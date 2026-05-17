# tests

import glob
import requests
import time
import sys

# Versuche, die Bibliotheken zu importieren
try:
    import adafruit_dht
    import board
    LIBS_AVAILABLE = True
except ImportError:
    print("WARNUNG: 'adafruit_dht' oder 'board' nicht gefunden!")
    print("Bitte installiere sie im venv: pip install adafruit-blinka adafruit-circuitpython-dht")
    LIBS_AVAILABLE = False

URL = "http://localhost:5000/api/temperature"

# Sensor nur initialisieren, wenn die Bibliotheken da sind
dht_device = None
if LIBS_AVAILABLE:
    try:
        # GPIO 4 (Pin 7 am Raspberry Pi)
        dht_device = adafruit_dht.DHT22(board.D4)
        print("DHT22 Sensor erfolgreich auf GPIO D4 initialisiert.")
    except Exception as e:
        print(f"Fehler bei der Sensor-Initialisierung: {e}")
        dht_device = None


def read_temp():
    # Falls die Hardware/Bibliothek fehlt, Dummy-Daten für Tests oder Fehler ausgeben
    if dht_device is None:
        print("Sensor nicht verfügbar (Simuliere keine Daten).")
        return None

    try:
        temperature_c = dht_device.temperature
        humidity = dht_device.humidity
        
        # Sicherheitscheck, da CircuitPython manchmal None zurückgibt ohne Exception
        if temperature_c is None or humidity is None:
            print("Sensor lieferte unvollständige Werte (None).")
            return None

        print(f"Temp: {temperature_c:.1f}°C    Humidity: {humidity}%")

        return {
            "temperature": round(temperature_c, 1),
            "humidity": round(humidity, 1)
        }

    except RuntimeError as err:
        # DHT-Sensoren werfen oft temporäre Lesefehler (z.B. Checksummenfehler).
        # Das ist normal, wir fangen es ab und versuchen es im nächsten Intervall erneut.
        print(f"Sensor liest ungenau (wird wiederholt): {err}")
        return None
    except Exception as err:
        print(f"Schwerwiegender Sensorfehler: {err}")
        return None

def send_to_server(data):
    if data is None:
        return
    try:
        # timeout=3 verhindert, dass das Skript einfriert, wenn der Server offline ist
        response = requests.post(URL, json=data, timeout=3)
        if response.status_code == 200:
            print(f"Erfolgreich gesendet: {data}")
        else:
            print(f"Server meldete Fehler: Status {response.status_code}")
    except requests.exceptions.RequestException as e:
        print(f"Netzwerkfehler beim Senden an {URL}: {e}")

# Hauptschleife
print("Starte Messschleife (Intervall: 10 Sekunden)...")
try:
    while True:
        data = read_temp()
        send_to_server(data)
        time.sleep(10)
except KeyboardInterrupt:
    print("\nSkript durch Benutzer beendet.")
    if dht_device:
        dht_device.exit() # Schließt den GPIO-Prozess sauber ab

import express from "express"
import pkg from "body-parser"
import { WebSocketServer, WebSocket } from "ws"
import path from "path"
import { fileURLToPath } from "url"
import { dirname } from "path"
import fs from "fs"

const { json } = pkg
const app = express()
app.use(json())

const __filename = fileURLToPath(import.meta.url)
const __dirname = dirname(__filename)

app.use(express.static(__dirname))

const HTML_FILE_PATH = path.join(__dirname, 'index.html')
let htmlContent = ''
try {
    htmlContent = fs.readFileSync(HTML_FILE_PATH, 'utf8')
    console.log("index.html erfolgreich geladen.")
} catch (error) {
    console.error(`Fehler beim Laden von ${HTML_FILE_PATH}:`, error)
}

let scores = {}
let tableMap = {}
let sensorData = {
    temperature: "N/A",
    humidity: "N/A"
}

// --- HTTP ENDPUNKTE ---
app.post("/register", (req, res) => {
    const deviceId = req.body.deviceId
    if (!deviceId) {
        return res.status(400).json({ error: "deviceId fehlt" })
    }
    
    const newTableId = `table-${deviceId.substring(0, 8)}`
    if (!tableMap[deviceId]) {
        tableMap[deviceId] = newTableId
        console.log(`Gerät ${deviceId} neu registriert als ${newTableId}`)
    }
    res.json({ tableId: tableMap[deviceId] })
})

app.get("/", (req, res) => {
    res.send(htmlContent)
})

app.post("/api/temperature", (req, res) => {
    console.log("Temperaturdaten empfangen:", req.body)
    const { temperature, humidity } = req.body

    if (typeof temperature !== "number") {
        console.warn("Ungültige Temperatur:", req.body)
        return res.status(400).json({ error: "invalid temperature" })
    }

    sensorData.temperature = `${temperature.toFixed(1)}°C`
    sensorData.humidity = typeof humidity === "number" ? `${humidity}%` : "N/A"

    console.log("Sensor OK:", sensorData.temperature, sensorData.humidity)

    broadcastScores() // Sofort an alle Clients pushen
    res.json({ status: "ok" })
})

// --- SERVER & WEBSOCKET KONFIGURATION ---
const server = app.listen(5000, "0.0.0.0", () => {
    console.log("Server läuft auf Port 5000 (HTTP/WS)")
})
const wss = new WebSocketServer({ server })

// Funktion zum Senden der aktuellen Spielstände an alle verbundenen Anzeigetafeln
function broadcastScores() {
    const data = JSON.stringify({
        type: "update",
        scores,
        temperature: sensorData.temperature,
        humidity: sensorData.humidity
    })

    wss.clients.forEach(client => {
        if (client.readyState === WebSocket.OPEN) {
            try {
                client.send(data)
            } catch (err) {
                console.error("Fehler beim Senden an Client:", err)
            }
        }
    })
}

// --- WEBSOCKET EVENT HANDLING ---
wss.on('connection', (ws) => {
    console.log('Neuer WebSocket-Client verbunden.')

    // Heartbeat-Setup für diesen spezifischen Client
    ws.isAlive = true
    ws.on('pong', () => {
        ws.isAlive = true
    })

    // Sofortigen Zustand beim Verbinden senden
    broadcastScores()

    // Wenn der Schiedsrichter (oder eine Anzeigetafel) eine Nachricht sendet
    ws.on('message', (message) => {
        try {
            const data = JSON.parse(message.toString())
            console.log("Empfangene Daten:", data)

            const tableId = data.table
            if (!tableId) {
                console.warn("Eingehende Nachricht ohne 'table' ID ignoriert.")
                return
            }

            ws.tableId = tableId // Verknüpfe die Tisch-ID mit dieser Verbindung
            scores[tableId] = data
            console.log(`Score für ${tableId} aktualisiert.`)

            broadcastScores()
        } catch (e) {
            console.error("Fehler beim Parsen der WebSocket-Nachricht:", e)
        }
    })

    ws.on('close', () => {
        console.log('WebSocket-Client getrennt.')
        if (ws.tableId) {
            console.log(`App getrennt → entferne Tisch ${ws.tableId}`)
            delete scores[ws.tableId]
            broadcastScores()
        } else {
            console.log('Keine Tisch-ID gesetzt, nichts zu entfernen.')
        }
    })
})

// --- GLOBALER HEARTBEAT INTERVALL (Überprüft alle Clients zentral) ---
const heartbeatInterval = setInterval(() => {
    wss.clients.forEach((ws) => {
        if (ws.isAlive === false) {
            console.log(`Client reagiert nicht (Ping Timeout) -> Verbindung beendet.`);
            if (ws.tableId) {
                delete scores[ws.tableId]
            }
            return ws.terminate()
        }

        ws.isAlive = false
        try {
            ws.ping()
        } catch (e) {
            console.error("Fehler beim Senden des Pings:", e)
        }
    })
}, 30000) // Alle 30 Sekunden prüfen

// Schließt das Intervall, falls der Server heruntergefahren wird (gute Praxis)
wss.on('close', () => {
    clearInterval(heartbeatInterval)
    clearInterval(fallbackBroadcastInterval)
})

// Fallback-Intervall (falls es keine Aktivität gibt, Daten alle 10 Sek synchronisieren)
const fallbackBroadcastInterval = setInterval(() => {
    broadcastScores()
}, 10000)

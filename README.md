/*
 * Project: GrainGuard - Smart Post-Harvest Grain Storage Monitor
 * Author:  Parth Sharma
 * Board:   NodeMCU 1.0 (ESP-12E Module / ESP8266)
 * Sensors: DS18B20 (Grain Core Temp), DHT11 (Ambient Air Temp & Humidity)
 * Output:  Standalone Wi-Fi Access Point Web Dashboard (http://192.168.4.1)
 */

#include <ESP8266WiFi.h>
#include <ESP8266WebServer.h>
#include <OneWire.h>
#include <DallasTemperature.h>
#include <DHT.h>

// ---------------- WI-FI HOTSPOT SETTINGS ----------------
const char* ap_ssid = "GrainGuard_Monitor";
const char* ap_pass = "12345678"; // Minimum 8 characters

// ---------------- SENSOR PIN DEFINITIONS ----------------
#define ONE_WIRE_BUS D1  // GPIO5: DS18B20 Data (with 1k-4.7k pull-up to 3V3)
#define DHT_PIN D2       // GPIO4: DHT11 Data
#define DHT_TYPE DHT11

OneWire oneWire(ONE_WIRE_BUS);
DallasTemperature grainSensor(&oneWire);
DHT dht(DHT_PIN, DHT_TYPE);

ESP8266WebServer server(80);

// ---------------- GLOBAL SENSOR & THREAT VARIABLES ----------------
float grainTemp = 0.0;
float airTemp = 0.0;
float humidity = 0.0;

bool grainOK = false;
bool dhtOK = false;

int threat = 0;
String threatLevel = "WAITING";
unsigned long lastUpdate = 0;

// ---------------- WHEAT SPOILAGE THREAT CALCULATION ----------------
void calculateThreat() {
  int score = 0;

  if (!grainOK || !dhtOK) {
    threatLevel = "SENSOR ERROR";
    threat = 0;
    return;
  }

  // Grain core temperature risk (Wheat safe threshold <= 25°C)
  if (grainTemp >= 35.0) score += 35;
  else if (grainTemp >= 30.0) score += 20;
  else if (grainTemp >= 25.0) score += 8;

  // Ambient air humidity risk (Wheat safe threshold <= 65% RH)
  if (humidity >= 75.0) score += 35;
  else if (humidity >= 65.0) score += 25;
  else if (humidity >= 60.0) score += 12;

  // Ambient air temperature risk
  if (airTemp >= 35.0) score += 25;
  else if (airTemp >= 30.0) score += 15;
  else if (airTemp >= 25.0) score += 5;

  threat = constrain(score, 0, 100);

  // Risk classification
  if (threat < 25) {
    threatLevel = "LOW";
  } else if (threat < 50) {
    threatLevel = "MODERATE";
  } else if (threat < 75) {
    threatLevel = "HIGH";
  } else {
    threatLevel = "CRITICAL";
  }
}

// ---------------- READ SENSORS ----------------
void readSensors() {
  grainSensor.requestTemperatures();
  grainTemp = grainSensor.getTempCByIndex(0);

  airTemp = dht.readTemperature();
  humidity = dht.readHumidity();

  grainOK = (grainTemp != DEVICE_DISCONNECTED_C &&
             grainTemp >= -55.0 && grainTemp <= 125.0);

  dhtOK = !isnan(airTemp) && !isnan(humidity) &&
          airTemp >= -40.0 && airTemp <= 80.0 &&
          humidity >= 0.0 && humidity <= 100.0;

  calculateThreat();
}

// ---------------- WEB DASHBOARD HTML ----------------
const char webpage[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>GrainGuard - Parth Sharma</title>
<style>
* { box-sizing: border-box; }
body { margin: 0; padding: 20px; font-family: 'Segoe UI', Arial, sans-serif; background: #07120d; color: #ffffff; }
.container { max-width: 850px; margin: auto; }
.header { padding: 20px 5px; border-bottom: 1px solid #263a2e; margin-bottom: 25px; }
.header h1 { font-size: 34px; margin: 0; color: #80e69a; letter-spacing: 1px; }
.header small { color: #82978a; font-size: 13px; }
.crop { font-size: 23px; margin-bottom: 20px; font-weight: bold; }
.crop span { color: #80e69a; }
.section-title { color: #9db4a3; font-size: 13px; letter-spacing: 2px; margin-bottom: 14px; }
.grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 14px; }
.card { background: #112219; border: 1px solid #263c2d; padding: 22px; border-radius: 15px; }
.card.full { grid-column: span 2; }
.card-title { color: #9db4a3; font-size: 14px; margin-bottom: 14px; }
.value { font-size: 35px; font-weight: bold; color: #eaffed; }
.unit { font-size: 17px; color: #80e69a; }
.threat-card { margin-top: 25px; padding: 25px; background: #112219; border: 1px solid #304b38; border-radius: 18px; }
.threat-heading { font-size: 20px; font-weight: bold; margin-bottom: 25px; }
.threat-content { display: flex; justify-content: space-around; align-items: center; flex-wrap: wrap; gap: 20px; }
.circle { width: 165px; height: 165px; border-radius: 50%; display: flex; align-items: center; justify-content: center; background: conic-gradient(#36cf72 0%, #203c2a 0%); position: relative; }
.circle::before { content: ""; position: absolute; width: 135px; height: 135px; background: #112219; border-radius: 50%; }
.circle-text { z-index: 1; text-align: center; }
.circle-text h2 { font-size: 35px; margin: 0; }
.circle-text small { color: #9db4a3; }
.status { font-size: 25px; font-weight: bold; color: #36cf72; margin-bottom: 10px; }
.status-description { color: #a3b7a8; font-size: 14px; max-width: 240px; line-height: 1.6; }
.warning { margin-top: 22px; background: #1b3022; padding: 15px; border-radius: 10px; color: #b8d7c0; font-size: 12px; line-height: 1.7; }
.footer { margin-top: 25px; text-align: center; color: #607568; font-size: 12px; }
#connection { color: #36cf72; font-size: 12px; margin-top: 15px; }
@media(max-width: 500px) {
  body { padding: 14px; }
  .header h1 { font-size: 29px; }
  .card { padding: 17px; }
  .value { font-size: 29px; }
}
</style>
</head>
<body>
<div class="container">
  <div class="header">
    <h1>GrainGuard</h1>
    <small>by Parth Sharma</small>
    <div id="connection">● CONNECTING TO DEVICE</div>
  </div>

  <div class="crop">🌾 <span>Wheat</span> Monitoring</div>
  <div class="section-title">LIVE SENSOR READINGS</div>

  <div class="grid">
    <div class="card">
      <div class="card-title">🌡 Grain Temperature</div>
      <div class="value"><span id="grain">--</span> <span class="unit">°C</span></div>
    </div>
    <div class="card">
      <div class="card-title">💧 Air Humidity</div>
      <div class="value"><span id="humidity">--</span> <span class="unit">%</span></div>
    </div>
    <div class="card full">
      <div class="card-title">🌤 Air Temperature</div>
      <div class="value"><span id="air">--</span> <span class="unit">°C</span></div>
    </div>
  </div>

  <div class="threat-card">
    <div class="threat-heading">Grain Threat Assessment</div>
    <div class="threat-content">
      <div class="circle" id="circle">
        <div class="circle-text">
          <h2><span id="percentage">--</span>%</h2>
          <small>THREAT SCORE</small>
        </div>
      </div>
      <div>
        <div class="status" id="level">WAITING</div>
        <div class="status-description" id="description">Waiting for sensor readings...</div>
      </div>
    </div>
    <div class="warning">
      <b>⚠ Important:</b> This percentage is an experimental environmental risk indicator, not a measured probability of spoilage. Grain moisture content is not directly measured by the installed sensors.
    </div>
  </div>

  <div class="footer">
    GRAINGUARD | LIVE WHEAT STORAGE MONITORING
    <p>Automatic updates every 2.5 seconds</p>
  </div>
</div>

<script>
async function updateData() {
  try {
    const response = await fetch('/data');
    const data = await response.json();

    document.getElementById("connection").innerHTML = "● DEVICE CONNECTED";
    document.getElementById("grain").innerText = data.grainOK ? data.grain.toFixed(1) : "--";
    document.getElementById("air").innerText = data.dhtOK ? data.air.toFixed(1) : "--";
    document.getElementById("humidity").innerText = data.dhtOK ? data.humidity.toFixed(0) : "--";
    document.getElementById("percentage").innerText = data.threat;

    const level = document.getElementById("level");
    level.innerText = data.level;

    let color = "#36cf72";
    let description = "Conditions look favourable for wheat storage.";

    if (data.level === "MODERATE") {
      color = "#e8c34a";
      description = "Some conditions need monitoring.";
    } else if (data.level === "HIGH") {
      color = "#ff963d";
      description = "Unfavourable conditions detected. Inspect the grain.";
    } else if (data.level === "CRITICAL") {
      color = "#ff4d4d";
      description = "Severe spoilage risk! Ventilate and cool grain immediately.";
    } else if (data.level === "SENSOR ERROR") {
      color = "#9e9e9e";
      description = "Check DS18B20 or DHT11 wiring connections.";
    }

    level.style.color = color;
    document.getElementById("description").innerText = description;
    document.getElementById("circle").style.background =
      `conic-gradient(${color} ${data.threat}%, #203c2a ${data.threat}%)`;
  } catch (err) {
    document.getElementById("connection").innerHTML = "● RECONNECTING...";
  }
}
setInterval(updateData, 2500);
updateData();
</script>
</body>
</html>
)rawliteral";

// ---------------- SERVER HANDLERS ----------------
void handleRoot() {
  server.send_P(200, "text/html", webpage);
}

void handleData() {
  String json = "{";
  json += "\"grain\":" + String(grainTemp, 1) + ",";
  json += "\"air\":" + String(airTemp, 1) + ",";
  json += "\"humidity\":" + String(humidity, 0) + ",";
  json += "\"grainOK\":" + String(grainOK ? "true" : "false") + ",";
  json += "\"dhtOK\":" + String(dhtOK ? "true" : "false") + ",";
  json += "\"threat\":" + String(threat) + ",";
  json += "\"level\":\"" + threatLevel + "\"";
  json += "}";
  server.send(200, "application/json", json);
}

// ---------------- SETUP & LOOP ----------------
void setup() {
  Serial.begin(9600);
  delay(500);

  grainSensor.begin();
  dht.begin();

  // Configure Standalone Wi-Fi Access Point
  WiFi.persistent(false);
  WiFi.disconnect(true);
  delay(300);
  WiFi.mode(WIFI_AP);

  IPAddress local_IP(192, 168, 4, 1);
  IPAddress gateway(192, 168, 4, 1);
  IPAddress subnet(255, 255, 255, 0);
  WiFi.softAPConfig(local_IP, gateway, subnet);
  WiFi.softAP(ap_ssid, ap_pass, 1, false);

  server.on("/", handleRoot);
  server.on("/data", handleData);
  server.begin();

readSensors();
}
void loop() {
server.handleClient();
if (millis() - lastUpdate >= 2500) {
lastUpdate = millis();
readSensors();
}
}

#include <WiFi.h>
#include <WebServer.h>
const char* AP_NAME = "HANDBALL_SYSTEM";
const char* AP_PASSWORD = "12345678";
WebServer server(80);
const int TRIG1 = 5;
const int ECHO1 = 18;
const int TRIG2 = 19;
const int ECHO2 = 21;
const float DETECTION_LIMIT_CM = 25.0;
const float REARM_LIMIT_CM = 30.0;
const unsigned long SENSOR_TIMEOUT_US = 12000;
const unsigned long SHOT_COOLDOWN_MS = 700;
const unsigned long SAMPLE_DELAY_MS = 25;
float distance1 = -1.0;
float distance2 = -1.0;
float previousDistance = -1.0;
unsigned long previousSampleTime = 0;
unsigned long lastShotTime = 0;
unsigned long shotCount = 0;
float lastSpeedMps = 0.0;
String lastZone = "None";
String lastResult = "Waiting";
bool shotArmed = true;
const int HISTORY_SIZE = 10;
String shotHistory[HISTORY_SIZE];
int historyIndex = 0;
float readUltrasonicCM(int trigPin, int echoPin) {
 digitalWrite(trigPin, LOW);
 delayMicroseconds(3);
 digitalWrite(trigPin, HIGH);
 delayMicroseconds(10);
 digitalWrite(trigPin, LOW);
 unsigned long duration =
 pulseIn(echoPin, HIGH, SENSOR_TIMEOUT_US);
 if (duration == 0) {
 return -1.0;
 }
 return (duration * 0.0343) / 2.0; 37
 addHistory(entry);
 Serial.println(entry);
 } } if (currentDistance >= REARM_LIMIT_CM) {
 shotArmed = true;
 } }
String buildDashboardPage() {
 String html = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Smart Handball Analytics</title>
<style>
body{font-family:Arial,sans-
serif;background:#f2f4f7;margin:0;padding:20px}
h1{text-align:center;color:#172554}
.wrap{max-width:900px;margin:auto}
.card{background:white;padding:16px;margin:12px 0;border-radius:10px;
box-shadow:0 2px 8px #0001}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
.zone{padding:20px;text-align:center;background:#dbeafe;border-radius:8px;
font-size:20px;font-weight:bold}
.value{font-size:25px;color:#1d4ed8;font-weight:bold}
small{color:#475569}
</style>
</head>
<body><div class="wrap">
<h1>Smart Handball Goal-Post Analytics</h1>
<div class="grid">
<div class="card">Total Shots<div class="value" id="shots">0</div></div>
<div class="card">Last Zone<div class="value" 
id="zone">None</div></div>
<div class="card">Estimated Speed<div class="value" id="speed">0.00 
m/s</div></div>
<div class="card">Speed Level<div class="value" 
id="level">Low</div></div>
</div>
<div class="card"><h3>Sensor Readings</h3>
<p>Sensor 1: <span id="d1">--</span> cm</p>
<p>Sensor 2: <span id="d2">--</span> cm</p>
<p>Status: <span id="status">Waiting</span></p></div>
<div class="card"><h3>Goal Zones</h3> 38
<div class="grid">
<div class="zone">G1</div><div class="zone">G2</div>
<div class="zone">G3</div><div class="zone">G4</div>
</div></div>
<div class="card"><h3>Recent Shots</h3><div id="history">No shots 
recorded</div></div>
<small>Connect to the HANDBALL_SYSTEM Wi-Fi network and open 
192.168.4.1.</small>
</div>
<script>
async function refreshData() {
try {
 const r=await fetch('/data');
 const d=await r.json();
 document.getElementById('shots').textContent=d.shots;
 document.getElementById('zone').textContent=d.zone;
 document.getElementById('speed').textContent=d.speed.toFixed(2)+' m/s';
 document.getElementById('level').textContent=d.level;
 document.getElementById('d1').textContent=d.d1.toFixed(1);
 document.getElementById('d2').textContent=d.d2.toFixed(1);
 document.getElementById('status').textContent=d.status;
 document.getElementById('history').innerHTML=d.history;
}catch(e){console.log('Dashboard update failed');}
}
setInterval(refreshData,1000);
refreshData();
</script>
</body></html>
)rawliteral";
 return html;
}
void handleRoot() {
 server.send(200, "text/html", buildDashboardPage()); }
void s etup() {
 Serial.begin(115200);
 pinMode(TRIG1, OUTPUT);
 pinMode(ECHO1, INPUT);
 pinMode(TRIG2, OUTPUT);
 pinMode(ECHO2, INPUT);
 digitalWrite(TRIG1, LOW);
 digitalWrite(TRIG2, LOW);
 WiFi.mode(WIFI_AP); 39
 WiFi.softAP(AP_NAME, AP_PASSWORD);
 Serial.println();
 Serial.println("Smart Handball System Started");
 Serial.print("Dashboard IP: ");
 Serial.println(WiFi.softAPIP());
 server.on("/", handleRoot);
 server.on("/data", handleData);
 server.begin();
 previousSampleTime = millis();
}
void loop() {
 server.handleClient();
 unsigned long now = millis();
 distance1 = readUltrasonicCM(TRIG1, ECHO1);
 delay(SAMPLE_DELAY_MS);
 distance2 = readUltrasonicCM(TRIG2, ECHO2);
 float nearestDistance = -1.0;
 int activeSensor = 0;
 if (distance1 >= 0 && distance2 >= 0) {
 if (distance1 <= distance2) {
 nearestDistance = distance1;
 activeSensor = 1;
 } else {
 nearestDistance = distance2;
 activeSensor = 2;
 } } else if (distance1 >= 0) {
 nearestDistance = distance1;
 activeSensor = 1;
 } else if (distance2 >= 0) {
 nearestDistance = distance2;
 activeSensor = 2;
 } if (activeSensor != 0) {
 processSensorReading(activeSensor, nearestDistance, now);
 previousDistance = nearestDistance; }
 previousSampleTime = now;
 Serial.print("US1: ");
 Serial.print(distance1);
 Serial.print(" cm | US2: ");
 Serial.print(distance2);
 Serial.println(" cm");
 delay(50);
}# Smart-Handball-Training-Analytics
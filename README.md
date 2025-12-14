# 🚪 IoT Door Status Monitor (ESP8266 Web Server)

Project ini adalah sistem keamanan pintu sederhana berbasis IoT menggunakan **WeMos D1 Mini (ESP8266)**. Sistem ini memonitor status pintu (Terbuka/Tertutup) menggunakan sensor magnet dan menampilkannya secara *real-time* melalui antarmuka Web Browser.

## 📝 Deskripsi Sistem
Alat ini bekerja dengan cara membaca input dari sensor magnet (Reed Switch).
1.  Jika pintu **TERBUKA**:
    * Buzzer berbunyi (Alarm).
    * LED indikator menyala.
    * Tampilan Web berubah menjadi Merah (Animasi bahaya).
2.  Jika pintu **TERTUTUP**:
    * Buzzer mati.
    * LED mati.
    * Tampilan Web berwarna Hijau (Aman).

Sistem menggunakan **AJAX (Fetch API)** sehingga status di web diperbarui setiap detik tanpa perlu refresh halaman manual.

## 🛠️ Kebutuhan Hardware
* **Microcontroller**: WeMos D1 Mini / NodeMCU ESP8266.
* **Sensor**: Magnetic Door Switch (Reed Switch).
* **Actuator**: Active Buzzer 5V & LED (dengan resistor 220Ω).
* **Kabel Jumper** & Breadboard.

## 🔌 Skema Rangkaian (Wiring)

Berikut adalah koneksi pin pada WeMos D1 Mini:

| Komponen | Pin WeMos / ESP8266 | Keterangan |
| :--- | :--- | :--- |
| **Sensor Pintu (Kaki 1)** | **Pin D1** (GPIO 5) | Mode `INPUT_PULLUP` |
| **Sensor Pintu (Kaki 2)** | **GND** | Ground |
| **Buzzer (+)** | **Pin D3** (GPIO 0) | Output Alarm |
| **Buzzer (-)** | **GND** | Ground |
| **LED Anoda (+)** | **Pin D7** (GPIO 13) | Indikator Visual |
| **LED Katoda (-)** | **GND** | Gunakan Resistor 220Ω |

## 🚀 Cara Instalasi
1.  Buka **Arduino IDE**.
2.  Pastikan board **ESP8266** sudah terinstal di Board Manager.
3.  Edit bagian konfigurasi WiFi di dalam kode:
    ```cpp
    const char* ssid = "NAMA_WIFI_ANDA";
    const char* password = "PASSWORD_WIFI_ANDA";
    ```
4.  Upload kode ke WeMos D1 Mini.
5.  Buka **Serial Monitor** (Baudrate 115200) untuk melihat IP Address.
6.  Buka Browser (HP/Laptop) dan ketik IP Address tersebut.

## 💻 Source Code

```cpp
/**********************************************
 Project : Deteksi Pintu Sederhana - Web Interface
 Chip : WeMos D1 Mini
 Input : Sensor Magnet di D1
 Output : Web Status
 ********************************************/
#include <ESP8266WiFi.h>
#include <ESP8266WebServer.h>

//---GANTI SESUAI JARINGAN WIFI ANDA---
const char* ssid = "WIFI IOT";
const char* password = "87654321";

#define DOOR_SENSOR  D1  // Sensor pintu di pin D1
#define BUZZ D3          // Buzzer
#define LED D7           // LED indikator

ESP8266WebServer server(80);

bool doorOpen = false;  // Status pintu

// ============== HTML SANGAT SEDERHANA ==============
const char MAIN_PAGE[] PROGMEM = R"=====(
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Door Status Monitor</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: Arial, sans-serif;
            background: #000;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        
        .status-container {
            text-align: center;
            width: 100%;
        }
        
        .status-box {
            font-size: 80px;
            font-weight: bold;
            padding: 50px;
            border-radius: 20px;
            margin: 20px;
            color: white;
            text-shadow: 0 0 20px rgba(255,255,255,0.5);
        }
        
        .open {
            background: linear-gradient(45deg, #ff0000, #ff4444);
            box-shadow: 0 0 50px red;
            animation: alarm 1s infinite;
        }
        
        .closed {
            background: linear-gradient(45deg, #00aa00, #00ff00);
            box-shadow: 0 0 50px green;
        }
        
        @keyframes alarm {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }
        
        .timestamp {
            color: white;
            font-size: 20px;
            margin-top: 20px;
            opacity: 0.8;
        }
    </style>
</head>
<body>
    <div class="status-container">
        <div class="status-box" id="doorStatus">
            LOADING...
        </div>
        <div class="timestamp" id="lastUpdate">
            Memuat data...
        </div>
    </div>
    
    <script>
        // Format waktu
        function getCurrentTime() {
            const now = new Date();
            return now.getHours().toString().padStart(2, '0') + ':' + 
                   now.getMinutes().toString().padStart(2, '0') + ':' + 
                   now.getSeconds().toString().padStart(2, '0');
        }
        
        // Ambil status dari ESP8266
        function updateStatus() {
            fetch('/status')
                .then(response => response.json())
                .then(data => {
                    const statusBox = document.getElementById('doorStatus');
                    const timestamp = document.getElementById('lastUpdate');
                    
                    if (data.status === "OPEN") {
                        statusBox.innerHTML = "🚨 PINTU TERBUKA";
                        statusBox.className = "status-box open";
                        document.body.style.background = "#220000";
                    } else {
                        statusBox.innerHTML = "✅ PINTU TERTUTUP";
                        statusBox.className = "status-box closed";
                        document.body.style.background = "#002200";
                    }
                    
                    timestamp.innerHTML = "Terakhir update: " + getCurrentTime();
                })
                .catch(error => {
                    document.getElementById('doorStatus').innerHTML = "ERROR";
                    console.log('Error:', error);
                });
        }
        
        // Update setiap 1 detik
        setInterval(updateStatus, 1000);
        
        // Update pertama kali
        updateStatus();
    </script>
</body>
</html>
)=====";

// ============== FUNGSI WEB SERVER ==============
void handleRoot() {
  server.send_P(200, "text/html", MAIN_PAGE); 
}

void handleStatus() {
  // Kirim status dalam format JSON sederhana
  String json = "{";
  json += "\"status\":\"";
  json += (doorOpen ? "OPEN" : "CLOSED");
  json += "\",";
  json += "\"sensor\":";
  json += digitalRead(DOOR_SENSOR);
  json += "}";
  
  server.send(200, "application/json", json);
}

// ============== SETUP ==============
void setup() {
  Serial.begin(115200);
  delay(1000);
  
  Serial.println("\n\n=== DOOR STATUS MONITOR ===");
  
  // Setup pin
  pinMode(DOOR_SENSOR, INPUT_PULLUP);
  pinMode(BUZZ, OUTPUT);
  pinMode(LED, OUTPUT);
  
  digitalWrite(BUZZ, LOW);
  digitalWrite(LED, LOW);
  
  // Koneksi WiFi
  Serial.print("Connecting to WiFi: ");
  Serial.println(ssid);
  
  WiFi.begin(ssid, password);
  
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
    digitalWrite(LED, !digitalRead(LED));
  }
  
  Serial.println("\nWiFi CONNECTED!");
  Serial.print("IP Address: ");
  Serial.println(WiFi.localIP());
  
  // Blink LED 3x cepat tanda koneksi sukses
  for(int i=0; i<3; i++) {
    digitalWrite(LED, HIGH);
    delay(100);
    digitalWrite(LED, LOW);
    delay(100);
  }
  
  // Setup web server
  server.on("/", handleRoot);
  server.on("/status", handleStatus);
  server.begin();
  
  Serial.println("Web server started!");
  Serial.println("Access at: http://" + WiFi.localIP().toString());
  
  // Baca status awal
  doorOpen = (digitalRead(DOOR_SENSOR) == HIGH);
  
  if(doorOpen) {
    digitalWrite(BUZZ, HIGH); 
  }
}

// ============== LOOP ==============
void loop() {
  server.handleClient();
  
  // Baca sensor pintu
  bool currentState = (digitalRead(DOOR_SENSOR) == HIGH);
  
  if(currentState != doorOpen) {
    doorOpen = currentState;
    
    if(doorOpen) {
      Serial.println("ALARM: DOOR OPEN!");
      digitalWrite(BUZZ, HIGH);  
      digitalWrite(LED, HIGH);   
    } else {
      Serial.println("DOOR CLOSED");
      digitalWrite(BUZZ, LOW);   
      digitalWrite(LED, LOW);    
    }
  }
  
  delay(100); 
}

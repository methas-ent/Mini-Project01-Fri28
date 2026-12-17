# Levi-Ball: ระบบรักษาระดับลูกปิงปองด้วย PID ควบคุมและติดตามผ่าน MQTT

โครงงาน **Mini Project 1** (ประเมิน **CLO 2 – CLO 4** ระดับ Mastery)  
**สมาชิก:**
1. เมธัส นายสู่ (680610708)
2. นายธนาธิป ทิพศรี (680610679)

> **หมายเหตุการปรับฮาร์ดแวร์:** เอกสารฉบับนี้อัปเดตจากเซ็นเซอร์เดิม (Sharp GP2Y0A21YK0F) เป็น **Ultrasonic (HC-SR04)** ตามการใช้งานจริง พร้อมวิธีต่อวงจร โค้ดครบทุก Phase และตารางเทียบเกณฑ์ CLO

---

## ภาพรวมการเชื่อมโยง Phase กับเกณฑ์ CLO 2–4

| Phase | งานหลักที่ทำ | CLO ที่ครอบคลุม | หลักฐานที่ต้องเก็บ |
| :--- | :--- | :--- | :--- |
| **Phase 1** | พิสูจน์ฟิสิกส์ (พัดลม + กรวย + ท่อ) & วัดกระแสจริง | **CLO 3** (Power Budget) | คลิป/ภาพลูกบอลลอย + ค่ากระแสวัดจริงเทียบ Adapter `24 V` |
| **Phase 2** | วงจรขับ MOSFET `IRLZ44N` + Flyback `1N5819` + PWM 25 kHz | **CLO 3** (Actuation 3/3) | รูปวงจร, ภาพ Scope ขา `GPIO18` / `Drain`, ตารางกระแส vs สเปก |
| **Phase 3** | Ultrasonic `HC-SR04` + Divider `10k/20k` + EMA Filter + ปุ่ม Debounce | **CLO 2** (Sensing 3 จาก 5) | กราฟ Calibration, Serial Plotter ก่อน/หลังกรอง, เทียบ `10/25/50/100 Hz`, ผล Debounce |
| **Phase 4** | โหมด A (On/Off + Hysteresis) + `FAULT` state ด้วย Loop `50 Hz` (`millis()`) | **CLO 2** (Hysteresis — ครบ 4/5 เกณฑ์) | กราฟสลับสถานะ Hysteresis (จุด MVP มีของส่งได้แน่นอน) |
| **Phase 5** | Wi-Fi + Non-blocking MQTT (`5 Hz`) + Node-RED Dashboard | **CLO 4** (IoT 3/3) | ภาพ Dashboard แสดงผล + สั่งงานกลับได้, ตาราง Topic, ไฟล์ Flow JSON |
| **Phase 6** | โหมด B (PID + `PWM_hover` + Anti-windup) + จูน + ซ้อมนำเสนอ | **CLO 3** (เสริม Step Response) + **Mastery** | กราฟ Step Response ก่อน/หลังจูน + ซ้อมตอบ Design Reasoning |

---

## แผนผังขาต่อวงจรทั้งหมด (ESP32 Pinout)

| อุปกรณ์ / ขา | ต่อเข้ากับ | หมายเหตุสำคัญ |
| :--- | :--- | :--- |
| **MOSFET `IRLZ44N` Gate (ขาซ้าย)** | `GPIO18` ผ่าน `R 220 Ω` + ดึงลง `GND` ด้วย `R 10 kΩ` | หันตัวหนังสือเข้าตัว: ซ้าย=**G**, กลาง=**D**, ขวา=**S** |
| **MOSFET Drain (ขากลาง)** | สายดำพัดลม (`-`) | ห้ามต่อสายดำพัดลมลง `GND` ตรงๆ |
| **MOSFET Source (ขาขวา)** | `GND` ร่วม | เชื่อม `GND` ESP32 ↔ Adapter 24 V (ขั้วลบ) ↔ Source |
| **พัดลม 24 V DC สายแดง (`+`)** | `+24 V` จาก Adapter 24 V | พัดลมที่ใช้: `24 V, 0.29 A`; ห้ามให้ `+24 V` แตะขา ESP32 |
| **Diode `1N5819` (Flyback)** | คร่อมพัดลม: **ขีดเงิน (K) → `+24 V`**, ฝั่งดำ (A) → **Drain** | ตรวจพิกัดไดโอดและแรงดันเอาต์พุต Adapter ก่อนจ่ายไฟ |
| **HC-SR04 `VCC` / `GND`** | `5V (VIN)` / `GND` ร่วม | ต่อ `C 10 µF` (`+` เข้า `5V`, `-` เข้า `GND`) ใกล้ตัวเซ็นเซอร์ |
| **HC-SR04 `TRIG`** | `GPIO27` | ห้ามใช้ `GPIO34–39` เพราะเป็น Input-only |
| **HC-SR04 `ECHO` (5 V)** | ผ่าน `R 10 kΩ` → **`GPIO34`** ← `R 20 kΩ` (`10k+10k`) → `GND` | ลดแรงดัน `5 V` เหลือ `3.33 V` ป้องกันขา ESP32 |
| **ปุ่ม 1 (Start / Stop)** | `GPIO25` ↔ `GND` | ใช้ `INPUT_PULLUP` ภายใน |
| **ปุ่ม 2 (เปลี่ยน Setpoint)** | `GPIO26` ↔ `GND` | ใช้ `INPUT_PULLUP` ภายใน |

---

## ขั้นตอนการทำทีละ Phase

### Phase 1: พิสูจน์ฟิสิกส์ก่อน (CLO 3 — Power Budget)
1. ประกอบพัดลม 24 V DC (0.29 A) + กรวยกระดาษแข็ง/เทป + ท่อใส (~45 cm) พร้อมยกฐานพัดลมให้ลอยจากพื้นโต๊ะเพื่อให้ดูดอากาศเข้าได้
2. ใส่ตะแกรงกันลูกบอลหล่นโดนใบพัดด้านล่าง และตัวกั้นโซนบอดด้านบน (~6–12 cm ใต้เซ็นเซอร์)
3. จ่ายไฟ 24 V ตามพิกัดพัดลม ทดสอบว่าลูกปิงปองลอยได้และลมนิ่งพอ (ถ้าลมหมุนวนแรงให้เพิ่มหลอดกาแฟ/ตะแกรงทำ Flow Straightener)
4. ใช้มัลติมิเตอร์วัดกระแสพัดลมจริง แล้วเทียบกับ Adapter `24 V` และค่าพิกัดพัดลม `0.29 A` เก็บเป็นหลักฐาน **Power Budget**; ตรวจว่ากระแส Adapter รองรับกระแสเริ่มหมุนของพัดลมด้วย

---

### Phase 2: Actuation (CLO 3 — ครบ 3/3)
1. **ต่อวงจร Low-side MOSFET:**
   * `GPIO18` → `R 220 Ω` → `Gate` และ `Gate` → `R 10 kΩ` → `GND`
   * `+24 V` → สายแดงพัดลม (`+`) | สายดำพัดลม (`-`) → `Drain` | `Source` → `GND` ร่วมกับขั้วลบ Adapter และ GND ของ ESP32
   * `1N5819` คร่อมพัดลม: ขีดสีเงินต่อ `+24 V`, ฝั่งดำต่อ `Drain`
2. **เช็ก Pre-power ก่อนเสียบ 24 V:** ตรวจขั้ว `1N5819`, ขา `G-D-S`, `GND` ร่วม และอย่าให้สาย `24 V` แตะ ESP32
3. **ทดสอบ PWM 25 kHz:** อัปโหลดโค้ดผ่าน USB ก่อนเสียบ Adapter 24 V เพื่อเทสต์ Duty `0% → 25% → 50% → 75% → 100%` *(ถ้าพัดลม 2 สายไม่หมุนช่วง Duty ต่ำ ให้ตรวจข้อกำหนด PWM ของผู้ผลิตและลองลดความถี่เป็น `500–1000 Hz`)*
4. **เก็บหลักฐาน CLO 3:**
   * รูปวงจรจริง + ตารางกระแสพัดลมวัดจริง (`24 V, 0.29 A` ตามป้ายพัดลม) เทียบกับพิกัด Adapter และ `IRLZ44N`
   * ภาพ Scope จับขา `GPIO18` และ `Drain` ตอนปิดโหลด *(อย่าถอด Diode ออกลองถ้าไม่มี MOSFET สำรอง)*

---

### Phase 3: Sensing — Ultrasonic & Buttons (CLO 2 — 3 จาก 5 หัวข้อ)
1. **ต่อวงจรเพิ่ม:**
   * `HC-SR04`: `VCC → 5V` (คร่อม `C 10 µF`), `GND → GND`, `TRIG → GPIO27`, `ECHO → ตัวแบ่งแรงดัน 10k/20k → GPIO34`
   * ปุ่มกด 2 ปุ่มต่อเข้า `GPIO25`, `GPIO26` และลง `GND`
2. **อ่านค่าแบบ Non-blocking 50 Hz:** ใช้ `attachInterrupt` จับเวลาขา `ECHO` เพื่อไม่ให้ Loop `50 Hz` (`20 ms`) สะดุด (ห้ามใช้ `pulseIn()` แบบไม่มี Timeout)
3. **ทำ Filter & Debounce:** ใช้ EMA Filter (`ALPHA = 0.30`) กรอง Noise ของระยะ `h = TUBE_LEN - d` และทำ Debounce `30 ms` ให้ปุ่มทั้ง 2 ปุ่ม
4. **เก็บหลักฐาน CLO 2:**
   * กราฟ Calibration (วัดระยะจริงด้วยไม้บรรทัดเทียบค่าจาก Ultrasonic)
   * ภาพ Serial Plotter เทียบค่า `Raw` vs `Filtered`
   * ผลเทียบ Sampling Rate `10 / 25 / 50 / 100 Hz` (สังเกต Ghost Echo ที่ `100 Hz` และ Delay ที่ `10 Hz`)
   * ผลทดสอบ Debounce ปุ่มกด (กด 1 ครั้งเปลี่ยนสถานะ 1 ครั้ง ไม่เด้งซ้ำ)

---

### Phase 4: โหมด A (On/Off + Hysteresis) & FAULT State (CLO 2 — ครบ 4/5 เกณฑ์)
1. **Loop ควบคุม `50 Hz` ด้วย `millis()`** (ไม่มี `delay()`)
2. **โหมด A (`On/Off + Hysteresis ±1.5 cm`):**
   * `h < SP - 1.5 cm` → `PWM = PWM_HIGH` (ตั้งต้น ~70%)
   * `h > SP + 1.5 cm` → `PWM = PWM_LOW` (ตั้งต้น ~40%)
   * อยู่ในช่วง `SP ± 1.5 cm` → คงค่า PWM เดิม (กันพัดลมสลับถี่)
3. **สถานะป้องกัน `FAULT` (Hysteresis):**
   * เข้า `FAULT` เมื่อ `d < 12 cm` หรืออ่านค่าไม่ได้เกิน `0.5 s` → ลด PWM เป็นค่าต่ำปลอดภัย (`~20%`)
   * กลับ `RUNNING` เมื่อ `d > 15 cm` ต่อเนื่อง `0.5 s`
4. **เก็บหลักฐาน CLO 2:** แคปภาพ Serial Plotter เห็น `PWM` สลับขึ้น-ลงเฉพาะตอนข้ามขอบ `SP ± 1.5 cm` และทดสอบเข้า-ออกสถานะ `FAULT` *(จุดนี้ถือเป็น MVP พร้อมส่งงานแล้ว)*

---

### Phase 5: IoT — Wi-Fi, MQTT & Node-RED Dashboard (CLO 4 — ครบ 3/3)

1. **ติดตั้ง Library & Node-RED:**
   * Arduino IDE: ติดตั้ง `PubSubClient` (by Nick O'Leary)
   * Node-RED: รัน `node-red` ใน CMD → เปิด `http://127.0.0.1:1880` → `☰` → **Manage palette** → Install `node-red-dashboard`
2. **Import ไฟล์ Dashboard สำเร็จรูป:**
   * กด `Ctrl + I` ใน Node-RED → เลือกไฟล์ [nodered_levi_ball_flow.json](./nodered_levi_ball_flow.json) → กด **Deploy**
   * เปิดหน้า Dashboard ที่ **`http://127.0.0.1:1880/ui`**
3. **ตาราง MQTT Topic (ใช้ Broker `broker.hivemq.com:1883`, Prefix `levi/team01/`):**

| ทิศทาง | Topic | ตัวอย่าง Payload | หน่วย |
| :--- | :--- | :--- | :--- |
| ESP32 → Dashboard | `levi/team01/height` | `{"raw":19.8,"filt":20.1}` | cm |
| ESP32 → Dashboard | `levi/team01/pwm` | `62.4` | % |
| ESP32 → Dashboard | `levi/team01/status` | `{"state":"RUNNING","mode":"A","sp":20.0}` | - |
| Dashboard → ESP32 | `levi/team01/cmd/run` | `START` / `STOP` | - |
| Dashboard → ESP32 | `levi/team01/cmd/setpoint` | `20` | cm |
| Dashboard → ESP32 | `levi/team01/cmd/mode` | `A` / `B` | - |
| Dashboard → ESP32 | `levi/team01/cmd/pid` | `{"kp":2.0,"ki":0.1,"kd":0.5}` | - |

4. **เก็บหลักฐาน CLO 4:** แคปภาพ Dashboard ขณะลูกบอลลอย (เห็นกราฟ `Height vs Setpoint` + สถานะ + ปุ่มสั่งงาน) และทดสอบว่าเมื่อ Wi-Fi หลุด Loop 50 Hz ยังทำงานต่อได้ไม่ค้าง (Non-blocking reconnect ทุก 5 วินาที, Publish `5 Hz`)

---

### Phase 6: โหมด B (PID + Anti-windup) & เตรียมประเมิน Mastery

1. **หาค่า `PWM_HOVER`:** ดูจาก Gauge บน Node-RED ว่าลูกบอลลอยนิ่งแถวกลางท่อที่ PWM กี่ `%` (เช่น `55%`)
2. **เก็บกราฟก่อนจูน (CLO 3):** สลับเป็น **Mode B** ด้วยค่าตั้งต้น `Kp = 1.0, Ki = 0, Kd = 0` → เปลี่ยน Setpoint `15 → 25 cm` → แคปกราฟ Step Response
3. **จูน PID ทีละตัวผ่านช่อง `PID Tuning` บน Node-RED:**
   * **`Kp` ก่อน:** เพิ่มจนลูกพุ่งขึ้นหาเป้าได้ไว
   * **`Kd` ตาม:** เพิ่มทีละน้อยเพื่อลดการพุ่งเลยเป้า (Overshoot) และการแกว่ง
   * **`Ki` ท้ายสุด:** เติมค่าน้อยๆ เพื่อเก็บ Steady-state Error
4. **เก็บกราฟหลังจูน (CLO 3):** เปลี่ยน Setpoint `15 → 25 cm` อีกครั้งแล้วแคปกราฟเทียบกับก่อนจูน

---

## โค้ดฉบับสมบูรณ์ (รวม Phase 2 – Phase 6)

> ก่อนอัปโหลดให้แก้ `WIFI_SSID`, `WIFI_PASS`, `PREFIX` และค่าคงที่ `TUBE_LEN` / `PWM_HOVER` ตามฮาร์ดแวร์จริง

```cpp
#include <WiFi.h>
#include <PubSubClient.h>

// --- ตั้งค่า Wi-Fi & MQTT ---
const char* WIFI_SSID   = "YOUR_WIFI_NAME";
const char* WIFI_PASS   = "YOUR_WIFI_PASS";
const char* MQTT_BROKER = "broker.hivemq.com";
const int   MQTT_PORT   = 1883;
const char* PREFIX      = "levi/team01/";

// --- ขา Hardware ---
#define PWM_PIN  18
#define TRIG_PIN 27
#define ECHO_PIN 34
#define BTN_RUN  25
#define BTN_SP   26

const float TUBE_LEN = 30.0; // ความยาวท่อจริง (cm)
const float ALPHA    = 0.30; // EMA Filter
const float DT       = 0.02; // 50 Hz = 0.02 s

// ค่าตั้งต้น โหมด A & FAULT
int PWM_HIGH = 178; // ~70%
int PWM_LOW  = 102; // ~40%
int PWM_SAFE = 50;  // ~20%
const float HYST_CM = 1.5, FAULT_ENTER_D = 12.0, FAULT_EXIT_D = 15.0;

// ค่าตั้งต้น โหมด B (PID)
float PWM_HOVER = 55.0; // ค่า PWM (%) ที่ลูกบอลลอยนิ่งแถวกลางท่อ
float kp = 2.0, ki = 0.1, kd = 0.5;
float pidIntegral = 0.0, prevH = 0.0, dTermFilt = 0.0;

enum SysState { IDLE, RUNNING, FAULT };
SysState state = IDLE;
char ctrlMode = 'A';

float spList[] = {10.0, 15.0, 20.0};
int spIdx = 1;
float setpoint = 15.0;

volatile unsigned long echoStart = 0, echoDur = 0;
volatile bool echoReady = false;
void IRAM_ATTR echoISR() {
  if (digitalRead(ECHO_PIN) == HIGH) echoStart = micros();
  else { echoDur = micros() - echoStart; echoReady = true; }
}

bool readBtn(int pin, bool &st, bool &rawPrev, unsigned long &tChg) {
  bool raw = digitalRead(pin);
  if (raw != rawPrev) { tChg = millis(); rawPrev = raw; }
  if (millis() - tChg > 30 && raw != st) {
    st = raw;
    if (st == LOW) return true;
  }
  return false;
}
bool st1 = HIGH, r1 = HIGH, st2 = HIGH, r2 = HIGH;
unsigned long t1 = 0, t2 = 0;

float hRaw = 0.0, hFilt = 0.0, dFilt = 30.0;
int pwmOut = 0;
unsigned long lastLoopMs = 0, lastEchoMs = 0, faultClearMs = 0;
unsigned long lastPubMs = 0, lastMqttTryMs = 0;
unsigned long lastWifiTryMs = 0;
const unsigned long WIFI_RETRY_INTERVAL_MS = 5000;
bool wifiWasConnected = false;

WiFiClient espClient;
PubSubClient mqtt(espClient);

float parseJsonNum(const char* json, const char* key, float fallback) {
  const char* p = strstr(json, key);
  if (!p) return fallback;
  p += strlen(key);
  while (*p == ' ' || *p == ':') p++;
  return atof(p);
}

void resetPidState() {
  pidIntegral = 0.0;
  dTermFilt = 0.0;
  prevH = hFilt;
}

void mqttCallback(char* topic, byte* payload, unsigned int len) {
  char msg[128];
  unsigned int n = (len < 127) ? len : 127;
  memcpy(msg, payload, n);
  msg[n] = '\0';

  if (strstr(topic, "cmd/run")) {
    if (strcmp(msg, "START") == 0 || strcmp(msg, "1") == 0) {
      state = RUNNING; pwmOut = PWM_HIGH; lastEchoMs = millis(); resetPidState();
    } else {
      state = IDLE; pwmOut = 0; resetPidState();
    }
  } else if (strstr(topic, "cmd/setpoint")) {
    float v = atof(msg);
    if (v >= 10.0 && v <= TUBE_LEN - 10.0) setpoint = v;
  } else if (strstr(topic, "cmd/mode")) {
    if (msg[0] == 'A' || msg[0] == 'B') { ctrlMode = msg[0]; resetPidState(); }
  } else if (strstr(topic, "cmd/pid")) {
    kp = parseJsonNum(msg, "\"kp\"", kp);
    ki = parseJsonNum(msg, "\"ki\"", ki);
    kd = parseJsonNum(msg, "\"kd\"", kd);
  }
}

void mqttMaintain(unsigned long now) {
  if (WiFi.status() != WL_CONNECTED) return;
  if (mqtt.connected()) { mqtt.loop(); return; }
  if (now - lastMqttTryMs >= 5000) {
    lastMqttTryMs = now;
    String cid = "LeviBall-" + String((uint32_t)ESP.getEfuseMac(), HEX);
    if (mqtt.connect(cid.c_str())) {
      char subTopic[64];
      snprintf(subTopic, sizeof(subTopic), "%scmd/#", PREFIX);
      mqtt.subscribe(subTopic);
    }
  }
}

// ตรวจสถานะ Wi-Fi และลองเชื่อมต่อใหม่เป็นระยะ โดยไม่หยุดลูปควบคุม
void wifiMaintain(unsigned long now) {
  bool wifiConnected = (WiFi.status() == WL_CONNECTED);

  if (wifiConnected) {
    if (!wifiWasConnected) {
      Serial.print("[WiFi] Connected, IP: ");
      Serial.println(WiFi.localIP());
      wifiWasConnected = true;
      lastMqttTryMs = 0; // ให้เริ่มลอง MQTT ได้ทันทีหลัง Wi-Fi กลับมา
    }
    return;
  }

  if (wifiWasConnected) {
    Serial.println("[WiFi] Disconnected");
    wifiWasConnected = false;
  }

  if (now - lastWifiTryMs >= WIFI_RETRY_INTERVAL_MS) {
    lastWifiTryMs = now;
    Serial.println("[WiFi] Reconnecting...");
    WiFi.reconnect();
  }
}

void setup() {
  Serial.begin(115200);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(BTN_RUN, INPUT_PULLUP);
  pinMode(BTN_SP, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(ECHO_PIN), echoISR, CHANGE);

  ledcAttach(PWM_PIN, 25000, 8); // ESP32 Core v3.x
  ledcWrite(PWM_PIN, 0);

  WiFi.mode(WIFI_STA);
  WiFi.setAutoReconnect(true);
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  lastWifiTryMs = millis();
  mqtt.setServer(MQTT_BROKER, MQTT_PORT);
  mqtt.setCallback(mqttCallback);
}

void loop() {
  unsigned long now = millis();
  wifiMaintain(now);
  mqttMaintain(now);

  if (readBtn(BTN_RUN, st1, r1, t1)) {
    state = (state == IDLE) ? RUNNING : IDLE;
    if (state == RUNNING) { pwmOut = PWM_HIGH; lastEchoMs = now; resetPidState(); }
    else { pwmOut = 0; resetPidState(); }
  }
  if (readBtn(BTN_SP, st2, r2, t2)) {
    spIdx = (spIdx + 1) % 3;
    setpoint = spList[spIdx];
  }

  // --- Loop ควบคุม 50 Hz (20 ms) ---
  if (now - lastLoopMs >= 20) {
    lastLoopMs = now;

    if (echoReady) {
      noInterrupts(); unsigned long dur = echoDur; echoReady = false; interrupts();
      float d = dur * 0.0343 / 2.0;
      if (d >= 2.0 && d <= TUBE_LEN + 5.0) {
        lastEchoMs = now;
        hRaw = TUBE_LEN - d;
        hFilt = ALPHA * hRaw + (1.0 - ALPHA) * hFilt;
        dFilt = TUBE_LEN - hFilt;
      }
    }
    digitalWrite(TRIG_PIN, LOW); delayMicroseconds(2);
    digitalWrite(TRIG_PIN, HIGH); delayMicroseconds(10);
    digitalWrite(TRIG_PIN, LOW);

    bool sensorLost = (now - lastEchoMs > 500);
    if (state == IDLE) {
      pwmOut = 0;
    } else if (state == RUNNING) {
      if (dFilt < FAULT_ENTER_D || sensorLost) {
        state = FAULT; faultClearMs = 0; pwmOut = PWM_SAFE;
      } else if (ctrlMode == 'A') {
        if (hFilt < setpoint - HYST_CM)      pwmOut = PWM_HIGH;
        else if (hFilt > setpoint + HYST_CM) pwmOut = PWM_LOW;
      } else {
        float err = setpoint - hFilt;
        pidIntegral += err * DT;
        float iTerm = ki * pidIntegral;
        if (iTerm > 25.0)  { iTerm = 25.0;  pidIntegral = 25.0 / max(ki, 0.001f); }
        if (iTerm < -25.0) { iTerm = -25.0; pidIntegral = -25.0 / max(ki, 0.001f); }

        float rawD = -(hFilt - prevH) / DT;
        prevH = hFilt;
        dTermFilt = 0.3 * rawD + 0.7 * dTermFilt;

        float pwmPct = PWM_HOVER + (kp * err) + iTerm + (kd * dTermFilt);
        pwmPct = constrain(pwmPct, 0.0, 100.0);
        pwmOut = (int)(pwmPct * 255.0 / 100.0);
      }
    } else if (state == FAULT) {
      pwmOut = PWM_SAFE;
      if (dFilt > FAULT_EXIT_D && !sensorLost) {
        if (faultClearMs == 0) faultClearMs = now;
        if (now - faultClearMs >= 500) { state = RUNNING; pwmOut = PWM_HIGH; resetPidState(); }
      } else faultClearMs = 0;
    }
    ledcWrite(PWM_PIN, pwmOut);
  }

  // --- Publish MQTT 5 Hz (200 ms) ---
  if (mqtt.connected() && (now - lastPubMs >= 200)) {
    lastPubMs = now;
    char topic[64], buf[128];

    snprintf(topic, sizeof(topic), "%sheight", PREFIX);
    snprintf(buf, sizeof(buf), "{\"raw\":%.1f,\"filt\":%.1f}", hRaw, hFilt);
    mqtt.publish(topic, buf);

    snprintf(topic, sizeof(topic), "%spwm", PREFIX);
    snprintf(buf, sizeof(buf), "%.1f", (pwmOut * 100.0) / 255.0);
    mqtt.publish(topic, buf);

    const char* stStr = (state == IDLE) ? "IDLE" : (state == RUNNING ? "RUNNING" : "FAULT");
    snprintf(topic, sizeof(topic), "%sstatus", PREFIX);
    snprintf(buf, sizeof(buf), "{\"state\":\"%s\",\"mode\":\"%c\",\"sp\":%.1f}", stStr, ctrlMode, setpoint);
    mqtt.publish(topic, buf);
  }
}
```

---

## เช็กลิสต์เตรียมประเมิน Mastery (ครบ 3 ส่วนทุกหัวข้อ)

กฎของวิชา: **ทุกหัวข้อต้องครบ (1) สาธิตสด + (2) อธิบายหลักการได้ทั้ง 2 คน + (3) หลักฐานทดสอบในรายงาน**

* **CLO 2 — Sensing (ผ่าน 4/5 หัวข้อตามเกณฑ์: ห้ามตกหล่นแม้แต่อันเดียว):**
  * [ ] Digital input (`INPUT_PULLUP` + Debounce)
  * [ ] Sampling rate (`10 / 25 / 50 / 100 Hz`)
  * [ ] Filter (`EMA`)
  * [ ] Hysteresis (โหมด A + `FAULT` state)
  * *(ทางเลือกเสริมเพื่อเซฟ 5/5: ต่อ Potentiometer ผ่านตัวแบ่งแรงดันเข้า ADC เพิ่ม 1 จุด)*
* **CLO 3 — Actuation (ครบ 3/3):**
  * [ ] ไดรเวอร์ `IRLZ44N`
  * [ ] Power budget (กระแสวัดจริงเทียบพัดลม `24 V, 0.29 A` และพิกัด Adapter 24 V)
  * [ ] Flyback diode `1N5819` (Circuit protection) + ภาพ Scope
* **CLO 4 — IoT (ครบ 3/3):**
  * [ ] Wi-Fi + MQTT
  * [ ] Publish/Subscribe สองทาง
  * [ ] Node-RED Dashboard แสดงค่าและสั่งงานกลับได้
* **คำถาม Design Reasoning ที่ต้องตอบได้ทั้ง 2 คน:**
  * ทำไมต้องใช้ `1N5819` คร่อมพัดลม และ `R 220 Ω` / `R 10 kΩ` ที่ Gate?
  * ทำไมต้องใช้ตัวแบ่งแรงดัน `10k/20k` กับขา `ECHO` ของ Ultrasonic?
  * ทำไมเลือก `50 Hz` แทน `10 Hz` หรือ `100 Hz` และใช้ `millis()` แทน `delay()`?
  * ทำไมต้องมี Hysteresis ทั้งในโหมด A และสถานะ `FAULT`?
  * ทำไมต้องแยกความถี่ Loop ควบคุม `50 Hz` กับ MQTT `5 Hz` และทำ Non-blocking reconnect?
  * ทำไมใน PID ต้องบวก `PWM_hover` และจำกัด Integral (Anti-windup)?

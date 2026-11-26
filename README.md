CARATULA:
# AUTOR: ANTHONY HERNANDEZ DE LA CRUZ GRUPO 3 UPN
FEHCA: 26/11/2026
PROFESOR: JORGE CHOMBA
CURSO: MICORCONTROLADORES
LUGAR: TRUJILLO-PERU

Main C MPLAB:
#include <xc.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// Bits de configuración básicos para oscilador interno (HFINTOSC) y Watchdog apagado
#pragma config FEXTOSC = OFF
#pragma config RSTOSC = HFINTOSC_64MHZ
#pragma config CLKOUTEN = OFF
#pragma config PR1WAY = OFF
#pragma config CSWEN = ON
#pragma config FCMEN = ON
#pragma config MCLRE = EXTMCLR
#pragma config PWRTS = PWRT_OFF
#pragma config MVECEN = OFF
#pragma config IVT1WAY = OFF
#pragma config LPBOREN = OFF
#pragma config BOREN = SBORDIS
#pragma config WDTE = OFF
#pragma config LVP = ON

// Frecuencia del reloj interno configurada en System_Init (16 MHz)
#define _XTAL_FREQ 16000000UL

// Definición de pines del hardware del invernadero
#define DHT11_TRIS   TRISEbits.TRISE1
#define DHT11_LAT    LATEbits.LATE1
#define DHT11_PORT   PORTEbits.RE1

#define FAN_TRIS     TRISCbits.TRISC0
#define FAN_LAT      LATCbits.LATC0    // Hacia resistencia de base (1k) del TIP120

typedef enum {
    MODE_AUTO = 0,
    MODE_FORCE_ON,
    MODE_FORCE_OFF
} FanMode_t;

static FanMode_t fanMode = MODE_AUTO;
static float tempThreshold = 30.0f;
static uint16_t gasThreshold = 400;
static uint8_t fanState = 0;

// ------------------ Inicialización del Sistema ------------------
void System_Init(void) {
    // Configurar oscilador interno HFINTOSC a 16 MHz
    OSCCON1 = 0x60;
    OSCFRQ  = 0x05;         // 0x05 = 16 MHz en PIC18F47K42

    // RA0 (AN0) como entrada analógica para sensor de gas MQ-135
    TRISAbits.TRISA0 = 1;
    ANSELAbits.ANSELA0 = 1;

    // RE1 como pin digital para sensor DHT11
    DHT11_TRIS = 1;
    ANSELEbits.ANSELE1 = 0;

    // RC0 como salida digital para controlar el TIP120 del ventilador 12V
    FAN_TRIS = 0;
    ANSELCbits.ANSELC0 = 0;
    FAN_LAT = 0;
    fanState = 0;

    // Configuración ADC de 12 bits (0 a 4095)
    ADCON0bits.FM = 1;      // Justificación a la derecha
    ADCON0bits.CS = 1;      // Reloj interno ADCRC
    ADREF = 0x00;           // VREF+ = VDD, VREF- = VSS
    ADPCH = 0x00;           // Canal AN0 (RA0)
    ADCON0bits.ON = 1;      // Encender módulo ADC

    // Configuración UART1 a 9600 baudios (Fosc = 16 MHz, BRGS = 1 -> SPBRG = 416 -> 0x01A0)
    // Nota: En la Curiosity Nano, el puente USB-Serial suele ir conectado a RF0 (TX) y RF1 (RX)
    // o puedes usar RC6/RC7 si conectas un conversor USB-TTL externo.
    TRISFbits.TRISF0 = 0;   // RF0 salida TX1 (CDC Curiosity Nano)
    TRISFbits.TRISF1 = 1;   // RF1 entrada RX1 (CDC Curiosity Nano)
    ANSELFbits.ANSELF0 = 0;
    ANSELFbits.ANSELF1 = 0;

    RF0PPS = 0x13;          // RF0 -> U1TX
    U1RXPPS = 0x29;         // RF1 -> U1RX (Puerto F = 0b101, pin 1 = 0b001 -> 0x29)

    U1BRGH = 0x01;
    U1BRGL = 0xA0;          // 416 decimal -> 9600 bps exactos con Fosc=16MHz y BRGS=1
    U1CON0 = 0xB0;          // BRGS=1, TXEN=1, RXEN=1, modo asíncrono 8 bits
    U1CON1 = 0x80;          // ON=1 (Habilitar UART1)
}

// ------------------ Lectura MQ-135 (ADC en RA0) ------------------
uint16_t Read_MQ135_Raw(void) {
    ADPCH = 0x00;           // Seleccionar canal AN0 (RA0)
    __delay_us(20);
    ADCON0bits.GO = 1;
    while (ADCON0bits.GO);
    return ((uint16_t)ADRESH << 8) | ADRESL;
}

uint16_t MQ135_To_PPM(uint16_t adcVal) {
    return (uint16_t)((adcVal * 1000UL) / 4095UL);
}

// ------------------ Lectura DHT11 (Digital en RE1) ------------------
uint8_t DHT11_ReadByte(void) {
    uint8_t i, byteVal = 0;
    for (i = 0; i < 8; i++) {
        uint16_t timeout = 0;
        while (!DHT11_PORT) {
            __delay_us(1);
            if (++timeout > 250) return 0;
        }
        __delay_us(35);
        if (DHT11_PORT) {
            byteVal |= (1 << (7 - i));
            timeout = 0;
            while (DHT11_PORT) {
                __delay_us(1);
                if (++timeout > 250) break;
            }
        }
    }
    return byteVal;
}

uint8_t DHT11_Read(float *tempC, uint8_t *humRH) {
    uint8_t rh_int, rh_dec, t_int, t_dec, checksum;
    uint16_t timeout = 0;

    // Pulso de inicio >= 18 ms en bajo
    DHT11_TRIS = 0;
    DHT11_LAT = 0;
    __delay_ms(20);
    DHT11_LAT = 1;
    __delay_us(30);
    DHT11_TRIS = 1;

    while (DHT11_PORT) {
        __delay_us(1);
        if (++timeout > 250) return 0;
    }
    timeout = 0;
    while (!DHT11_PORT) {
        __delay_us(1);
        if (++timeout > 250) return 0;
    }
    timeout = 0;
    while (DHT11_PORT) {
        __delay_us(1);
        if (++timeout > 250) return 0;
    }

    rh_int   = DHT11_ReadByte();
    rh_dec   = DHT11_ReadByte();
    t_int    = DHT11_ReadByte();
    t_dec    = DHT11_ReadByte();
    checksum = DHT11_ReadByte();

    if ((uint8_t)(rh_int + rh_dec + t_int + t_dec) != checksum) {
        return 0;
    }

    *humRH = rh_int;
    *tempC = (float)t_int + ((float)t_dec * 0.1f);
    return 1;
}

// ------------------ Control del Ventilador 12V (RC0 -> TIP120) ------------------
void Update_Fan_Control(float tempC, uint16_t gasPPM) {
    uint8_t shouldRun = 0;

    if (fanMode == MODE_FORCE_ON) {
        shouldRun = 1;
    } else if (fanMode == MODE_FORCE_OFF) {
        shouldRun = 0;
    } else {
        if ((tempC >= tempThreshold) || (gasPPM >= gasThreshold)) {
            shouldRun = 1;
        } else {
            shouldRun = 0;
        }
    }

    FAN_LAT = shouldRun ? 1 : 0;
    fanState = shouldRun ? 1 : 0;
}

// ------------------ Comunicación Serial UART1 ------------------
void UART1_WriteChar(char c) {
    while (!U1PIRbits.TX1IF);
    U1TXB = c;
}

void UART1_WriteString(const char *str) {
    while (*str) {
        UART1_WriteChar(*str++);
    }
}

void Process_Serial_Command(char *cmd) {
    if (strcmp(cmd, "FAN:1") == 0) {
        fanMode = MODE_FORCE_ON;
    } else if (strcmp(cmd, "FAN:0") == 0) {
        fanMode = MODE_FORCE_OFF;
    } else if (strcmp(cmd, "MODE:AUTO") == 0) {
        fanMode = MODE_AUTO;
    } else if (strncmp(cmd, "TH:", 3) == 0) {
        float newT = 0.0f;
        uint16_t newG = 0;
        if (sscanf(cmd + 3, "%f,%hu", &newT, &newG) == 2) {
            tempThreshold = newT;
            gasThreshold = newG;
        }
    }
}

void Poll_UART_Commands(void) {
    static char rxBuf[32];
    static uint8_t idx = 0;

    while (U1PIRbits.RX1IF) {
        char c = U1RXB;
        if (c == '\n' || c == '\r') {
            if (idx > 0) {
                rxBuf[idx] = '\0';
                Process_Serial_Command(rxBuf);
                idx = 0;
            }
        } else if (idx < sizeof(rxBuf) - 1) {
            rxBuf[idx++] = c;
        }
    }
}

void main(void) {
    System_Init();

    float temperatura = 25.0f;
    uint8_t humedad = 60;
    uint16_t gasPPM = 200;
    char txBuffer[64];

    while (1) {
        Poll_UART_Commands();

        // Leer sensores
        DHT11_Read(&temperatura, &humedad);
        uint16_t adcRaw = Read_MQ135_Raw();
        gasPPM = MQ135_To_PPM(adcRaw);

        // Actualizar estado del ventilador de 12V en RC0
        Update_Fan_Control(temperatura, gasPPM);

        // Enviar trama exacta que lee tu página web invernadero_web.py
        snprintf(txBuffer, sizeof(txBuffer), "T:%.1f,H:%u,G:%u,F:%u\r\n",
                 temperatura, humedad, gasPPM, fanState);
        UART1_WriteString(txBuffer);

        // Esperar ~1.5 s atendiendo comandos entrantes desde la web
        for (uint8_t i = 0; i < 15; i++) {
            Poll_UART_Commands();
            __delay_ms(100);
        }
    }
}
VISUAL STUDIO:
json
import random
import threading
import time
import webbrowser
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlparse

try:
    import serial
    import serial.tools.list_ports
except ImportError:
    serial = None

# Estado compartido entre el puerto serie y la página web
state = {
    "connected": False,
    "port": "",
    "simulating": False,
    "temp": 25.0,
    "hum": 60,
    "gas": 220,
    "fan_on": False,
    "fan_mode": "AUTO",   # AUTO, ON, OFF
    "temp_thresh": 30.0,
    "gas_thresh": 400,
    "logs": ["Servidor web listo. Conecta tu PIC18F47K42 o inicia Simulación."]
}
state_lock = threading.Lock()
ser_conn = None
serial_running = False


def add_log(msg: str):
    ts = time.strftime("%H:%M:%S")
    with state_lock:
        state["logs"].append(f"[{ts}] {msg}")
        if len(state["logs"]) > 60:
            state["logs"] = state["logs"][-60:]


def evaluate_fan(fan_from_pic=None):
    mode = state["fan_mode"]
    if mode == "ON":
        state["fan_on"] = True
    elif mode == "OFF":
        state["fan_on"] = False
    elif fan_from_pic is not None:
        state["fan_on"] = fan_from_pic
    else:
        state["fan_on"] = (state["temp"] >= state["temp_thresh"]) or (state["gas"] >= state["gas_thresh"])


def send_serial_cmd(cmd: str):
    global ser_conn
    add_log(f"TX -> {cmd}")
    if ser_conn and ser_conn.is_open:
        try:
            ser_conn.write((cmd + "\n").encode("utf-8"))
        except Exception as e:
            add_log(f"Error enviando TX: {e}")


def serial_reader_worker():
    global ser_conn, serial_running
    while serial_running and ser_conn and ser_conn.is_open:
        try:
            line = ser_conn.readline().decode("utf-8", errors="ignore").strip()
            if not line:
                continue
            add_log(f"RX <- {line}")
            parts = line.split(",")
            t, h, g, f = None, None, None, None
            for p in parts:
                if ":" in p:
                    k, v = p.split(":", 1)
                    k, v = k.strip().upper(), v.strip()
                    try:
                        if k == "T":
                            t = float(v)
                        elif k == "H":
                            h = int(float(v))
                        elif k == "G":
                            g = int(float(v))
                        elif k == "F":
                            f = (v == "1")
                    except ValueError:
                        pass
            if t is not None and h is not None and g is not None:
                with state_lock:
                    state["temp"] = t
                    state["hum"] = h
                    state["gas"] = g
                    evaluate_fan(f)
        except Exception as e:
            add_log(f"Error lectura serial: {e}")
            break

    with state_lock:
        state["connected"] = False


def simulation_worker():
    while True:
        time.sleep(1.5)
        with state_lock:
            if not state["simulating"]:
                continue
            state["temp"] = round(random.uniform(24.0, 34.5), 1)
            state["hum"] = random.randint(52, 76)
            state["gas"] = random.randint(210, 490)
            evaluate_fan()
            add_log(
                f"SIM -> T:{state['temp']}°C, H:{state['hum']}%, "
                f"G:{state['gas']}ppm, FAN:{1 if state['fan_on'] else 0}"
            )


HTML_PAGE = """<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Invernadero Digital — PIC18F47K42</title>
  <style>
    :root {
      --bg: #0f172a; --card: #1e293b; --border: #334155;
      --text: #f8fafc; --muted: #94a3b8; --accent: #10b981;
      --danger: #ef4444; --warning: #f59e0b; --info: #38bdf8;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: "Segoe UI", system-ui, sans-serif; }
    body { background: var(--bg); color: var(--text); padding: 22px; }
    .container { max-width: 1150px; margin: 0 auto; display: flex; flex-direction: column; gap: 20px; }
    .topbar { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 14px; padding-bottom: 16px; border-bottom: 1px solid var(--border); }
    h1 { font-size: 1.5rem; }
    .subtitle { color: var(--muted); font-size: 0.9rem; margin-top: 4px; }
    .controls { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; }
    select, input { background: #0f172a; border: 1px solid var(--border); color: var(--text); padding: 8px 12px; border-radius: 8px; }
    .btn { border: none; border-radius: 8px; padding: 9px 14px; font-weight: 600; cursor: pointer; }
    .btn:hover { opacity: 0.9; }
    .btn.primary { background: var(--accent); color: #06281e; }
    .btn.danger { background: var(--danger); color: white; }
    .btn.warning { background: var(--warning); color: #1c1917; }
    .btn.secondary { background: #334155; color: var(--text); }
    .btn.active { background: var(--info); color: #082f49; }
    .grid-4 { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 16px; }
    .grid-2 { display: grid; grid-template-columns: 1fr 2fr; gap: 16px; }
    @media (max-width: 820px) { .grid-2 { grid-template-columns: 1fr; } }
    .card { background: var(--card); border: 1px solid var(--border); border-radius: 12px; padding: 18px; }
    .card-head { display: flex; justify-content: space-between; color: var(--muted); font-size: 0.85rem; margin-bottom: 10px; }
    .tag { background: #0f172a; color: var(--info); padding: 2px 8px; border-radius: 6px; font-family: monospace; }
    .val { font-size: 2.2rem; font-weight: 700; margin-bottom: 10px; }
    .bar { height: 8px; background: #0f172a; border-radius: 99px; overflow: hidden; margin-bottom: 8px; }
    .fill { height: 100%; transition: width 0.3s; }
    .fan-box { display: flex; align-items: center; gap: 10px; padding: 12px; border-radius: 8px; font-weight: 700; margin-bottom: 12px; }
    .fan-on { background: rgba(16,185,129,0.18); color: #34d399; border: 1px solid #10b981; }
    .fan-off { background: rgba(148,163,184,0.1); color: var(--muted); }
    .spin { display: inline-block; font-size: 1.5rem; animation: rot 1s linear infinite; }
    @keyframes rot { 100% { transform: rotate(360deg); } }
    .console { background: #090d16; border: 1px solid var(--border); border-radius: 8px; padding: 12px; height: 190px; overflow-y: auto; font-family: Consolas, monospace; font-size: 0.85rem; color: #34d399; white-space: pre-wrap; }
    .form-row { display: flex; flex-direction: column; gap: 6px; margin-bottom: 12px; font-size: 0.9rem; color: var(--muted); }
  </style>
</head>
<body>
  <div class="container">
    <header class="topbar">
      <div>
        <h1>Invernadero Autónomo — PIC18F47K42</h1>
        <p class="subtitle">Curiosity Nano • DHT11 (RE1) • MQ-135 (RA0) • Ventilador 12V TIP120 (RC0)</p>
      </div>
      <div class="controls">
        <select id="portSelect"></select>
        <button class="btn secondary" onclick="loadPorts()">↻</button>
        <button id="btnConn" class="btn primary" onclick="toggleConnect()">Conectar USB</button>
        <button id="btnSim" class="btn warning" onclick="toggleSim()">Simulación</button>
      </div>
    </header>

    <section class="grid-4">
      <div class="card">
        <div class="card-head"><span>Temperatura (DHT11)</span><span class="tag">RE1</span></div>
        <div class="val"><span id="tempVal">--</span> °C</div>
        <div class="bar"><div id="tempBar" class="fill" style="background:var(--danger);width:0%"></div></div>
        <small style="color:var(--muted)">Umbral: &gt; <b id="lblT">30</b> °C</small>
      </div>

      <div class="card">
        <div class="card-head"><span>Humedad Relativa</span><span class="tag">RE1</span></div>
        <div class="val"><span id="humVal">--</span> %</div>
        <div class="bar"><div id="humBar" class="fill" style="background:var(--info);width:0%"></div></div>
        <small style="color:var(--muted)">Sensor digital DHT11</small>
      </div>

      <div class="card">
        <div class="card-head"><span>Gas / Calidad Aire</span><span class="tag">RA0</span></div>
        <div class="val"><span id="gasVal">--</span> ppm</div>
        <div class="bar"><div id="gasBar" class="fill" style="background:var(--warning);width:0%"></div></div>
        <small style="color:var(--muted)">Umbral: &gt; <b id="lblG">400</b> ppm</small>
      </div>

      <div class="card">
        <div class="card-head"><span>Ventilador 12V (TIP120)</span><span class="tag">RC0</span></div>
        <div id="fanBox" class="fan-box fan-off">
          <span id="fanIcon" style="font-size:1.5rem">❋</span>
          <span id="fanText">APAGADO (0V)</span>
        </div>
        <div class="controls">
          <button id="mAUTO" class="btn secondary active" onclick="setMode('AUTO')">Auto</button>
          <button id="mON" class="btn secondary" onclick="setMode('ON')">ON</button>
          <button id="mOFF" class="btn secondary" onclick="setMode('OFF')">OFF</button>
        </div>
      </div>
    </section>

    <section class="grid-2">
      <div class="card">
        <h3 style="margin-bottom:12px">Umbrales de Control</h3>
        <div class="form-row">
          <label>Temperatura máxima (°C):</label>
          <input type="number" id="inTemp" value="30" step="0.5" />
        </div>
        <div class="form-row">
          <label>Gas máximo (ppm):</label>
          <input type="number" id="inGas" value="400" step="10" />
        </div>
        <button class="btn primary" style="width:100%" onclick="saveThresh()">Actualizar Umbrales</button>
      </div>

      <div class="card">
        <div class="card-head"><h3>Monitor Serial UART (9600 bps)</h3></div>
        <div id="console" class="console">Cargando...</div>
      </div>
    </section>
  </div>

  <script>
    let isConnected = false;
    let isSim = false;

    async function api(path, body = null) {
      const opts = body ? { method: "POST", headers: {"Content-Type": "application/json"}, body: JSON.stringify(body) } : {};
      const res = await fetch(path, opts);
      return res.json();
    }

    async function loadPorts() {
      const data = await api("/api/ports");
      const sel = document.getElementById("portSelect");
      sel.innerHTML = "";
      data.ports.forEach(p => {
        const opt = document.createElement("option");
        opt.value = p; opt.textContent = p;
        sel.appendChild(opt);
      });
    }

    async function toggleConnect() {
      const port = document.getElementById("portSelect").value;
      await api("/api/connect", { action: isConnected ? "disconnect" : "connect", port });
      refresh();
    }

    async function toggleSim() {
      await api("/api/sim", { enable: !isSim });
      refresh();
    }

    async function setMode(mode) {
      await api("/api/mode", { mode });
      refresh();
    }

    async function saveThresh() {
      const temp = parseFloat(document.getElementById("inTemp").value) || 30;
      const gas = parseInt(document.getElementById("inGas").value) || 400;
      await api("/api/thresh", { temp, gas });
      refresh();
    }

    async function refresh() {
      const s = await api("/api/state");
      isConnected = s.connected;
      isSim = s.simulating;

      const btnConn = document.getElementById("btnConn");
      btnConn.textContent = isConnected ? "Desconectar" : "Conectar USB";
      btnConn.className = isConnected ? "btn danger" : "btn primary";

      const btnSim = document.getElementById("btnSim");
      btnSim.textContent = isSim ? "Detener Sim." : "Simulación";
      btnSim.className = isSim ? "btn danger" : "btn warning";

      document.getElementById("tempVal").textContent = s.temp.toFixed(1);
      document.getElementById("humVal").textContent = s.hum;
      document.getElementById("gasVal").textContent = s.gas;
      document.getElementById("lblT").textContent = s.temp_thresh;
      document.getElementById("lblG").textContent = s.gas_thresh;

      document.getElementById("tempBar").style.width = Math.min(100, (s.temp / 50) * 100) + "%";
      document.getElementById("humBar").style.width = Math.min(100, s.hum) + "%";
      document.getElementById("gasBar").style.width = Math.min(100, (s.gas / 1000) * 100) + "%";

      const fanBox = document.getElementById("fanBox");
      const fanIcon = document.getElementById("fanIcon");
      const fanText = document.getElementById("fanText");
      if (s.fan_on) {
        fanBox.className = "fan-box fan-on";
        fanIcon.className = "spin";
        fanText.textContent = `ENCENDIDO (12V — ${s.fan_mode})`;
      } else {
        fanBox.className = "fan-box fan-off";
        fanIcon.className = "";
        fanText.textContent = `APAGADO (0V — ${s.fan_mode})`;
      }

      ["AUTO", "ON", "OFF"].forEach(m => {
        document.getElementById("m" + m).className = (s.fan_mode === m) ? "btn secondary active" : "btn secondary";
      });

      const con = document.getElementById("console");
      con.textContent = s.logs.join("\\n");
      con.scrollTop = con.scrollHeight;
    }

    loadPorts();
    refresh();
    setInterval(refresh, 1000);
  </script>
</body>
</html>
"""


class RequestHandler(BaseHTTPRequestHandler):
    def log_message(self, format, *args):
        pass  # Silenciar logs HTTP en terminal

    def _send_json(self, data):
        payload = json.dumps(data).encode("utf-8")
        self.send_response(200)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(payload)))
        self.end_headers()
        self.wfile.write(payload)

    def do_GET(self):
        path = urlparse(self.path).path
        if path == "/":
            body = HTML_PAGE.encode("utf-8")
            self.send_response(200)
            self.send_header("Content-Type", "text/html; charset=utf-8")
            self.send_header("Content-Length", str(len(body)))
            self.end_headers()
            self.wfile.write(body)
        elif path == "/api/state":
            with state_lock:
                self._send_json(dict(state))
        elif path == "/api/ports":
            if serial is None:
                ports = ["Instala pyserial"]
            else:
                ports = [p.device for p in serial.tools.list_ports.comports()] or ["Sin puertos"]
            self._send_json({"ports": ports})
        else:
            self.send_error(404)

    def do_POST(self):
        global ser_conn, serial_running
        length = int(self.headers.get("Content-Length", 0))
        raw = self.rfile.read(length).decode("utf-8") if length else "{}"
        data = json.loads(raw)
        path = urlparse(self.path).path

        if path == "/api/sim":
            enable = bool(data.get("enable"))
            with state_lock:
                state["simulating"] = enable
            add_log("Simulación ACTIVADA." if enable else "Simulación DETENIDA.")
            self._send_json({"ok": True})

        elif path == "/api/mode":
            mode = data.get("mode", "AUTO")
            with state_lock:
                state["fan_mode"] = mode
                evaluate_fan()
            if mode == "AUTO":
                send_serial_cmd("MODE:AUTO")
            elif mode == "ON":
                send_serial_cmd("FAN:1")
            elif mode == "OFF":
                send_serial_cmd("FAN:0")
            self._send_json({"ok": True})

        elif path == "/api/thresh":
            t = float(data.get("temp", 30.0))
            g = int(data.get("gas", 400))
            with state_lock:
                state["temp_thresh"] = t
                state["gas_thresh"] = g
                evaluate_fan()
            send_serial_cmd(f"TH:{t:.1f},{g}")
            self._send_json({"ok": True})

        elif path == "/api/connect":
            action = data.get("action")
            port = data.get("port", "")
            if action == "disconnect":
                serial_running = False
                if ser_conn and ser_conn.is_open:
                    ser_conn.close()
                with state_lock:
                    state["connected"] = False
                add_log("Puerto serie desconectado.")
            else:
                if serial is None or not port or "Sin" in port:
                    add_log("No se encontró un puerto COM válido.")
                else:
                    try:
                        with state_lock:
                            state["simulating"] = False
                        ser_conn = serial.Serial(port, 9600, timeout=1)
                        serial_running = True
                        with state_lock:
                            state["connected"] = True
                            state["port"] = port
                        add_log(f"Conectado a {port} @ 9600 bps.")
                        threading.Thread(target=serial_reader_worker, daemon=True).start()
                    except Exception as e:
                        add_log(f"Error al conectar {port}: {e}")
            self._send_json({"ok": True})
        else:
            self.send_error(404)


if __name__ == "__main__":
    threading.Thread(target=simulation_worker, daemon=True).start()
    server = ThreadingHTTPServer(("127.0.0.1", 8000), RequestHandler)
    url = "http://127.0.0.1:8000"
    print(f"Servidor web activo en {url} (Presiona Ctrl+C en la terminal para detener)")
    webbrowser.open(url)
    server.serve_forever()

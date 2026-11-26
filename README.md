# anthony
invernadero pic18f47k42 para plantas
import json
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

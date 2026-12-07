# RPI_Router_4G — Referencia de Componentes

Documento de referencia técnica para desarrolladores. Describe cada componente,
sus responsabilidades, entradas/salidas, y cómo se interconectan.
**No contiene instrucciones paso a paso** — para eso consulta los tutoriales y how-tos.

---

## 1. Visión general de arquitectura

```
                     ┌───────────────────────────────────────┐
                     │         Raspberry Pi 4                │
                     │                                       │
  Internet ◄─────────┤ eth0 (WAN primario)                   │
                     │                                       │
  4G/LTE  ◄──────────┤ EC25 → /dev/ttyUSB* → modem.py       │
                     │          ↓                            │
                     │   ec25_monitor.py (hilo, 5s)          │
                     │          ↓                            │
                     │   queue.Queue → SSE → navegador       │
                     │                                       │
  Clientes WiFi ◄───┤ wlan0 (AP, 192.168.50.1/24)          │
                     │   hostapd + dnsmasq + iptables NAT    │
                     │                                       │
  Panel web ────────┤ Gunicorn :5000 → Flask → Jinja2       │
                     │   ├── / (dashboard)                   │
                     │   ├── /settings (APN, WiFi, WAN)      │
                     │   ├── /network (AP config, scan)      │
                     │   └── /api/* (REST + SSE streaming)   │
                     │                                       │
  Systemd ──────────┤ ec25-router.service (app web)          │
                     │ wan-failover.service + .timer (30s)   │
                     │ wan-manager.service (rutas, 5s)       │
                     │ watchdog.service (auto-recovery)      │
                     │ wlan0-ap.service (WiFi iface)         │
                     └───────────────────────────────────────┘
```

### Stack tecnológico

| Capa | Tecnología |
|---|---|
| Backend | Python 3.9+, Flask, Flask-Login, Gunicorn (2 workers) |
| Frontend | Jinja2 templates, Vanilla JS, CSS custom properties |
| Módem | pyserial, comandos AT sobre `/dev/ttyUSB*` |
| Red | iptables, hostapd, dnsmasq, systemd-networkd |
| Sistema | systemd (5 servicios + 1 timer), bash |

### Flujo de datos principal

```
EC25 modem ──AT──→ modem.py ──dict──→ ec25_monitor.py
                                         │
                              ┌── queue.Queue ──→ SSE /api/ec25/stream
                              │
                              └── _last_data cache ──→ /api/ec25/data
```

---

## 2. Módulos Python (`app/`)

### 2.1 `app/__init__.py` — Factory de la aplicación Flask

**Archivo:** `app/__init__.py:10`

**Función principal:** `create_app() → Flask`

**Responsabilidad:** Construir y configurar la instancia de Flask.

**Lo que hace en orden:**
1. Detecta el directorio base del proyecto (relativo a `run.py`)
2. Crea `Flask(__name__)` con `template_folder` y `static_folder` absolutos
3. Asigna `secret_key` (hardcodeada — **cambiar en producción**)
4. Configura `setup_logging()` con RotatingFileHandler a `/var/log/ec25-router/app.log`
5. Inicializa `Flask-Login` con `LoginManager`, vista de login en `web.login`
6. Registra el Blueprint `web`
7. Arranca `ec25_monitor.start_monitor(update_interval=5.0)` según `EC25_ENABLED`

**Dependencias:** `flask`, `flask_login`, `app.web`, `app.auth`, `app.logging_config`, `app.ec25_monitor`

---

### 2.2 `app/web.py` — Rutas Flask y API REST/SSE

**Archivo:** `app/web.py` (819 líneas)

**Blueprint:** `web = Blueprint("web", __name__)`

Es el módulo más grande. Contiene **todas** las rutas de la aplicación web organizadas en grupos:

#### Autenticación
| Ruta | Método | Descripción |
|---|---|---|
| `/login` | GET, POST | Formulario de login. Autentica contra `WEB_PASSWORD` en `.env` |
| `/logout` | GET | Cierra sesión Flask-Login |

#### Páginas principales
| Ruta | Método | Auth | Descripción |
|---|---|---|---|
| `/` | GET | login | Dashboard principal |
| `/network` | GET | login | Configuración de red/WiFi |
| `/settings` | GET | login | Ajustes (APN, WAN, seguridad) |
| `/restarting` | GET | no | Página post-reinicio |

#### API — Módem EC25
| Ruta | Método | Descripción |
|---|---|---|
| `/api/ec25/data` | GET | Últimos datos cacheados (JSON, sin streaming) |
| `/api/ec25/status` | GET | Estado: detectado, habilitado, disponible |
| `/api/ec25/toggle` | POST | Activa/desactiva el monitor EC25 |
| `/api/ec25/stream` | GET | **SSE**: streaming en tiempo real (server-sent events) |
| `/api/signal` | GET | Señal CSQ y QCSQ del módem |
| `/api/modem/info` | GET | Info completa: operador, red, registro, SIM |
| `/api/modem/reset` | POST | Reinicia módem via `AT+CFUN=1,1` |
| `/api/apn` | GET, POST | Lee/establece APN |

#### API — WiFi AP
| Ruta | Método | Descripción |
|---|---|---|
| `/api/wifi/config` | GET, POST | Lee/escribe `/etc/hostapd/hostapd.conf` |
| `/api/wifi/status` | GET | Estado AP (running, clientes, IP) |
| `/api/wifi/scan` | GET | Escanea redes con `iw dev wlan0 scan` |
| `/api/wifi/clients` | GET | Clientes conectados desde leases dnsmasq |

#### API — WAN
| Ruta | Método | Descripción |
|---|---|---|
| `/api/wan` | GET, POST | Modo WAN (auto/eth/lte) |
| `/api/system/wan-mode` | GET | Modo del failover (ethernet-only, lte-only, auto-smart) |
| `/api/system/set-wan-mode` | POST | Cambia modo y reinicia `wan-failover.service` |

#### API — Sistema
| Ruta | Método | Descripción |
|---|---|---|
| `/api/system/info` | GET | Hostname, uptime, CPU temp, RAM, disco |
| `/api/system/restart` | POST | `shutdown -r +1` |
| `/api/system/shutdown` | POST | `shutdown -h now` (o con delay) |
| `/api/system/fix-ethernet` | POST | Corrige rutas duplicadas sin gateway |
| `/api/system/eth-mode` | GET | Modo eth0 (WAN o LAN) |
| `/api/system/set-eth-lan` | POST | eth0 como LAN (salida) |
| `/api/system/set-eth-wan` | POST | eth0 como WAN (entrada) |
| `/api/web-password` | POST | Cambia `WEB_PASSWORD` en `.env` |
| `/api/speedtest` | POST | Ejecuta speedtest (30-60s) |
| `/api/security` | POST | Aislamiento de clientes + apply_firewall |

#### Funciones helper (no rutas)
- `get_system_info()` → lee `/proc/uptime`, `/proc/meminfo`, `/sys/class/thermal/thermal_zone0/temp`, `statvfs("/")`
- `get_ec25_enabled()` / `set_ec25_enabled()` → lee/escribe `EC25_ENABLED` en `.env`
- `read_hostapd_config()` / `write_hostapd_config()` → parsea/escribe `/etc/hostapd/hostapd.conf`

**Dependencias:** `flask`, `flask_login`, `app.modem`, `app.config`, `app.network`, `app.firewall`, `app.speedtest`, `app.ec25_monitor`, `app.auth`

---

### 2.3 `app/ec25_monitor.py` — Hilo de monitoreo 4G

**Archivo:** `app/ec25_monitor.py:1`

**Propósito:** Ejecutar un hilo daemon que consulta el módem EC25 cada 5s y distribuye los datos vía `queue.Queue` y un diccionario cache.

**Variables globales:**
- `ec25_data_queue = queue.Queue(maxsize=10)` — cola thread-safe para SSE
- `_last_data: Dict` — caché del último estado, protegido por `_data_lock`
- `_monitor_enabled` — control de activación/desactivación sin detener el hilo
- `_monitor_running` — flag de continuación del loop

**Funciones públicas:**
| Función | Descripción |
|---|---|
| `get_latest_data() → Dict` | Devuelve copia del último dato (thread-safe) |
| `start_monitor(interval, enabled)` | Crea y arranca el hilo daemon |
| `stop_monitor()` | Detiene el hilo con timeout 5s |
| `set_monitor_enabled(bool)` | Pausa/reanuda sin matar el hilo |
| `is_monitor_running() → bool` | ¿Está vivo el hilo? |
| `is_monitor_enabled() → bool` | ¿Está activo el monitoreo? |

**Ciclo del worker (`_monitor_worker`):**
1. Si `_monitor_enabled == False`, duerme 1s y reintenta
2. Llama a `is_ec25_detected()` desde `modem.py`
3. Si detectado → `get_signal()` + `get_network_info()`
4. Si no detectado → datos vacíos con `"detected": False`
5. Actualiza `_last_data` bajo lock
6. Intenta `queue.put_nowait()`; si la cola está llena, descarta el más antiguo
7. Espera `update_interval` segundos

**Estructura de datos producida:**
```json
{
  "signal": {"csq": "20/31 (-73 dBm)", "csq_raw": "...", "qcsq": "LTE: RSRP -95dBm...", "qcsq_raw": "..."},
  "network": {"operator": "T-Mobile (LTE)", "network": "LTE - B2 @ 1900 MHz", "registration": "Registrado", "sim": "Lista"},
  "timestamp": 1723400000.0,
  "enabled": true,
  "detected": true
}
```

---

### 2.4 `app/modem.py` — Comandos AT y parseo

**Archivo:** `app/modem.py:1`

**Propósito:** Capa de abstracción sobre el puerto serial del EC25. Envía comandos AT y parsea las respuestas.

#### Descubrimiento de puerto
- `find_at_port(force_refresh=False)`: busca entre todos los `/dev/ttyUSB*`
  - Prioridad: `/dev/ttyUSB2` → `/dev/ttyUSB3` → resto ordenado
  - Envía `AT\r\n` a cada puerto, espera `OK`
  - **Cachea** el resultado 30s (`CACHE_DURATION`) para evitar búsquedas costosas
  - Baudrate: 115200, timeout: 1s

#### Envío de comandos
- `send_at(cmd: str) → str | None`: busca puerto, abre Serial, envía comando + `\r\n`, espera `OK`/`ERROR`, retorna respuesta cruda

#### Parsers
| Comando AT | Parser | Extrae |
|---|---|---|
| `AT+CSQ` | `parse_csq()` | RSSI (0-31), convierte a dBm: `-113 + rssi*2` |
| `AT+QCSQ` | `parse_qcsq()` | Tecnología, RSRP (dBm), RSRQ (dB), SINR (dB) |
| `AT+COPS?` | `parse_cops()` | Operador + tipo de red (GSM/UTRAN/LTE/NB-IoT) |
| `AT+QNWINFO` | `parse_qnwinfo()` | Modo, MCC-MNC, banda, canal en MHz |
| `AT+CREG?` / `AT+CEREG?` | `parse_reg_status()` | Estado de registro (Registrado/Buscando/Denegado/Roaming) |
| `AT+CPIN?` | `parse_cpin()` | Estado SIM (Lista/PIN/PUK requerido) |

#### Funciones de alto nivel
| Función | Comandos | Retorna |
|---|---|---|
| `get_signal()` | `AT+CSQ`, `AT+QCSQ` | `{csq, csq_raw, qcsq, qcsq_raw}` |
| `get_network_info()` | `AT+COPS?`, `AT+QNWINFO`, `AT+CREG?`, `AT+CEREG?`, `AT+CPIN?` | `{operator, network, registration, sim, *_raw}` |
| `set_apn(apn)` | `AT+CGDCONT=1,"IPV4V6","{apn}"` | Respuesta AT |
| `reset_modem()` | `AT+CFUN=1,1` | Respuesta AT |
| `is_ec25_detected()` | `find_at_port()` | `bool` |

**Dependencias:** `pyserial`, `glob`, `time`

---

### 2.5 `app/config.py` — Gestión de configuración

**Archivo:** `app/config.py:1`

**Funciones:**
- `load_config() → dict`: Lee `data/config.json` con `json.load()`
- `save_config(cfg) → None`: Escribe `data/config.json` con indentación

**Estructura de `data/config.json`:**
```json
{
  "apn": "wap.tmovil.cl",
  "ip_type": "IPV4V6",
  "wan_mode": "auto",
  "security": {
    "isolate_clients": true,
    "allow_admin_from_ap": true
  },
  "auth": {
    "username": "admin",
    "password_hash": ""
  }
}
```

**⚠️ Ojo:** `password_hash` existe en el esquema pero **no se usa** actualmente. La autenticación real lee `WEB_PASSWORD` de `.env` en texto plano.

---

### 2.6 `app/network.py` — Detección de WAN activa

**Archivo:** `app/network.py:1`

**Constantes:**
- `ETH_IFACE = "eth0"`
- `LTE_IFACE = "usb0"`

**Funciones:**
| Función | Descripción |
|---|---|
| `iface_up(iface) → bool` | ¿Existe la interfaz? (`ip link show`) |
| `has_internet(iface) → bool` | Ping a `8.8.8.8` bindeado a la interfaz |
| `active_wan() → str` | `"eth"`, `"lte"`, o `"down"` según `wan_mode` en config |
| `get_wan_status() → dict` | Estado detallado de ambas interfaces + WAN activa |

**Lógica de `active_wan()`:**
- `wan_mode="eth"`: solo eth0
- `wan_mode="lte"`: solo usb0
- `wan_mode="auto"` (default): eth0 primero, luego usb0, sino `"down"`

---

### 2.7 `app/firewall.py` — iptables/NAT

**Archivo:** `app/firewall.py:1`

**Función principal:** `apply_firewall() → None`

**Interfaces y redes:**
- `AP_IF = "wlan0"` — interfaz del Access Point
- `AP_NET = "192.168.4.0/24"` — subred de clientes WiFi
- `WAN_IFS = ["eth0", "usb0"]` — interfaces WAN

**Reglas que aplica (idempotentes, verifican existencia con `-C` antes de `-A`):**

1. **FORWARD policy** = ACCEPT
2. **NAT MASQUERADE**: `POSTROUTING -s 192.168.4.0/24 -o eth0/usb0 -j MASQUERADE`
3. **Return traffic**: `FORWARD -i eth0/usb0 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT`
4. **AP → WAN**: `FORWARD -i wlan0 -o eth0/usb0 -j ACCEPT`
5. **Aislamiento de clientes** (opcional): `FORWARD -i wlan0 -o wlan0 -j DROP`
6. **Persistencia**: `netfilter-persistent save`

**⚠️ Nota:** `AP_NET = "192.168.4.0/24"` en firewall.py, pero el AP real usa `192.168.50.1/24`. Posible inconsistencia.

---

### 2.8 `app/speedtest.py` — Test de velocidad

**Archivo:** `app/speedtest.py:1`

**Función:** `run_speedtest() → dict`

1. Crea `speedtest.Speedtest()`
2. `get_best_server()` — selecciona servidor óptimo
3. `download()` / `upload()` — convierte bytes a Mbps (`/ 1_000_000`)
4. Retorna `{success, download, upload, ping, server: {name, country, sponsor}}`

**Dependencia:** `speedtest-cli`

---

### 2.9 `app/auth.py` — Autenticación

**Archivo:** `app/auth.py:1`

**Modelo:** `User(UserMixin)` — dataclass con `id` y `username`

**Funciones:**

| Función | Descripción |
|---|---|
| `get_env_password() → str` | Lee `WEB_PASSWORD` de `.env`. Default: `"admin"` |
| `set_env_password(new_password)` | Reescribe `.env` actualizando `WEB_PASSWORD` |
| `authenticate(username, password) → User \| None` | Solo acepta `admin` + contraseña del `.env` |
| `get_user() → User` | Retorna `User(id="1", username="admin")` |

**⚠️ Seguridad:** Contraseña en texto plano en `.env`. No usa `password_hash` de config. Solo hay un usuario (`admin`).

---

### 2.10 `app/logging_config.py` — Logs rotativos

**Archivo:** `app/logging_config.py:1`

**Función:** `setup_logging(log_path="/var/log/ec25-router/app.log")`

- Crea directorio `/var/log/ec25-router/` si no existe
- `RotatingFileHandler`: 1MB máximo, 5 backups
- Formato: `%(asctime)s %(levelname)s %(name)s: %(message)s`
- También emite a consola (stdout)

---

### 2.11 `app/utils.py` — Utilidades

**Archivo:** `app/utils.py:1`

Funciones auxiliares — **no son usadas actualmente por el resto de la app** (web.py tiene sus propias implementaciones de `get_system_info()`):

| Función | Descripción |
|---|---|
| `get_system_info() → dict` | Uptime via `uptime -p`, timestamp ISO |
| `check_internet() → bool` | Ping a `8.8.8.8` |
| `get_ip_addresses() → list` | `hostname -I` parseado |

---

## 3. Scripts del sistema (`scripts/`)

### 3.1 `wan-failover.sh` — Failover WAN Sticky

**Archivo:** `scripts/wan-failover.sh` (388 líneas)

**Propósito:** Lógica central de failover con comportamiento **sticky** (no cambia de WAN hasta que falle). Se ejecuta cada 30s via systemd timer.

**Modos de operación:**

| Modo | Comportamiento |
|---|---|
| `ethernet-only` | Fuerza eth0, auto-repara con dhclient si pierde gateway |
| `lte-only` | Fuerza wwan0, auto-repara con dhclient |
| `auto-smart` (default) | Sticky: prioridad eth0, failover a wwan0 si eth0 falla, regresa a eth0 cuando vuelve |

**Variables clave:**
- `WAN_ETH=eth0`, `WAN_4G=wwan0`
- `PING_TARGET=8.8.8.8`
- `STATE_FILE=/var/run/wan-failover-state`
- `CONFIG_FILE=/etc/ec25-router/wan-mode.conf`
- `ETH_LAN_FLAG=/etc/ec25-router/eth0-lan-mode`

**Funciones:**

| Función | Descripción |
|---|---|
| `test_wan_ping(iface, count)` | Ping con binding a interfaz específica |
| `auto_repair_gateway(iface)` | Si tiene IP pero no gateway → `dhclient` |
| `switch_to_wan(iface, gw)` | Cambia ruta default, guarda en `STATE_FILE` |
| `clean_duplicate_routes()` | Elimina rutas sin gateway (`scope link`) |
| `get_current_wan()` | Interfaz de la ruta default actual |

**⚠️ Ojo:** `WAN_4G="wwan0"` (interfaz QMI/ECM real) pero `network.py` usa `LTE_IFACE="usb0"`. Hay dos modelos de naming dependiendo del driver del EC25.

---

### 3.2 `wan-manager.sh` — Gestión de rutas con métricas

**Archivo:** `scripts/wan-manager.sh` (58 líneas)

**Propósito:** Servicio continuo (loop cada 5s) que aplica rutas con métricas usando `ip route replace`. Alternativa/complemento a `wan-failover.sh`.

- Lee `wan_mode` de `config.json` con `jq`
- Prioridad Ethernet: métrica 100, LTE: métrica 300
- Usa rutas múltiples simultáneas (no cambia ruta default, añade con métricas)

**⚠️ Overlap:** Este script y `wan-failover.sh` compiten por el control de rutas. Se ejecutan simultáneamente con estrategias diferentes (sticky switch vs. múltiples rutas con métricas).

---

### 3.3 `watchdog.sh` — Auto-recovery

**Archivo:** `scripts/watchdog.sh` (51 líneas)

**Propósito:** Loop infinito que verifica conectividad cada 10s. Si ambas WAN fallan:

1. Intenta `dhclient` en `usb0`
2. Si aún no hay internet → `AT+CFUN=1,1` (reset del módem) escribiendo directamente a `/dev/ttyUSB*`
3. Espera 30s y reintenta

---

### 3.4 `setup-ap.sh` — Configuración WiFi AP

Configura `hostapd` + `dnsmasq` + iptables NAT en `wlan0`. Red `192.168.50.0/24`, DHCP, WPA2-PSK.

### 3.5 `verify-install.sh` — Diagnóstico post-instalación

Verifica: servicios systemd, WiFi AP, iptables, Python venv, módem EC25, puerto 5000.

---

## 4. Servicios systemd

| Servicio | Tipo | Ejecuta | Usuario | Reinicio |
|---|---|---|---|---|
| `ec25-router.service` | simple | `gunicorn -w 2 -b 0.0.0.0:5000 run:app` | `%USER%` | always (3s) |
| `wan-failover.service` | oneshot | `wan-failover.sh` | root | — |
| `wan-failover.timer` | timer | Dispara failover cada 30s | — | — |
| `wan-manager.service` | simple | `wan-manager.sh` (loop ∞) | root | always (3s) |
| `watchdog.service` | simple | `watchdog.sh` (loop ∞) | root | always (3s) |
| `wlan0-ap.service` | oneshot | Configura `wlan0` como AP | root | — |

**Árbol de dependencias de arranque:**

```
boot
├── network-online.target
├── wlan0-ap.service        → configura wlan0
├── ec25-router.service     → app Flask :5000
├── wan-failover.timer      → activa el timer
│   └── wan-failover.service → (cada 30s)
├── wan-manager.service     → loop rutas 5s
└── watchdog.service         → loop recovery 10s
```

---

## 5. Datos y persistencia

| Archivo | Formato | Escritura | Lectura |
|---|---|---|---|
| `data/config.json` | JSON | `app/config.py:save_config()` | `app/config.py:load_config()` |
| `.env` | `KEY=VALUE` | `app/auth.py:set_env_password()`, `app/web.py:set_ec25_enabled()` | `app/auth.py:get_env_password()`, `app/web.py:get_ec25_enabled()` |
| `/etc/ec25-router/wan-mode.conf` | `MODE=<modo>` | `app/web.py:api_system_set_wan_mode()` | `scripts/wan-failover.sh` |
| `/etc/ec25-router/eth0-lan-mode` | flag file | `scripts/setup-eth-lan.sh` | `scripts/wan-failover.sh` |
| `/var/run/wan-failover-state` | nombre de iface | `scripts/wan-failover.sh:switch_to_wan()` | `scripts/wan-failover.sh` |
| `/etc/hostapd/hostapd.conf` | INI-style | `app/web.py:write_hostapd_config()` | `app/web.py:read_hostapd_config()` |
| `/var/log/ec25-router/app.log` | texto | `RotatingFileHandler` (1MB×5) | — |

---

## 6. Flujos clave

### 6.1 Arranque del sistema

```
1. systemd arranca todos los servicios
2. wlan0-ap.service configura hostapd + dnsmasq (AP en 192.168.50.1)
3. ec25-router.service lanza Gunicorn con create_app():
   a. setup_logging()
   b. Flask-Login
   c. start_monitor(5.0) → hilo daemon EC25
   d. Blueprint web registrado
4. wan-failover.timer empieza a disparar cada 30s
5. wan-manager.service loop de rutas cada 5s
6. watchdog.service loop de recovery cada 10s
```

### 6.2 Failover WAN automático

```
[Timer cada 30s] → wan-failover.sh

1. Si eth0-lan-mode → fuerza wwan0 y sale
2. clean_duplicate_routes()
3. Según WAN_MODE:
   - ethernet-only: fuerza eth0, auto-repara si sin gateway
   - lte-only: fuerza wwan0, auto-repara
   - auto-smart:
     a. Si no hay WAN activa: eth0 first, wwan0 fallback
     b. Si hay WAN activa: 3 pings para confirmar
        - Si OK y es wwan0: verifica si eth0 volvió (prioridad)
        - Si FALLÓ: cambia a la otra interfaz
```

### 6.3 Ciclo de monitoreo EC25

```
[Hilo EC25Monitor, cada 5s]

1. Verifica _monitor_enabled
2. is_ec25_detected() → busca /dev/ttyUSB*
3. Si detectado:
   - get_signal() → AT+CSQ, AT+QCSQ → parseo
   - get_network_info() → AT+COPS?, AT+QNWINFO, AT+CREG?, AT+CEREG?, AT+CPIN?
4. Actualiza _last_data (thread-safe)
5. put_nowait() en ec25_data_queue (max 10 items)
6. Sleep 5s
```

**Consumo desde el frontend:**
- `EventSource("/api/ec25/stream")` → SSE stream
- `fetch("/api/ec25/data")` → JSON instantáneo (cache)

### 6.4 Petición web típica

```
Navegador ──GET /api/signal──→ Gunicorn :5000
                                  │
                                  ├── @login_required (Flask-Login)
                                  ├── get_signal()
                                  │   ├── send_at("AT+CSQ") → Serial → EC25
                                  │   ├── parse_csq()
                                  │   ├── send_at("AT+QCSQ")
                                  │   └── parse_qcsq()
                                  └── jsonify({csq, qcsq})
```

---

## 7. Inconsistencias conocidas

| Issue | Detalle |
|---|---|
| **AP_NET mismatch** | `firewall.py:6` usa `192.168.4.0/24`, pero `setup-ap.sh` configura `192.168.50.1/24` |
| **Interfaz LTE naming** | `network.py` usa `usb0`, `wan-failover.sh` usa `wwan0`. Depende del driver ECM |
| **Contraseña texto plano** | `WEB_PASSWORD` en `.env` sin hash. `password_hash` en config.json no se usa |
| **secret_key hardcodeada** | `app/__init__.py:18` — `"change-this-secret-in-prod-ec25-router"` |
| **Doble gestión de rutas** | `wan-failover.sh` (sticky switch default) compite con `wan-manager.sh` (múltiples rutas con métricas) |
| **`utils.py` no usado** | Las funciones de `utils.py` están duplicadas/ignoradas por `web.py` |

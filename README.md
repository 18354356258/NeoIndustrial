# NeoIndustrial · Industrial Data Acquisition & Analytics

[中文](README.md) | **English**

<div align="center">

![logo](picture/elephant_logo_512.png)

**Two editions: WEB Enterprise (browser platform) · Community (open-source desktop client)**

[![.NET Framework 4.8](https://img.shields.io/badge/.NET-4.8-blue)](https://dotnet.microsoft.com/download/dotnet-framework/net48)
[![License](https://img.shields.io/badge/License-AGPLv3-blue)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey)]()
[![GitHub](https://img.shields.io/badge/GitHub-NeoIndustrial-black)](https://github.com/18354356258/NeoIndustrial)
[![Gitee](https://img.shields.io/badge/Gitee-JEDI_MASTER-red)](https://gitee.com/JEDI_MASTER/neoIndustrial)
[![Release](https://img.shields.io/badge/Download-Releases-brightgreen)](https://github.com/18354356258/NeoIndustrial/releases)

**Industrial data acquisition · millisecond MQTT uplink · 7 database targets · AI-native via MCP · AGPLv3**

</div>

---

## 🌐 WEB Enterprise · 15-Minute Full Demo

<div align="center">

[![NeoIndustrial · 15-minute full demo](picture/web-demo-15min-cover.png)](picture/web-demo-15min.mp4)

**▶ Click the cover to watch the full demo** (15:40 · 1600×900 · Chinese subtitles · narration)

**This video demonstrates the WEB Enterprise Edition** — the browser-based industrial data platform, not the open-source Community client in this repository.

</div>

One continuous walkthrough — real UI, real device data — from **shop-floor devices** to **AI-generated deliverables**:

| Stage | What you will see |
|---|---|
| Data acquisition | 8 devices / 275 tags; live reads over Siemens S7 and Mitsubishi MC |
| Device operations | per-device start/stop, tag editing, CSV import/export, config cloning |
| Drivers | Protocol and database drivers across 7 categories; hot-loaded plugins |
| Semantic layer | ontology modelling, data mapping (bindings / inheritance rules / candidates) |
| Knowledge graph | relationship layer, 3D force layout, star-orbit; rotate and zoom |
| AI Agent | a real question → auto-decomposed 5-step plan → real platform tool calls |
| AI deliverables | JY-27 live dashboard with trend charts; scheduled HTML report |
| Domestic stack | Dameng / MySQL / SQL Server / PostgreSQL |

> A shorter 1:53 overview video is also available in the [WEB Enterprise Edition section](#-web-enterprise-edition--the-whole-factory-in-a-browser).

### Video walkthrough (English subtitles)

- `NeoIndustrial_EN.mp4` — full 15-minute demo of the running system: [watch on GitHub](https://github.com/18354356258/NeoIndustrial/blob/main/picture/NeoIndustrial_EN.mp4) (the same file is also in this repo’s `picture/`)
- Subtitles: `NeoIndustrial_EN.srt` — download both files into the same folder and open
  the video in VLC; the subtitles load automatically.

### What is the WEB Enterprise Edition?

- **One process**: acquisition, database writes, MQTT, REST API and AI all run inside a single service — no middleware to glue together.
- **24 collectable protocol drivers** (21 built-in + 3 bundled plugins) in 7 categories (9 legacy drivers removed for licensing or compliance, 11 skeleton drivers deleted because their protocol layer was never implemented correctly — BACnet / EtherNet/IP / OPC UA now ship as plugins). **7 database kinds written in parallel** including Dameng DM8, hot-loading plugins, usable right after install. Current build: **v3.29.60**;
- **Semantic layer + 3D knowledge graph**: nine entity classes with attribute inheritance, 17 relation types, 12 event handling modes; ontology modelling, data mapping, force / star-orbit / chord layouts, rotate and zoom.
- **Hermes Agent**: reads the platform's own data, decomposes tasks, calls tools, produces dashboards and HTML reports. The platform exposes **267 built-in MCP tools** (unique names; each configured data source adds query aliases at runtime).
- **Domestic stack ready**: Dameng / Kylin, SELinux enforcing mode, single-root tar deployment, offline version upgrade, versions switchable and reversible from the web UI.
- **Execution governance**: writes move as command tickets — dry run on the same validation path as real dispatch, approval by a named person, expiry, interlock and circuit breaker, read-back reconciliation with five verdicts. Implemented and validated on the test channel; no action has ever been executed on a production machine tool.

> The WEB Enterprise Edition is closed-source and commercially licensed — see [How to get it](#how-to-get-it-important).
> Everything below describes the **open-source Community Edition** in this repository.

---



---

## 🖥️ Community Edition (this repository, open source)

The Community Edition is a production-grade industrial data acquisition workstation that runs on a single Windows PC. Downward, it speaks to PLCs, CNC machines, power equipment, meters and building-automation devices through **39 built-in protocol drivers**. Upward, it writes collected data into **seven kinds of databases** and publishes it over **MQTT** with millisecond latency. In between, it cleans data at the edge, models a factory-wide semantic layer, raises four-level alarms, renders a live dashboard, and hands control to AI assistants over **MCP** and third-party systems over a **REST API**.

It is a WinForms desktop application written in C# on .NET Framework 4.8 — one executable, no server, no container, no database server required to get started. Connect a device, start collection, and watch the data land.

> This repository contains the **complete source code** of the community desktop client, released under the GNU Affero General Public License v3.0 (AGPLv3) — download it, build it, deploy it, adapt it.

### 📸 See it in action

<div align="center">

![Login](picture/登录页.png)

**Login** — a default administrator account is created automatically on first start

![Device Management](picture/设备管理.png)

**Device management** — four-level hierarchy, groups, drag & drop, live status lights

![Dashboard](picture/看板.png)

**Dashboard** — device status, live alarms, realtime values, trend curves and data-flow rates on one screen

![AI Conversation](picture/AI对话.png)

**AI assistant (MCP)** — add devices, configure variables and query data in natural language

</div>

---

## ✨ Core Capabilities

| Capability | What you get |
|------|------|
| 🔌 **39 protocol drivers in 7 categories** | PLC & controllers, CNC, industrial Ethernet, fieldbus, power & energy, building automation, IoT / semiconductor / others — all real implementations, no stubs |
| 🌲 **Four-level device hierarchy** | Company → workshop → process → device, with groups, drag & drop, "move to", live search and 🟢🔴🟡 status lights |
| 🎛️ **Per-variable configuration** | Address, data type, byte order, linear scaling (`y = kx + b`), rounding, units, HH/H/L/LL alarms, custom scripts, edge calculation and formula application — every variable individually |
| 🧹 **Edge computing** | 9 data-cleansing strategies (dead-zone, spike suppression, rate limiting, 3σ outlier removal, freeze detection …) executed in pipeline order before storage |
| 📡 **MQTT publishing** | Two-tier topics (batch packet + per-variable sub-topics), configurable publish mode per device, offline caching with automatic replay |
| 🗄️ **7 database targets in parallel** | SQLite, MySQL, SQL Server, PostgreSQL, TDengine, Oracle, ODBC — each with an independent on/off switch and automatic table creation |
| 🧬 **Semantic layer (digital-twin modeling)** | Device tree auto-syncs into a factory semantic tree; 17 variable relation types; datasource field bindings; Chinese/English tag namespace |
| ⚡ **Fabric time-series engine** | 8 hot-pluggable operators — aggregation, trend, threshold, anomaly, correlation, root-cause, prediction, daily report |
| 🎛️ **Dashboard** | Device status matrix, live alarm panel, realtime metrics, trend curves, data-flow monitoring; coexists with the collection page |
| 📋 **Event rules** | Rules attached to semantic-tree nodes with 12 handling methods — alarm, message, email, SMS, HTTP callback, work order, AI analysis … |
| 📦 **Templates · cloning · batch deployment** | Export a device's full configuration as a template, apply it to many devices, or clone an identical device and just change the IP |
| 🕳️ **Network tunnels** | VPN / NAT tunnel management with IP mapping for devices behind cross-segment networks — no need to re-address devices |
| 🤖 **AI assistant over MCP** | Built-in MCP server with 44 tools — any MCP-capable client (Claude Desktop, etc.) manages devices, variables and queries in natural language |
| 🔄 **REST API** | Standalone HTTP service with Bearer-token authentication and optional Swagger docs for third-party integration |
| 📊 **CSV bulk import/export** | Excel-compatible UTF-8 files for creating hundreds of variables in one go |
| 🌍 **Bilingual UI** | Chinese / English switchable at runtime — about 650 UI strings flip instantly, no restart |
| 🧪 **Simulator driver** | Realistic simulated process values — run the entire pipeline with zero hardware |
| 🔐 **Accounts, tokens & activation** | SHA256 + salt password storage, token authentication for MCP/REST, software activation bound to the machine |

---

## 🔌 The 39 Built-in Drivers

Drivers are organized in **7 categories** — pick the category, then the driver, in the new-device dialog.

### ⚙️ PLC & Controllers (11)

| Driver | Covers |
|------|------|
| **Modbus TCP** | Schneider, Siemens, Mitsubishi, Delta, Inovance, Xinje and every Modbus TCP device; zone-prefixed addressing (`0/1/3/4xxxx`) |
| **Modbus RTU** | RS-232/485 serial devices, same register model |
| **Siemens S7** | S7-200/300/400/1200/1500 — DB, input, output and Merker areas |
| **Beckhoff ADS** | The full TwinCAT 2/3 range |
| **CODESYS** | CODESYS V3+ compatible controllers (Beckhoff, Hollysys, Inovance, …) |
| **Mitsubishi FX** | FX1S/1N/2N/3U/5U programming port |
| **Mitsubishi MELSEC** | iQ-R / iQ-F / Q / L series via the MC protocol |
| **Keyence KV** | KV-5000/7000/8000 series |
| **Panasonic Mewtocol** | The full FP series |
| **Omron FINS** | Omron CJ/CS/CP series over FINS |
| **Omron HostLink** | Omron HostLink, serial and Ethernet |

### 🔧 CNC Machine Tools (5)

| Driver | Covers |
|------|------|
| **Fanuc FOCAS** 🔑 | 0i/16i/18i/21i/30i/31i/32i — real reads via the FOCAS library: macro variables (`100` / `#100`) and dynamic points `@SPINDLE` `@FEED` `@X/Y/Z` `@ALARM` `@RUN`; the library is vendor-licensed and **not** in this repo — put `Fwlib64.dll` next to the exe, otherwise values fall back to simulation |
| **Siemens 840D** 🔑 | Sinumerik 840D/840Di CNC systems |
| **Haas CNC** | The full NGC controller range (serial) |
| **Mazak** | Mazatrol controllers (Smooth series) |
| **Heidenhain** 🔑 | TNC series via Remo Tools / DNC |

### 🌐 Industrial Ethernet (3)

**EtherNet/IP** 🔑 — Rockwell / Allen-Bradley ControlLogix & CompactLogix · **PROFINET** — Siemens PROFINET IO · **OPC UA** — built on the official OPC Foundation stack

### 🔗 Fieldbus (3)

**PROFIBUS** — Siemens PROFIBUS DP (via gateway) · **DeviceNet** 🔑 — Allen-Bradley CIP · **CC-Link** 🔑 — Mitsubishi

### ⚡ Power & Energy (2)

**IEC 104** — power telecontrol · **DNP3** — North American power SCADA

### 🏢 Building Automation (5)

**BACnet** — Honeywell / Johnson Controls / Siemens building control · **KNX** 🔑 — smart-building bus · **DALI** — digital addressable lighting · **LonWorks** 🔑 — building control networks · **M-Bus** — heat / water / electricity meters

### ☁️ IoT / Semiconductor / Others (10)

| Driver | Covers |
|------|------|
| **MQTT Subscribe** | Reverse acquisition — devices or gateways that publish to a broker themselves |
| **Sparkplug B** | Industrial IoT MQTT sub-protocol |
| **HTTP REST** | Poll and collect from RESTful JSON APIs |
| **DLMS/COSEM** 🔑 | Smart electricity meters |
| **HART IP** 🔑 | IP variant of HART instruments |
| **MTConnect** | CNC machine connectivity standard |
| **SECS/GEM** 🔑 | Semiconductor equipment communication standard |
| **OPC DA** 🔑 | Classic OPC Data Access servers |
| **OPC UA PubSub** | OPC UA publish/subscribe mode |
| **Simulator** | Built-in simulated variables for testing, demos and training |

> ⚖️ **Drivers that require a license — please read first**
>
> **All 39 drivers in this repository are open-source implementations**, and the runtime libraries shipped with the package are under open-source licences too. **No commercially licensed driver that must be bought from a vendor is pre-installed or bundled.**
>
> If a device on site needs a commercially licensed driver, there are two routes: **① integrate it yourself** — deploy the driver you have purchased and licensed (`.dll` / `.zip`); **② let the AI add it** — the WEB Enterprise Edition ships a driver-management UI that accepts uploads, and its built-in AI can search online for candidates, state the source and licence, and install only after you agree. **The licence itself must still be obtained by the user — the platform only loads the driver, it never resells or cracks anything.**
>
> The drivers marked 🔑 above are governed by **commercial licenses or membership terms from the original vendor or the standards body**. **Before production, commercial or customer-facing use, contact the vendor or licensing body, purchase a legitimate license and obtain formal permission.** Without a license, use them for learning, research and evaluation only.
>
> This software only implements protocol connectivity. It does **not** bundle, resell, crack or redistribute any vendor SDK, license file, license key or licensed feature option, and does not act as an agent for any vendor licensing.
>
> | 🔑 Licensed drivers | Who to contact | Typical license form |
> |---|---|---|
> | Fanuc FOCAS | FANUC or an authorized distributor | FOCAS library license (agreement required) |
> | Heidenhain (Remo Tools / DNC) | HEIDENHAIN | Paid machine DNC / Remo option |
> | Siemens 840D (OPC UA / Access MyMachine) | SIEMENS | Paid CNC runtime option |
> | SECS/GEM | SEMI (standards must be purchased) + the vendor SDK you use | Standards documents + vendor SDK |
> | OPC DA | The third-party OPC server vendor you connect to | Commercial OPC server license |
> | HART IP | FieldComm Group | Membership / specification license |
> | EtherNet/IP / DeviceNet | ODVA | Membership + specification subscription |
> | CC-Link | CC-Link Partner Association (CLPA) | Membership / specification license |
> | KNX | KNX Association | Membership (specifications are member-only) |
> | DLMS/COSEM | DLMS User Association | Membership (specifications are member-only) |
> | LonWorks | LonMark International / licensors | Membership / specification license |
>
> **Unmarked drivers** (Modbus, Siemens S7, Mitsubishi MC/FX, Keyence KV, Panasonic Mewtocol, Omron FINS/HostLink, Beckhoff ADS, CODESYS, Haas, Mazak, MTConnect, PROFIBUS, PROFINET, BACnet, OPC UA, IEC 104, DNP3, DALI, M-Bus, MQTT, Sparkplug B, HTTP REST, etc.) are implemented from open specifications and normally require no vendor license to implement: **MTConnect is documented by its owner as an open, royalty-free standard**, **PI states explicitly that PI membership is not required to implement PROFINET/PROFIBUS**, and **Beckhoff permits royalty-free redistribution of the unmodified ADS DLLs**. For some protocols the **standards documents themselves must be purchased or are member-only** (e.g. ASHRAE 135 / BACnet, IEC 62386 / DALI, EN 13757 / M-Bus, IEC 60870-5-104, IEEE 1815 / DNP3) — but buying the specification is enough to implement; no vendor license fee is involved. **Whether a license is required is ultimately governed by the vendor's and standards body's current terms — this table is a heads-up only.**
>
> **Compliance & responsibility**: users must verify and obtain all licenses and permissions required for the devices and protocols they use. This software is provided "as is" with no warranty regarding third-party protocol licensing; any liability or dispute arising from the use of such protocols without a license rests with the user.

---

## 🚀 Quick Start

### Requirements

| Item | Minimum | Recommended |
|------|----------|----------|
| OS | Windows 7 SP1 / Windows Server 2008 R2 | Windows 10 / Windows Server 2019+ |
| Runtime | .NET Framework 4.8 | .NET Framework 4.8 ([download](https://dotnet.microsoft.com/download/dotnet-framework/net48)) |
| Memory | 4 GB | 8 GB+ |
| Disk | 500 MB (excluding stored data) | SSD |

### Build from source

**Toolchain:** Windows + **Visual Studio 2019 or newer** with the **.NET Framework 4.8 developer pack** installed, or a standalone MSBuild from the same toolset. NuGet packages are **not** committed — `packages/`, `bin/` and `obj/` are all ignored — so restore them first.

**Option 1 — one-click preparation (recommended):**

```bat
git clone https://github.com/18354356258/NeoIndustrial.git
cd NeoIndustrial
setup.bat
```

`setup.bat` at the repository root does three things: clears stale build output (`bin/`, `obj/`), unblocks files that Windows flagged as downloaded (a zip download breaks builds otherwise), and runs `nuget restore` on the solution — downloading `nuget.exe` automatically if it is missing.

**Option 2 — manual:**

```bat
nuget restore IndustrialDataCollector.sln
msbuild IndustrialDataCollector.sln /p:Configuration=Release
```

Or open `IndustrialDataCollector.sln` in Visual Studio and build from the IDE (right-click the solution → Restore NuGet Packages, then Build).

**Output:** `IndustrialDataCollector/bin/Release/IndustrialDataCollection.exe` — no installation needed, keep the exe together with its resource folders and run.

### First launch

1. Double-click `IndustrialDataCollection.exe` (a global mutex prevents a second instance; if Windows SmartScreen asks, click "Run anyway");
2. Log in with the default account **admin / admin** — created automatically on first start with administrator rights. **Change this password before production use.**
3. Complete **software activation**: enter your license key — activation is **online** (automatic when connected) or **offline** (export a request file, obtain a license file, import it back). The license is bound to the machine's MAC address (virtual adapters are filtered automatically) and stored as `license.dat` in the config directory.
4. The program opens the **Dashboard**; click **Collection Management** to enter the collection window. First start creates the local database, account store, semantic database and config directory automatically — nothing to pre-configure.

### Your first collection task (no hardware needed)

1. In the device tree, right-click → **Add Device** → pick the **Simulator** driver;
2. Double-click the device → **Add Variable** (or use **CSV Import** for a batch) → **Apply** — changes take effect on the next cycle without stopping;
3. Right-click the device → **Start Collection** — the status light turns green;
4. Open the Dashboard: realtime values, trend curves and the data-flow meters are already rolling.

### Connecting real devices

| Device type | Key configuration |
|----------|---------|
| Modbus TCP PLC | IP + port 502 + station number + register address (zone prefixes `0/1/3/4xxxx` supported) |
| Siemens S7-1200 | IP + Rack 0 / Slot 1 + DB address (e.g. `DB1.DBD0`) |
| Fanuc CNC | IP + port 8193 + macro variable number (FOCAS) |
| MQTT-publishing device | Driver **MQTT Subscribe** + broker address + `TopicFilter` (`#` for everything, `/VariableName` for a single variable) |

**Recommended configuration order:** database first (where data goes) → MQTT (if publishing) → groups & devices → variables → start & verify → semantic tree and event rules last. The semantic tree never blocks collection — it can be added at any time.

---

## 📖 Usage Highlights

### Device management

The device tree organizes everything as **company → workshop → process → device**. Right-click any node to add, rename or delete; drag & drop to move devices or whole folders; use **Move to…** for precise relocation via a path picker; the search box filters live by name or IP. Each device runs in its own collection thread and shows a status light — 🟢 collecting, 🔴 stopped, 🟡 fault. Device group paths drive the automatic Chinese tag namespace (`Workshop1/Extruder/Extruder-28/BarrelTemp`).

### Variable configuration

Double-click a device to open its configuration. Every variable carries:

| Field | Description |
|------|------|
| Variable name | Chinese/English label |
| Address / register | Protocol address (Modbus `40001`, S7 `DB1.DBD0`, …) |
| Data type | Int16 / Int32 / Float / Double / Bool / String |
| Byte order | ABCD (big-endian) / DCBA (little-endian) / BADC / CDAB |
| Collection interval | Milliseconds, per variable |
| Linear scaling | `y = kx + b` — raw value to engineering value |
| Rounding & unit | Decimal places, engineering unit (℃, MPa, rpm …) |
| Alarms | HH / H / L / LL four-level thresholds |

**Apply takes effect immediately** — the configuration is written to disk and running devices pick it up on the next collection cycle, no stop required.

![Variable - basic info](picture/变量基本信息.png)

![Variable - alarms](picture/变量报警.png)

### Data quality at the edge

Enable edge computing per variable (`PointEditForm_Edge`). Nine cleansing strategies run in pipeline order, plus rounding, first/second-order filtering, calculation formulas (e.g. `{Temp} * 1.8 + 32`) and the four alarm levels:

| Category | Strategy | Effect |
|------|------|------|
| Value correction | Null filter | Detects NaN / Inf / negatives; replaces with last valid or fixed value |
| | Dead-zone suppression | Small fluctuations are not recorded until the change exceeds a threshold |
| | Spike suppression | MAD-based single-point jump detection; replaced by the median |
| | Rate limiting | Clamps the maximum change between consecutive samples |
| | Clamping | Truncates to max/min limits |
| | Outlier removal | 3σ statistical removal of outliers |
| Quality checks (log only) | Freeze detection | Flags N consecutive identical values (possibly a stuck sensor) |
| | IQR | Inter-quartile-range outlier flagging |
| | Range sanity | Flags values beyond the sensor's physical range |

![Variable - edge computing](picture/变量边缘计算.png)

![Variable - custom script](picture/变量自定义脚本.png)

![Variable - advanced calculation](picture/变量高级计算-公式套用转换.png)

### MQTT publishing

One global broker configuration (address, port 1883/8883, client ID, credentials, topic prefix, QoS, auto-reconnect) referenced by every device. Each device selects a publish mode:

| Mode | Topics | Behavior |
|------|------|------|
| **Original (batch only)** | `{prefix}/{DeviceName}` | One complete JSON packet per collection cycle |
| **Resolved (batch + sub-topics)** | `{prefix}/{DeviceName}` + `{prefix}/{DeviceName}/{VariableName}` | Batch packet plus a per-variable sub-topic push |

Batch message example:

```json
{
  "timestamp": 1783176200000,
  "driver": "SiemensS7",
  "device": "Extruder-28",
  "values": [
    {
      "id": "Extruder-28|BarrelTemp",
      "dt": "float",
      "v": "72.3",
      "u": "°C",
      "variable_id": "a1b2c3d4-...",
      "tag_cn": "Workshop1/Extruder/Extruder-28/BarrelTemp"
    }
  ]
}
```

While the link is down, unpublished messages accumulate in an independent offline cache and are replayed automatically on recovery — no data loss regardless of outage length.

### Database storage

Seven database types, each with an **independent enable switch** — write to one, or to all of them in parallel:

| Database | Notes | Auto table creation |
|--------|------|:---:|
| **SQLite** | File-based, zero config — the default | ✅ |
| **MySQL** | Server / port / user / password / database | ✅ |
| **SQL Server** | Instance name, auth mode, database | ✅ |
| **PostgreSQL** | Host / port / user / password / database | ✅ |
| **TDengine** | REST interface (port 6041), one super table per device | ✅ |
| **Oracle** | Via the dedicated adapter | ✅ |
| **ODBC** | Any ODBC-accessible source | ✅ |

All targets share the same row schema — one row per collected value: `device`, `variable`, `data_type`, `value`, `unit`, `tag` (English tag), `tag_zh` (Chinese tag path), `timestamp`. A **retention-days** setting (default 7, `0` = keep forever) drives a batched cleanup job every 6 hours; for TDengine, manage retention with the database's own `KEEP` parameter and set the platform retention to 0.

![Database write configuration](picture/数据库写入配置.png)

### MCP AI integration

The built-in **MCP server** exposes **44 AI-callable tools**. Any MCP-capable client — Claude Desktop and friends — connects over Streamable HTTP and then operates the collector in plain language:

```
User: Add a Siemens S7-1200 PLC at IP 192.168.1.100
AI  : Device created (protocol S7). Now let's configure variables — provide the register addresses.

User: Temperature DB1.DBD0 (float), pressure DB1.DBD4 (float), status M0.0 (bool)
AI  : Added 3 variables (°C / MPa / bool). Configure alarms?

User: Alarm above 85 for temperature, below 0.3 for pressure
AI  : Alarm rules configured. Start collection now?

User: Start, and give me a report in 30 minutes
AI  : Collection started. (30 minutes later) Report generated: avg outlet temp 72.3 °C … 0 alarms.
```

To enable it: **Tools → MCP Service Config** → set the port (default **5101**, auto-increments if busy — the effective port is logged) → generate a token → enable. Endpoint: `http://<machine-ip>:5101/mcp?token=***`.

Tool coverage: device CRUD & collection control · variable management · datasource analytics (discover sources → inspect schema → sample → time-range queries, no SQL needed) · realtime & history queries · semantic tree queries and writes · Fabric analytics · platform self-description · plus one dynamic tool registered per configured datasource.

**Safety by design:** destructive operations (deleting devices or relations) are deliberately excluded from MCP — they happen only in the UI, behind a double-confirmation gate.

![MCP service](picture/MCP服务.png)

![AI conversation 1](picture/AI对话1.png)

![AI conversation 2](picture/AI对话2.png)

### REST API

**Tools → API Service Config**: standalone HTTP service, default port **5000**, Bearer-token authentication, optional Swagger documentation.

```
Authorization: Bearer <your-token>

GET /api/devices                              # device list
GET /api/devices/{id}/realtime                # realtime data
GET /api/variables/{id}/history?from=&to=     # history
GET /api/status                               # system status
```

![API service](picture/API服务.png)

### CSV bulk import

For large point lists: **Export Template** on the device configuration page → fill the UTF-8 CSV in Excel → **Import CSV** to create every variable in one shot, alarms and scaling included.

### Network tunnels

Devices behind VPN/NAT don't need re-addressing. Create a tunnel (VPN: OpenVPN / L2TP / IPsec, TUN or TAP; NAT: generic or vendor-specific), maintain the IP mapping table (`original IP:port → mapped IP:port`), then select the tunnel on the device — collection flows through the mapped address.

### Logs & troubleshooting

| Location | Content |
|------|------|
| `Logs/` (next to the exe) | Daily runtime logs; older than 30 days are purged automatically |
| `%LOCALAPPDATA%\IndustrialDataCollection\` | `devices.json` (all device/variable config), `groups.json`, `mqtt.json`, `dbConfig.json`, `datasources.json`, `auth.db` (accounts), `semantic_v2.db`, `tunnels.json`, `license.dat`, `crash.log` |
| `Data/offline_cache.db` | MQTT / database offline caches + device heartbeats |

Default log level is Info (start/stop, errors, API requests). When the app crashes, check `crash.log` first. Exiting from the tray runs a reverse-order shutdown so MQTT, databases and collection threads are released cleanly.

---

## 🏭 Enterprise-Grade Capabilities

### Semantic layer · digital-twin modeling

The device tree auto-syncs into a factory semantic tree (workshop / line / equipment / variable) — no manual rebuild. Drag-to-reorganize changes are remembered (`parent_override`) and survive later syncs. On top of the hierarchy:

- **Tag system** — one unified variable namespace across devices and protocols (`Workshop1/Extruder/Extruder-28/BarrelTemp`);
- **Variable relations** — 17 relation types plus bindings of variables to datasource fields, constants or expressions; trace any datum from source device → driver → database → topic;
- **Node events** — event rules attach to semantic nodes: pick a trigger (threshold / state change / device offline) and one or more of **12 handling methods** (log, alarm, message, email, SMS, HTTP callback, workflow / work order, MCP task / AI analysis …);
- **Node status** — synced nodes follow their devices; manual nodes are freely editable.

Alarm output is machine-parsable and source-pinned: `[ALARM HH] [Extruder-28] BarrelTemp = 92.5 °C`.

### ⚡ Fabric time-series engine

Eight hot-pluggable operators for analysis that would otherwise need hand-written SQL or scripts:

| Operator | Function | Typical use |
|------|------|------|
| **window_aggregate** | Windowed aggregation (avg / max / min / sum / count / stddev) | Hourly averages, daily peaks |
| **trend_detect** | Trend detection over historical series | Rising temperature trends |
| **threshold_alarm** | Threshold checks | Process-window violations |
| **anomaly_detect** | Statistical outlier detection | Sudden spikes, sensor drift |
| **correlation** | Multi-variable correlation | Vibration vs. temperature |
| **root_cause** | Trace contributing upstream variables | Fault diagnosis |
| **predict** | Short-term linear-regression forecasting | Predictive maintenance |
| **daily_report** | Automated report generation | Shift-handover summaries |

Fabric reads history from any enabled database (tick **Fabric history** in the database configuration) and executes through MCP (`fabric_list_operators` / `fabric_execute`), so the AI can run analytics as part of a conversation.

### 🎛️ Dashboard

The default main window, coexisting with the collection page (monitor and adjust configuration at the same time): per-device collection / MQTT / REST status, a live alarm panel with a 20-minute window and duplicate merging, realtime metrics, trend curves and data-flow monitoring (collection rate, write rate, throughput). Four alarm levels — HH / H / L / LL — keep severity obvious at a glance.

### 📦 Templates · cloning · batch deployment

- **Config templates** — export a device's complete configuration (driver + variables + alarms + MQTT mode + semantic relations, Fabric, events and cleansing) as a reusable template; manage, search and delete templates in Template Management;
- **Apply template** — match by variable name onto a different device model, with per-device overrides afterwards;
- **Device cloning** — full config inheritance for identical devices: clone, change the IP and register addresses, apply, start.

Deploying ten identical devices becomes a two-minute job instead of an afternoon.

![Template management](picture/设备模板生成-配置管理.png)

![Template apply / clone](picture/设备模板生成-套用-覆盖-快速复制配置.png)

### 🗄️ TDengine

High-frequency time-series workloads land in TDengine through its REST interface: one super table per device, reserved words mapped automatically (`value → val`, `tag → tag_id`, `timestamp → ts`), suited to tens of millions of points per day.

![TDengine data](picture/TD数据.png)

### 📝 WEB Enterprise recent evolution (v3.26.266 → v3.30.08)

> Only field-visible changes; each has a measured record in the version-change log.

| Version | Change |
|---|---|
| v3.27.1 | **Single-source turn verdict**: badge, execution summary and stored field read one verdict — a successful pure-query turn is no longer labelled "incomplete"; **write approval tightened** to L3 by default (reversible) |
| v3.27.2 | Per-point **"store to database" switch actually enforced**; **subject lock** (no mid-answer device switch) |
| v3.27.3 | **Attribution check**: another device's numbers written into a conclusion are flagged and downgraded to human review |
| v3.27.4 | REST device status reports **real runtime state** (all 8 previously said "stopped"); **point config audit** (report only); health check separates collectable from empty-shell devices |
| v3.27.5 | **Conversation summary was never sent to the model** (long chats lost early agreements) — fixed; context guard accumulated per round (squared) and forced early wrap-up — fixed; driver counts unified (21 injected vs 24 selectable vs 28 listed) |
| v3.27.6–8 | **Timezone aligned end to end**: UTC in storage, local 24-hour on every surface; Fabric epoch was 8.00 h behind truth (measured) — fixed; a non-existent tool name (`write_file`) in prompts replaced with the real one |
| v3.27.9 | **Web search restored** (Bing 302 was treated as unreachable, producing a false "egress gateway blocking" message); failure text now reports per-backend facts |
| v3.28.0 | **Data-stale watch is configurable** (enable / threshold / per-device exemption) — the threshold used to be hard-coded at 10 minutes with no UI, so hourly-polled meters alarmed every hour |
| v3.30.08 | **30-day trial + trial limits**: unactivated installs get a 30-day trial from first start; trial capped at 2 devices and 2 users; once expired, only the activation page is reachable (skip is gone) |
| v3.30.07 | **Duplicated AI answers, second net**: before finalizing, collapse a whole from-the-start restatement (A + A + rest → A + rest, deleting only the verbatim duplicate); covers the case 3.30.06's per-merge fix missed — a full restatement inside a single stream |
| v3.30.06 | **Fix duplicated AI answers**: continuation / goal-round merge now detects a from-the-start restatement and rebuilds (old prefix + new text) instead of appending both copies |
| v3.30.05 | **Mid-run follow-ups steer the running task**: a message sent while a task is running is injected into the tool loop on the next round (no longer waits for the turn to end); queue chips list each message with per-item and clear-all cancel |
| v3.30.04 | **Model management: one-click "Set as default"** (row button + visible checkbox in the edit dialog); **task card "tool calls · duration" now live-updates during a run** (previously only written at turn end, showed 0 while running) |
| v3.30.03 | **Single-row chat composer**: input and the "Enter to send / attach / send" controls share one row (removed the empty band), shorter composer; selected device/attachment chips moved above the input (shown only when present) |
| v3.30.02 | **SearXNG bundle rides the upgrade path**: the upgrade page places the package's searxng/ into the deploy root on first upgrade (kept as-is if present); install scripts warn on duplicate searxng containers; docs fixes |
| v3.30.01 | **Web search settings page redesign + SearXNG bundled in delivery packages**: two-column layout (backend radio cards, toggle, structured connectivity test: reachable / unreachable / not configured); Windows & Linux packages ship searxng/ (compose + config template + one-click install scripts + ~106MB offline image); point it to http://127.0.0.1:8888 after install |
| v3.29.105 | **SearXNG web search + settings page + intranet bridge**: System settings → Web search (backend / URL / language / count / timeout / allow-private / trusted hosts / outbound proxy, defaults + connectivity test); local/intranet SearXNG on any port; AI can use get_web_search_config (diagnose) and set_web_search_config (ai:manage) |
| v3.29.104 | **Delete single task card**: each card in the Tasks sheet gets a Delete button (with confirm, own cards only; the chat itself is untouched) |
| v3.29.103 | **Task sheet cleanup**: plain Q&A / chitchat is no longer a task (no tool calls, no deliverables → hidden from list and stats); list shows last 30 days, storage keeps 90 days; added "Clear accepted" |
| v3.29.102 | **Intent frames go live + custom tools v2**: the intent frame is injected into the system prompt, boosts deliverable-relevant tools in assembly, is stored on the task card, and feeds the deliverable-expectation verdict; custom tools are callable by all signed-in users (registration still ai:manage) with static dangerous-script screening, child-process environment minimisation and audit logs |
| v3.29.101 | **Intent frames (shadow) + tool metadata / category search + missing-tool protocol + custom tools**: each turn records an intent frame (deliverable / constraints / unknowns); tool_search supports `category` browsing and returns category/risk; an explicit missing-tool protocol (search → web/skills → self-build → ask_user) with triggers; new custom_tool_save / custom_tool_run / list_custom_tools (script-based custom tools, ai:manage, searchable and callable) |
| v3.29.100 | **Unified content continuation + structured summary state + entry cleanup + 30-case business regression set**: large content reads use offset/max_chars + next_offset (workspace files / pages / PDF); summary is followed by structured state (confirmed constraints / deliverables / past pitfalls); Skills and Evolution admin-only entries; 30-case business regression set (24 positive + 6 negative) with a scorer |
| v3.29.99 | **Task cards + deliverables**: every real request becomes a task card (status / deliverables / accept / tool calls / duration), new "Tasks" sidebar tab with a 30-day one-shot success rate; 5 common task templates in the empty state; regular users can use *their own* scheduled tasks and workspace files (resource-level permission); role/profile injected into the system prompt; new "Tasks" group on the AI quality dashboard |
| v3.29.98 | **User activity details + in-site message isolation + admin menu consolidation**: page_view now records IP/detail/UA; in-site messages carry an owner (each user sees only their own; system messages for ai:manage), attachments no longer anonymous and cannot open another user's dashboard; System performance / Tool approvals / AI quality dashboard folded into in-page tabs under Storage & Cleanup and AI master switch; Watchdog shown on Windows only; in-site messages auto-pruned |
| v3.29.97 | **AI idle-loop governance, P1 four items**: auto-continue prompt carries a failure digest (tool × count) and "auto-continue N/2"; `page_publish` same-name overwrite skips identical content and archives the old version to `_history` (keep 3); `export_document` keeps an explicit filename (no timestamp, overwrites) and blocks probe files; **session-level tool budget** (300 calls per 60-min window, then wrap up) |
| v3.29.96 | **AI failure circuit-breaker trio**: account capability boundary declared up front in the system prompt (denied ops + alternatives when no ai:manage); permission denials carry the alternative path on the first refusal (page_publish / export_document); hard breaker after 3 consecutive same-cause failures and per-turn breaker at >50% failure rate (root cause: the 12-23 case — 66 turns, 1998 calls, 346 permission denials, 72 idle minutes) |
| v3.29.95 | **Excel attachments, three upgrades**: `get_attachment_xlsx` reads on demand (overview / row ranges / in-memory SQL GROUP BY, no python needed); `export_document` accepts `sheets` for multi-sheet workbooks; preview widened 30→50 rows with a hint to continue reading |
| v3.29.94 | **File logs: “Clean selected”** (delete checked days, today included); **scheduled log cleanup** (Housekeeping 30-min loop trims file logs + DB logs by retention days) |
| v3.29.93 | **ontology_query now returns code/path** (disambiguates same-name nodes) + kind-alias note; **Hermes built-in persona updated** (risk-graded write rule, skill self-supply, semantic-layer fact; existing prompts migrated) |
| v3.29.92 | **Faster Enter-to-reply in AI chat**: non-task chit-chat/Q&A turns skip the non-streamed tool-decision round and stream directly without tools, with thinking disabled; task turns unchanged |
| v3.29.91 | Academic Achievements page: hero title colour fixed (white) + the #79 review & decision record (4-page PDF) embedded in the evidence section; 31 upgraded via the in-platform hot-update path |
| v3.29.90 | 8-page paper switched back to the attached camera version (PaperC_Bridge8p_camera.pdf); 31 upgraded through the in-platform “System upgrade” hot-update path (upload → switch → restart), validating that path |
| v3.29.89 | **“Academic Achievements” tab in the manual header**: two AAAI-27 Bridge Bench2Evidence papers accepted — an 8-page deployment report (Submission #79 · Accept, revised camera-ready r1) and a 2-page statement of interest (Submission #13 · Accept as Statement of Interest); full texts embedded, A0 poster and both OpenReview acceptance screenshots shown in the manual; /help?tab=academic deep link; manuals updated in three languages (approval mode 0 default, skill store + AI skill self-supply, full-capability write-tool default 92) |
| v3.29.88 | **Skills store rebuilt**: whole page scrolls; card grid with Chinese category chips, Chinese hints (e.g. "Excel · Office docs"), real ★star counts (seed repos no longer show 0), sort/updated/license; Chinese keywords search GitHub ("表格" → excel); **AI self-planning + skill self-supply**: plan with todo first, and when a skill is missing autonomously skill_discover → preflight → skill_install → skill_open and follow it |
| v3.29.87 | **Tool approval now defaults to "AI decides + audit trail"** (mode 0; can still switch back to manual approval) + **Skills page is now a store** (GitHub search / preflight / one-click install + manual source install) + **User activity page**: date range comes first, action/user dropdowns linked to the range, header shows name instead of employee ID |
| v3.29.86 | **Thread-pool starvation fix + zombie-circuit idle loop stop**: ThreadPool.SetMinThreads(128); graph loop exits after 2 consecutive cancellations |
| v3.29.85 | **Fix intermittent stalls (full plugin rescan every minute)**: after the 60s DriverCounts snapshot TTL, any page reading DriverCount (login/collector) called ListAll → unconditional Rescan() reloading all plugins (~2.9s), queueing every request for 3–10s; now EnsureFresh compares a directory fingerprint and only rescans when plugin files actually changed |
| v3.29.84 | **Fix blank/jammed graph on /semantic?tab=graph**: the script route table is now query-aware (QueryExtras: semantic + tab=graph → semantic-graph.js) and the page-scripts.js guard understands queries; rev587 matched path only and missed this embedded component, leaving __sgInit/__sgReceive undefined and making the layout loop stall 60s per interop call |
| v3.29.83 | **Per-page lazy script loading**: App.razor now emits only the scripts a route needs (4 layout scripts globally; Sortable/device-tree/driver-cascade/CSV import only on collector, the 90KB graph script only on /semantic-graph) — any page drops from ~290KB to ~20–120KB; new page-scripts.js guard reloads the page if an enhanced-navigation lands on a script-heavy page |
| v3.29.82 | **Faster page switches**: response compression (Brotli/Gzip) enabled for JS/CSS/HTML (e.g. ai-chat.js 53.5KB→20.6KB, app.css 104KB→34.6KB, blazor.web.js 187KB→63KB); versioned static assets (?v=current version) get a 7-day strong cache so switching pages no longer revalidates every file |
| v3.29.81 | **User-management hardening (built-in admin account protection)**: the admin account's password/profile/role/active-state/deletion can only be changed by admin itself (other admin-role users are refused at the service layer, UI entry hidden); fixed password-reset missing actor (feature was broken); added actor gates to SetUserDataPermissions/SetOrgDataPermissions (permission:manage), ImportUsers fail-open → fail-closed + actor pass-through, AdminController Actor for all calls, granting/creating admin role requires permission:manage |
| v3.29.80 | **Model fetch returns metadata + auto vision detection**: fetching /models now parses and shows display name / context length / image-input support (input_modalities etc.); clicking an entry fills the config (still editable); if the current model lacks the Vision tick but /models metadata says it accepts images, Vision is auto-enabled and persisted and images/scanned PDFs go straight to the model; fixed a bug where editing an existing model never saved Vision/continuations/timeout fields |
| v3.29.79 | **Write-tool permissions can be granted in-dialog + vision self-check fixed**: when a write tool is denied, the AI can call request_tool_permission to show a confirmation card in the chat — "Allow and continue" grants it (same permission boundary as capability_grant + audit) and the task resumes; capability_status vision now does a real probe (18432 reachable or a model with Vision), failure texts point to ticking "can read images"; historical images are reloaded from disk when the model has Vision; GuessVision recognises deepseek-flash etc. |
| v3.29.78 | **Per-database query timeout + event-log start/stop switch**: query timeout is no longer a flat 30 s — call parameter timeout_seconds (5–300) > data-source setting queryTimeoutSeconds (5–600) > per-DB default (TDengine 30 / MySQL·SQLite 60 / SQL Server·PostgreSQL·Oracle·Dameng 90); timeout errors now give three ways out (narrow the SQL, pass timeout_seconds, raise the source setting); the event-log page gains an "Auto-log collection start/stop" switch (default on; when off, no automatic start/stop records are written, semantic rules and alarms are unaffected) |
| v3.29.77 | **MCP platform self-description fully refreshed**: introduce_platform and the MCP connect instructions now cover the last two months of AI capabilities (background tasks / multi-session isolation, process replay & execution summary, skills market, agent-cluster collaboration, the AI delivery toolchain, data & time-zone discipline, R2R packaging) — AI clients no longer see a v3.26-era picture of the platform |
| v3.29.76 | **Publish with ReadyToRun (R2R)**: deliverable packages ship assemblies pre-compiled to native machine code, so the JIT cold-start window after every upgrade restart shrinks significantly (previously the first few minutes after a restart felt slow when switching pages); package size grows by roughly a third |
| v3.29.75 | **Galaxy gold toned down + compact golden nucleus**: the broad warm-gold haze is pulled back (bulge glow and centre wisps blend gold heavily into violet; CSS warm halo .15→.08), returning mainly to the violet→blue gradient; a small dense cluster of bright gold particles is added at the very centre (tiny but clearly visible, drawn on top); warm-orange arm stars 35%→30% |
| v3.29.74 | **Chat galaxy centre gets a real-galaxy colour gradient**: the centre is no longer one flat blue-violet blob — modelled on real galaxy photos, it now has a radial temperature gradient of "warm golden bulge → violet transition ring → blue arms" (bulge soft glow goes warm gold; innermost core grains bright gold/cream), and the arm accents become scattered bright stars of three populations (blue-white / warm orange / pure white); the lightning layer is unchanged |
| v3.29.73 | **Login nebula: a touch of purple in the golden core + cloud lightning**: the Nebula Gravity theme's golden core now mixes in a few violet particles (~17% of the core particles) and a faint blue-violet glow; the same intermittent, subtle cloud-lightning layer from the chat home (a soft glow lighting the core clouds + faint arcs) is now on the login nebula too |
| v3.29.72 | **Welcome page by default + cross-conversation isolation + purple centre & cloud lightning**: the Hermes Evolution button lands on the nebula welcome page (a session opens only when its label is clicked); background runs only update the UI state of the session being viewed, queued/auto-continue messages are per-session (A's queued message can no longer be sent into B), and the stop button only stops the current session; the nebula centre gets a touch of purple plus intermittent, subtle "cloud lightning" (a soft glow lighting the core clouds and faint arcs) |
| v3.29.71 | **Chat nebula green → deep blue**: the mint-green nebula (and its green glow) becomes a small deep-blue nebula (blue [.13,.32,.82] / blueDeep [.05,.14,.50] / blueWhite [.64,.78,1.00]; the arm accent colour goes deep blue too); the login page's reduced-gold core stays unchanged |
| v3.29.70 | **Chat nebula gold → green**: the chat home's warm-gold core/glow is replaced by a small amount of tech mint-green nebula (~4.5% wispy green clouds + sparks; the 4.5% warm accent dots in the arms also go green); **the login page's golden core is kept but reduced** (9%→5%, softer glow) |
| v3.29.69 | **Fixed heading over the chat nebula**: "Hermes Evolution" + subtitle "Let cognition spiral upward" (centered at the top, not rotating with the disc) |
| v3.29.68 | **Chat home becomes a nebula welcome zone**: the old liquid-core + title + subtitle card is gone; the login page's "Nebula Gravity" galaxy now fills the whole welcome area (responsive 975×526, WebGL 50k points + golden core + pointer parallax); the three suggested prompts become floating chips inside the nebula — orbiting with the disc, highlighted on hover/auto-cycle with a centre→chip dashed link, click fills the input |
| v3.29.67 | **Nebula visual boost**: slightly larger galaxy (radius 0.47W/0.53H, centre shifted to 0.50W), 30k → 50k particles brighter and thicker, wider spiral arms; new Milky-Way-style **golden core** (9% warm-gold particles Gauss-clustered at the centre, drawn last over the navy core, with a CSS golden glow); left arm no longer clipped |
| v3.29.66 | **Nebula Gravity is now the default login theme**; chips orbit with the galaxy (0.72 ring, equal radius/speed, hover pins the highlight); galaxy particle parameters aligned to the reference (8% low-alpha large particles placed along the two arms instead of scattered, light-theme palette/size/alpha/field coefficients restored, bright core kept) |
| v3.29.65 | **New login theme "Nebula Gravity"**: WebGL galaxy on the left (30k points, two spiral arms + core + dust, differential rotation, perspective tilt) with pointer-move yaw/tilt parallax; six feature chips (Data Acquisition / Semantic Graph / Hermes Evolution / Multi-source Data / Process Orchestration / Knowledge Base) float over the star field, highlighting on hover or auto-cycle with a dashed centre→chip link; the previous three themes are untouched |
| v3.29.64 | **Caliber dictionary meets real columns**: `field_alias_lookup` gains `scan_columns=true` (scans exposed data-source column names/comments with the aliases, returns candidate table.column); new `flow_diff` tool (node/edge/binding diff between two released versions) |
| v3.29.63 | **Data-field caliber dictionary**: alias dictionary v2 (id / formula / unit); new read-only tool `field_alias_lookup` (shop-floor term → canonical concept + aliases + formula + unit + cautions + match evidence); prompt block now carries the caliber and points to the tool |
| v3.29.62 | **Flow metadata governance**: flow validation now returns per-issue stepId / problem type / expected / actual / fix, plus a byKind aggregate and a per-node problemSteps list (no longer clipped by the 2000-char result summary); steps gain a **process-type enum** (feed / process / inspect / rework / store / other), nodes can be filtered by process type, bound device or bound table, and runtime metrics can be fetched together with the graph |
| v3.29.61 | **Chat "regenerate" now re-answers in place** — later turns are no longer deleted and the question is no longer re-sent as a new message; the regenerated answer only sees context up to its own question, and the old answer is replaced only once the new run actually starts |

### 🛡️ Reliability & configuration safety net

| Mechanism | Behavior |
|------|------|
| **Dual offline caches** | MQTT and database writes fail independently; each keeps its own cache (`offline_mqtt_cache` / `offline_db_cache`), checked every 10 seconds and replayed on recovery — cached data is never deleted by age |
| **Device heartbeats** | Per-device heartbeat records in the offline cache database |
| **Auto-reconnect** | MQTT reconnects automatically after disconnects |
| **Auto-recovery** | A corrupted `devices.json` is restored from backups automatically; the corrupt file is kept as `.corrupted` and the incident is logged |
| **Rolling config backups** | Every save rotates `devices.json.bak.1 ~ .bak.50`; roll back from **Tools → Config History**, or press **Ctrl+Z** outside text fields |
| **Single instance** | A global mutex blocks double launch |
| **Clean shutdown** | Reverse-order shutdown of every subsystem, 5-second timeout per step |

---

## 🆚 Community Edition vs WEB Enterprise Edition

One protocol driver core, two delivery forms: the **Community Edition** is a desktop client installed on an industrial PC (this repository, open source); the **WEB Enterprise Edition** is a browser platform that lives on a server (closed source, commercially licensed).

| Capability | Community Edition (this repo) | WEB Enterprise Edition |
|----------|:---:|:---:|
| Industrial protocol drivers (PLC / CNC / general) | 39 | **24 collectable** (21 built-in + 3 plugins; v3.29.60; same core — 9 removed for licensing/compliance, 11 skeleton drivers removed because they never worked) |
| Millisecond MQTT push | ✅ | ✅ |
| SQLite / MySQL / SQL Server / PostgreSQL | ✅ | ✅ |
| TDengine time-series database | ✅ | ✅ |
| Dameng DM8 (domestic database) | ❌ | ✅ |
| MCP AI tools | 44 | **267** (v3.30.08) |
| **Driver management (categories / upload / AI-added)** | ❌ | ✅ |
| REST API | ✅ | ✅ |
| CSV bulk import/export | ✅ | ✅ |
| UI languages | Chinese / English | Chinese / English / Vietnamese (+ built-in manual) |
| **Semantic-layer digital-twin modeling** | ✅ (14 node types) | ✅ (9 entity classes with inheritance) |
| **2D / 3D knowledge-graph visualization** | ❌ | ✅ |
| **Fabric time-series engine** | ✅ (8 operators) | ✅ (27 operators) |
| **Dashboard monitoring wall** | ✅ | ✅ |
| **Config templates · device cloning** | ✅ | ✅ |
| **Offline caching · re-send** | ✅ | ✅ |
| **Event rule engine** | ✅ | ✅ |
| **Auth · hardware binding · Token** | ✅ | ✅ |
| **Multi-user online collaboration · audit trail** | ❌ | ✅ |
| **AI multi-agent · memory & self-evolving skills** | ❌ | ✅ |
| **Execution governance (command tickets, dry run, approval, read-back)** | ❌ | ✅ (validated on test channel) |
| **Browser (B/S) access — no per-PC install** | ❌ | ✅ |
| **Xinchuang Linux support (self-contained package)** | ❌ | ✅ |
| **Multi-generation rolling config backups** | ✅ | ✅ |
| **Commercial license · technical support** | ✅ | ✅ |

> WEB Enterprise numbers reflect the current build, **v3.30.08** (25 December 2026).

> 🖥️ **Community Edition**: single-machine desktop, works offline, 39 drivers out of the box — ideal for deep acquisition on one plant/machine and for edge-side deployment.
> 🌐 **WEB Enterprise Edition**: the whole factory in a browser — multi-user collaboration, AI multi-agent orchestration, 2D/3D knowledge graph and Xinchuang support. See the next section.

---

## 🌐 WEB Enterprise Edition — The Whole Factory in a Browser

> The Community Edition is software installed on an industrial PC; the WEB Enterprise Edition is an industrial data operating system that lives on a server.
>
> The same protocol driver core, plus B/S multi-user collaboration, AI multi-agent orchestration and 2D/3D industrial semantics. It is not a port of the desktop edition — it is a redesigned, web-native platform.

What it solves that the desktop edition cannot:

- **One industrial PC → one network**: open a browser and go. No per-machine installs; upgrade once and the whole plant is on the new version.
- **One operator → a whole team online**: three-tier permissions (organization / role / user) with concurrent access; who changed a config, who exported which data — everything is logged and auditable.
- **AI as an add-on → AI-native**: a built-in AI chat workspace with multi-agent orchestration. AI operates the platform directly — add devices, configure variables, query historical data, build dashboards — and agents can dispatch tasks to one another.
- **Forgets you → learns you**: AI memory, team knowledge distillation, and skills that are captured automatically and self-improve. The longer you use it, the better it understands your plant and your process.
- **Flat tables → 2D/3D knowledge graph**: an industrial semantic tree plus relationship-graph visualization turns "40001 = 245.6" into a digital twin you can see, click into, and trace.

### 📸 Semantic knowledge graph in 2D / 3D

<div align="center">

<img src="picture/web-gif-01-force-expand.gif" width="47%" alt="Force-directed layout — unfold animation">&nbsp;<img src="picture/web-gif-02-radial-to-force.gif" width="47%" alt="Layout switch: Radial → Force-directed">

<img src="picture/web-gif-03-2d-to-3d.gif" width="47%" alt="2D → 3D demo switch">&nbsp;<img src="picture/web-gif-04-3d-rotation.gif" width="47%" alt="3D sphere rotation">

<img src="picture/web-gif-05-star-orbit.gif" width="47%" alt="Star-orbit layout">&nbsp;<img src="picture/web-gif-06-3d-layouts.gif" width="47%" alt="3D layout switch">

<img src="picture/web-gif-07-3d-suspend.gif" width="47%" alt="3D floating network">

**▲ Semantic-graph highlights — layout switching · 2D / 3D** (looping GIFs)

</div>

### 🎬 WEB Enterprise Edition — full demo video

<div align="center">

<a href="https://github.com/18354356258/NeoIndustrial/raw/main/picture/web-demo.mp4"><img src="picture/web-demo-cover.jpg" width="90%" alt="▶ Click to watch the WEB Enterprise Edition demo video"></a>

**▶ Click the cover to watch the full demo** (1 min 53 s · 1080p)

</div>

This video is a complete walkthrough of the **WEB Enterprise Edition** — from **data collection** to the **semantic knowledge graph (2D / 3D)** and the **Hermes Evolution Agent**:

- **① Data collection**: device-tree management (workshop → process → device) with per-variable configuration and custom Python post-processing scripts (e.g. sliding-window filtering) that turn raw signals into clean, production-ready data;
- **② Semantic graph 2D / 3D**: switch between force-directed, radial, tree, star, star-orbit, flow, chip and ring layouts in one click; in 3D sphere mode you can rotate and zoom to grasp the whole relationship network at a glance;
- **③ Hermes Evolution Agent**: **self-evolution** (automatic skill distillation, evolution-proposal approval, feedback-driven skill refinement) · **scheduled tasks** (report / query-summary / alert / digest jobs with custom cron, generating daily briefs and HTML boards from natural-language instructions) · **push settings** (in-site messages + email + WeCom / DingTalk / Feishu bot webhooks).

> 📺 Recorded on the WEB Enterprise Edition; best viewed at 1080p.

### Core capabilities

| Capability | Details |
|------|------|
| 🔌 Industrial protocol drivers | **24 collectable** drivers (21 built-in + 3 bundled plugins) in the current build (v3.29.60), organized into 7 driver categories — pick the category first, then the driver. 9 legacy drivers (OPC UA, PROFIBUS, DeviceNet, CC-Link, OPC UA PubSub, Sparkplug B, Mazak, DLMS/COSEM, IEC 61850) were removed for licensing or compliance; if a site needs one, a compliant implementation can be loaded as a plugin |
| 🧩 Driver management | A single driver inventory: driver / category / source / provider / size / installed at / status, filterable by keyword, source and category. **Commercial-licensed drivers you have purchased, or open-source drivers, can be uploaded by you**; built-in drivers can be disabled and restored, plugin drivers can be deleted |
| 🤖 AI adds drivers | For a protocol the platform does not have, just ask the built-in AI to search online: it explains the source and the license, and installs into the category you choose once you agree. The source URL and time are recorded server-side, and the inventory marks it "Added by AI" |
| 🗄️ Parallel database writes | 7 kinds: SQLite / MySQL / SQL Server / PostgreSQL / Oracle / TDengine / Dameng DM8 (domestic, Xinchuang-ready) |
| 🤖 MCP atomic tools | **267** built-in AI-callable tools (unique names; each configured data source adds query aliases at runtime), covering device collection & control, collection drivers, data sources, offline cache, Fabric time-series analysis and industrial semantics |
| 🧠 AI multi-agent | Built-in chat workspace; create your own agents, grant each one a capability boundary, and let them collaborate by dispatching tasks |
| 🔬 Fabric time-series engine | 27 hot-pluggable operators: aggregate / correlation / anomaly / digital-twin benchmarking / rate / accumulate / threshold / prediction… |
| 🕸️ Industrial semantics & knowledge graph | 9 entity classes with attribute inheritance, 17 variable relation types, 12 event handling modes; 2D/3D graph visualization |
| 🧭 Process flow designer | Canvas-based process flowcharts: swimlanes, nodes, links and data-source bindings; saving a flow syncs it into platform process templates (steps resolve to devices); AI can read and write flows (bindings and structure); the canvas embeds read-only into dashboards and the home page, zoomable and clickable |
| 🗂️ NC program library & DNC | Versioned program library (version + SHA-256 + approval), DNC delivery over three channel kinds (folder / FTP / SFTP) with read-back verification; scheduled reconciliation sorts each machine file into one of five verdicts (matched / mismatch / missing / unexpected / unknown) |
| 📊 Dashboards · alarms · scheduled jobs | Real-time monitoring wall, 4-level alarms, scheduled reports, in-app messages and a document workspace |
| 🤖 AI answer trustworthiness | Every turn reports a **single-source execution summary and status badge** (steps / failures / empty results / deliveries / verdict — no longer "goal achieved" beside "incomplete"); **subject lock** keeps a named device from being silently swapped for a similarly named one, and numbers belonging to another device are flagged as an attribution issue and downgraded to human review |
| 🛡️ AI write approval | Business writes (devices / variables / datasources / ontology / schedules / config reload, L3) are **submitted for approval by default**; an administrator sees tool, arguments, risk level and requester in the tool approval desk before anything runs. L4 (in-process commands / loading assemblies) is gated too |
| 🔍 Data governance | The per-point **"store to database" switch is actually enforced** (it used to be cosmetic); the health check runs a **config audit** (zero factor / outlier factor within a unit / all points inactive / all storage off — report only, never auto-fix); **timestamps are unified** to local 24-hour on every outward surface (UTC kept in storage); **data-stale watch** is configurable per threshold and per-device exemption |
| 🪹 Execution governance | Writes move as command tickets: dry run on the same validation path as real dispatch, approval by a named person, expiry, interlock and circuit breaker, all-or-nothing batches with per-item manual retry, playbook conditional branches and chained calls, read-back reconciliation with five verdicts. Validated on the test channel; never executed on a production machine |
| 👥 Permissions & audit | Three-tier permissions (organization / role / user), user activity tracing, system logs, hardware management |
| 🌍 Trilingual | Chinese / English / Vietnamese, switchable at runtime, with the built-in product manual in all three |
| 🧩 Xinchuang-ready | A self-contained Linux x64 runtime package (no .NET install required), Dameng DM8 usable out of the box, SELinux enforcing mode, offline version upgrade, versions switchable and reversible from the web UI |
| 🚀 Deployment | Runs on a single machine; .NET 8 + Blazor, browser access, no client install on every PC |

### 🛡️ Actuation & Program Delivery

> **Boundary first**: this entire actuation chain has **never once been executed on a production machine tool** — no start, stop, feed hold or alarm reset. The read path (collection, semantic model, dashboards, AI analysis) runs on site every day; the write path (command tickets, dry run, dual approval, approval with expiry, read-back, post-hoc re-verification, program reconciliation, batches, playbooks) has only been exercised on the **test channel**. That boundary is stated in the product and stated here.

| Stage | How it works |
|------|------|
| **Action definitions** | 10 built-in actions: device start/stop, alarm reset, parameter write, program select, program download, recipe load, output set, process advance, e-stop (L3 — refused). Each carries a parameter schema with limits; risk level can only go up |
| **Binding** | Action centre → device node + action code + channel (`simulator` / `modbus` / `dnc_folder` / `dnc_ftp` / `dnc_sftp`) + channel parameters. A binding declares "how this machine may be moved" |
| **Six gates** | ① design: whitelist + parameter schema + capability matrix; ② proposal: preconditions + dry run (zero side effects); ③ approval: separation of duties, dual approval, 30-minute expiry, parameter digest locked; ④ execution: per-device mutex, timeout, idempotency, circuit breaker; ⑤ receipt: **mandatory read-back** (sent ≠ executed); ⑥ after the fact: hash-chained evidence — who proposed, who approved, what was sent, what the device reported |
| **Risk levels** | L1 executes directly; L2 needs dual approval (program delivery, parameter writes); **L3 (e-stop / safety gate) is refused by the platform** — the platform does not claim a functional-safety level; that stays in the PLC safety circuit |
| **Program library** | SHA256 computed on upload; an approved version is immutable (changes require a new version); **only approved versions can enter a command ticket**, and the payload is generated by the library — never hand-typed |
| **Three DNC channels** | `dnc_folder` share / `dnc_ftp` / `dnc_sftp` under one contract: three-element verification, file downloaded back and SHA256 recomputed on read-back, failure if it cannot be read; uploads are atomic (temp file + rename) so a machine never reads half a program |
| **Reconciliation** | Read-only scan of what is actually on the machine: `matched` / `mismatch` (highest risk) / `missing` / `unexpected` / no baseline. Fast mode compares size only and **never claims a match**; `unexpected` is silent by default — 7 false alarms out of 11 machines would drown the real problem |
| **Batches** | Swap programs across machines in one ticket: created only if every pre-check passes (transactional), stops at the first failure; "resume" only touches items that never ran; failed items must be named by a human to retry (max 3 per item, re-approval required); **verified items are never redone** |
| **Playbooks** | sequential / wait / gate / verify / probe / if / nested (depth 5, 50 steps); stops at any approval and resumes after it is granted |
| **Permissions** | `action:view` / `propose` / `approve` / `execute` (further split by device, alarm, parameter, program, process) / `manage` / `interlock` / `emergency` |

### 🔌 Driver categories & driver management

Connecting a device is a two-level choice — **category first, then driver** — and the collection page and the driver management page share one category definition:

| Category | Covers | Built-in drivers |
|------|------|:---:|
| Industrial common | Modbus TCP / RTU, Siemens S7, MQTT subscribe, Simulator | 5 |
| PLC / industrial control | Mitsubishi MC, Omron FINS / HostLink, Keyence KV, Beckhoff ADS, Mitsubishi FX, Panasonic Mewtocol | 7 |
| CNC | FANUC FOCAS, Heidenhain, MTConnect, Haas CNC | 4 |
| Building automation | none built in (BACnet / KNX / DALI / M-Bus removed — protocol layer never implemented); plugin only | 0 |
| Power / energy | none built in (IEC 104 / DNP3 / HART-IP same reason); plugin only | 0 |
| Semiconductor | none built in (SECS/GEM framing was wrong); plugin only | 0 |
| General / other | HTTP REST, OPC DA (Windows only), SNMP | 3 |

> **24 collectable drivers** in total (21 built-in + 3 bundled plugins, v3.29.60). Empty categories stay visible in the UI and accept imported plugin drivers — we do not pad the list with stubs that look supported but read nothing.

What the driver management page does:

- **One inventory** — driver / category / source / provider / size / installed at / status / actions, filterable by keyword, source and category;
- **Upload assigns the category** — uploading a `.dll` or `.zip` (≤100 MB) requires choosing the category first, so the driver lands exactly where it belongs;
- **Re-categorise in place** — a plugin driver's category can be switched right in the list;
- **Built-in drivers can be disabled / restored, plugin drivers deleted** — built-in drivers ship with the program (their code cannot be deleted) and can be disabled and restored; uploaded plugins can be removed together with their folder;
- **Added by AI** — for a protocol the platform lacks, ask the AI to search online, explain the source and licence, and install into the chosen category once you agree (marked "Added by AI"; source URL and timestamp are recorded server-side, not self-reported by the AI).

### Which edition should you choose?

| Your scenario | Recommended edition |
|----------|----------|
| Single plant, single machine, deep desktop use, semantic layer + dashboards | **Community Edition** — open source in this repository; the client is downloadable from Releases, and a formal license is issued by machine ID |
| Multi-user online collaboration, plant-wide governance, AI multi-agent, Xinchuang environments | **WEB Enterprise Edition** — [download the trial package](https://github.com/18354356258/neoindustrial-releases) (30-day trial), or apply to the author (licensed by device/machine count) |

### How to get it (important)

- **Community Edition (this repository)**: prebuilt client is available for direct download — [GitHub Releases](https://github.com/18354356258/NeoIndustrial/releases) | [Gitee Releases](https://gitee.com/JEDI_MASTER/neoIndustrial/releases)
  Unzip and run (Windows 7 SP1+ with .NET Framework 4.8, no installer needed). Source is AGPLv3 — clone and build it yourself if you prefer. For a formal license, send us your machine code.
- **WEB Enterprise Edition**: download the **trial package** first — [GitHub · neoindustrial-releases](https://github.com/18354356258/neoindustrial-releases) | [Gitee · neoindustrial-releases](https://gitee.com/JEDI_MASTER/neoindustrial-releases). Unactivated is a **30-day trial** (up to 2 devices, 2 users); activation is required after it expires. A commercial license is applied for directly from the author, priced by device/machine count.
- **In-app shortcut**: in the desktop client, **Help → Contact Me** opens both repositories and lets you copy the licensing e-mail; the login screen also carries a “Contact Me · Get Enterprise Edition” link.

<img src="picture/联系我.png" width="70%" alt="Contact Me (repositories + licensing)">

**To apply for a WEB Enterprise Edition license, please state the following five items in your email or call:**

1. **Use case** — which industry, which production line, and what problem you want to solve;
2. **Applicant** — a company or an individual;
3. **Intended purpose** — in-house production / project delivery / teaching & research / secondary development…;
4. **License period** — the expected term and go-live date;
5. **Number of devices** — how many devices or machines you need to manage.

📮 Email: `751326339@qq.com`　📞 Phone: `18354356258` / `18854344113` (Zhang Chenglong, WeChat available)

---

## 📁 Repository Layout

```
NeoIndustrial/
├── IndustrialDataCollector.sln      # the solution
├── setup.bat                        # one-click environment prep (clean + unblock + nuget restore)
├── LICENSE                          # GNU AGPLv3
├── docs/                            # user manuals (EN/CN) and release notes
├── picture/                         # screenshots used by this README
└── IndustrialDataCollector/         # the application source
    ├── Controls/                    # shared UI controls
    ├── Drivers/                     # 39 protocol drivers + IDriver interface + DriverManager
    ├── Forms/                       # WinForms UI (34 forms: device, MQTT, database, semantic, MCP, dashboard …)
    ├── Models/                      # data models
    ├── Properties/                  # assembly info
    ├── Resources/                   # language packs and resources
    ├── Services/                    # collection engine, database adapters, MQTT publishing, MCP,
    │                                # REST API, semantic service, Fabric engine, templates, licensing …
    └── Utils/                       # helpers
```

**Third-party dependencies** are managed with NuGet via `packages.config` (31 packages), including MQTTnet, NModbus (+ NModbus.Serial), S7netplus, the official OPC Foundation UA stack, MySqlConnector (MIT), Npgsql, System.Data.SQLite, Newtonsoft.Json and log4net. Each keeps its own license.

---

## 📜 Version History

### v1.2.3 (current)

The open-source snapshot of the desktop client: complete source for all 39 drivers, the full service layer (collection, storage, MQTT, MCP, REST, semantic, Fabric, templates, licensing) and the entire UI.

### v1.0.2 | 2026-09-21 — Modbus address-zone fix

- **Zone-prefixed addressing**: variable addresses now accept `0/1/3/4xxxx` zone prefixes (1-based) — `0xxxx` coils, `1xxxx` discrete inputs, `3xxxx` input registers, `4xxxx` holding registers; plain numbers keep the legacy 0-based holding-register behavior;
- **Read-failure visibility**: read errors now show `ERR` in the live view and are logged (previously silently reported as 0) — applies to both Modbus TCP and RTU;
- **Verified**: 20/20 automated tests against a local Modbus TCP slave simulator (9 parsing + 11 read cases).

### v1.0.0 | 2026-07-16 — first release

- 39 industrial protocol drivers across PLC, CNC, power, building automation and IoT;
- MQTT two-tier topic publishing;
- MCP AI tools + REST API;
- CSV bulk import/export; bilingual Chinese/English UI; simulator driver;
- SQLite / MySQL / SQL Server / PostgreSQL parallel writes.

Later releases added the TDengine / Oracle / ODBC targets, the semantic layer, the Fabric engine, templates & cloning, tunnels and more. The full (Chinese) release notes live at `docs/工业数采平台_版本记录.md`.

---

## ❓ FAQ

**Q1: The device shows offline but it is actually online?**
Check connectivity first (ping / telnet to the device port), open the port in the firewall (Modbus 502, S7 102, …), verify station number / baud rate against the device, and for cross-segment devices confirm a tunnel is selected. Then check `Logs/` for the actual error.

**Q2: Data is not written to the database?**
Click **Test Connection** in the database config; make sure that database's **enable switch** is ticked; the database user needs CREATE TABLE / INSERT rights; check the device is included in that database's device list (empty = all devices). While the link is down, rows accumulate in the offline cache and replay on recovery.

**Q3: Data older than 7 days disappears — I want permanent retention?**
Retention days defaults to 7 with cleanup every 6 hours. **Set it to 0 for permanent retention.** For TDengine, manage retention with the database-side `KEEP` parameter instead and set the platform retention to 0.

**Q4: Will an MQTT outage lose data?**
No. MQTT and database writes maintain independent offline caches replayed every 10 seconds — no data loss no matter how long the outage.

**Q5: The AI assistant cannot connect?**
Make sure the MCP service is enabled, use the effective port from the log (default 5101, auto-increments when busy), match the token, and use the Streamable HTTP transport. If the port shows "access denied", run as administrator or authorize once: `netsh http add urlacl url=http://+:5101/ user=Everyone` (REST uses 5000).

**Q6: I broke the configuration — how do I roll back?**
Tools → Config History → pick a version → roll back; or press **Ctrl+Z** outside text fields. Auto-recovery from backups is the last safety net.

**Q7: Deploying 10 identical devices one by one is slow?**
Configure one → right-click **Clone Device** → change the new device's IP and register addresses → apply → start. Use **config templates** for different device models.

**Q8: Which column identifies a variable in `industrial_data`?**
`tag_zh` — the Chinese tag path (e.g. `Workshop1/Extruder/Extruder-28/BarrelTemp`); `device` and `variable` carry the plain names; on TDengine the mapped names are `tag_id / val / ts`.

**Q9: Can the dashboard and the collection page be open at the same time?**
Yes — they coexist. Closing the dashboard returns to the collection page without exiting the process.

**Q10: Forgot the admin password?**
The account store is `auth.db` in the config directory. Contact technical support for a reset — do not delete `auth.db`, other settings depend on it.

**Q11: Anything to watch out for when migrating machines?**
Back up the whole config directory (especially `devices.json`, `groups.json`, `mqtt.json`, `dbConfig.json`, `semantic_v2.db`, `license.dat`). The license is bound to the MAC address — arrange re-activation before changing hardware.

---

## 🤝 Contributing

One person can go fast, but a group of people can go far.

This project was written by one person — it is definitely not perfect, it definitely has bugs, and there are definitely industrial protocols out there you've seen and the author has never heard of. **And that's fine.** The point of open source was never "hand over a flawless finished product" — it's "put something useful here so the people who need it can use it, improve it, and make it better together".

- 🐛 **Report bugs** → [GitHub Issues](https://github.com/18354356258/NeoIndustrial/issues) — attach today's log from `Logs/`, `crash.log` if any, the driver type and a sanitized screenshot of the connection parameters;
- 💻 **Contribute code** → Fork → branch → PR (make sure it builds);
- 🔌 **Request a driver** → open an issue with the tag `driver-request` — describe the device, the protocol and where its documentation lives;
- 📖 **Improve docs** → the manuals in `docs/` and this README all accept PRs;
- 💬 **Just want to chat** → open an issue anytime, no bug required.

If this project helped you connect a PLC and solve a real problem, **give it a Star ⭐** — it costs nothing and it keeps the project alive.

---

## 📄 License

The source code in this repository is released under the [GNU Affero General Public License v3.0 (AGPLv3)](LICENSE), Copyright 2026 Zhang Chenglong. You are free to use, modify and redistribute it, but **derivative works must also be licensed under AGPLv3**; if you run a modified version as a network service, you must offer the corresponding source code to its users. Copyright and license notices must be preserved.

**Software activation:** the application includes an activation module — a license key bound to the machine's MAC address, activated online or offline, verified at every start. To obtain a license key for a deployed instance, contact the author:

> 📮 Email: `751326339@qq.com`　📞 Phone: `18354356258` / `18854344113` (Zhang Chenglong, WeChat available)

**Third-party components** (NuGet packages and protocol runtime libraries) remain under their own licenses; see the notice in the driver section regarding vendor-licensed protocols.

---

## Related work

- [AssetOpsBench (IBM)](https://github.com/IBM/AssetOpsBench) is an open benchmark for
  tool-using AI agents in industrial asset operations and maintenance
  ([paper](https://arxiv.org/abs/2506.03828)). NeoIndustrial works on the deployment side
  of the same question: what must hold before an agent's output is acted on in a real
  workshop.

## 👤 About the Author

**Zhang Chenglong** — art student turned full-stack developer, digital-twin system architect.

In the spring of 2026, while building the UI prototypes and driver logic for an aluminum-extrusion digital-twin system, one thing was missing: something that could actually connect to every device on the shop floor. PLCs, CNCs, sensors, meters, power cabinets, building controllers — they all speak different languages. The options out there were either absurdly expensive, too heavy for an industrial PC, or so old they had never heard of AI.

**So the brush went down and Visual Studio opened.** (Background: joined a steel plant right after graduation; 3 years in the aluminum-extrusion industry; 12 years in IT in total.) In under three months, one person built from scratch: 39 industrial protocol drivers, multi-database parallel writes, millisecond MQTT publishing, an MCP tool surface for AI agents, a REST API and a live dashboard — the set of nerve endings that brings a digital twin to life.

Why open source? Because getting a usable data-acquisition program onto your own industrial PC, for free, shouldn't require sky-high license fees, pirated installers, or two months wrestling with a patchwork of components that still can't talk to your devices. Industrial data acquisition is the bedrock of digital twins and smart manufacturing — and now it's here, source and all: download, build, connect your devices.

**This is not "yet another piece of industrial software". This is the data foundation of the digital-twin world — opened up.**

---

<div align="center">

**Industrial Data Collector — the data foundation of the digital twin**

© 2026 Zhang Chenglong · GNU AGPLv3

</div>

<h1 align="center">Scadora OPC UA Client</h1>

<p align="center">
  <b>Free OPC UA client for Windows 7–11</b><br>
  Browse any OPC UA server, watch and chart its tags, write values, read history, acknowledge alarms and get a shift report. No installation.
</p>

<p align="center">
  <a href="https://github.com/AnatoliiRavkov/scadora-opc-ua-client/releases/latest"><img src="https://img.shields.io/github/v/release/AnatoliiRavkov/scadora-opc-ua-client?label=version" alt="Latest version"></a>
  <a href="https://github.com/AnatoliiRavkov/scadora-opc-ua-client/releases"><img src="https://img.shields.io/github/downloads/AnatoliiRavkov/scadora-opc-ua-client/total?label=downloads" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/platform-Windows%207%E2%80%9311-0e7490" alt="Platform">
  <img src="https://img.shields.io/badge/price-free-3C9A5F" alt="Free">
</p>

<p align="center">
  <a href="https://scadora.app/tools/opc-ua-client/"><b>Website</b></a> ·
  <a href="https://github.com/AnatoliiRavkov/scadora-opc-ua-client/releases/latest"><b>Download</b></a> ·
  <a href="#на-русском"><b>На русском</b></a>
</p>

![Scadora OPC UA Client](docs/scadora-opc-ua-client.png)

This repository hosts **downloads and release notes only**. Scadora OPC UA Client is free to use, including commercially.

## Download

Get `scadora-opc-ua-client-<version>-x86.zip` from **[Releases](https://github.com/AnatoliiRavkov/scadora-opc-ua-client/releases/latest)**, unpack it to any folder and run `ScadoraUaClient.exe`: there is nothing to install. It is a 32-bit program that runs on 32- and 64-bit Windows 7 SP1, 8.1, 10 and 11 with .NET Framework 4.8 (built into Windows 10 and 11). Every release lists the SHA-256 checksum; the archive includes THIRD-PARTY-NOTICES.txt. The file is not code-signed yet, so Windows SmartScreen may warn you: compare the checksum, then choose *More info → Run anyway*.

## What it does

- Several servers at once, a node tree with search by name and NodeId, OPC UA discovery (server, LDS, LDS-ME)
- SignAndEncrypt connections with a certificate fingerprint check, user name and password or Anonymous
- Monitor sheets with values, quality and source time; drag tags from the tree, copy them between sheets, paste NodeIds from a text list
- Per-tag sampling interval, deadband and a warning when a tag has not been updated for a set time
- Writing scalar values and single array elements; viewing and writing structures described by the server
- Group writing of 2 to 64 scalar tags of one server with a check of the current values before sending
- A process diagram with indicators, dial gauges, pumps, valves and tanks, saved to a file; an ON button and a toggle for boolean tags with a confirmation; separate live trend windows; color thresholds
- Trend for up to eight tags with zoom, A/B cursors, a common or separate Y scale, saving to PNG
- Events and alarms journal with filters by server, severity and text; acknowledgement with a comment; CSV export
- Recording of events and acknowledgements to SQLite, and a shift report: how many times each alarm occurred, how long it lasted, how soon it was acknowledged
- Raw tag history from the server (Historical Access) on a trend and in a table
- Calling object methods with simple scalar arguments
- Background recording of all sheets to CSV or SQLite at an interval from 250 ms to one hour; SQLite recordings open right in the client
- Attributes, engineering unit and range of the selected tag; connection diagnostics with read latency; stored trust in server certificates per address
- Automatic reconnection and resubscription after a link loss. Writes are never repeated
- Movable panels, saved layout, projects without passwords; English and Russian interface

Not supported yet: processed history (averages, minimums, maximums) and methods with arrays or structures as arguments. Alarms and history need a server that provides them. Times in the journal, the archive and the shift report are in UTC.

## First connection

1. Choose **+ Server** and enter the address, or find the server with **Find UA**. For [Industrial OPC Bridge](https://github.com/AnatoliiRavkov/industrial-opc-bridge) on the same computer use `opc.tcp://127.0.0.1:4841/Modbus` and clear *SignAndEncrypt*.
2. For an encrypted connection compare the SHA-256 fingerprint of the server certificate with the server administrator. If the server must trust the client first, export its certificate in **About**.
3. Drag variables from the tree to the table. Double-click a row to write a value.

## Feedback

Found a bug or missing a feature? Open an **[issue](https://github.com/AnatoliiRavkov/scadora-opc-ua-client/issues)** with the version, the OPC UA server you connect to, what you did and what happened.

## All Scadora repositories

| | What it is |
| --- | --- |
| **[Scadora](https://github.com/AnatoliiRavkov/scadora-releases)** | Free SCADA and HMI for Windows: screen editor, PLC drivers, alarms, trends, web HMI |
| **[Modbus Tools](https://github.com/AnatoliiRavkov/modbus-tools)** | Modbus master: poll and write devices over TCP, RTU and ASCII |
| **[Modbus Simulator](https://github.com/AnatoliiRavkov/modbus-simulator)** | Modbus slave simulator: test a SCADA or a master without hardware |
| **[Industrial OPC Bridge](https://github.com/AnatoliiRavkov/industrial-opc-bridge)** | OPC UA server for Modbus, Siemens S7, Omron, Mitsubishi, IEC 104, M-Bus and DLMS devices |
| **[Scadora OPC UA Client](https://github.com/AnatoliiRavkov/scadora-opc-ua-client)** (this one) | OPC UA client: browse, monitor, chart and write tags of any OPC UA server |
| **[Scadora BACnet Explorer](https://github.com/AnatoliiRavkov/scadora-bacnet-explorer)** | BACnet/IP explorer: find controllers, read objects, check command priorities and schedules |
| **[Scadora Meter Tools](https://github.com/AnatoliiRavkov/scadora-meter-tools)** | Meter reader for M-Bus and DLMS/COSEM, Wireless M-Bus telegram decoder |
| **[Scadora Alarm Notifier](https://github.com/AnatoliiRavkov/scadora-alarm-notifier)** | Alarm messages from Modbus TCP and OPC UA tags to Telegram, e-mail and webhooks |
| **[Scadora Protocol Gateway](https://github.com/AnatoliiRavkov/scadora-protocol-gateway)** | Modbus TCP/RTU gateway: serve Siemens S7, OPC UA and RTU data to Modbus clients |
| **[Scadora Modbus TCP Analyzer](https://github.com/AnatoliiRavkov/scadora-modbus-tcp-analyzer)** | Modbus TCP capture analyzer: requests, replies, latency, timeouts and a register map from PCAP files |
| **[Scadora S7 Tools](https://github.com/AnatoliiRavkov/scadora-s7-tools)** | Siemens S7 watch table: read, chart and write tags without TIA Portal |
| **[Scadora Serial Terminal](https://github.com/AnatoliiRavkov/scadora-serial-terminal)** | COM port terminal with HEX, ASCII and Modbus RTU decoding |
| **[Scadora Data Logger](https://github.com/AnatoliiRavkov/scadora-data-logger)** | Modbus TCP, OPC UA and Siemens S7 logger to SQLite and PostgreSQL |
| **[Scadora Suite](https://github.com/AnatoliiRavkov/scadora-suite)** | All twelve tools in one archive, started from one window |

All tools: **[scadora.app/tools](https://scadora.app/tools/)**.

---

## На русском

**Scadora OPC UA Client** — бесплатный клиент OPC UA для Windows 7–11: дерево узлов, таблицы тегов, график с курсорами, запись значений и массивов, история с сервера, квитирование аварий и сводка смены, вызов методов, архив в CSV и SQLite, переподключение после обрыва. Установка не нужна. Здесь лежат только файлы для скачивания и описания версий.

- **Скачать:** [последняя версия](https://github.com/AnatoliiRavkov/scadora-opc-ua-client/releases/latest), страница на сайте — [scadora.app/ru/tools/opc-ua-client/](https://scadora.app/ru/tools/opc-ua-client/).
- **Ошибки и пожелания:** [Issues](https://github.com/AnatoliiRavkov/scadora-opc-ua-client/issues), можно на русском.
- **Другие программы:** [Scadora](https://github.com/AnatoliiRavkov/scadora-releases) (SCADA и HMI), [Modbus Tools](https://github.com/AnatoliiRavkov/modbus-tools), [Modbus Simulator](https://github.com/AnatoliiRavkov/modbus-simulator), [Industrial OPC Bridge](https://github.com/AnatoliiRavkov/industrial-opc-bridge), [все инструменты](https://scadora.app/ru/tools/).

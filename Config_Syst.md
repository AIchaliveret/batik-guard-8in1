### GENIOS Guardian - CONFIG SYST - The Best
Observer: https://github.com/asuveleikha-ai/praktek.aplikasi_autonomouse-batik
Object: https://github.com/AIchaliveret/batik-guard-8in1
Code version: config_syst.py (in observer repo)
This file is the English documentation version for international judges.
MCP Standard: https://modelcontextprotocol.io/llms.txt - Official MCP Documentation

One config for everything: GPU, Sensors, WiFi, Safety, MCP.
If this config changes, the whole system follows it.

0. MCP - Official Standard - USB-C for AI
MCP (Model Context Protocol) is an open-source standard for connecting AI applications to external systems.

Think of MCP like a USB-C port for AI applications. Just as USB-C provides a standardized way to connect electronic devices, MCP provides a standardized way to connect AI applications to external systems.

GENIOS Guardian uses the official MCP standard. We do not create our own protocol. We use MCP to connect the Neural Index to a real factory.

Official examples in MCP docs:

Agents can access Google Calendar and Notion
Claude Code can generate a web app using a Figma design
Enterprise chatbots can connect to multiple databases
AI models can create 3D designs on Blender and print them
Our example in GENIOS Guardian:

Agent can access Ketel, Glassmeter, Turbine sensors
Neural Index can generate a factory schedule from sensor data
AI can open cold water valve, start pump, sound buzzer - directly to a real factory
Build once, integrate everywhere: MCP is supported by Claude, ChatGPT, VS Code, Cursor, and many others. Our GENIOS MCP Server follows the same pattern, so any MCP Client can call our tools.

Mapping - Official MCP Terms to GENIOS Guardian:

Official MCP Term	GENIOS Guardian	Description
Host / AI Application	Neural Index	Browser page showing Eyes, Brain, Hands, Mouth
MCP Client	JS fetch in Neural Index	Calls tools/list first, then tools/call
MCP Server	GENIOS MCP Server	1 server for 1 factory, holds all safety rules
Tools (executable)	Hands	baca_sensor, buka_kran, tutup_kran, set_pwm, set_jadwal, pindah_listrik, buzzer, voice_warning
Resources (read-only)	Eyes	ketel/status, glassmeter/volume, turbin/rpm, listrik/dc-pln, log/terakhir
Prompts (workflow)	Brain	cek_keselamatan - If temperature rises, what should Brain do?
Data Sources	8x ESP32S3 Sensors	Ketel, Kran, Glassmeter, Turbin, DC, PLN, Pompa+IPAL, Pusat
Architecture:

Neural Index (Host) -> MCP Client -> GENIOS MCP Server -> WiFi -> ESP32S3 8in1
Discovery - Same as USB-C, plug once, works everywhere:
Client always calls server/discover and tools/list first to check server version + capabilities, then calls tools/call. No hard-coded guessing.

1. GPU - Meta AI Inference (Eyes)
GPU is used for: Infrared detection, Glassmeter reading, Camera reading, Danger prediction.
If no GPU exists, system auto-falls back to CPU. System still works, only slower.

Enabled: True
Provider: AMD / NVIDIA / Intel - auto detect
Mode: auto (auto | gpu | cpu)
Model: meta-ai-vision-sensor
Scan every: 2 seconds
Min Confidence: 0.85 - Below 0.85, Brain asks for re-scan, never decides blindly.
Cameras (8):
KAMERA_1_Ketel_Depan
KAMERA_2_Turbin_Kiri
KAMERA_3_Turbin_Kanan
KAMERA_4_Pipa_Atas
KAMERA_5_Pipa_Bawah_Jambangan
KAMERA_6_Ruang_Kerja
KAMERA_7_Pintu
KAMERA_8_Gudang
CCTV Auto-Scan: 10 seconds per camera
2. Full Sensor Detection - 8in1
All sensors are read every 2 seconds, sent via WiFi to MCP Server.

No	Tool	Node	IP	Normal	Warning	Emergency
1	Ketel Uap 2x250L	ESP32-KETEL	192.168.1.11	150-185C, 1.5-2.5 bar	Kuning 1: 190C, Kuning 2: 205C	Merah: 220C / 3.0 bar = STOP TOTAL
2	Pipa + Stop Kran	ESP32-KRAN	192.168.1.12	Hybrid	-	-
3	Glassmeter Isometrik	ESP32-GLASS	192.168.1.13	3/5 - 4/5 (150-200L)	2/5 or 5/5	-
4	Turbin Turbo	ESP32-TURBIN	192.168.1.14	2500-3000 RPM, PWM 72%	-	-
5	Alternator + DC	ESP32-DC	192.168.1.15	2400-3000W	-	-
6	PLN	ESP32-PLN	192.168.1.16	220V	-	Fallback to DC
7	Pompa + IPAL	ESP32-POMPA	192.168.1.17	Buangan max 40C	-	-
8	ESP32S3 Pusat	ESP32-PUSAT	192.168.1.18	WiFi ON	-	Fail-Safe 10 sec
Glassmeter: Max 250L. Read via Infrared + Meta AI Vision.
Pump + IPAL Flow: Ketel > Jambangan Pendingin > IPAL > IPAL Utama > Clean Disposal. If water is still hot (>40C), hold in Jambangan first. Never dump hot water directly.
Cooling Pump: Never dies. If PLN drops, auto-switch to DC for cooling pump + emergency light.

3. Eyes - Brain - Hands - Mouth - Main Rules
HIJAU - Safe: Schedule continues. Beep 1x soft. Log: Safe.
KUNING 1 - Light Warning: Brain: Lower heater PWM. Hands: Open cold water valve 25%. Mouth: Voice "Attention, temperature rising".
KUNING 2 - Medium Warning: Brain: Open valve 50%. Hands: Increase pump. Mouth: Loud Voice + HP Notification.
KUNING 3 - Ignored: If Kuning 2 for 3 minutes without "Saya Cek" button, Brain takes over. Voice loud: "Warning ignored".
MERAH - Emergency: STOP OTOMATIS TOTAL: Heater OFF, Turbine STOP, Main Valve OPEN, Cold water keeps flowing to Jambangan > IPAL. Tank and pipe are NOT damaged because steam is not locked inside.
Golden Rule: If Merah, never lock steam inside. Open valve, flow cold water, dump to Jambangan > IPAL. Cold in, hot out, tank safe.

If WiFi Drops: Each ESP32 has Local Fail-Safe. If no command from Neural Index for 10 seconds, ESP32 enters SAFE mode itself: Heater OFF, Cold water valve OPEN, Local buzzer ON. When WiFi returns, ESP32 sends log "WiFi down 10:05-10:07, safe mode active".

4. MCP Server - GENIOS MCP Server (1 Server for 1 Factory)
Name: genios-guardian-mcp
Version: 1.0.0
Transport: Streamable HTTP (for remote / factory to owner HP)
Local Transport: STDIO (for laptop demo)
Discovery: server/discover - Client always checks server version + capabilities first.
Tools (executable):
baca_sensor, buka_kran, tutup_kran, set_pwm, set_jadwal, pindah_listrik, buzzer, voice_warning

Resources (read-only):
ketel/status, glassmeter/volume, turbin/rpm, listrik/dc-pln, log/terakhir

Prompts:
cek_keselamatan - If temperature rises, what should Brain do?

This is the same pattern as Wellknown MCP: 1 MCP Server provides many tools, Host only calls tools/list then tools/call. Difference: our tools control a factory, not web search.

5. Intelligent Market Room - 2 Selling Options
Premium - Not cheap: Observation + Podcast Intelligent Market + Full Autonomous Connected. Initial price for assembling everything.
Cheap - For market traders: Observation + Podcast Intelligent Market only. Subscription adjusted to be cheap.
Connection Choice: Connected or Not Connected. Same room, same system. Only difference is whether hardware is connected or not.
Principle: We do not sell tools only. We sell the feeling of being controlled and safe.
Team: GENIOS Guardian - Tuan Cin, Nishanth Ponugoti, Tony Wijaya
Event: AGENT STACK 48
Observer (Brain): https://github.com/asuveleikha-ai/praktek.aplikasi_autonomouse-batik
Object (Body): https://github.com/AIchaliveret/batik-guard-8in1
WiFi Details: See wifi-config.md in object repo
Code Config: See config_syst.py in observer repo
MCP Official Docs: https://modelcontextprotocol.io/llms.txt


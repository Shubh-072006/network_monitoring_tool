📋 Project Overview
This Network Monitoring Tool is a Python GUI app for local network analysis. It lets you track bandwidth usage, discover connected devices, visualize topology, receive real-time alerts, and (optionally) sniff packets to classify TCP/UDP traffic.

🛠️ Technologies Used
Python: main language

Tkinter: GUI framework

psutil: system/network monitoring

Scapy: raw packet sniffing, ARP device discovery

NetworkX, Matplotlib: topology visualization

Threading: real-time background monitoring

Logging: persistent logs and alerts

🚀 Installation Steps
1. Prerequisites

Python 3.7+

Administrator rights for full scanning

2. Setup
Open Windows Terminal and run:

powershell
mkdir network_monitoring_tool
cd network_monitoring_tool
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
3. Install Npcap

Download and install Npcap (check "WinPcap mode" option).

Restart your PC.

🏁 Running the Application
Open Windows Terminal as Administrator

Navigate to your project folder:

powershell
cd C:\Users\<YourName>\Desktop\network_monitoring_tool
.\venv\Scripts\Activate.ps1
python network_monitor_main.py
🎮 How to Use
Dashboard Tab: See quick stats (devices, bandwidth, alerts).

Bandwidth Monitor: View live upload/download speeds and total usage.

Device Scanner: Scan your subnet for connected devices by IP/MAC.

Network Topology: Visualize your network graphically.

Logs & Alerts: View activity logs, configure alerts (e.g. bandwidth limit).

Packet Sniffer Tab (if added): Display captured TCP and UDP packet counts, log their details.

🔧 Configuration
Edit device_scanner.py's get_local_network() to change scan subnet if needed.

Adjust update intervals in network_monitor_main.py (self.root.after(...)).

Change alert thresholds in the Logs tab.

📑 Features
Real-time bandwidth measurement.

Live device discovery (ARP scan).

Visual network mapping.

Alert system for threshold exceedance and new connections.

Persistent log file (network_monitor.log).

(Optional) Packet sniffer logs packet type, src/dst addresses and ports (packet_log.txt).

🗒️ Troubleshooting
Run as Administrator for network scans.

If Scapy warns about WinPcap, install Npcap and restart.

Check Windows firewall settings.

Review logs in network_monitor.log and packet_log.txt for event details.

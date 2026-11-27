### Daniel Torrico Alvarez | SecurityX 🛡️
**SOC Analyst L1 | Wazuh SIEM | Blue Team**

🔍 Home SOC Lab con segmentación real FortiGate
- **Atacante:** Kali 192.168.10.10/24
- **Víctima:** Windows 192.168.20.30:3389 (RDP)
- **SIEM:** Wazuh 192.168.20.20

🧪 **LAB-01 Completado:** RDP Brute Force T1110.001
Detección: Wazuh Rule 60122 + Custom 100200 (8 fails / 2 min)
Triage L1: True Positive, bloqueo IP, hardening RDP

👉 Ver mi lab: [cartera de analista de SOC](https://github.com/dttorrico-securityX/cartera-de-analista-de-SOC)

🧰 **Stack:** Wazuh | FortiGate | Kali | Hydra | Windows Event 4625 | MITRE ATT&CK

![Topología](https://github.com/dttorrico-securityX/cartera-de-analista-de-SOC/blob/main/lab-01-rdp-brute-force/topologia-pro.jpg)

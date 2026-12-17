<p align="center">
  <img src="./banner.png" alt="Banner Yair Rosas" width="100%" />
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=00FFA3&center=true&vCenter=true&width=700&lines=Yair+Rosas;Aspiring+SOC+Analyst+L1+%7C+Blue+Team;Wazuh+%C2%B7+Splunk+%C2%B7+Sysmon+%C2%B7+MITRE+ATT%26CK;Detection+Engineering+%26+Incident+Response" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="#soc-lab"><b>🔬 SOC Lab</b></a> &nbsp;·&nbsp;
  <a href="#proyectos"><b>🧪 Proyectos</b></a> &nbsp;·&nbsp;
  <a href="#stack"><b>🛡️ Stack</b></a> &nbsp;·&nbsp;
  <a href="#certificaciones"><b>📜 Certificaciones</b></a> &nbsp;·&nbsp;
  <a href="#contacto"><b>📫 Contacto</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Detection_Rules-9-00FFA3?style=for-the-badge&labelColor=0D1117" />
  <img src="https://img.shields.io/badge/MITRE_ATT%26CK-7_techniques-E60026?style=for-the-badge&labelColor=0D1117" />
  <img src="https://img.shields.io/badge/HTB_Academy-Top_5%25-9FEF00?style=for-the-badge&labelColor=0D1117" />
  <img src="https://img.shields.io/badge/UNRC-9.67%2F10-0077B5?style=for-the-badge&labelColor=0D1117" />
</p>

> [!TIP]
> **Abierto a oportunidades** como Analista SOC N1 / Ciberseguridad Jr. · Ciudad de México 🇲🇽 · Remoto o híbrido

---

## 🖥️ whoami

```bash
┌──(secroses㉿github)-[~/]
└─$ whoami --status

  🎓  Lic. Tecnologías de la Información y Comunicación — UNRC (4.º semestre)
  🛡️   SOC Operations | Blue Team | SIEM & Log Analysis
  🔬  SOC Detection Lab: 9 reglas personalizadas · 7 técnicas MITRE ATT&CK
  🏅  Google Cybersecurity Professional · HTB Junior Cybersecurity Analyst
  🤝  Buscando mi primera oportunidad como Analista SOC N1
```

---

<a name="soc-lab"></a>
## 🔬 Proyecto destacado: SOC Detection Lab

> **Laboratorio aislado de 3 máquinas virtuales para generar, recopilar y analizar eventos de seguridad, y escribir detecciones propias alineadas a MITRE ATT&CK.**

<p align="center">
  <a href="https://github.com/secroses/soc-detection-lab">
    <img src="https://img.shields.io/badge/Ver_repositorio-soc--detection--lab-00FFA3?style=for-the-badge&logo=github&logoColor=black" />
  </a>
  <img src="https://img.shields.io/github/last-commit/secroses/soc-detection-lab?style=for-the-badge&labelColor=0D1117&color=00FFA3" />
</p>

| | |
|---|---|
| **🧱 Arquitectura** | 3 VMs en VirtualBox: Windows 10, Ubuntu Server y Kali Linux (atacante) |
| **📡 Telemetría** | Wazuh · Sysmon · Auditd |
| **🔎 Detecciones** | 9 reglas personalizadas validadas con actividad simulada desde Kali |
| **⚡ Respuesta** | Active Response que bloquea temporalmente la IP atacante ante fuerza bruta por RDP |
| **📝 Documentación** | Abuso de Certutil y BITSAdmin: línea de tiempo, IoCs y remediación |

```mermaid
flowchart LR
    K["🐉 Kali Linux<br/>atacante"] -->|actividad simulada| W["🪟 Windows 10<br/>Sysmon"]
    K -->|actividad simulada| U["🐧 Ubuntu Server<br/>Auditd"]
    W -->|logs| WZ["🔎 Wazuh<br/>reglas personalizadas"]
    U -->|logs| WZ
    WZ -->|alerta| AR["⚡ Active Response<br/>bloqueo de IP"]
```

<details>
<summary><b>🗺️ Ver técnicas MITRE ATT&CK cubiertas (7)</b></summary>

<br>

| ID | Técnica |
|---|---|
| T1110 | Brute Force |
| T1059.001 | Command and Scripting Interpreter: PowerShell |
| T1105 | Ingress Tool Transfer |
| T1053.005 | Scheduled Task |
| T1070.001 | Clear Windows Event Logs |
| T1003.001 | OS Credential Dumping: LSASS Memory |
| T1197 | BITS Jobs |

</details>

<!-- 💡 Añade una captura de tus alertas en Wazuh (lo que más impacto visual tiene):
<p align="center"><img src="./assets/soclab-alertas.png" width="85%" /></p> -->

---

<a name="proyectos"></a>
## 🧪 Otros proyectos y prácticas

| Proyecto | Qué hice | Herramientas |
|---|---|---|
| 🏢 **MegaCorp SOC** | Investigué compromiso de cuenta con escalada de privilegios (T1078) y exfiltración vía servicio web (T1567); correlacioné eventos y practiqué respuesta con SOAR. | Graylog · MISP · Cortex SOAR · Active Directory |
| ☁️ **Cymbal Retail** | Analicé una fuga de datos simulada en Google Cloud; aislé y restauré VMs y endurecí buckets. | Security Command Center · IAM · VPC Firewall · IAP |
| 🐍 **MagicSniffer v0.1** | CLI que compara *magic bytes* con la extensión declarada para detectar suplantación de archivos. | Python · Pytest |
| 🦠 **HTB Sherlock: FortySeven-2** | Análisis de malware en VM aislada con writeup documentado. | PE Studio · exiftool · strings · monodis · objdump |

<p align="center">
  <a href="https://github.com/secroses/Cybersecurity-Portfolio"><img src="https://img.shields.io/badge/🛡️_Cybersecurity_Portfolio-0D1117?style=for-the-badge&labelColor=0D1117&color=00FFA3" /></a>
  <a href="https://github.com/secroses/google-cloud-portfolio"><img src="https://img.shields.io/badge/☁️_Google_Cloud_Portfolio-0D1117?style=for-the-badge&labelColor=0D1117&color=4285F4" /></a>
</p>

---

<a name="stack"></a>
## 🛡️ Stack técnico

**🔎 SIEM, telemetría y análisis**

![Wazuh](https://img.shields.io/badge/Wazuh-3F88C5?style=flat-square)
![Splunk](https://img.shields.io/badge/Splunk_SPL-000000?style=flat-square&logo=splunk&logoColor=white)
![Graylog](https://img.shields.io/badge/Graylog-FF3633?style=flat-square)
![Sysmon](https://img.shields.io/badge/Sysmon-0078D4?style=flat-square)
![Auditd](https://img.shields.io/badge/Auditd-FCC624?style=flat-square&logo=linux&logoColor=black)
![MISP](https://img.shields.io/badge/MISP-1B3A57?style=flat-square)
![Cortex SOAR](https://img.shields.io/badge/Cortex_SOAR-FA582D?style=flat-square)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-E60026?style=flat-square)

**🖥️ Sistemas y redes**

![Windows](https://img.shields.io/badge/Windows_10%2F11-0078D4?style=flat-square&logo=windows&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_Server-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-0078D4?style=flat-square)
![Nmap](https://img.shields.io/badge/Nmap-004088?style=flat-square)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=flat-square&logo=virtualbox&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**☁️ Cloud y desarrollo**

![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

<!-- 📊 ACTIVA ESTA SECCIÓN después de ejecutar una vez el workflow stats.yml
     (así evitas una imagen rota en tu perfil). Quita las marcas de comentario:

<a name="actividad"></a>
## 📊 Actividad

<p align="center">
  <img src="./profile/stats.svg" alt="GitHub stats" />
</p>

---
-->

<a name="certificaciones"></a>
## 📜 Certificaciones

| Certificación | Emisor | Fecha |
|---|---|---|
| 🏅 **Junior Cybersecurity Analyst Job Role Path** (20 módulos · Top 5 %) | Hack The Box Academy | Dic 2026 |
| 🤖 IA y Ciberseguridad para el Empleo | Santander Open Academy · Fundación Universia · The Bridge | Oct–Dic 2026 |
| 🛡️ MenCISO Gen 1 (respuesta a incidentes, ransomware, gobernanza) | The Devil's Hacker Academy | Sep 2026 |
| 🏅 **Google Cybersecurity Professional Certificate** | Google / Coursera | May 2026 |
| 🔍 Splunk Search Expert Specialized Program (101–103) | Splunk / Coursera | May 2026 |
| 🟢 Google Cloud Cybersecurity Certificate | Google Cloud | Abr 2026 |

<details>
<summary><b>Ver formación anterior</b></summary>

<br>

- Google IT Support Professional Certificate — Google / Coursera (Dic 2025)
- Google Cloud Computing Foundations — Google Cloud (Oct 2025)
- Introduction to Cybersecurity — Cisco Networking Academy (Jul 2025)

</details>

---

## 🎓 Formación y 🌱 aprendiendo ahora

🏛️ **Universidad Nacional Rosario Castellanos** — Lic. en Tecnologías de la Información y Comunicación · 4.º semestre · Promedio 9.67/10 · Programa de Alto Rendimiento

🌱 Análisis de malware (más Sherlocks de HTB) · Inglés técnico (A2 en desarrollo)

---

<a name="contacto"></a>
## 📫 Contacto

<p align="center">
  <a href="https://www.linkedin.com/in/yair-rosas">
    <img src="https://img.shields.io/badge/LinkedIn-Conecta_conmigo-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:edgaryair0032@gmail.com">
    <img src="https://img.shields.io/badge/Email-Escríbeme-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
</p>

<p align="center">
  <i>"Security is a process, not a product." — Bruce Schneier</i>
</p>

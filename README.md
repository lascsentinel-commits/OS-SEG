# 🛡️ OS-SEG · Investigación de Sistemas Operativos de Ciberseguridad & Cloud

Repositorio dedicado exclusivamente a la evaluación técnica, laboratorio y documentación de sistemas operativos especializados en **Pentesting/Ofensiva, Blue Team/Forense, Cloud/Virtualización y Privacidad/Rescate** *(separado de `LASC-Sentinel-Infra-stt-tts-gpu-remota`)*.

## 📋 Plantilla de Evaluación
Usa [`os-research/_TEMPLATE.md`](./os-research/_TEMPLATE.md) para documentar cada sistema operativo probado (base, requerimientos de RAM/VRAM, instalación, herramientas destacadas y conclusiones).

---

## 🗂️ Lista de Sistemas Operativos en Estudio

## OS / Scripts a Investigar

### Hacking / Pentesting / Ofensiva
- [ ] Fedora Security Lab
- [ ] REMnux
- [ ] Santoku
- [ ] NodeZero
- [ ] Tsunami
- [ ] DracOS
- [ ] Cyborg Linux

### Seguridad Defensiva / Blue Team
- [ ] Security Onion
- [ ] SIFT Workstation
- [ ] SELKS
- [ ] PALADIN
- [ ] CAINE
- [ ] Kali Purple
- [ ] Deft Zero
- [ ] Buscador
- [ ] CSI Linux
- [ ] Tsurugi Linux
- [ ] Flare VM (Windows)

### Cloud / Virtualización
- [ ] OpenEuler
- [ ] Talos Linux
- [ ] FreeBSD

### Especializadas
- [ ] Tails
- [ ] Whonix
- [ ] Qubes OS
- [ ] Subgraph OS
- [ ] PureOS
- [ ] SystemRescue
- [ ] GParted Live
- [ ] Clonezilla
- [ ] Raspberry Pi OS
- [ ] OpenWrt
- [ ] PfSense

---

## 🛡️ Capa de Seguridad y Mantenimiento Automatizado

Este repositorio cuenta con auditoría continua en GitHub Actions (`.github/workflows/security-scan.yml`) usando **únicamente herramientas 100% gratuitas / open-source**:

- **Detección de secretos:** `gitleaks` CLI `v8.30.1` (licencia MIT, sin cuotas ni llaves comerciales).
- **Auditoría de dependencias (CVE):** `google/osv-scanner-action` `v2.7.1` (Apache-2.0) contra la base pública OSV.
- **Análisis estático:** `Bandit`, `Ruff` (reglas de seguridad) y `ShellCheck`, además de `.github/dependabot.yml`.

> **📌 Regla obligatoria de mantenimiento:** Cada vez que se agregue una funcionalidad, módulo o mejora de seguridad, se **debe actualizar también este `README.md`** en el mismo cambio o Pull Request.


---

## 🤝 Cómo Contribuir (Humanos e IA)

¡Las mejoras de la comunidad y las propuestas asistidas por **IA** (Claude, Antigravity, Cursor, Copilot, ChatGPT) son bienvenidas mediante **Fork + Pull Request**!

- Lee la guía paso a paso en [`CONTRIBUTING.md`](./CONTRIBUTING.md).
- Nadie modifica la rama principal directamente: envía tu PR desde un Fork y el Owner lo revisará tras pasar los escáneres gratuitos de seguridad.


---

## 📜 Términos de Uso
El uso de este repositorio está sujeto a [`TERMS_OF_USE.md`](./TERMS_OF_USE.md).

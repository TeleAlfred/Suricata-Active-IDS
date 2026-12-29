# Suricata Active IDS — Detección y Respuesta Automatizada en LAN

Sistema de Detección de Intrusiones (IDS) con respuesta activa construido sobre **Ubuntu Server**, **Suricata**, **Python**, **iptables** y alertas en tiempo real mediante **Telegram Bot API**.

## Objetivo
Implementar un sensor de seguridad de red en laboratorio doméstico (`192.168.101.0/24`) capaz de inspeccionar tráfico local, detectar escaneos y ataques de fuerza bruta con reglas personalizadas, aplicar bloqueos temporales automatizados en firewall y notificar incidentes al instante.

## Topología del laboratorio
* **Subred LAN:** `192.168.101.0/24`
* **Gateway / Router principal:** `192.168.101.1`
* **Sensor IDS (Ubuntu Server en VirtualBox - Adaptador Puente):** `192.168.101.210`
* **Host de administración y pruebas:** `192.168.101.75`

## Estructura del proyecto
* `config/` — Configuraciones de Suricata, lista blanca (`whitelist.json`) y servicio `systemd`.
* `rules/` — Reglas personalizadas de detección (`local.rules`).
* `scripts/` — Utilidades de red (Modo Gateway selectivo).
* `src/` — Módulos en Python para monitoreo de `eve.json`, bloqueo en `iptables` y notificaciones.
* `evidence/` — Logs de muestra y capturas de pruebas controladas.

## Estado de implementación (Fases)
- [x] **Fase 1:** Servidor Ubuntu base, IP estática y estructura inicial del repositorio.
- [ ] **Fase 2:** Instalación y configuración base de Suricata (`suricata.yaml`).
- [ ] **Fase 3:** Reglas personalizadas (`local.rules`) y pruebas de detección.
- [ ] **Fase 4:** Modo Gateway selectivo para inspección de tráfico LAN.
- [ ] **Fase 5:** Monitor en Python para lectura en tiempo real de `eve.json`.
- [ ] **Fase 6:** Bloqueo temporal automático en `iptables` con lista blanca.
- [ ] **Fase 7:** Alertas en tiempo real vía Telegram Bot API.
- [ ] **Fase 8:** Servicio `systemd`, prueba integral y documentación final.
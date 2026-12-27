---
tags:
  - career
  - cs
  - university
  - fri
created: 2026-12-27
---

# CS Career & FRI VS Strategy (2026–2031)

> **Core takeaway:** A CS diploma is not useless — the *default* path (basic CRUD/web dev with zero work experience) is dying. Survive by moving **down the stack** (hardware, OS, networks, security, infra) or **up the stack** (architecture, reliability, business integration), and locking in *študentsko delo* early.

---

## 1. Market Reality (2026–2031)

- **Oversupply at entry level (official first-choice applications):**
  - **UL FRI VS:** 252 apps / 165 seats (2025/26, cutoff 74.5 pts) · 231 apps / 165 seats (2026/27, cutoff 69.0 pts)
  - **UL FRI UNI:** 166 / 170 (no cutoff, 2025/26) · 178 / 170 (51.5 pts, 2026/27)
  - **UM FERI RIT VSŠ:** 136 apps / 80 seats (2025/26, cutoff 74 pts)
  - Even with ~40–50% Year 1 dropout, FRI alone graduates ~200+ BSc CS students/year into a 2.1M-person market.
- **Demand shift:** ZRSZ *Poklicni barometer* downgraded programmers from *shortage* → *equilibrium (ravnovesje)*. Seniors with AI tools cover the output of 2–3 devs from 2021, so companies cut junior hiring and prioritize seniors (5+ yrs).
- **5-year outlook (graduating ~2029–2030):** Average coding is no longer a guaranteed middle-class trade; value is concentrating in high-accountability systems, security, infrastructure, and physical-world engineering.
- **Slovenia starting pay (junior):** ~1,300–1,800 € net (~1,800–2,500 € gross). Real upside comes at 2+ years, switching to product/R&D hubs, commuting to Austria (e.g. Graz), or remote *s.p.* later.
- **VS vs. UNI:** Private sector barely distinguishes after 1–2 years of experience. FRI VS gives less math/theory overhead + mandatory final-year *praksa*, making it easier to work *študentsko delo* (the primary hiring pipeline).

---

## 2. ŠCC KER (*Poklicna Matura*) University Options & Alternatives

| Path | Entry from KER | Year 1 Difficulty | AI Resistance & Reality |
|---|---|---|---|
| **UL FRI VS / UM FERI RIT VS** | Direct | Medium | Safe **only** if targeting infra, security, embedded, or serious backend + *študentsko delo*. |
| **UL FE VS (*Aplikativna elektrotehnika*) / FERI Elektro VS** | Direct | Medium–Hard (math, physics, circuits) | **Best safety-net pivot.** Automation, PLC, power/grid, robotics, embedded. |
| **UL FS VS (*Strojništvo*)** | Direct | Hard (mechanics, statics, no KER base) | Strong in Slovenia (manufacturing, robotics, pharma). Lower junior pay unless R&D/Austria. |
| **UL FGG VS (*Operativno gradbeništvo*)** | Direct | Hard | Bulletproof demand + legal sign-off (*pooblaščeni inženir*). High stress, zero CS overlap. |
| **UNI tracks (FE / FS / FGG)** | +1 general matura exam (*5. predmet*, Math for FS/FGG; Math/Physics for FE) | Hard | Worth it mainly for R&D/academic path; VS is usually better ROI from KER. |
| **FFA (Pharmacy) / MF (Medicine)** | 1-year *maturitetni tečaj* (5 general matura exams) | Very Hard (chem/bio gap) | Maximum moat (Lek/Krka, pharmacies, aging demographics). Only if 100% committed. |
| **VSŠ (2 yrs) / Skilled Trades** | Direct | Low–Medium | Industrial electrician, PLC, HVAC/heat pumps, solar. Independent *s.p.* can hit 3,000–5,000+ € net. |

**Key asymmetry:** **FRI VS** gives software/IT/security/some embedded, *not* electrical/power/industrial automation. **FE VS** gives physical-world engineering *plus* IT/embedded/DevOps/software employers still hire FE grads.

---

## 3. Non-Negotiable Core (Do Regardless of Specialty)

- **Linux & OS:** CLI, permissions, `systemd`, cron, SSH, shell scripting; processes, threads, virtual memory, file descriptors; debugging with `htop`, `journalctl`, `ss`, `lsof`, `strace`, `df`/`du`.
- **Networking:** TCP vs. UDP, subnetting/VLANs, DNS, HTTP/HTTPS & TLS handshakes, NAT/firewalls, routing basics; tools: `Wireshark`, `tcpdump`, `curl -v`, `dig`, `traceroute`.
- **Databases (PostgreSQL / MS SQL):** Beyond ORMs — B-tree & composite indexes, `EXPLAIN ANALYZE`, transactions/ACID, locks/deadlocks, backups/restores, migrations.
- **Git, Debugging & AI Auditing:** `rebase`, `bisect`, PR reviews, tracing unfamiliar codebases, integration tests, spotting bugs/security flaws in AI-generated code.

---

## 4. 4 Most AI-Resistant CS Lanes *(Pick 1 Primary + 1 Secondary)*

### A. Infrastructure, Networking, Cloud & DevOps / SRE *(Highest steady demand in SI)*
- **Topics:** Docker & Compose, Kubernetes basics, Ansible, Terraform/OpenTofu, CI/CD (GitHub Actions / GitLab CI), Nginx/Traefik/HAProxy, TLS/Let's Encrypt, Prometheus + Grafana + Loki/ELK, WireGuard, pfSense/OPNsense or MikroTik, Proxmox, AWS/Azure basics.
- **Portfolio project:** Cheap mini-PC or €5/mo VPS running Proxmox/Linux + Docker + reverse proxy with HTTPS + WireGuard VPN + automated encrypted backups + Prometheus/Grafana alerts.

### B. Cybersecurity *(EU legal moat: NIS2, DORA, ISO 27001)*
- **Topics:** OWASP Top 10, secure APIs, OAuth2/OIDC/JWT pitfalls, Active Directory & Kerberos, firewalls/VPNs/segmentation, PKI/TLS, SIEM & log analysis (Wazuh / Elastic), Wireshark forensics, Linux/Windows hardening. Practice on OverTheWire (Bandit), TryHackMe, HackTheBox.
- **Portfolio project:** Home lab with vulnerable VM + Wazuh SIEM + Suricata IDS; simulate attacks, detect them in logs, document fixes.

### C. Embedded Systems, Firmware & Low-Level *(Physical-world moat)*
- **Topics:** C (pointers, structs, bits, memory layout), modern C++ (or Rust), ESP32/STM32, UART/SPI/I2C/CAN/Modbus/MQTT, FreeRTOS, Embedded Linux (RPi, cross-compile, Yocto basics), multimeter, cheap USB logic analyzer, GDB/OpenOCD.
- **Portfolio project:** STM32/ESP32 sensor node talking over I2C/SPI + CAN or MQTT to a Linux gateway with dashboard/alerts.

### D. Serious Backend & Production Systems *(NOT basic CRUD)*
- **Topics:** C#/.NET or Java/Spring Boot (top SI/EU enterprise demand), Go, Python; RabbitMQ/Kafka/Redis, caching, rate limiting, idempotency, concurrency/race conditions, integration & load testing.
- **Production AI track:** Structured outputs, RAG (embeddings + `pgvector`/hybrid search), evals, prompt-injection defense, latency/cost control.
- *(Also viable non-coding CS exits: ERP consulting — SAP/Dynamics/Odoo — and Pre-Sales / Solutions Engineering.)*

---

## 5. Traps to Avoid & 3-Year FRI VS Plan

**Do NOT waste time on:**
- Learning 5 JS frontend frameworks or building Todo/weather/Netflix clones.
- Letting AI ghostwrite Year 1–2 labs (use AI as a *tutor*, not a solver).
- Hoarding Udemy certificates (a real deployed repo/homelab or 6 mo *študentsko delo* beats 20 certs).

**Execution checklist:**
- [ ] **Year 1:** Daily-drive Linux (dual-boot/VM). Master C/Java/Python fundamentals, Git, SQL, and Networking. Do hard labs yourself.
- [ ] **Year 2:** Pick 1 lane above → build 1–2 deployed projects you can explain from memory. Start applying for *študentsko delo* (even IT support / sysadmin / QA automation as a foot in the door).
  - *Best SI job channels:* Slo-Tech job board, Slovenski Developerji (FB/Discord), Kariera na FRI / POPR, Ljubljana meetups, direct cold emails with GitHub.
- [ ] **Year 3:** Convert mandatory VS *praksa* + student job into real production CV experience and a full-time offer before thesis (*diploma*).

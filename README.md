# Head-End Health and Availability: Monitoring the BMS Itself
**Monitoring the building-automation system as a system, the way BMS supervisors are judged on uptime: integration and device availability, controller health, network and internet status, backup success and a scheduled restore test, with availability KPIs and alarms routed through the alarm strategy.**

[![YouTube](https://img.shields.io/badge/YouTube-The%20Control%20Cabinet-red?logo=youtube)](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)
[![Portfolio](https://img.shields.io/badge/Portfolio-the--control--cabinet-24292f?logo=github)](https://github.com/the-control-cabinet)
![Domain](https://img.shields.io/badge/BMS-system%20health-blue)
![Status](https://img.shields.io/badge/Status-Partly%20live-yellowgreen)

> **The short version:**
> - **Availability KPIs:** % of integrations loaded, devices online by type (ESPHome, Zigbee, BLE proxies), gateway health (RAMSES-II, Zigbee, MQTT).
> - **Platform health:** host CPU, memory, disk, database size, add-on status, update backlog.
> - **Network:** router WAN status, latency/speed tests, local DNS/DHCP health.
> - **Recovery:** nightly backup verified off-site, and an **annual restore test** onto spare hardware with a timed recovery.

**Portfolio position:** Management level · system health. Feeds: [alarm strategy](https://github.com/the-control-cabinet/alarm-and-trend-strategy) (P3 alarms). Related: [integration schedule](https://github.com/the-control-cabinet/home-assistant-integration-schedule) · [ESPHome fleet](https://github.com/the-control-cabinet/esphome-fleet-standards) · [O&M pack](https://github.com/the-control-cabinet/om-manual-handover-pack)

---

## Status at a glance

| Item | Status |
|---|---|
| KPI list and targets | ✅ Written ([doc 01](docs/01-kpis.md)) |
| Alarm thresholds and priorities | ✅ Written ([doc 02](docs/02-alarms.md)) |
| Restore-test procedure | ✅ Written ([doc 03](docs/03-restore-test.md)) |
| **RAMSES-II gateway health** (traffic-based, auto-restart watchdog) | ✅ Live: built during a real gateway fault ([gateway case](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration/blob/main/docs/B6-gateway-reliability.md)) |
| **Wi-Fi network health** (per-device signal, access point status, alerts) | ✅ Live ([home network monitoring](https://github.com/the-control-cabinet/home-network-monitoring-aimesh-ha)) |
| ESPHome health sensors (online, Wi-Fi signal, reset reason) on every board; heap/loop-time diagnostics only during an investigation, then retired ([fleet standards](https://github.com/the-control-cabinet/esphome-fleet-standards)) | ✅ Live |
| Head-end freeze diagnosed (ADB integration) and database audit | ✅ Done (Nov-Dec 2026, below) |
| Availability dashboard, monthly report, first timed restore test | ⏳ To build |

## Why monitor the BMS itself

A BMS is judged on uptime. When a gateway, a controller or the head end fails quietly, the plant can keep running while the supervisor goes blind, and nobody notices until a complaint. The house has a real example: a RAMSES-II gateway that stalled while still "connected", detected only because its **radio traffic** was measured. This repo turns that lesson into a system: every layer of the head end gets a measured value, a target and an alarm.

## The layers monitored

```mermaid
flowchart TB
    subgraph L1["Field devices"]
        E["ESPHome boards<br/>(online, uptime, resets)"]
        Z["Zigbee devices<br/>(last seen)"]
        B["BLE proxies<br/>(scanner age)"]
    end
    subgraph L2["Gateways and networks"]
        G["RAMSES-II gateway<br/>(RF traffic, watchdog)"]
        ZC["Zigbee coordinator / MQTT"]
        W["Wi-Fi access points<br/>(node status, per-device RSSI)"]
        I["Internet / WAN"]
    end
    subgraph L3["Head end"]
        H["HA host: CPU, memory, disk, database"]
        C["Integrations loaded"]
        BK["Backups + annual restore test"]
    end
    L1 --> L2 --> L3 --> AL["Alarms → alarm strategy<br/>(P2-P4)"]
```

## KPIs and targets

| KPI | Source | Target |
|---|---|---|
| Integrations loaded | HA config entry state | 100 % (excluding known-disabled) |
| ESPHome devices online | Device status entities | ≥ 99 % monthly |
| Zigbee devices reporting | Zigbee2MQTT last-seen | ≥ 98 % |
| BLE proxies reporting | Scanner age | All < 10 s |
| RAMSES-II gateway | RF messages (not MQTT status) | Receiving; auto-restart on stall |
| Wi-Fi access points | AiMesh node status | 4 of 4 connected |
| Host resources | System monitor | CPU < 50 %, disk < 80 % |
| Backup | Backup status | Daily success with an off-site copy |
| Internet | Router + speed test | Online; latency within range |

## Alarms

| Alarm | Condition | Priority |
|---|---|---|
| Gateway silent | RAMSES-II or Zigbee: no messages for 10 min | **P2** (heating and safety data at risk) |
| Integration failed | Config entry in error > 15 min | P3 |
| Device group degraded | > 2 devices of one type offline > 30 min | P3 |
| Access point offline | Node not connected for 5 min | P3 |
| Backup failed | No successful backup in 26 h | P3 |
| Disk high | > 85 % | P3 |
| Internet down | WAN down > 10 min | P4 (local control continues) |

## Case: the head-end itself was freezing (Nov 2026)

A plant controller kept dropping its connection to Home Assistant. A temporary 1 s heartbeat from the board showed values arriving **late but complete**, in bursts, every ~10 minutes: the board was fine and **Home Assistant had stopped processing for 10-11 s**. Each gap matched, to the second, a log warning that a media player update was taking over 10 seconds: the Android TV (ADB) integration waiting on sleeping TV sticks. Its 8 devices and 16 entities were used by nothing, so it was disabled; with the board's message rate also cut, drops fell ~96 % ([plant monitoring doc 19](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/19-control-room-esp-api-drops.md)).

**Lesson for any head-end:** an integration that blocks the event loop looks like a field-device or network fault. A heartbeat that separates "late" from "lost" is the quickest test.

## Housekeeping audit (Dec 2026)

- **661 unavailable entities**, sorted by integration and by device: most expected (devices off or asleep), the rest leftovers to remove ([HA housekeeping](https://github.com/the-control-cabinet/ha-areas-dashboards-automations/blob/main/docs/08-housekeeping-audit-and-recorder.md)).
- **Database writers:** ~1.16 M state rows a day; the worst writers fixed at source (board traffic, a polling air conditioner); database repacked 6.7 → 5.6 GB.

## Lessons already built in

- **Measure the service, not the connection.** The gateway's MQTT status said "online" through every outage; only its traffic told the truth.
- **Parent suppression:** a board offline raises one alarm, not one per sensor (rule from the [alarm strategy](https://github.com/the-control-cabinet/alarm-and-trend-strategy)).
- **Backups aren't proven until restored:** hence the annual timed restore with a recorded recovery time (RTO).

## Documents

| Doc | Contents |
|---|---|
| [01 KPIs and points](docs/01-kpis.md) | What is measured |
| [02 Alarms](docs/02-alarms.md) | Thresholds and routing |
| [03 Disaster-recovery restore test](docs/03-restore-test.md) | Annual timed recovery |

## Roadmap
- [ ] Availability entities and a health dashboard
- [ ] Alarms into the alarm register
- [ ] First timed restore test
- [ ] Monthly availability report

## Skills demonstrated (as built)
| Skill | Evidence |
|---|---|
| System health monitoring | Availability KPIs across integrations and devices |
| Resilience | Backup verification and timed restore test |
| Operations | Alarm thresholds and a monthly availability report |

📺 [The Control Cabinet on YouTube](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)

*Built and documented by James · part of [The Control Cabinet BMS portfolio](https://github.com/the-control-cabinet/the-control-cabinet). MIT Licence.*

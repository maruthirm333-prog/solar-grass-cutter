# Electrical Wiring

## Wiring Diagram

![12V Solar Motor Switch Wiring Guide](wiring-diagram/12v-solar-motor-switch-wiring.png)

---

## Complete Connection (using 4-pin DPST switch, top pair 1 & 2)

```
Solar Panel (12V, e.g. 20W)
    PV+  ──► Solar Charge Controller PV+
    PV−  ──► Solar Charge Controller PV−

Solar Charge Controller
    BAT+ ──► Battery (+) 12V 7Ah
    BAT− ──► Battery (−)
    LOAD+ ──► Fuse (5A–10A) ──► Switch Pin 1
    LOAD− ──────────────────────────────────► Motor (−)

Switch (4-pin DPST — use top pair only)
    Pin 1 ──► Input from fuse (positive)
    Pin 2 ──► Motor (+) output
    Pin 3 ──► Not used (keep empty)
    Pin 4 ──► Not used (keep empty)

DC Motor (12V)
    Motor+ ──► Switch Pin 2
    Motor− ──► LOAD− (negative return)
```

---

## Switch Pin Summary

| Pin | Connection | Used? |
|-----|-----------|-------|
| 1 (top left) | Input from fuse — positive | ✅ Yes |
| 2 (top right) | Output to motor — positive | ✅ Yes |
| 3 (bottom left) | Not used | ❌ Keep empty |
| 4 (bottom right) | Not used | ❌ Keep empty |

> This is a **DPST switch** (two separate ON/OFF switches inside one body).
> Use **only one pair** — either top (1–2) or bottom (3–4). Never both.

---

## Component Connections

### Solar Charge Controller
| Controller Terminal | Connects to |
|--------------------|-------------|
| PV+ | Solar panel (+) |
| PV− | Solar panel (−) |
| BAT+ | Battery (+) |
| BAT− | Battery (−) |
| LOAD+ | Fuse → Switch Pin 1 |
| LOAD− | Motor (−) |

---

## ⚠️ Important Rules

| Rule | Why |
|------|-----|
| Use correct fuse rating (5A–10A based on motor current) | Overcurrent protection |
| Use proper wire thickness (1–1.5mm²) | Prevents overheating under load |
| Check polarity (+/−) carefully | Wrong polarity can burn motor |
| Do NOT connect motor directly to solar panel | Panel voltage unregulated — use charge controller |
| First test without blade | Confirm motor runs before attaching blade |
| Then attach blade only after motor test passes | Safety |

---

## Circuit Rules

| Rule | Reason |
|------|--------|
| All 12V current through screw terminals or connectors | Breadboard strips only handle ~1A; motor draws 3–5A+ |
| Fuse between LOAD+ and switch Pin 1 | Overcurrent protection |
| Wire size: minimum 1mm² for load circuit | Motor startup current can be 3–5× running current |
| Solar charge controller between panel and battery | Prevents overcharge and over-discharge |

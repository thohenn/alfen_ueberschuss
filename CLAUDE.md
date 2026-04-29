# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Node-RED flow project for intelligent EV charging (Überschussladen / surplus charging) using an Alfen wallbox. The system dynamically adjusts charging current and phases based on PV production, battery state, and house consumption to optimize solar energy usage.

## Architecture

### Node-RED Flow Structure

The flow is contained in `flows (1).json` and implements a 30-second polling cycle that:

1. **Data Collection**: Gathers sensor data from Home Assistant entities including:
   - Wallbox status and configuration (`sensor.alfen_modbus_car_connected`, `number.alfen_modbus_max_current_limit_s1`)
   - PV production (`sensor.pv_power`)
   - House consumption (`sensor.house_consumption`)
   - Battery state of charge for two systems (`sensor.e5008_batterie`, `sensor.battery_state_of_charge`)
   - Time of day (`myhour`)
   - Energy production tracking (`sensor.energy_production_today`)
   - Pause timer state (`timer.pauseueberschussladen`)
   - Phase configuration (`select.alfen_modbus_usable_phases1`)

2. **Join & Calculate**: All sensor values are joined into a single payload and processed by the `calculate_current` function node

3. **Output Actions**: Conditionally updates:
   - `number.alfen_modbus_max_current_limit_s1` (charging current in Amperes)
   - `select.alfen_modbus_usable_phases1` (1 Phase or 3 Phases)

### Core Logic (`calculate_current` function)

The charging algorithm follows these rules:

**Night/Low Battery Mode** (before 5am AND BYD battery < 70%):
- Forces 3-phase 16A charging regardless of surplus

**Surplus Charging Mode** (BYD battery > 75%):
- Calculates surplus: `pv_power - house_consumption`
- Dynamically adjusts current (5-16A) and phases (1 or 3) based on:
  - Increase thresholds: +240W for 1-phase, +720W for 3-phase
  - Decrease thresholds: -100W for 1-phase, -300W for 3-phase
- Phase switching logic:
  - 1→3 phase: when at 16A and surplus > 720W
  - 3→1 phase: when at 5A on 3-phase with low surplus

**Minimum Operating Point**: 5A (clamped to prevent going below)

## Integration Points

- **Home Assistant Server**: Node ID `ba598030.2de82` configured as add-on integration
- **API Nodes**: Uses `node-red-contrib-home-assistant-websocket` v0.80.3 for entity state queries and service calls
- **Time Node**: Uses `node-red-contrib-simpletime` v3.1.0 for time-of-day logic

## Test Scenarios

The flow includes inject nodes for testing edge cases:
- Switch to 3-phase (16A/1-phase → 6A/3-phase transition)
- Switch to 1-phase (5A/3-phase → 16A/1-phase transition)
- Minimum current boundary (5A/1-phase holding)
- Maximum current boundary (16A/3-phase holding)
- Wallbox disconnected handling
- Night mode with high production

## Working with Node-RED

Since this is a Node-RED flow configuration, modifications should be made through the Node-RED UI rather than direct JSON editing. The flow file uses standard Node-RED export format with:
- Node coordinates (x, y) for visual layout
- Wire connections between nodes
- JSONata expressions for data transformation
- Function node JavaScript for business logic

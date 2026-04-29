# Alfen Überschussladen (Surplus Charging)

Intelligent EV charging automation for Alfen wallboxes using Node-RED and Home Assistant. This system dynamically adjusts charging current and phases based on solar PV production to maximize the use of excess solar energy.

![Node-RED Flow Diagram](ueberschussladen_flow.png)

## Features

- **Dynamic Current Control**: Automatically adjusts charging current (5-16A) based on available PV surplus
- **Smart Phase Switching**: Switches between 1-phase and 3-phase charging to optimize solar energy usage
- **Battery-Aware**: Considers both home battery (BYD) and vehicle battery states
- **Night Mode**: Ensures minimum charging during off-peak hours when battery is low
- **Pause Control**: Integrates with Home Assistant timer for manual override

## How It Works

The system polls Home Assistant sensors every 30 seconds and calculates:

```
surplus = pv_power - house_consumption
```

Based on the surplus, it adjusts the wallbox charging parameters:

- **Surplus > +240W (1-phase)**: Increase current by 1A
- **Surplus < -100W (1-phase)**: Decrease current by 1A  
- **At 16A/1-phase with surplus > 720W**: Switch to 3-phase at 6A
- **At 5A/3-phase with low surplus**: Switch to 1-phase at 16A

## Requirements

- Alfen wallbox with Modbus integration
- Home Assistant with Node-RED add-on
- Solar PV system with power monitoring
- Battery storage system (optional but recommended)

### Node-RED Modules

- `node-red-contrib-home-assistant-websocket` (v0.80.3)
- `node-red-contrib-simpletime` (v3.1.0)

## Installation

1. Import `ueberschuss.json` into your Node-RED instance
2. Configure the Home Assistant server connection (node ID: `ba598030.2de82`)
3. Verify sensor entity IDs match your Home Assistant setup
4. Deploy the flow

## Configuration

Key entities to configure in the flow:

- `sensor.alfen_modbus_car_connected` - Wallbox connection status
- `number.alfen_modbus_max_current_limit_s1` - Current limit control
- `select.alfen_modbus_usable_phases1` - Phase selection
- `sensor.pv_power` - PV production power
- `sensor.house_consumption` - House power consumption
- `sensor.battery_state_of_charge` - BYD battery SoC
- `sensor.e5008_batterie` - Secondary battery SoC
- `timer.pauseueberschussladen` - Manual pause timer

## Testing

The flow includes test inject nodes for validating:

- Phase switching behavior (1↔3 phase transitions)
- Current limit boundaries (5A minimum, 16A maximum)
- Wallbox disconnected scenarios
- Night mode operation

## License

This project is provided as-is for personal use.

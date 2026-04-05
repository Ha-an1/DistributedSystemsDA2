# Node-RED Smart Home IoT Dashboard

This project contains a Node-RED flow (`flow.json`) that simulates a smart home IoT dashboard. It uses MQTT to publish and subscribe to various sensor topics and visualizes the data using the `node-red-dashboard` UI module.

## Architecture & Flow

The flow consists of several simulated sensors generating telemetry data and interacting via a local MQTT broker (localhost:1883). 

### Sensors & Topics

1. **Energy Monitor**
   - Topic: `home/energy`
   - Generates simulated energy usage data (Watts) between 100W and 900W.
   - Displayed on the UI dashboard as a donut gauge.
2. **Temperature Sensor**
   - Topic: `home/temp`
   - Generates simulated temperature readings between 25.0°C and 35.0°C.
   - Displayed on the UI dashboard as a time-series line chart.
3. **Humidity Sensor**
   - Topic: `home/humidity`
   - Generates simulated humidity readings between 30% and 80%.
   - Displayed on the UI dashboard as a gauge.

### Actuators & Controls

1. **Light Switch**
   - Topic: `home/light`
   - A UI switch to turn the light "ON" or "OFF".
   - Publishes state to MQTT, which is monitored by a debug node.
2. **Fan Control**
   - Topic: `home/fan`
   - A UI slider to control the fan speed (0 to 5 steps).
   - Publishes speed context to MQTT, which is monitored by a debug node.

## Prerequisites

- [Node-RED](https://nodered.org/) installed and running.
- An MQTT broker (like [Mosquitto](https://mosquitto.org/)) running on `localhost` at port `1883`.
- The `node-red-dashboard` package installed in your Node-RED instance.

```bash
cd ~/.node-red
npm install node-red-dashboard
```

## How to use

1. Start your local MQTT broker (if running locally: `mosquitto`).
2. Start Node-RED.
3. Import the `flow.json` file into your Node-RED workspace.
4. Deploy the flow.
5. Navigate to `http://localhost:1880/ui` to view and interact with the smart home dashboard.

# Azure IoT Hub

Connects the gateway to a Microsoft Azure IoT hub as one device, so sensor data
reaches Azure without any code or flows to maintain.

## What it does

- Sends every report from the sensors you choose as a **device-to-cloud
  message**: one JSON message per report, with the sensor's name, type,
  location, battery, signal strength and readings. From the hub it can go on to
  message routing, Stream Analytics, Functions, Event Hubs or Azure Data
  Explorer.
- Keeps each sensor's **latest state in the device twin**, under reported
  properties, along with a block describing the gateway. Sensors you stop
  publishing are removed from the twin.
- Signs and **renews its own access tokens**, so the connection keeps running
  without attention.
- Holds up to 500 messages in memory while Azure is unreachable and sends them
  when the connection returns.
- Shows a **daily message estimate** against your hub tier's quota, and can
  limit how often each sensor sends.
- Answers the direct methods `ping`, `get_status` and `twin_resync`, and shows
  cloud-to-device messages and desired-property changes on its Diagnostics
  page.
- Works with **Automations**: it reports whether the hub connection is up, and
  any automation can send a message to Azure or set a value in the device twin.

## Requirements

- Atrium platform **2.8.0** or newer.
- An Azure IoT hub. The Free and Standard tiers support everything; Basic tiers
  have no device twin, direct methods or cloud-to-device messages.
- Outbound TCP port **8883** from the gateway to your hub. The connection does
  not use the gateway's HTTP proxy.
- A correct gateway clock, because access tokens are time-based.

## Configuration

1. In the Azure portal, open your IoT hub, go to **Devices** and add a device
   with authentication type **Symmetric key**. Use one Azure device per
   gateway.
2. Open the device and copy its **Primary connection string**.
3. In the app, open **Azure settings**, paste the connection string, choose
   your hub tier and select **Save and connect**. The key is stored encrypted
   on the gateway and is never shown again.
4. Open **Sensors** and switch on the sensors to publish. Nothing is sent to
   Azure until you do.
5. Select **Send test message** to confirm the connection end to end.

**Diagnostics** shows the connection, the token's renewal time, the device
twin's size, recent messages and the last error.

## Limitations

- Devices that authenticate with X.509 certificates are not supported in this
  version.
- Messages queued while offline are lost if the gateway restarts, and stored
  history is not replayed into Azure.
- Desired properties are displayed but do not configure the app or the sensors.

## Licensing

Azure IoT Hub is **free**. No license is needed to install or use it.

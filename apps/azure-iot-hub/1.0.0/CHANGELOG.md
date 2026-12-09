# Changelog

## 1.0.0

- **First App Center release.** Verified against a real Azure IoT hub. No
  functional change from 0.1.1.
- Requires Atrium 2.8.0.

## 0.1.1

- `connection.state` no longer reports `connected` false during the planned
  reconnect that renews the SAS token, so an automation on it is not fired
  about once a day. A renewal that takes longer than a minute is reported.
- A `twin.report` value cleared while the hub was unreachable is removed from
  the twin on the next connect.
- A connection the platform refused is retried every minute instead of waiting
  for a settings change.
- The twin's `gateway.sensors_published` and `gateway.telemetry_enabled` follow
  changes made while connected.

## 0.1.0

First version. Device-to-cloud telemetry and device twin reported properties;
self-renewing SAS tokens and an in-memory offline queue; direct methods,
cloud-to-device and desired-property display; the `connection.state` event,
`message.send` and `twin.report` actions, and the `overview` MCP read.

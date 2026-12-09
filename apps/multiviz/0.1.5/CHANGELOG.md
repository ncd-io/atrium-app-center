# Changelog

## 0.1.5

- **TLS follows the port.** Port 1883 connects as plain (unencrypted) MQTT,
  any other port — MultiViz's 8883 included — with TLS. The broker popup
  shows which under the Port field. Before, TLS was always on with no way to
  turn it off in the popup, so a local test broker on 1883 (e.g. Mosquitto)
  could never connect ("socket disconnected before secure TLS connection was
  established"). Already-saved settings pick this up on upgrade, no re-save
  needed; Test connection applies the same rule.
- Topic root field example changed to `connect/ncd/abC12345`.

## 0.1.4

- **MQTT logs.** A **Logs** button in the MultiViz MQTT Broker popup opens a
  small panel under it with the connection's recent activity: connecting
  (host, port, TLS, whether a user name/password is set, topic root),
  connected, connection lost, each failed attempt with the broker's reason,
  test-connection results, and every frame published or not published (with
  its topic). Kept in memory (last 200 events), so it starts empty after a
  gateway service restart.
- **Clear settings.** A button in the same popup deletes all saved broker
  settings (URL, port, user name, password, topic root) after a confirmation
  and disconnects, so new credentials can be entered from scratch. Linked
  sensors stay linked.

## 0.1.3

- **Fix:** a multi-level topic root keeps its hierarchy. A root such as
  `connect/ncd/afJ2Ow3E` was published to as `connect-ncd-afJ2Ow3E/<device_id>`
  because the whole root was sanitized as one level, turning its `/` into `-`.
  Each level is now sanitized on its own (MQTT wildcards `+`/`#` still become
  `-`), and leading, trailing or doubled slashes are dropped.

## 0.1.2

- Frames are published to MultiViz at **QoS 1**: the broker acknowledges each
  one, and a frame in flight when the connection drops is sent again on
  reconnect, so a once-a-day waveform isn't lost to a brief drop. Frames that
  arrive while the connection is down are still skipped.

## 0.1.1

- **First App Center release.**
- Requires Atrium 2.8.0 (`minPlatformVersion`), which the MultiViz bridge needs
  for its own MQTT connection. 0.1.0 installed on older platforms with the
  bridge disabled.
- README rewritten for customers; development and submission notes moved to
  `multiviz-dev/`. No code changes.

## 0.1.0

Initial version: broker connection, sensor linking, processed-data bridge,
continuous on-request waveform data (Regular/Custom/Smart). Superseded this
app's original ISA-95 asset-mapping design (MultiViz maps on its own side) and
renamed from "Viking" to "MultiViz".

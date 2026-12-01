# Changelog

## 1.0.0

First App Center release.

**Requires Atrium 2.10.0.** This release makes the server safe to run inside the
gateway's ingestion service, which every sensor's data passes through. It moves the
network port under the platform's control and puts a ceiling on everything a
connected client can ask the gateway to hold or compute.

It has been tested with the suite in `opcua-dev/tests/` (a client written for the
tests, over loopback), and installed and tested on a gateway by NCD. Validation with
customer OPC UA clients is in progress.

### The port belongs to the platform

- The OPC UA port is opened through the platform's listener service
  (`net:listen`) instead of by the app itself. The platform decides who may
  connect, how many connections there are, and disconnects a client that stops
  reading its replies.
- **Off until you turn it on.** A fresh install listens on nothing; switch the
  server on under Settings. A gateway already running 0.1.0 keeps serving after
  the upgrade.
- **Private networks only by default.** Connections are accepted from private,
  link-local and loopback addresses. "Any address" is a choice you make under
  Settings, with a warning.
- **Allow-list** (Settings): addresses and CIDR ranges that may connect. It is
  checked when you save, and a mistyped entry is an error, never "everyone".
- **Connections per address** (Settings, default 10).
- If the port cannot be opened (in use, reserved, a setting the platform refuses),
  the reason is shown on the Connection and Settings pages, and a port that is
  merely in use is tried again automatically.
- On a gateway older than Atrium 2.10.0 the app does not listen and says so.

### Limits on what a client can cost the gateway

- A client can no longer make the gateway hold an unlimited amount of unfinished
  request data: it is limited per connection in total, and to four requests in
  progress at once.
- A client that asks for the endpoint list without security (every client does,
  before it connects securely) can do only that: GetEndpoints and FindServers, a
  few small requests, for 30 seconds.
- Requests that need a login are refused before they are read in full when there
  is no login.
- The private-key work done for a connection attempt or a password is capped
  before it starts.
- The certificate check no longer reads the certificate folder for every
  connection attempt, and a stream of unknown certificates can no longer wear the
  gateway's storage or push out the certificate you are about to trust.
- Password checks run one at a time. Repeated wrong passwords from an address make
  it wait (up to a minute), and five on one connection close it.
- Subscriptions, queued values, continuation points and security tokens that are
  never collected now expire or are capped.
- Reading history no longer holds up sensor data: one request runs at a time and
  the gateway does other work between sensors.
- Starting the app no longer pauses sensor data while the address space is built.
- Names and other text sent by clients are shortened and cleaned before they are
  logged, stored, shown or returned to an AI assistant; log lines caused by
  clients are rate limited.

The numbers are in the README under *Limits*. On an EG5100 the largest request
is 512 kB and the largest response 1 MB (were 4 MB), with 24 connections (were
25), 10 nodes × 500 values per HistoryRead (were 100 × 1,000) and a minimum
publishing and sampling interval of 250 ms (was 100 ms).

### Removing access now takes effect at once

Untrusting a client certificate, deleting or disabling a user, changing a user's
password, switching an endpoint off, or turning anonymous access off now
disconnects the clients that depended on it within a few seconds. Before, they
stayed connected until they reconnected.

### What a client may notice

- A security token's lifetime is enforced; a client that does not renew in time
  is disconnected (as the standard requires). Renewing twice within 5 seconds is
  refused.
- A session can move to a new connection (after a network cut) only with the same
  security policy, mode and client certificate, and on the None endpoint only for a
  named user with its password. An anonymous session on the None endpoint cannot
  move; the client opens a new session instead.
- A subscription can be transferred only between sessions of the same named user,
  or of the same client certificate when anonymous.
- Requested values larger than the limits are revised down (subscription lifetime
  to about an hour, queue size, notifications per Publish). Clients read the
  revised values from the response.
- When too many logins arrive at once, some are answered `BadResourceUnavailable`
  and should be retried.
- A response too large for the client is answered with `BadResponseTooLarge`
  instead of nothing.
- A connection with no session for two minutes is closed.

### Fixes

- Saving settings with a malformed request returns an error message instead of a
  server error.
- The status page no longer re-reads the server key and every certificate every
  five seconds.

## 0.1.0

First version.

- Dependency-free OPC UA server (UA-TCP binary) in the ingest daemon: discovery,
  sessions, Browse/BrowseNext, TranslateBrowsePathsToNodeIds, Read, HistoryRead (raw),
  subscriptions and monitored items (data change filters, absolute deadband,
  queues, keep-alives, Republish, TransferSubscriptions).
- Security policies Basic256Sha256, Aes128_Sha256_RsaOaep and Aes256_Sha256_RsaPss
  (Sign, SignAndEncrypt); None available but off by default. Self-signed application
  certificate generated on first start; client certificates trusted explicitly.
- UserName tokens (encrypted passwords) against app-owned accounts; anonymous off
  by default.
- Address space: `Objects/Sensors/<name>` with properties, `Health` and
  `Measurements`; per-sensor-type ObjectTypes; engineering units; staleness as
  `UncertainLastUsableValue`; `Objects/Gateway` with counts.
- Configuration UI: connection, security (endpoints, users, certificates), sensors,
  settings, diagnostics.
- AI-agent reads: `server_config`, `tag_map`.
- Client certificates are accepted up to a day before their validFrom, so a client
  that just generated its certificate isn't refused (BadCertificateTimeInvalid, which
  trusting can't fix) by a gateway clock running behind. Found on an EG5100 two
  seconds behind the client. Expired certificates are still refused.
- Endpoint host defaults to the gateway's mDNS name, `ncd-XXXX.local` (XXXX from the
  LAN MAC on the label, `gateway_mac`), not the system host name `atrium-gateway`
  that every unit shares. The certificate lists both. When the certificate doesn't
  list the advertised host (one made before, or after a host change), Connection
  and Security say so and point at Regenerate.
- Copy buttons copy. The dashboard is plain http on the LAN and frames apps in a
  sandbox without clipboard access, so `navigator.clipboard` was missing and the
  button only selected the text; it now copies with `execCommand('copy')`.
- Aes256_Sha256_RsaPss works with node-opcua 2.16x (the one in
  node-red-contrib-opcua), which labels its session signature with the
  xmldsig-more RSA-PSS URI; the server refused it as BadApplicationSignatureInvalid.
- EG5100: 20 sessions and 25 channels (were 5 and 10). Node-RED opens a session per
  OPC UA client node and ran out on a small flow.

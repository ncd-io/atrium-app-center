# OPC UA Server

Turns the gateway into an OPC UA server, so SCADA systems, historians and other OPC UA clients browse, subscribe to and historize every NCD wireless sensor with no custom mapping.

## What it does

- **One object per sensor.** Each sensor appears under `Objects/Sensors` by its name in Atrium, with its measurements and health below it. Node IDs are built from the sensor's radio MAC, so a client's tags survive a rename.
- **Typed values with engineering units.** Every sensor type has its own object type, and measurements carry units where they are certain.
- **Health with every sensor.** Battery, signal strength, last seen and an online flag. When a sensor stops reporting, its values turn uncertain, so a client never shows a dead sensor's last value as live.
- **Live values.** Subscriptions are updated the moment a sensor reports.
- **History.** A historian can read raw history from the gateway's own storage, and backfill after an outage.
- **Security.** Signed and encrypted connections by default, explicit trust of each client's certificate, and its own user accounts. Anonymous access is off unless you turn it on.
- **Read-only.** Clients cannot write to the gateway.

## What it needs

- **Atrium 2.10.0 or newer.** Atrium 2.10.0 is a pre-release. To install it, open the gateway's **Settings, Updates**, choose **Force Update to Specific Version** and enter `2.10.0`.
- An OPC UA client that supports one of the security policies Basic256Sha256, Aes128_Sha256_RsaOaep or Aes256_Sha256_RsaPss.
- A client on the same private network as the gateway.
- No license. The app is free.

## Getting started

1. Open the app. The server is off until you turn it on under **Settings**.
2. Under **Security**, create a user.
3. Point your client at `opc.tcp://<gateway address>:4840`, choose a secure endpoint and sign in as that user. The **Connection** page shows the exact address to paste.
4. The first attempt is refused, because the gateway does not yet trust your client's certificate. Under **Security**, **Client certificates**, trust the waiting certificate.
5. Connect again. If your client also checks the server, trust the gateway's certificate in the client.

## Who can connect

By default the server answers only clients on private network addresses, so a gateway with a public address does not offer OPC UA to the internet.

- **Who may connect** has two choices: private addresses only, or any address.
- An **allow-list** narrows either choice to the addresses and ranges you list.
- Removing a user, a password or a trusted certificate closes the connections that depended on it within a few seconds.

## Good to know

- This is an early release. OPC UA clients differ, and validation with customer clients is in progress. Test with your own client before relying on it, and tell NCD what you find.
- Temperature values carry no engineering unit, because the gateway does not record which unit a sensor reported in.
- The **Connection** page lists recent refused connections with the reason, which is the first place to look when a client cannot connect.

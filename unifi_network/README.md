# UniFi Network YAML

Reads a UniFi Network console through its API key (the UniFi Network Integration API, UniFi
Network 9.0 or later on a UniFi OS console) and writes, every 30 seconds, to the `API` tag
provider:

| Tag | What |
|---|---|
| `[API]UniFi Network/Clients` | Document: every connected client (wired, wireless, VPN) with its `macAddress`, `ipAddress`, `name`, `type`, `connectedAt` |
| `[API]UniFi Network/ClientCount` | How many clients are connected |
| `[API]UniFi Network/Devices` | Document: the site's UniFi devices (gateway, switches, access points) |
| `[API]UniFi Network/Sites` | Document: the console's sites |
| `[API]UniFi Network/Functions/clients/Status/LastSuccess` | When the client list was last read |

Lists are read a page at a time (200 per page) until every client is in, so it needs the API
Client module for Ignition 2027.2 or later, which has `pagination` and the `LastSuccess` status tag.

The Location module's **API Client** network source reads `Clients` to make people Home when
their phone joins the home Wi-Fi.

## Setup

1. In UniFi Network, open **Settings > Control Plane > Integrations** (or **Integrations** in the
   console's sidebar) and create an API key. A read-only admin's key is enough.
2. In the gateway, **API > APIs > Create API**: name it `UniFi Network` and paste `config.yaml`.
3. **More > variables**:
   - `baseUrl`: the console, e.g. `https://192.168.1.1` (no trailing slash)
   - `apiKey`: the key from step 1
   - `site`: the site's short name, `default` unless you have several sites

The console's certificate is self-signed, so `httpsVerification` is off: the API key goes to
whatever answers at `baseUrl`. Use the console's IP address on a network you trust.

The old version of this file logged in with a UniFi username and password (`authType: session`)
and read the classic `stat/sta` endpoint; the API key needs no admin password and survives
password changes and two-factor login.

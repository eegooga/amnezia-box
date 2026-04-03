---
icon: material/new-box
---

!!! question "Since amnezia-box"

### Structure

```json
{
  "type": "awg",
  "tag": "awg-ep",

  "useIntegratedTun": true,
  "private_key": "",
  "address": [],
  "mtu": 1408,
  "listen_port": 0,

  "jc": 0,
  "jmin": 0,
  "jmax": 0,
  "s1": 0,
  "s2": 0,
  "s3": 0,
  "s4": 0,
  "h1": "",
  "h2": "",
  "h3": "",
  "h4": "",
  "i1": "",
  "i2": "",
  "i3": "",
  "i4": "",
  "i5": "",

  "peers": [
    {
      "address": "vpn.example.com",
      "port": 51820,
      "public_key": "",
      "preshared_key": "",
      "allowed_ips": ["0.0.0.0/0", "::/0"],
      "persistent_keepalive_interval": 25
    }
  ],

  ... // Dial Fields
}
```

### Example

```json
{
  "endpoints": [
    {
      "type": "awg",
      "tag": "awg-main",
      "useIntegratedTun": true,
      "private_key": "<base64-private-key>",
      "address": ["10.66.66.2/32", "fd00:66::2/128"],
      "mtu": 1408,
      "peers": [
        {
          "address": "vpn.example.com",
          "port": 51820,
          "public_key": "<base64-peer-public-key>",
          "preshared_key": "<base64-optional-psk>",
          "allowed_ips": ["0.0.0.0/0", "::/0"],
          "persistent_keepalive_interval": 25
        }
      ]
    }
  ]
}
```

### Fields

#### useIntegratedTun

Enable integrated TUN handling for this endpoint.

#### private_key

==Required==

Base64-encoded private key.

#### address

==Required==

List of local interface prefixes (IPv4/IPv6 CIDR).

#### mtu

AWG MTU. `1408` is used by default when omitted.

#### listen_port

Optional local UDP listen port.

#### jc / jmin / jmax / s1 / s2 / s3 / s4 / h1 / h2 / h3 / h4 / i1 / i2 / i3 / i4 / i5

Optional AmneziaWG obfuscation and handshake tuning parameters.

#### peers

==Required==

List of peer definitions.

#### peers.address

Peer host or IP address. Domains are resolved before tunnel initialization.

#### peers.port

Peer UDP port.

#### peers.public_key

==Required==

Base64-encoded peer public key.

#### peers.preshared_key

Optional Base64-encoded peer preshared key.

#### peers.allowed_ips

==Required==

List of prefixes routed through this peer.

#### peers.persistent_keepalive_interval

Optional keepalive interval in seconds.

### Dial Fields

See [Dial Fields](/configuration/shared/dial/) for details.

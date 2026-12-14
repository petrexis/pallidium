# Running your own relay

[Back to the start](../README.md)

> Not released yet. This is how it will work; the compose file is published with the first release.

A relay is a small service that carries video between your Server and you when you are away. It stores no media.

## Do you need one?

Only for playback away from home through the hub. A hub may offer a default relay with limits; your own relay is limited by your
server's and your home's connection.

## What you need

- A rented server (VPS) with a public address and port 443 free; about 1 processor core and 512 MB of RAM
- A domain name pointing to it
- Docker with Compose
- Enough monthly traffic: every watched gigabyte goes in and out once

A host at home works only if it is reachable from the internet on port 443. Many home connections are not, which is why a VPS
is the recommended place.

## The steps

```mermaid
flowchart LR
  A["Point a domain<br/>at your VPS"] --> B["Start the compose file"] --> C["Connect it to your<br/>hub account"] --> D["Play away from home"]
```

1. Point a domain, for example `relay.example.org`, at your server.
2. Start the relay with its compose file (image `ppetrbednar/pallidium-relay`). The certificate is obtained and renewed for you.
3. Connect it to your hub account with the code it shows, or with a pairing key created on the hub.
4. The player now offers your relay, and can test its speed.

## Managing it

The relay runs without a screen, and also has a control panel. The panel is not exposed to the internet: reach it through an SSH
tunnel. Friends can use your relay only if you allow it for a shared library.

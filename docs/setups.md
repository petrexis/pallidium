# Choose your setup

[Back to the start](../README.md)

On a PC there is one installer. It offers two components: the **Server** (selected) and the **Home** (optional). You can add the
Home later by running the installer again.

The hub at `pallidium.cz` is invite only for now: a hub account needs an invitation. Setup B works without one.

## A. Server only, managed from the hub

The simplest way. Your PC runs the Server; you add libraries and watch at `pallidium.cz`.

```mermaid
flowchart LR
  subgraph PC["Your PC"]
    S["Server"]
  end
  S --> H["Hub"]
  YOU["You, anywhere"] --> H
```

1. Install the Server.
2. Open its control panel and set a password.
3. Pair it with your hub account using the code it shows.
4. Add your folders.

## B. Server and Home on one PC, local only

Everything stays in your household. No public account needed. Metadata is still fetched from TMDB.

```mermaid
flowchart LR
  subgraph PC["Your PC"]
    S["Server"] --- HM["Home"]
  end
  TV["TV, phone, laptop<br/>on your network"] --> HM
```

1. Install both components.
2. Create the household administrator in the Home.
3. Pair the Server to the Home with the code it shows.
4. Add your folders and your family members.

To reach the Home from other devices, switch on network access; it serves them over HTTPS with your household's own certificate,
which you install once on each device.

## C. Home and hub together

Setup B, plus the Server paired with your hub account too. At home you use the Home; away you use the hub. You decide for each
library whether the hub may see it. Add [profile sync](how-it-works.md#profile-sync) to keep your history in one place.

```mermaid
flowchart LR
  subgraph PC["At home"]
    S["Server"] --- HM["Home"]
  end
  S --> H["Hub"]
  HM -. "profile sync" .-> H
  IN["You at home"] --> HM
  OUT["You away, friends"] --> H
```

## D. Full stack with your own relay

Setup C, plus a [relay on a rented server](relay.md), so that video away from home moves as fast as your own lines allow.

```mermaid
flowchart LR
  subgraph HOME["NAS or PC at home"]
    S["Server"] --- HM["Home"]
  end
  subgraph VPS["Rented server"]
    R["Relay"]
  end
  S --> H["Hub"]
  S == video ==> R == video ==> OUT["You away, friends"]
```

## E. No server at all

A hub account alone lets you keep records and ratings, and watch libraries that friends share with you.

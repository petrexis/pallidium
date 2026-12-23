# How Pallidium works

[Back to the start](../README.md)

## From a folder to your screen

```mermaid
flowchart LR
  A["You point the Server<br/>at a folder"] --> B["It recognises<br/>films and episodes"]
  B --> C["Posters and details<br/>are added"]
  C --> D["You press play"]
  D --> E{"Can your device<br/>play the file?"}
  E -- yes --> F["Sent as it is"]
  E -- no --> G["Converted while<br/>you watch"]
```

The Server never changes or removes the files that are already in your folders. When a device cannot play a format, the Server converts it
on the fly, using your graphics hardware where that is supported.

## Adding with your own download tools

You can add to your library with a download tool that you install and run yourself, such as JDownloader or qBittorrent. It is off until you
switch it on in the Server's control panel and install the plug-in for your tool.

```mermaid
flowchart LR
  A["You give it what<br/>you want added"] --> B["You check what was found<br/>and how it is named"]
  B --> C["Your tool fetches it"]
  C --> D["Your virus scanner<br/>checks it, if you set one up"]
  D --> E["It is named and placed<br/>in your library"]
```

- Only new files are written, into the folders you chose for them.
- What you type is encrypted in your browser for your Server. The hub passes it on and does not store it.
- Add only what you have the right to.

## How video reaches you

| Where you are | The path |
|---|---|
| On your home network | Straight from your Server |
| Away from home | Through a relay |
| Away from home *(planned)* | Directly to your Server when your networks allow it, with the relay as the fallback |

```mermaid
flowchart LR
  S["Your Server"]
  C["Your browser"]
  R["Relay"]
  H["Hub"]
  C -- "1. who are you, what to play" --> H
  H -- "2. here is your ticket" --> C
  S -- "3. video" --> R -- "3. video" --> C
```

- **The hub never carries your video.** It knows who you are and introduces the two ends.
- **Your Server only connects outwards.** You do not have to open a port on your router to use the hub.
- **Whoever runs a relay can technically see the video passing through it.** Run your own if that matters to you.

## Your data

| What | Where it lives |
|---|---|
| Your media files | On your disks, only |
| What you have (titles, files) | On your Server; a copy of the list on the Home or hub you connect it to |
| Ratings, history, profile | On your Home or your hub account |
| Posters and descriptions | Fetched from TMDB and cached |

## Profile sync

If you use a Home, you can link your profile to a hub account. Ratings, watch history and playback preferences then travel both
ways, so what you watch at home shows up when you are away, and the other way round. It is optional and per person.

<div align="center">

<img src="assets/icon.png" alt="Pallidium icon" width="96" height="96">

# Pallidium

**Your films and series, on your own disks, on every screen you own.**

![Status](assets/badges/status.svg)
![Hub](assets/badges/hub.svg)
![Server](assets/badges/server.svg)
![Home](assets/badges/home.svg)
![Relay](assets/badges/relay.svg)
![Android](assets/badges/android.svg)
![Android TV](assets/badges/android-tv.svg)

[Download](https://get.pallidium.cz) · [How it works](docs/how-it-works.md) · [Choose your setup](docs/setups.md) · [NAS](docs/nas.md) · [Relay](docs/relay.md)

<img src="assets/banner.svg" alt="Pallidium preview (placeholder artwork)" width="100%">

</div>

> **Pallidium is in development.** The first public release is not out yet. This page describes what we are building;
> items marked *planned* come later.

## Why Pallidium

- **Your library stays yours.** Your files stay on your disks. Pallidium never changes or removes the files that are already there.
- **It looks after itself.** Point it at a folder: it recognises films and series and fetches posters, descriptions and cast.
- **Add with your own tools.** Add to your library with your own download tools, such as JDownloader or qBittorrent. You check what was found and how it is named before it is added.
- **Plays where you are.** In a browser, on your TV through Chromecast, and later in our own phone and TV apps.
- **Remembers everything.** What you watched, when, how you rated it, with statistics of your own viewing.
- **For the whole household.** Everyone gets a profile; you decide who sees what.
- **Share with friends.** Give a friend access to a library, with limits you choose.
- **Runs your way.** One PC, a NAS, a rented server, or just a browser.

## Adding to your library

Pallidium has no content of its own and does not look for any. If you already use a download tool, such as JDownloader or qBittorrent, you can
connect it to your Server with a plug-in and use it from the web app:

1. Give it what you want added.
2. Check what was found, choose what you want and how it is named.
3. The files are placed in your library and recognised like the rest. A virus scanner you choose can check them first.

It is off until you switch it on. Add only what you have the right to.

## A quick look

<table>
<tr>
<td width="50%"><img src="assets/screenshots/library.svg" alt="Library (placeholder)"><br><b>Your library</b>, sorted and searchable</td>
<td width="50%"><img src="assets/screenshots/player.svg" alt="Player (placeholder)"><br><b>The player</b>, with subtitles and audio tracks</td>
</tr>
<tr>
<td><img src="assets/screenshots/profile.svg" alt="Profile (placeholder)"><br><b>Your profile</b>, history and ratings</td>
<td><img src="assets/screenshots/tv.svg" alt="On the TV (placeholder)"><br><b>On the TV</b></td>
</tr>
</table>

## The pieces

You only install what you need.

| Piece | What it does | Where it runs |
|---|---|---|
| **Server** | Reads your disks, streams and converts video | Your PC or NAS |
| **Home** | Your household's own web app, users and profiles | Your PC or NAS |
| **Hub** `pallidium.cz` | Accounts, friends, sharing and access from anywhere. Nothing to install | Run by us |
| **Relay** | Carries your video to you when you are away | A rented server (VPS) |
| **Apps** *(planned)* | Phone, tablet and Google TV | Android |

```mermaid
flowchart LR
  subgraph YOURS["At home"]
    DISKS[("Your films<br/>and series")] --> SERVER["Server"]
    SERVER --- HOME["Home"]
  end
  subgraph NET["Internet"]
    HUB["Hub<br/>pallidium.cz"]
    RELAY["Relay"]
  end
  YOU["You at home"] --> HOME
  AWAY["You away<br/>or a friend"] --> HUB
  SERVER -.- HUB
  SERVER == video ==> RELAY == video ==> AWAY
```

## Pick your setup

| You want | You install |
|---|---|
| Just use it from anywhere, managed on the web | **Server** + a hub account |
| Keep it all at home, no public account | **Server** + **Home** |
| Both: a household at home and access from outside | **Server** + **Home** + hub account |
| The same, with your own fast path for video | add a **Relay** |

Each one is explained in [Choose your setup](docs/setups.md).

## Built with

Java and FFmpeg for the server side, React for the web app, PostgreSQL for the hub, an embedded database for Server and Home,
Docker for NAS and relay installs, native installers for Windows, Linux and macOS.

## Get it

Releases will be published on this repository and offered at **[get.pallidium.cz](https://get.pallidium.cz)**.

---

<sub>This product uses the TMDB API but is not endorsed or certified by TMDB. © 2026 Petr Bednář. All rights reserved.</sub>

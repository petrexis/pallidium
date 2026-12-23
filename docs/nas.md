# Pallidium on a NAS

[Back to the start](../README.md)

> Not released yet. This is how it will work; the compose files are published with the first release.

On a NAS, the Server and the Home are **two separate Docker apps**. Run only the Server, or both.

## What you need

- A NAS that runs Docker Compose apps (for example TrueNAS SCALE), 64-bit x86 or ARM
- At least 2 GB of RAM for both apps together
- A folder for your media and one data folder for each app. The media folder can be mounted read-only; a folder you want to add to with your own download tools must be writable

## The images

| App | Image | Port to publish |
|---|---|---|
| Server | `ppetrbednar/pallidium-server` | `38443` (media and control panel) |
| Home | `ppetrbednar/pallidium-home` | `8443` (the web app) |

Always use an exact version number as the tag. Updating means changing that number; nothing updates by itself.

## The steps

1. Choose the name and address your household will type, for example `nas.local`.
2. Install the **Server** app from its compose file, then open its panel and set a password with the setup code from the log.
3. Install the **Home** app the same way and create the household administrator.
4. Pair the Server to the Home with the code the Server shows.
5. Install your household certificate on phones, TVs and Cast devices, so that they connect without warnings.

## Good to know

- Video conversion needs processor or graphics power; a small NAS handles one conversion at a time.
- Each app backs up its database before an update changes it.
- To use it from outside, pair the Server with a [hub account](setups.md#c-home-and-hub-together). No router changes are needed.

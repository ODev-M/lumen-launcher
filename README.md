<div align="center">

<img src="img/logo.svg" width="110" alt="Ory Launcher logo">

# Ory Launcher

**A lightweight, free Minecraft: Java Edition launcher for Linux.**
Black, white, and out of your way.

![Platform](https://img.shields.io/badge/platform-Linux-ffffff?labelColor=000000)
![Rust](https://img.shields.io/badge/built%20with-Rust%20%2B%20Tauri-ffffff?labelColor=000000)
![Price](https://img.shields.io/badge/price-free-ffffff?labelColor=000000)
![Status](https://img.shields.io/badge/status-in%20development-ffffff?labelColor=000000)

<img src="img/home.png" width="900" alt="Ory Launcher home screen">

</div>

---

## What is Ory Launcher?

Ory (short for Ory Launcher) is a small desktop launcher that keeps your Minecraft instances, mods, worlds and skins in one clean interface. The engine is written in Rust and the window uses Tauri, so it stays light.

## Features

| | |
|---|---|
| **Instances** | Separate instances, each with its own version, mods, worlds, screenshots, settings and icon (any block from the game, or your own image). |
| **Mod loaders** | Vanilla, Fabric, Quilt, Forge and NeoForge. |
| **Modrinth built in** | Search and install mods, modpacks, resource packs and shaders, update everything in one click, and get a warning before installing a mod that clashes with one you already have. |
| **Locker** | Your account's current skin, your own saved outfits, a 3D skin editor with mirror mode and layers, and your cape. |
| **Share** | Export an instance as a `.mrpack` and send it to a friend. |
| **World backups** | Automatic backups when you close the game, with one-click restore that never overwrites. |
| **Statistics** | Time played, the last 7 days, and per-instance totals. |
| **Discord** | Optional "Playing …" status. |
| **Two languages** | English and Spanish. |

## Screenshots

### Instance page
<img src="img/instance.png" width="900" alt="An instance with its content and settings">

### Locker and skin editor
<img src="img/skins.png" width="900" alt="The locker with the account skin and saved outfits">

### Settings
<img src="img/settings.png" width="900" alt="Settings with account, memory, color and language">

## Signing in

- You sign in with **your own Microsoft account** using Microsoft's official **device code flow**: you type a code on Microsoft's website, so Ory never sees your password.
- Ory uses the Xbox and Minecraft services only to **check that you own the game**, load your profile and start it.
- Tokens are stored **only on your computer**.
- Playing the full game **requires owning Minecraft: Java Edition**. Without signing in you can only open the official demo mode. There is no offline or cracked mode.
- Mojang has approved this application's ID for its API allow list.

## Status

Ory Launcher is in active development. A `.deb` package for Debian, Ubuntu and Pop!_OS is being prepared.

---

<div align="center">
<sub>Ory Launcher is an independent project. It is <b>not an official Minecraft product</b> and is not approved by or associated with Mojang or Microsoft.<br>
Minecraft and its textures belong to Mojang AB. Mod names and icons belong to their authors.</sub>
</div>

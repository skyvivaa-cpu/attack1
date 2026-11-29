# Attack1

A personal Minecraft: Java Edition launcher for competitive PvP, made by IXLAW.

Attack1 is built for low input latency and steady frame rates in vanilla PvP without lowering the game's graphics. It is a personal project for my own use and is not distributed.

## What it does

- Signs in with a Microsoft account (Microsoft → Xbox Live → Minecraft services); offline mode for single player.
- Installs Minecraft 26.3, the Fabric loader and Mojang's own Java runtime, verifying every file.
- Ships a small pinned set of client-side performance mods (Sodium, Lithium, FerriteCore, ImmediatelyFast, EntityCulling, MoreCulling, ModernFix, Krypton and others). Graphics settings stay vanilla.
- Tunes the Java garbage collector for short pauses and runs the game at a higher CPU priority.
- Launches straight into the main menu or joins a server directly.
- Lets me browse and add extra mods and resource packs from Modrinth.

## What it does not do

No gameplay advantages: no reach, aim, auto-clicking, fullbright or anything else that breaks server rules.

## Built with

Rust (Tauri) for the launcher, plain HTML/CSS/JS for the interface.

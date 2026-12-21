# AquaticApp

AquaticApp is a desktop launcher for **Minecraft: Java Edition** (Windows). It manages game
instances, mods and accounts in one place, with an ocean-themed interface.

> **Unofficial project.** AquaticApp is not affiliated with, endorsed by, or approved by
> Mojang, Microsoft, or Modrinth. Its interface is inspired by Modrinth App. Minecraft is a
> trademark of Mojang Synergies AB.

## Download

Get the latest installer from the **[Releases](../../releases)** page.

The installer is not code-signed, so Windows SmartScreen may show a warning.
Click **More info -> Run anyway**. A SHA-256 checksum is published with every release so you can
verify the file.

## Features

- **Instances:** create separate instances with their own game version, loader
  (Vanilla, Fabric, Quilt, Forge, NeoForge), memory setting and icon or custom image.
- **Mods:** search and install mods from the Modrinth API (files are verified by SHA-1),
  add local `.jar` files, enable, disable or delete them.
- **Import:** bring mods and settings from Modrinth App profiles, any game folder, or `.mrpack` files.
- **Accounts:** Microsoft sign-in (device code flow) and local offline accounts.
  Several accounts can run at the same time.
- **Skins for offline accounts:** client-side, using the CustomSkinLoader mod.
- **Optional In-Game Account Switcher:** a third-party mod from Modrinth with its own sign-in,
  can be turned off in Settings.
- **Logs and themes:** launcher and game output in one place, selectable colour themes.

## Accounts and authentication

- **Microsoft accounts:** sign-in uses the OAuth 2.0 device code flow with a public client
  (application ID `f0de7043-26ad-4279-93cf-4035008a222e`). No client secret is stored in the app.
  Access to the Minecraft Services API is

# AquaticApp

**AquaticApp** is a desktop launcher for **Minecraft: Java Edition** built with Electron, React, TypeScript, Tailwind CSS, and Vite. The project focuses on a responsive ocean-themed interface, structured instance management, and clean separation between UI and main-process authentication logic.

## Overview

Modern Minecraft setups often involve multiple game versions, modloaders, and configuration profiles. AquaticApp is designed to keep those workflows organized in a single Windows desktop application while keeping authentication flows isolated in the Electron main process.

## Planned & Core Capabilities

- **Instance Management:** Create, organize, and launch isolated Minecraft: Java Edition profiles and game directories.
- **Mod & Asset Organization:** Manage mods, resource packs, and per-instance settings without polluting the base installation.
- **Microsoft Account Authentication:** Planned OAuth2 / public client sign-in flow using Microsoft Entra ID (Azure) application registration (`f0de7043-26ad-4279-93cf-4035008a222e`) to obtain Minecraft Services tokens for legitimate account holders.
- **Diagnostics & Logs:** Surface launcher and game output logs to simplify troubleshooting for users.

## Architecture Notes

- **Renderer (`src/renderer` / React + TypeScript + Tailwind):** Views, instance cards, settings panels, and state presentation.
- **Main Process (`src/main` / Electron):** IPC handlers, filesystem/instance orchestration, and authentication integration.
- **Build Tooling:** Vite for fast frontend bundling and Electron packaging workflows.

## Security & Compliance

- No client secrets are embedded in desktop builds (public client flow configuration).
- Intended to follow Minecraft EULA and API Usage Guidelines; account authentication is scoped to official Microsoft sign-in once allowlisted.

## Project Status & Roadmap

- UI shell and core desktop structure are in active development.
- Microsoft Services API allowlisting is pending review.
- Future milestones include refined instance presets, automated integrity checks, and Windows installer packaging.

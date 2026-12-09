# SomeMinecraft

**SomeMinecraft** is a bilingual (Arabic / English) desktop launcher for **Minecraft: Java Edition**, built in Rust with Tauri 2. It is designed to make managing modded Minecraft simple for Arabic-speaking players, with a full right-to-left Arabic interface alongside English.

> Status: in active development. This repository is the project's public home page; releases will be published here when ready.

![Home](screenshot-home.png)

## What it does

- **Microsoft account sign-in** — players sign in with their own Microsoft account (OAuth2 authorization code + PKCE, loopback redirect). Game ownership is verified through Minecraft Services before launching. **Original accounts only — there is no offline/cracked mode.**
- **Isolated profiles** — every modpack and setup lives in its own profile/instance with its own game directory, mods, and settings.
- **Mod loaders** — Vanilla, Fabric, Quilt, Forge, and NeoForge preparation built in.
- **Content store** — browse and install mods, shaders, resource packs, and modpacks from Modrinth (CurseForge support in progress), with automatic dependency resolution and file verification.
- **Cosmetics** — character customization that is visible to other SomeMinecraft users.
- **Arabic-first experience** — full Arabic UI with RTL layout, Arabic crash analysis, and an Arabic content library, switchable to English instantly.

![Store](screenshot-store.png)

## Screenshots

| Profiles | Settings |
| --- | --- |
| ![Home](screenshot-home.png) | ![Settings](screenshot-settings.png) |

## Technology

- Rust core (profiles, downloads, loaders, launch, authentication)
- Tauri 2 desktop shell (Windows / Linux)
- Microsoft Entra app registration for sign-in; Minecraft Services API used solely for authentication and ownership verification

## Disclaimer

SomeMinecraft is an independent project and is not affiliated with Mojang Studios or Microsoft. Minecraft is a trademark of Mojang Synergies AB. A legitimate copy of Minecraft: Java Edition is required to play.

---

# SomeMinecraft — بالعربي

لانشر ماين كرافت بالعربي والإنجليزي، مبني بـ Rust. بروفايلات مستقلة لكل مودباك، متجر مودز وشادرات وريسورس باك من Modrinth، دعم Fabric وForge وNeoForge وQuilt، وكوزمتيكس بتظهر لمستخدمي اللانشر. تسجيل الدخول بحساب Microsoft الأصلي فقط — مفيش وضع مكرك.

المشروع قيد التطوير حاليًا، والإصدارات هتتنشر هنا لما تجهز.

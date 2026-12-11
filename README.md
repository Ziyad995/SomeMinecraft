# SomeLauncher

> **Independence notice:** SomeLauncher is an independent third-party application, not affiliated with or endorsed by Minecraft, Mojang Studios, or Microsoft. A legitimate copy of Minecraft: Java Edition is required to play. Sign-in is with a Microsoft account only, and game ownership is verified before every launch — there is no offline play, no local username, and no cracked mode.

**SomeLauncher** is an independent bilingual (Arabic / English) desktop launcher for **Minecraft: Java Edition**, built in Rust with Tauri 2. It is designed to make managing modded Minecraft simple for Arabic-speaking players, with a full right-to-left Arabic interface alongside English.

> Status: in active development. This is an updated local copy of the project's public materials; it has not been published yet in this batch. Releases will be published when ready.
>
> Contact: ziyadalaa95@gmail.com

![Home](screenshot-home.png)

## What it does

- **Microsoft account sign-in only** — players sign in with their own Microsoft account (OAuth2 authorization code + PKCE, loopback redirect through the system browser), then Xbox Live → XSTS → Minecraft Services. Game ownership (entitlements + profile) is verified **before every launch**. **Original accounts only — no offline play, no local username, no cracked mode.**
- **Isolated profiles** — every modpack and setup lives in its own profile/instance with its own game directory, mods, and settings.
- **Mod loaders** — Vanilla, Fabric, Quilt, Forge, and NeoForge preparation built in.
- **Content store** — browse and install mods, shaders, resource packs, and modpacks from Modrinth and CurseForge, with automatic dependency resolution and file verification.
- **Visual-only cosmetics** — character customization visible to other SomeLauncher users. **No capes** — no third-party capes, even for launcher users only.
- **Arabic-first experience** — full Arabic UI with RTL layout, Arabic crash analysis, and an Arabic content library, switchable to English instantly.

![Store](screenshot-store.png)

## Screenshots

| Profiles | Settings |
| --- | --- |
| ![Home](screenshot-home.png) | ![Settings](screenshot-settings.png) |

| Character (visual-only cosmetics, no capes) | Store |
| --- | --- |
| ![Character](screenshot-character.png) | ![Store](screenshot-store.png) |

## Technology

- Rust core (profiles, downloads, loaders, launch, authentication)
- Tauri 2 desktop shell (Windows / Linux)
- Microsoft Entra app registration for sign-in; Minecraft Services API used solely for authentication and ownership verification

## Disclaimer

SomeLauncher is an independent third-party project and is not affiliated with or endorsed by Minecraft, Mojang Studios, or Microsoft. Minecraft is a trademark of Mojang Synergies AB. A legitimate copy of Minecraft: Java Edition is required to play. Contact: ziyadalaa95@gmail.com

---

# SomeLauncher — بالعربي

> **تنبيه الاستقلال:** SomeLauncher تطبيق مستقل من طرف ثالث، غير تابع لـ Minecraft أو Mojang Studios أو Microsoft وغير معتمد منهم. اللعب يتطلب نسخة شرعية من Minecraft: Java Edition، وتسجيل الدخول بحساب Microsoft فقط مع التحقق من الملكية قبل كل تشغيل — لا يوجد لعب بدون اتصال ولا اسم مستخدم محلي ولا وضع مكرك.

لانشر مستقل بالعربي والإنجليزي للعبة Minecraft: Java Edition، مبني بـ Rust مع Tauri 2. بروفايلات مستقلة لكل مودباك، متجر مودز وشادرات وريسورس باك من Modrinth وCurseForge، دعم Fabric وForge وNeoForge وQuilt، وكوزمتيكس بصرية فقط بتظهر لمستخدمي اللانشر — بدون كابات (capes) إطلاقًا.

المشروع قيد التطوير حاليًا، ودي نسخة محلية محدثة من المواد العامة لم تُنشر بعد في هذه الدفعة. التواصل: ziyadalaa95@gmail.com

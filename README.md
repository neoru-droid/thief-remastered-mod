<!-- NEORU_EN_START -->
[Русский ↓](#user-content-ru) · [English Showcase](https://neoru-droid.com/en/games/thief-remastered/)

# Thief: The Dark Project Remastered - Garrett's Stash Mod Menu v1.1.3 [EN / RU]

In-game mod menu (+24) and standalone Cheat Engine table (+17) for **Thief: The Dark Project Remastered** (verified on Steam build `27330325`, Windows and Steam Deck). All releases are open to everyone; support on [Boosty](https://boosty.to/cd_tixo) is voluntary.

**[Video demo, screenshots & download on the Showcase](https://neoru-droid.com/en/games/thief-remastered/)**

Mirror: [GitHub Releases](https://github.com/neoru-droid/thief-remastered-mod/releases/latest) · Optional support & patch alerts: [Boosty](https://boosty.to/cd_tixo/posts/dbe332a7-cc30-4a99-807e-0db97b700c33)

![Garrett's Stash v1.1.3 cover](docs/cover_wide_en.png)

## Download

- **[Thief_Remastered_ModMenu_v1.1.3.zip](https://github.com/neoru-droid/thief-remastered-mod/releases/latest/download/Thief_Remastered_ModMenu_v1.1.3.zip)** (in-game menu + bilingual `.CT`) · [VirusTotal (0 / 67)](https://www.virustotal.com/gui/file/78093af6bea05ba3dc3bf04677dd57f078bfbd1be159e588bd3d614a70bfc361) · [version.dll VT (0 / 69)](https://www.virustotal.com/gui/file/198e26f7cf45642259f3798d89c3369e760721e30b2b3f16f6de41c103678927)
- **[Thief_The_Dark_Project_Remastered_v1.1.3.CT](https://github.com/neoru-droid/thief-remastered-mod/releases/latest/download/Thief_The_Dark_Project_Remastered_v1.1.3.CT)** (standalone English Cheat Engine table) · [VirusTotal (0 / 60)](https://www.virustotal.com/gui/file/cd738a24f34bb50bb34b9cdf5e8e2777538eb9a97e2bb562896859474c04f16d)

`SHA-256`:
- `Thief_Remastered_ModMenu_v1.1.3.zip`: `78093af6bea05ba3dc3bf04677dd57f078bfbd1be159e588bd3d614a70bfc361`
- `version.dll`: `198e26f7cf45642259f3798d89c3369e760721e30b2b3f16f6de41c103678927`
- `Thief_The_Dark_Project_Remastered_v1.1.3.CT`: `cd738a24f34bb50bb34b9cdf5e8e2777538eb9a97e2bb562896859474c04f16d`

## Features

- **Stealth & AI:** Light Gem 0% or dim twilight cap, quiet footsteps, instant guard alert reset, freeze AI guards, god mode, infinite underwater air, and noclip flight.
- **Quiver & Gear:** infinite arrows and consumables, instant lockpicking, free pre-mission shop, 2D Loot ESP markers through walls (value & distance in EN/RU + SelfIllum), honest mission loot collector via `FrobExecute` (counts into HUD & mission `Total` without the 16-item cap), +500 gold button, and direct spawning for all arrow types, bombs, mines, potions, and lockpicks.
- **Beacons & Sandbox:** 3 teleport beacons with position rollback, unstick player, game speed, player speed, jump boost, damage multiplier, one-hit kill, full health restore, Ghost / Full Quiver presets, and full panic reset (`Alt+0`).

## Screenshots

| Stealth & AI (EN) | Quiver & Gear (EN) |
| :---: | :---: |
| ![Stealth & AI tab in English](docs/screenshots/05_stealth_tab_en.png) | ![Quiver & Gear tab in English](docs/screenshots/06_quiver_tab_en.png) |

| Live 3D Quiver & Dark Light Gem | Cheat Engine Table (.CT) |
| :---: | :---: |
| ![Live 3D gameplay with spawned water arrows and 0% light gem](docs/screenshots/08_live_3d_quiver.png) | ![Cheat Engine table with live AOB addresses](docs/screenshots/10_cheat_engine_ct.png) |

## Installation

### Windows
1. Copy `version.dll` from the archive into the game folder next to `Thief1Remastered.exe`.
2. Launch the game and press **F1** (or **L3 + R3** on a controller; **ESC** closes the menu, **Alt+0** resets all patches).
3. To uninstall, delete `version.dll`. Saves and game files remain untouched.

### Steam Deck / Linux (Proton)
1. Copy `version.dll` next to `Thief1Remastered.exe`.
2. Add to Steam Launch Options:
   ```text
   WINEDLLOVERRIDES="version=n,b" %command%
   ```
3. Press **F1** or **L3 + R3** in-game.
<!-- NEORU_EN_END -->

---

<a id="user-content-ru"></a>

# Тайник Гарретта: мод-меню и .CT таблица для Thief: The Dark Project Remastered

Мод-меню (+24) и отдельная таблица Cheat Engine (+17) для Steam-версии **Thief: The Dark Project Remastered** (сборка `27330325`, Windows и Steam Deck).

**[Видео-демо, скриншоты и файлы на витрине](https://neoru-droid.com/games/thief-remastered/)**

Mirror: [GitHub Releases](https://github.com/neoru-droid/thief-remastered-mod/releases/latest) · Обновления и поддержка: [Boosty](https://boosty.to/cd_tixo/posts/dbe332a7-cc30-4a99-807e-0db97b700c33) · [Telegram @neoru_droid](https://t.me/neoru_droid)

![Обложка мод-меню «Тайник Гарретта» для Thief: The Dark Project Remastered](docs/cover_wide.png)

## Что внутри

- **Тень и стража:** Светокристалл 0% или сумрак, тихие шаги, сброс тревоги, заморозка стражи, бессмертие, бесконечный воздух под водой и полёт сквозь стены.
- **Колчан и снаряжение:** бесконечные стрелы и расходники, быстрый взлом замков, бесплатная лавка перед миссией, 2D-подсветка лута сквозь стены (золотые маркеры с ценой и расстоянием + подсветка моделей), честный сбор добычи миссии через движок с зачётом в HUD и статистику (`Total`), +500 золота и выдача любых стрел, бомб, мин, зелий и отмычек прямо в инвентарь.
- **Маяки и песочница:** 3 маяка телепорта с откатом позиции, кнопка освобождения при застревании, скорость мира и Гарретта, сила прыжка, множитель урона, убийство с одного удара, полное лечение, пресеты «Призрак» и «Весь колчан», плюс полный сброс всех правок (**Alt+0**).

## Скриншоты из игры

![Вкладка «Тень и Стража»: профиль «Призрак» и чёрный Светокристалл 0% у поместья Баффорда](docs/screenshots/01_stealth_tab_ru.png)

![Вкладка «Колчан и Снаряжение»: +500 золота, выдача стрел и бесконечный колчан](docs/screenshots/02_quiver_tab_ru.png)

![Вкладка «Маяки и Телепорт»: сохранённый Маяк 1 и полёт сквозь стены](docs/screenshots/03_beacons_tab_ru.png)

![Вкладка «Песочница и Урон»: скорость бега 1.25x и урон 2x](docs/screenshots/04_sandbox_tab_ru.png)

## Установка

### Windows
1. Откройте папку с игрой рядом с `Thief1Remastered.exe` и скопируйте туда `version.dll` из архива.
2. Запустите игру и нажмите **F1** или **L3 + R3** на геймпаде (закрыть: **ESC** или **F1**, быстрые клавиши: **Alt+1..8**, полный сброс: **Alt+0**).
3. Чтобы убрать мод, просто удалите `version.dll`. Сейвы и файлы игры не меняются.

### Steam Deck / Linux (Proton)
1. Скопируйте `version.dll` рядом с `Thief1Remastered.exe`.
2. Добавьте в параметры запуска Steam:
   ```text
   WINEDLLOVERRIDES="version=n,b" %command%
   ```
3. В игре откройте окно через **F1** или **L3 + R3**.

## Таблица Cheat Engine (.CT)

В релизе лежит отдельная таблица `.CT` с теми же основными функциями. Работает без `version.dll`, при отключении галочек всё чисто возвращается обратно.

---

Страница игры и каталог: https://neoru-droid.com/games/thief-remastered/
Обновления в Telegram: https://t.me/neoru_droid
Поддержка на Boosty: https://boosty.to/cd_tixo

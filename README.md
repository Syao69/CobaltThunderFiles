# Cobalt Thunder

Сборка Cobalt Thunder (Minecraft 1.21.1, NeoForge 21.1.268) с автообновлением.

## Как установить

Скачай [`launcher/CobaltThunder_Setup.exe`](launcher/CobaltThunder_Setup.exe) и запусти. Установщик спросит, какой у тебя лаунчер:

| Лаунчер | Что делает установщик | Обновление |
|---|---|---|
| **Modrinth App** | создаёт на рабочем столе файл `.mrpack` и открывает его в Modrinth App | запусти установщик снова и импортируй новый файл |
| **CurseForge** | создаёт на рабочем столе архив для импорта (моды CurseForge скачает сам) | то же |
| **TLauncher** | кладёт моды в `%APPDATA%\.minecraft`, ставит NeoForge 21.1.268 (если найдёт Java 21) | запусти установщик снова — старые версии удалятся сами |
| **Legacy Launcher** | то же, в `%APPDATA%\.tlauncher\legacy\Minecraft\game` | то же |
| **Нет лаунчера** | ставит Prism Launcher со сборкой и ярлык «Cobalt Thunder» | **само**, перед каждым запуском |

Через Prism (вариант «нет лаунчера») — первый раз: «Аккаунты» → «Добавить Microsoft», войти, выбрать «Cobalt Thunder» → «Запустить». Дальше просто открывай ярлык.

## Что внутри

- `pack/` — описание сборки в формате [packwiz](https://packwiz.infra.link/): моды берутся прямо с CurseForge.
- `files/` — мод Battleground (bgrooms).
- `launcher/` — установщик (`CobaltThunder_Setup.exe`) и лаунчер на основе Prism (`CobaltThunder.exe`).

# Cobalt Thunder

Сборка Cobalt Thunder (Minecraft 1.21.1, NeoForge 21.1.268) с автообновлением.

## Как установить

Скачай [`launcher/CobaltThunder_Setup.exe`](launcher/CobaltThunder_Setup.exe) и запусти. Откроется окно установщика: выбери лаунчер и нажми «Установить» — дальше всё само.

| Лаунчер | Что делает установщик | Обновление |
|---|---|---|
| **Modrinth App** | скачивает сборку и открывает окно импорта в Modrinth App (одно нажатие «Установить») | запусти установщик снова |
| **CurseForge** | сам создаёт профиль «Cobalt Thunder» в «Мои модпаки» со всеми модами | запусти установщик снова |
| **TLauncher** | кладёт моды в `%APPDATA%\.minecraft`, сам ставит Java 21 и NeoForge 21.1.268 | запусти установщик снова — старые версии удалятся сами |
| **Legacy Launcher** | то же, в `%APPDATA%\.tlauncher\legacy\Minecraft\game` | то же |
| **Нет лаунчера** | ставит Prism Launcher со сборкой и ярлык «Cobalt Thunder» | **само**, перед каждым запуском |

Чужие моды из общей папки `mods` (TLauncher/Legacy) не удаляются, а переносятся в `mods_off_cobalt`.

Через Prism — первый раз: «Аккаунты» → «Добавить Microsoft», войти, выбрать «Cobalt Thunder» → «Запустить». Дальше просто открывай ярлык.

## Что внутри

- `pack/` — описание сборки в формате [packwiz](https://packwiz.infra.link/): моды берутся прямо с CurseForge.
- `files/` — мод Battleground (bgrooms).
- `launcher/` — установщик (`CobaltThunder_Setup.exe`) и лаунчер на основе Prism (`CobaltThunder.exe`).

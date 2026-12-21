# Last Dawn — Minecraft Bedrock Add-on

Исходный проект «Последний Рассвет» для Minecraft Bedrock 26.71.

## Исходники

Полный исходный проект хранится в архиве [LastDawn_source-1.zip](./LastDawn_source-1.zip).
Внутри находятся каталоги `BP/`, `RP/`, `docs/`, `tools/`, скрипт `build.py` и UUID-файл `uuids.json`.

## Автоматическая сборка

GitHub Actions автоматически распаковывает архив, собирает и проверяет пакеты при каждом push в `main`/ `master`, а также при pull request. Сборку можно запустить вручную во вкладке **Actions → Build Last Dawn packs → Run workflow**.

Готовые файлы доступны в артефакте **LastDawn-packs** у завершённого запуска:
- `LastDawn.mcaddon`
- `LastDawn_BP.mcpack`
- `LastDawn_RP.mcpack`
- `PACKAGING_REPORT.md`

Чтобы создать GitHub Release с этими файлами, опубликуйте тег вида `v0.2.1`.

## Важно

Workflow использует `python build.py --pack-only`: он упаковывает и проверяет существующие `BP/` и `RP/`, не перегенерируя игровой контент. Логика, квесты, баланс, предметы, мобы и текстуры не изменяются.

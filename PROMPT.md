Делаем скин Simpless для синтезатора <НАЗВАНИЕ> (The Usual Suspects).
Приложены: DESIGN.md (стиль, читать первым), skin-kit.zip (общие спрайты, шрифт, скрипты), исходный скин <имя>.zip.

Исходные данные:
- Цвет панелей: <например, приглушённый цвет железа / hex>
- Логотип и названия секций: из исходного скина
- Начни со страницы: <Main / Osc / ...>

Правила:
1. Стиль строго по DESIGN.md: палитра, рамка 14 dp (сверху 24), зазоры 14 dp, Gabarito, .txt 24 dp / 400, красный без свечения.
2. Все id плагина (xtKnob, xtButton, xtLed, dropdown и т.д.) не менять, классы с префиксом simp_.
3. Регуляторы выравнивать по подписям: центр на 89 dp выше центра подписи.
4. Сдвигать элементы только по дереву (tools/shift_toplevel.py), не по отступам. Надписи на фоне с кольцами переносить через tools/move_text.py.
5. Работай по одной странице, показывай результат, дальше только после моего ответа.
6. Отвечай коротко, без длинных объяснений. Присылай только изменённые файлы, не весь архив.
7. В конце обнови DESIGN.md (журнал решений) и README шаблон из skin-kit/template.

---
Процесс релиза (The Usual Suspects / Simpless):

Ветвление:
- Фиксы/фичи в ветку `xenia-<name>` от `main`
- Коммит, пуш, PR → merge в `main`

Тег и релиз:
- Тег формата: `xenia/v<MAJOR>.<MINOR>.<PATCH>` (например `xenia/v0.3.0`)
- Пуш тега запускает `.github/workflows/release.yml`
- Workflow: собирает ZIP из `Simpless_Xenia/`, встраивает скриншоты из `release/xenia/screenshots/`, берёт заметки из `release/xenia/v<VER>.md`

Скриншоты:
- Класть в `release/xenia/screenshots/` как `01.png`, `02.png`... (перезаписывать при новом релизе)
- В release notes `release/xenia/v<VER>.md` плейсхолдер `<!-- Screenshots added automatically... -->` заменится на inline `<img>` теги

Release notes шаблон: `release/template.md` → копировать в `release/xenia/v<VER>.md`, заменить `{SYNTH}`, `{VERSION}`, `{AUTHOR}`

PROJECT_LOG.md (локальный, в .gitignore): добавлять сессию после каждого этапа (ветка, коммиты, что сделано)
DESIGN.md: добавлять записи в «Журнал решений» (таблица v<VER> | дата | решение)

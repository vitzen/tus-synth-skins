# PROJECT LOG

## Обзор проекта

Репозиторий `tus-synth-skins` предназначен для создания скинов для VST-синтезаторов компании **The Usual Suspects**.

Первый скин — **Simpless** для синтезатора **Xenia**. Расположен в папке `Simpless_Xenia`.

Общие идеи дизайна, распространяемые на все скины, описаны в `DESIGN.md`.

## Скин Simpless (Xenia)

### Автор
Vitalii Zenkov (KYOTO) — kyotochillout@gmail.com

### Версия
0.1

### Описание
Clean, minimal re-design интерфейса Xenia. Цель — спокойный, неперегруженный вид, при котором каждый элемент управления легко считывается. Вместо busy hardware-style графики — набор softly rounded панелей на тёмном фоне.

### Структура папки `Simpless_Xenia/`

| Файл / папка | Назначение |
|---|---|
| `README.txt` | Описание скина, авторские права, контакты, palette, compatibility, installation, font, inspiration, modifications |
| `Simpless.rml` | Разметка интерфейса (RML, 785 строк): корневое тело, все страницы (Osc, Mod, Arp/FX, Multi, Wave, Patch Manager), элементы управления и их позиции |
| `Simpless.rcss` | Таблица стилей (RCSS, 1027 строк): спрайт-листы, классы ручек, кнопок, светодиодов, выпадающих списков, цветовая палитра |
| `bgMain.png` | Фоновое изображение корневого окна (3352×2008) |
| `pgOsc.png`, `pgMod.png`, `pgArp.png`, `pgMulti.png`, `pgWave.png`, `pgPatchManager.png` | Фоновые изображения страниц |
| `kbMainBi*.png`, `kbMainKT*.png`, `kbMainUni*.png`, `kbRedUni*.png`, `kbWavetable*.png` | Спрайт-листы ручек (разные стили/размеры) |
| `lbPlayParams_page*.png` | Спрайт-лист больших ручек (octave/semi/quality) |
| `btBrowser.png` | Кнопка патч-менеджера |
| `btWaveEditor.png` | Кнопка волнового редактора |
| `buttonLEDclick.png` | Кнопки переключения страниц |
| `simp_button*.png` | Кнопки основного стиля (обычные, плюс/минус, красные плюс/минус, малые) |
| `led.png`, `ledMidi.png` | Светодиоды (обычные и MIDI) |
| `f1Type*.png` | Иконки типов фильтра F1 |
| `Gabarito-VariableFont_wght.ttf` | Шрифт Gabarito (SIL Open Font License) |
| `OFL-Gabarito.txt` | Лицензия шрифта Gabarito |

### Дизайн (из DESIGN.md / README.txt)

- **Внешний вид:** каждая секция (осцилляторы, волны, микшер, фильтры, обертки, модуляционные слоты и т.д.) на своей округлой панели с тёмной заголовком-вкладкой.
- **Ручки:** простые кремовые колпачки с тонкой тиковой обводкой, значение читается за один взгляд.
- **Текст:** тонкий, дружелюбный шрифт Gabarito.
- **Выпадающие списки и кнопки:** тот же округлый тёмный стиль.
- **Активные состояния:** красные светодиоды и кнопки.
- **Палитра:** мягкий медный-оранжевый для панелей (оттенок couleurs Xenia), кремовый текст/элементы, тёмная рамка вокруг всего окна, красный как единственный акцент для включённого.
- **Совместимость:** сохранены element IDs и структура, которые ожидает плагин, поэтому все страницы (Main, Mod, Arp/FX, Multi, Wave, Patch Manager) работают как в дефолтном скине; все контролы находятся там, где плагин их ищет.

### Установка
Положить папку `Simpless` в директорию `skins` плагина Xenia и выбрать "Simpless" в меню скинов.

### Классы стилей (Simpless.rcss)

Спрайт-листы: `btBrowser`, `kbMainBi_page0`, `kbMainKT_page0`, `kbMainUni_page0`, `kbRedUni_page0`, `kbWavetable_page0`, `lbPlayParams_page0`, `lbPlayParams_page1`, `ledMidi`, `led`, `buttonLEDclick`, `simp_button`, `simp_button_minus`, `simp_button_plus`, `simp_button_red_minus`, `simp_button_red_plus`, `simp_button_small`.

Классы UI: `.btBrowser`, `.knob`…`.knob5`, `.led`, `.ledMidi`, `.list`, `.grid`, `.pm-infopanel`, `.listentry`, `.gridentry`, `.pm-hlayout`, `.pm-info-headline`, `.pm-info-name`, `.pm-info-text`, `.pm-status`, `.pm-vlayout`, `.pm-count`, `.txt`, `.txt1`, `.txt2`, `.buttonLEDclick`, `.simp_button` (все варианты), `body`, `input.text`, скроллбары, `tree`, `treenode`.

### Страницы (Simpless.rml)

1. **Root / главное окно** — MIDI-LED, кнопки страниц (Main, Mod, Arp/FX, Multi, Wave, Patch Manager), Part Select (8 частей), Save, Multi Mode, Main Volume, 4 playing-parameter секции (knob1/knob2/knob3 варианты).
2. **pageOsc** (tabpage 0) — Oscillator 1/2, Wave 1/2, Mixer, Amplifier, Quality, Filters (F1/F2), Filter Envelope, LFOs 1/2, Amp Envelope.
3. **pageMod** (tabpage 2) — 16 Modulation Slots (Source/Dest/Amount), Free Envelope, Modifiers, Control Delay, Wave Envelope (8 стадий), Glide.
4. **pageArp** (tabpage 3) — Arpeggiator (Mode, Clock, Pattern, Direction, Order, Velocity, Tempo, Range, Reset), 16 пользовательских паттернов, Pattern Length, Effects (Chorus, Flanger, AutoWah, Overdrive, AmpMod, Delay), Glide, Detune, DePan, Play Parameters, Patch Parameters, Main Volume.
5. **pageMulti** (tabpage 4) — 8 мульти-частей (MI0…MI7): Transpose, Detune, Key Low/High, Velo Lo/Hi, Pan, Volume, Midi Channel, Output, Enabled.
6. **pageWave** (tabpage 5) — Wave Editor: Wave Tables, Wave Control Table, Waves, Wave Editor (Preview, Save, Frequency, Phase).
7. **pagePatchManager** (tabpage 1) — Part Select, Patch Manager, 8 частей с Volume/Pan, PatchName, контейнер patchmanager (template `patchmanager`).

### Ход работы

- `b83b338` — Add .gitignore
- `3eb587f` — Initial commit
- `341841f` — Hide HOWTORELEASE.md via gitignore
- `87bf78f` — Format crypto donation addresses as list
- `75f1f79` — Add Vavra skin in-development note
- `e2593a4` — Fix screenshots row layout: same line, width 220
- `8100f29` — Update author section with social links, remove dev/license sections
- `37dd916` — Author icons with brand colors
- `4dd05e9` — Remove list bullets from author links
- `1eadb6a` — Add icons to author social links
- `8100f29` — Update author section with social links, remove dev/license sections
- `7908ce7` — Add comprehensive README with donate/support section (Russian → English)
- `90a9f1d` — Width 550 + document screenshot URL issue in HOWTORELEASE.md
- `d16cee1` — Remove table, inline images side by side without borders
- `732db81` — Initial release workflow
- `836d906` — Redraw logo block with right border and rounded corners (bgMain.png)

В дальнейшем в этот файл будут вноситься записи о работе со всеми скинами проекта.

---

## 📝 Session 2 (2026-11-19): Release workflow & README setup

### Что сделано

#### Release Workflow (`.github/workflows/release.yml`)
- Триггер: `push tags */v*.*.*` (например, `xenia/v0.1.0`)
- Использует `softprops/action-gh-release@v1` для создания релиза
- Собирает ZIP через `scripts/build_zip.py`
- Вставляет скриншоты в release body через инлайн `<img>` (без таблицы)

#### Проблема: таблицы и borders в release body
- **Причина:** GitHub Action runner обрезает inline `style` в HTML-таблицах
- **Решение:** заменили таблицы на инлайн `<img>` теги (горизонтально, через пробел)
- `width="550"` для release body (2 картинки в ряд)

#### Проблема: скриншоты друг над другом в README
- **Причина:** 3×280px = 840px не влезает в контейнер GitHub (~700px)
- **Решение:** `width="220"`, 3 картинки в одной строке через пробел

#### README.md (финальная структура)
- Заголовок + описание
- For Musicians
- Installation
- Screenshots (3 в ряд, без рамок, inline images)
- Support (GitHub Sponsors + crypto list)
- Author (ссылки с иконками simple-icons)
- In Development (Vavra)

#### .gitignore
- `HOWTORELEASE.md` скрыт (внутренняя шпаргалка, не для публичного репо)
- `release/` и `scripts/` НЕ скрывать — нужны для workflow

#### Теги
- `xenia/v0.1.0` создан и запушен
- After: manual make repo public

---

## 📋 UNIVERSAL SKIN PROMPT (используется для каждого нового скина)

> **Делаем скин Simpless для синтезатора `<НАЗВАНИЕ>` (The Usual Suspects).**
> **Приложены:** `DESIGN.md` (стиль, читать первым), `skin-kit.zip` (общие спрайты, шрифт, скрипты), исходный скин `<имя>.zip`.
>
> **Исходные данные:**
> - Цвет панелей: `<например, приглушённый цвет железа / hex>`
> - Логотип и названия секций: из исходного скина
> - Начни со страницы: `<Main / Osc / ...>`
>
> **Правила:**
> 1. Стиль строго по `DESIGN.md`: палитра, рамка 14 dp (сверху 24), зазоры 14 dp, Gabarito, `.txt` 24 dp / 400, красный без свечения.
> 2. Все id плагина (`xtKnob`, `xtButton`, `xtLed`, `dropdown` и т.д.) не менять, классы с префиксом `simp_`.
> 3. Регуляторы выравнивать по подписям: центр на 89 dp выше центра подписи.
> 4. Сдвигать элементы только по дереву (`tools/shift_toplevel.py`), не по отступам. Надписи на фоне с кольцами переносить через `tools/move_text.py`.
> 5. Работай по одной странице, показывай результат, дальше только после моего ответа.
> 6. Отвечай коротко, без длинных объяснений. Присылай только изменённые файлы, не весь архив.
> 7. В конце обнови `DESIGN.md` (журнал решений) и `README` шаблон из `skin-kit/template`.

---

## 📝 Session 3 (2026-11-24): Logo block right border fix

### Что сделано

- **bgMain.png** — логоблок Simpless_Xenia narrowed by ~30px on the right edge
- Добавлена чёрная вертикальная граница с скруглёнными углами справа от логотипа
- Старый цвет медной области сохранен слева от новой границы

### Файл
- `Simpless_Xenia/bgMain.png` — изменен, коммит `836d906` в ветке `xenia-bug-fix`

---

## 📝 Session 4 (2026-11-30): Xenia GUI fixes & creator copyright

### Что сделано

- **Simpless.rml** — мелкие визуальные правки GUI
- **bgMain.png** — визуальные корректировки фона
- **btWaveEditor.png** — обновлена кнопка волнового редактора
- Добавлен копирайт создателя скина
- Обновлены скриншоты в `release/xenia/screenshots/`

### Файлы
- `Simpless_Xenia/Simpless.rml`
- `Simpless_Xenia/bgMain.png`
- `Simpless_Xenia/btWaveEditor.png`
- `release/xenia/screenshots/01-06.png`
- Коммит `fbb6723` в ветке `xenia-gui-fixes`

---

## 📝 Session 5 (2026-11-30): Vavra skin start

### Что сделано

- Создана ветка `vavra` от `main`.
- Папка `Simpless_Vavra/` с готовым скином v0.1 (Vavra): панель `#a9672f`, шрифт `Simpless LCD Mono`, страницы Osc/Mix, Filter/Env, LFO/Mod, FX/Arp, Multi, Patch Manager.
- Обновлены `DESIGN.md` (раздел 6, журнал решений) с данными по Vavra.

### Файлы
- `Simpless_Vavra/*`
- `DESIGN.md`

---

## 📝 Session 7 (2026-12-04): Osirus skin v0.1

### Что сделано

- Создана ветка `skin-simpless-osirus` от `main`.
- Папка `Simpless_Osirus/` с готовым скином v0.1 (Osirus): панель `#3d3c42` (тёмный графит), шрифт `Gabarito`, страницы Osc, LFO, FX, Arp, Patch Browser, Multi.
- 16 частей в Multi-режиме (вместо 8 у Xenia/Vavra).
- Размер окна: 3342 × 1993 dp, страницы 2740 × 1525 dp со смещением left: 588dp, top: 454dp.
- Все элементы (id, структура) сохранены для совместимости с плагином.
- Обновлены `DESIGN.md` (раздел 6, 6.1, 6.2, журнал решений) с данными по Osirus.

### Файлы
- `Simpless_Osirus/*` (36 файлов: Simpless.rml, Simpless.rcss, bgMain.png, pageOsc.png, pageLfo.png, pageFx.png, pageArp.png, pagePatchBrowser.png, pageMulti.png, спрайт-листы регуляторов, кнопок, лампочек, шрифт Gabarito, лицензии)
- `DESIGN.md`

---

## 📝 Session 8 (2026-12-05): Xenia v0.4.0 — minor GUI fixes

### Что сделано

- **Simpless.rml** — мелкие визуальные правки
- **pgOsc.png**, **pgArp.png**, **pgPatchManager.png** — обновлены страницы
- Обновлены скриншоты в `release/xenia/screenshots/`

### Файлы
- `Simpless_Xenia/Simpless.rml`
- `Simpless_Xenia/pgOsc.png`
- `Simpless_Xenia/pgArp.png`
- `Simpless_Xenia/pgPatchManager.png`
- `release/xenia/screenshots/01-06.png`
- Коммиты `1fb2510`, `840207c` в ветке `xenia-some-gui-fixes`
- Релиз: `xenia/v0.4.0`

---

## 📝 Session 9 (2026-12-08): NodalRed2X skin (Simpless_NodalRed2X)

### Что сделано

- Проиндексирована папка `Simpless_NodalRed2X/` — скин **Simpless** для синтезатора **NodalRed2X** (The Usual Suspects), версия 0.1.0.
- Ветка для разработки создана от `main` (имя с пробелами не прошло валидацию git, создано пользователем отдельно).

### Файлы
- `Simpless_NodalRed2X/Simpless.rml` — 510 строк, разметка интерфейса (RML): корень 3342×1724 dp, `rootScale="0.5"`, 3 страницы (`page_1_main` tabpage 0, `page_2_browser` tabpage 1, `page_3_perf` tabpage 2), версия `1.3.2.13` (строка 504).
- `Simpless_NodalRed2X/Simpless.rcss` — 1218 строк, стили: 14 `@spritesheet` (btBrowser, kbMainBi/ KT/ Uni/ RedUni/ Wavetable_page0, lbPlayParams_page0/1, ledMidi, led, buttonLEDclick, simp_button/ minus/ plus/ red_minus/ red_plus/ small, knobSens), классы UI (`.btBrowser`, `.knob`…`.knob5`, `.led`, `.ledMidi`, `.simp_button` варианты, `.txt`/`.txt1`…`.txt6`, `.sliderH`, `.settings-root`, `.simp_lcd_name`, `.simp_lcd_value`), цветовая палитра.
- `Simpless_NodalRed2X/README.txt` — описание, автор Vitalii Zenkov (KYOTO), контакты, лицензия Gabarito, инструкция установки.
- `Simpless_NodalRed2X/Gabarito-VariableFont_wght.ttf` + `OFL-Gabarito.txt` — шрифт Gabarito (SIL OFL).
- Изображения: `background.png`, `panel_1_main.png`, `panel_1_main_lfo2.png`, `panel_1_main_arpeggiator.png`, `panel_2_browser.png`, `panel_3_perf.png`, спрайт-листы кнопок/LED/слайдеров, клавиатуры `kbMainBi/ KT/ Uni/ RedUni/ Wavetable`, регуляторы `lbPlayParams_page0/1`.

### Дизайн
- **Внешний вид:** секции на округлых панелях с тёмными заголовками-вкладками, мягкий приглушённый красный для панелей, кремовый текст (`#fbf1e4`), акцент `#8f4d25`, активные состояния — красные LEDs/кнопки.
- **Ручки:** классы `knob` (128 frames, `knobSens_`), `knob1`/`knob2`/`knob3`/`knob4`/`knob5` (90 frames, разные спрайт-листы).
- **Палитра:** фон панелей `#1c120c`, текст `#fbf1e4`/`#f5cd92`, выделение `#8f4d25`.
- **Совместимость:** element IDs и структура сохранены для плагина NodalRed2X; установка — папка `skins`, выбор "Simpless" в меню скинов.

### Файлы
- `Simpless_NodalRed2X/*` (39 файлов)

## Скин Simpless (JE-8086)

### Автор
Vitalii Zenkov (KYOTO) — kyotochillout@gmail.com

### Описание
Скин Simpless для синтезатора JE-8086 в стиле серии Simpless: мягкие скруглённые панели на тёмном фоне, кремовый текст, красный акцент, шрифт Gabarito. Поддерживает режимы Keyboard/Rack, страницы Main/Patch Browser/Voice Mod, Arpeggiator.

### Структура папки `Simpless_Je8086/`

| Файл / папка | Назначение |
|---|---|
| `Simpless.rml` | Разметка интерфейса (RML): глобальный блок, страницы Main/Patch Browser/Voice Mod, Arp |
| `Simpless.rcss` | Таблица стилей (RCSS): спрайт-листы, классы ручек/кнопок/светодиодов, цветовая палитра |
| `bgMain.png`, `pgMain.png`, `pgBrowser.png`, `pgVoice.png` | Фоновые изображения страниц |
| `ovRack.png`, `ovKbd.png`, `ovRackTop.png`, `ovKbdTop.png` | Оверлеи rack/keyboard |
| `kbMainUni*.png`, `kbMainBi*.png`, `kbMainKT*.png`, `kbRedUni*.png`, `kbWavetable*.png` | Спрайт-листы ручек |
| `lbPlayParams*.png` | Большие ручки |
| `simp_button*.png`, `buttonLEDclick.png`, `btBrowser.png`, `btWaveEditor.png` | Кнопки |
| `led.png`, `ledMidi.png` | Светодиоды |
| `slider*.png`, `sliderFill*.png` | Слайдеры |
| `Gabarito-VariableFont_wght.ttf`, `OFL-Gabarito.txt` | Шрифт Gabarito (SIL OFL) |

### Особенности
- Контекстные подсказки (FocusedParameterTooltip) отключены: элемент с классом `txt2` скрыт через RCSS (`display: none`).
- Панель цвета `#3a4660` (сине-серый).
- Окно 3600 × 2008 dp.

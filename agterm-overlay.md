# agterm overlay: всё в одном месте

Конспект того, что мы разобрали: как открывать программы и HTML-страницы в overlay agterm, чем отличаются полноэкранный режим и плавающая панель, как работает HTML + JS и мост `agterm.request`, какие есть горячие клавиши.

## Содержание

- [Что такое overlay](#что-такое-overlay)
- [Базовый запуск](#базовый-запуск)
- [Скриншоты](#скриншоты)
- [Что можно открыть](#что-можно-открыть)
- [Полный экран или плавающая панель](#полный-экран-или-плавающая-панель)
- [Программы в overlay: nano и revdiff](#программы-в-overlay-nano-и-revdiff)
- [HTML + JavaScript и мост к agterm](#html--javascript-и-мост-к-agterm)
- [HUD — пассивная плашка](#hud--пассивная-плашка)
- [Горячие клавиши](#горячие-клавиши)
- [Шпаргалка команд](#шпаргалка-команд)
- [Файлы в этой папке](#файлы-в-этой-папке)

## Что такое overlay

Overlay — это слой внутри пейна терминала agterm, а не отдельное окно macOS. Он бывает двух видов:

- **полноэкранный** — закрывает весь пейн сессии (по умолчанию);
- **плавающая панель** — центрированная «модалка» поверх сессии, сессия видна за ней (`--size-percent`, `--width`, `--height`).

В overlay может работать программа (nano, vim, revdiff, htop, любой скрипт) или открываться страница/документ: HTML, URL, Markdown, текст/лог, картинка, PDF.

Пока overlay открыт, сессия под ним продолжает жить. Процесс overlay закрывается, когда завершается команда (для HTML-страницы — когда её закрыли вручную).

## Базовый запуск

Внутри agterm доступны переменные окружения:

- `AGTERM_ENABLED=1`
- `AGTERM_SESSION_ID` — id текущей сессии
- `AGTERM_SOCKET` — путь к сокету управления
- `AGTERM_WINDOW_ID` / `AGTERM_WORKSPACE_ID`

Почти всегда нужно явно указывать свою сессию, иначе команда попадёт в активную (чужую) сессию:

```bash
agtermctl session overlay open "nano file.txt" --target "$AGTERM_SESSION_ID" --follow
```

- `--target "$AGTERM_SESSION_ID"` — в какой сессии открыть overlay. Без него берётся `active`.
- `--follow` — переключить пользователя на эту сессию после открытия. Без него overlay откроется тихо в фоне.
- `--pane left|right` — overlay только поверх одной половины сплита (всегда полноэкранный для этого пейна).
- `--background-color "#rrggbb"` — свой фон overlay.
- `--wait` — не закрывать overlay после выхода команды (ждать нажатия клавиши).
- `--block` — дождаться завершения и вернуть exit code / результат (для программы или HTML-страницы с `submit`).

> **Важно про PATH.** Команда overlay запускается через `sh -c` с GUI-окружением agterm, где обычно нет `/opt/homebrew/bin` и других путей из `.zshrc`. Поэтому либо абсолютный путь, либо обёртка в login-shell:
>
> ```bash
> agtermctl session overlay open "zsh -lc 'htop'" --target "$AGTERM_SESSION_ID"
> agtermctl session overlay open "/opt/homebrew/bin/revdiff HEAD~1 HEAD" --target "$AGTERM_SESSION_ID"
> ```
>
> Иначе бинарник не находится: `zsh:1: command not found`, exit 127, overlay мигает и исчезает.

## Скриншоты

### HTML-страница в overlay

![HTML-страница в overlay](screenshots/01-html-overlay.png)

`hello-overlay.html`, открытый как плавающая панель (`--html ... --size-percent 70 --follow`). На полосе сверху — имя файла, заголовок страницы и кнопка закрытия. Страница подхватывает цвета темы agterm через CSS-переменные.

### nano

![nano в overlay](screenshots/02-nano.png)

`nano` с файлом `nano-demo.txt` — полноэкранный overlay (без `--size-percent`). Сверху видна строка файла, снизу — подсказки `^O` сохранить, `^X` выйти.

### revdiff — обзор диффа

![revdiff: config.yaml](screenshots/03-revdiff-config.png)

`revdiff HEAD~1 HEAD` в репозитории `~/Web/mihomo`: слева дерево изменённых файлов, справа дифф `config.yaml` с подсветкой добавленных строк, снизу статус-бар.

### revdiff — inline-аннотация

![revdiff: Engine.swift и аннотация](screenshots/04-revdiff-engine.png)

`revdiff` с открытой inline-аннотацией на `Engine.swift`. Аннотации сохраняются в overlay и не меняют сам репозиторий.

## Что можно открыть

| Что | Команда |
|---|---|
| Программа | `agtermctl session overlay open "cmd args" --target "$AGTERM_SESSION_ID"` |
| HTML-файл | `... session overlay open --html FILE [--js]` |
| URL / dev-сервер | `... session overlay open --url http://localhost:5173/ --js --follow` |
| Markdown | `... session overlay open --markdown README.md` |
| Текст / исходник | `... session overlay open --text file.swift --line 42` |
| Лог с live-хвостом | `... session overlay open --text app.log --follow-file --tail 5000` |
| Картинка | `... session overlay open --image shot.png` |
| PDF | `... session overlay open --pdf doc.pdf` |
| Интерактивный выбор | `... session overlay open --html picker.html --block` |

HTML-страница может быть:

- обычной статикой без скриптов;
- со скриптами (`--js`) и мостом `agterm.request`;
- с навигацией по флагам `--navigation`, `--persistent`, `--browse`, `--accept-files`;
- без верхней полосы (`--chromeless`), тогда закрывать её нужно через `⌘W`, `session overlay close` или свою кнопку;
- в режиме компаньона или отдельной вкладки-страницы (`--companion` / `--page`) вместо слота overlay.

## Полный экран или плавающая панель

Это решает не тип содержимого, а флаг размера:

- **без флага** — полноэкранный overlay (nano, revdiff в наших примерах);
- **`--size-percent N`** (1–100) — плавающая панель на N% сессии (HTML-демки мы открывали с `--size-percent 70` и `75`);
- **`--width` / `--height`** в пунктах — точные размеры панели;
- **`--full`** в `resize` — вернуть полноэкранный режим.

Для HTML-страницы с полосой сверху к высоте добавляется 29pt полосы. Без `--size-percent` страница тоже занимает весь пейн.

```bash
# открыть HTML как модалку
agtermctl session overlay open --html demo.html --js --size-percent 75 \
  --target "$AGTERM_SESSION_ID" --follow

# программа тоже может быть плавающей
agtermctl session overlay open "revdiff HEAD~1 HEAD" --size-percent 75 \
  --target "$AGTERM_SESSION_ID"

# поменять размер уже открытого overlay
agtermctl session overlay resize --size-percent 60 --target "$AGTERM_SESSION_ID"
agtermctl session overlay resize --full --target "$AGTERM_SESSION_ID"
```

Управление без перетаскивания:

- **скрыть/показать, не закрывая**: `agtermctl session overlay hide|show|toggle` или `⇧⌘J`;
- **закрыть**: `agtermctl session overlay close` или `⌘W`;
- **перезагрузить HTML-страницу после правки файла**: `agtermctl session overlay reload --target "$AGTERM_SESSION_ID"`.

**Перетаскивать overlay нельзя.** Он не отдельное окно macOS, а слой внутри терминала: у него нет свободной позиции на экране. Нет и команды move. Привязка только к сессии или половине сплита (`--pane left|right`; с `--size-percent` не сочетается — pane-overlay всегда полный, но можно открыть два независимых overlay на левой и правой половине).

## Программы в overlay: nano и revdiff

### nano

```bash
# демо-файл лежит в examples/nano-demo.txt
agtermctl session overlay open "nano $HOME/Desktop/agterm-overlay-guide/examples/nano-demo.txt" \
  --target "$AGTERM_SESSION_ID" --follow
```

Внутри работают обычные клавиши nano: стрелки, `Ctrl+O` — сохранить, `Ctrl+X` — выйти. При выходе overlay закрывается сам.

### revdiff

Ставится через Homebrew:

```bash
brew install revdiff
```

Показ диффа последнего коммита в репозитории `~/Web/mihomo`:

```bash
agtermctl session overlay close --target "$AGTERM_SESSION_ID" 2>/dev/null || true

agtermctl session overlay open \
  "zsh -lc 'cd ~/Web/mihomo && /opt/homebrew/bin/revdiff HEAD~1 HEAD'" \
  --target "$AGTERM_SESSION_ID" --follow
```

Надёжнее вызывать по абсолютному пути или через `zsh -lc`, потому что в GUI PATH нет `/opt/homebrew/bin` — иначе получим `zsh:1: command not found: revdiff`.

Внутри revdiff: дерево файлов, диффы, `?` — помощь, `q` — выход, можно оставлять inline-аннотации.

## HTML + JavaScript и мост к agterm

Без `--js` страница рендерится как статика, скрипты выключены. С `--js` работают скрипты и появляется объект `agterm` с методом `request`.

```bash
agtermctl session overlay open --html page.html --js --size-percent 75 \
  --target "$AGTERM_SESSION_ID" --follow
```

### agterm.request

```js
const res = await agterm.request('tree');
const tree = res.tree; // ВАЖНО: ответ обёрнут в { tree: ... }
const sessions = (tree.workspaces || []).flatMap(w => w.sessions || []);
```

Метод возвращает промис с результатом команды (`result` из ответа agtermctl). То есть `agterm.request('tree')` возвращает `{ tree: { workspaces: [...], ... } }`, а не сам tree.

Можно передавать аргументы и target:

```js
await agterm.request('session.overlay.close');
await agterm.request('session.rename', { args: { name: 'Новое имя' } });
```

Из страницы можно переключать сессии, переименовывать, ставить статус, закрывать overlay и т.д. Без `--js` доступен другой путь — теги `data-agterm` без скриптов.

### Кнопки без JS через data-agterm

```html
<button type="button" data-agterm="session.select" data-agterm-target="3F2A">api</button>

<button type="button" data-agterm="session.overlay.close">Закрыть</button>

<form data-agterm="session.rename">
  <input name="name">
  <button>Переименовать</button>
</form>
```

### Выбор через --block

```bash
choice=$(agtermctl session overlay open --html picker.html --block \
  --target "$AGTERM_SESSION_ID" --follow)
# exit 0 — submitted: {"pageID":"...","outcome":"submitted","value":"main"}
# exit 2 — dismissed (закрыли без выбора)
# exit 1 — ошибка
```

`picker.html`:

```html
<button type="button" data-agterm="session.overlay.submit"
        data-agterm-args='{"value":"main"}'>main</button>
```

### Тема и оформление

Страница получает CSS-переменные темы agterm:

- `--agterm-background`, `--agterm-foreground`
- `--agterm-color-0` … `--agterm-color-15` (1 красный, 2 зелёный, 3 жёлтый, 4 синий, 5 маджента, 6 циан; 8–15 — яркие)

Их не нужно объявлять у себя — наоборот, не переопределяй `--agterm-*`. Для полей и рамок удобно `color-mix`:

```css
body { background: var(--agterm-background, Canvas); color: var(--agterm-foreground, CanvasText); }
.card {
  background: color-mix(in srgb, var(--agterm-foreground, #fff) 6%, transparent);
  border: 1px solid color-mix(in srgb, var(--agterm-foreground, #fff) 16%, transparent);
}
```

### Прочее по HTML-страницам

- `--navigation` — кнопки назад/вперёд/перезагрузить/открыть в браузере/показать в Finder (для Markdown — переходы по ссылкам на соседние `.md`).
- `--chromeless` — убрать верхнюю полосу (только для `--html` или loopback `--url`); закрывать тогда `⌘W` или своей кнопкой с `data-agterm="session.overlay.close"`.
- `--persistent` — общее постоянное хранилище cookies/localStorage для `--url`-страниц.
- `--browse` — разрешить `--url`-странице уходить на другие сайты.
- `--accept-files` (с `--js`) — принимать пути файлов, брошенных на страницу (событие `agterm:files`).
- `--cwd DIR` — дать локальной HTML-странице доступ к файлам внутри `DIR` (нельзя `/` и домашнюю папку).
- `--url` для локального dev-сервера: `--js http://localhost:5173/`.
- Если страница открыта на другой Mac-презентере, её bridge-запросы идут обратно на исходную сессию.

Примеры-страницы из нашей демонстрации лежат в `examples/`:

- `examples/hello-overlay.html` — статичная страница с карточкой, градиентом и подсказками.
- `examples/html-js-demo.html` — часы, canvas-анимация, счётчик и кнопка «Запросить tree() у agterm».

### Полезные команды для текстовых страниц

```bash
# поиск по открытой текстовой/логовой странице
agtermctl session overlay search ERROR --target "$AGTERM_SESSION_ID"
agtermctl session overlay search --next --target "$AGTERM_SESSION_ID"
agtermctl session overlay search --close --target "$AGTERM_SESSION_ID"

# лог: follow, обёртка строк, JSONL
agtermctl session overlay follow toggle --target "$AGTERM_SESSION_ID"
agtermctl session overlay wrap toggle --target "$AGTERM_SESSION_ID"
agtermctl session overlay expand toggle --target "$AGTERM_SESSION_ID"

# шаги по изменениям в .diff/.patch
agtermctl session overlay changes --next --target "$AGTERM_SESSION_ID"
agtermctl session overlay files --go 1 --target "$AGTERM_SESSION_ID"
```

## HUD — пассивная плашка

HUD — небольшое пассивное сообщение поверх сессии (сессия остаётся активной и типируемой). Он занимает тот же слот, что и overlay: если открыть одно, другое заменяется. В отличие от overlay, у HUD есть якоря `position` (центр, углы, края), но перетаскивания тоже нет.

## Горячие клавиши

### Общие для overlay

| Клавиши | Действие | Action в keymap.conf |
|---|---|---|
| `⌘⇧J` | Скрыть/показать overlay, не закрывая его (View ▸ Show/Hide Overlays) | `toggle_overlay` |
| `⌘W` | Закрыть overlay в фокусе; если его нет — закрыть сессию | `close_session` |
| `⌘⇧Return` | Зум терминала: показать сессию под overlay, не убивая его | `toggle_terminal_zoom` |
| `⌃⌘F` | Полноэкранный режим окна | `toggle_fullscreen` |

Нюансы:

- `⌘⇧J` скрывает и программные, и страничные overlay; процесс/страница продолжают работать. Слот остаётся занятым — новый overlay туда открыть нельзя, пока старый не закроешь.
- `⌘W` закрывает overlay того пейна, что в фокусе. Если overlay открыт на другой половине сплита, `⌘W` закроет сессию/обычное поведение.
- Для `--chromeless`-страницы так же работает `⌘W` или `session overlay close`.

### Внутри HTML/текстовых страниц

| Клавиши | Действие |
|---|---|
| `/` или `⌘F` | Поиск по текстовой/логовой странице |
| `n` / `N` | Следующее / предыдущее совпадение |
| `Esc` | Очистить поиск / выйти из поля, иначе закрыть страницу |
| `w` | Включить/выключить перенос строк |
| `e` | Развернуть/свернуть JSONL |
| `F` | Вкл/выкл follow у лога |
| `G` / `End` | Вниз и следить за логом |
| `g` / `Home` | Наверх |
| `]` / `[` | Следующее/предыдущее изменение в diff-странице |
| `f` | Список файлов `.diff`/`.patch` |

### В программных overlay

Клавиши уходят самой программе: в nano — `Ctrl+O`/`Ctrl+X`, в revdiff — `?`/`q`. Управление самим overlay (`⌘⇧J`, `⌘W`) работает как обычно.

### Перебиндить под себя

`~/.config/agterm/keymap.conf`:

```
map cmd+shift+k toggle_overlay
map cmd+shift+x close_session
```

Посмотреть текущие и проверить, что применилось:

```bash
agtermctl keymap list          # resolved keymap + live menu equivalents
agtermctl keymap reload        # перечитать keymap.conf
agtermctl keymap check FILE    # проверить файл на ошибки
```

Полезные действия из `keymap list`: `cmd+shift+j → toggle_overlay`, `cmd+w → close_session`, `cmd+d → toggle_split`, `cmd+j → toggle_scratch`, `ctrl+cmd+s → toggle_sidebar`, `ctrl+shift+p → command_palette`, `ctrl+p → session_palette`.

## Шпаргалка команд

```bash
# окружение
echo "$AGTERM_SESSION_ID" "$AGTERM_SOCKET"

# открыть программу
agtermctl session overlay open "nano file.txt" --target "$AGTERM_SESSION_ID" --follow
agtermctl session overlay open "zsh -lc 'cd ~/Web/mihomo && /opt/homebrew/bin/revdiff HEAD~1 HEAD'" \
  --target "$AGTERM_SESSION_ID" --follow

# HTML: статика и JS-демка
agtermctl session overlay open --html examples/hello-overlay.html --size-percent 70 \
  --target "$AGTERM_SESSION_ID" --follow
agtermctl session overlay open --html examples/html-js-demo.html --js --size-percent 75 \
  --target "$AGTERM_SESSION_ID" --follow

# документы и медиа
agtermctl session overlay open --markdown README.md --size-percent 95 \
  --target "$AGTERM_SESSION_ID"
agtermctl session overlay open --text main.go --line 42 --size-percent 95 \
  --target "$AGTERM_SESSION_ID"
agtermctl session overlay open --text app.log --follow-file --size-percent 95 \
  --target "$AGTERM_SESSION_ID"
agtermctl session overlay open --image shot.png --target "$AGTERM_SESSION_ID"
agtermctl session overlay open --pdf doc.pdf --target "$AGTERM_SESSION_ID"

# управление
agtermctl session overlay resize --size-percent 60 --target "$AGTERM_SESSION_ID"
agtermctl session overlay resize --full --target "$AGTERM_SESSION_ID"
agtermctl session overlay hide --target "$AGTERM_SESSION_ID"
agtermctl session overlay show --target "$AGTERM_SESSION_ID"
agtermctl session overlay toggle --target "$AGTERM_SESSION_ID"
agtermctl session overlay reload --target "$AGTERM_SESSION_ID"
agtermctl session overlay close --target "$AGTERM_SESSION_ID"
agtermctl session overlay result --target "$AGTERM_SESSION_ID"

# объёмный вывод HTML-страниц через --block
out=$(agtermctl session overlay open --html picker.html --block \
  --target "$AGTERM_SESSION_ID" --follow)
echo "exit=$? outcome=$out"
```

## Файлы в этой папке

```
agterm-overlay-guide/
├── agterm-overlay.md          ← этот конспект
├── screenshots/
│   ├── 01-html-overlay.png    ← HTML-страница в плавающей панели
│   ├── 02-nano.png            ← nano в полноэкранном overlay
│   ├── 03-revdiff-config.png  ← revdiff, обзор диффа config.yaml
│   └── 04-revdiff-engine.png  ← revdiff, Engine.swift с аннотацией
└── examples/
    ├── hello-overlay.html     ← статичная HTML-демка
    ├── html-js-demo.html      ← демка с JS и agterm.request('tree')
    └── nano-demo.txt          ← текстовый файл для nano
```

Оригиналы скриншотов оставлены на Рабочем столе без изменений, здесь — их копии с понятными именами.

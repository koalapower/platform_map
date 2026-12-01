# Platform Integration Map

🇷🇺 [Русский](#-русский) · 🇬🇧 [English](#-english)

---

# 🇷🇺 Русский

# Карта интеграций платформы

Интерактивная карта, которая показывает, как продукты связаны с центральной платформой (OSMP) и чем это полезно заказчику.

**Сайт:** `https://koalapower.github.io/platform_map/`

> Неофициальный проект сообщества. Не является официальным ресурсом вендора.

## Возможности

- **Граф «хаб и грани»** - платформа в центре, продукты вокруг, сгруппированы и окрашены по категориям.
- **Клик по продукту** - описание, скриншоты, полезные ссылки.
- **Клик по линии** - что даёт интеграция и какую задачу решает.
- **Визуальные обозначения** - пунктирная обводка = *часть платформы*, пунктирная линия = *планируется*.
- **Режим фокуса** - клик по центру показывает внутренние компоненты платформы.
- **RU / EN** - полная локализация: тексты, ссылки, категории, скриншоты.
- **Светлая / тёмная тема.**
- **Один файл, без сборки и зависимостей** - работает офлайн.

## Локальный запуск

Откройте `index.html` в любом современном браузере.

> Про офлайн: шрифт *Golos Text* подгружается с Google Fonts. Без интернета страница использует системный шрифт, всё остальное работает так же.

## Редактирование содержимого

Все данные находятся в начале блока `<script>` в `index.html`:

| Константа | Что содержит |
|---|---|
| `GROUPS` | Категории и принадлежность продуктов к ним |
| `PRODUCTS` | Карточки продуктов (узлы на орбите) |
| `CENTER_PRODUCT` | Карточка центральной платформы |
| `PLATFORM_COMPONENTS` | Внутренние компоненты для режима фокуса |
| `EDGES` | Интеграции (по одной на пару «продукт ↔ платформа») |

У каждого текстового поля есть две версии - `...Ru` и `...En`:

```js
{ product: 'SIEM', future: false,
  descRu: '...',  descEn: '...',
  imgRu: 'img/osmp-siem/main.png',
  imgEn: 'img/osmp-siem/main_en.png',      // скриншоты для каждого языка
  links: [
    { labelRu: '...', labelEn: '...',
      url:   'https://support.vendor.ru/...',
      urlEn: 'https://support.vendor.com/...' }   // необязательно; иначе берётся url
  ] }
```

- `future: true` → пунктирная линия (планируемая интеграция).
- `platform: true` (в `PRODUCTS`) → пунктирная обводка (часть платформы).
- В описаниях можно использовать `<b>…</b>` и `<br><br>`.
- Если поле `...En` не заполнено, показывается русский текст.

## Участие в проекте

Обратная связь и pull request'ы приветствуются: исправления описаний, битые ссылки, новые интеграции, новые версии, переводы. Если планируете крупное изменение - сначала откройте issue.

---

# 🇬🇧 English

# Platform Integration Map

An interactive map that shows how products connect to a central platform (OSMP) - and why that matters for the customer.

**Live:** `https://koalapower.github.io/platform_map/`

> Unofficial community project. Not an official vendor resource.

## What it does

- **Hub-and-spoke graph** - the platform in the center, products around it, grouped and color-coded by category.
- **Click a product** - description, screenshots, useful links.
- **Click a line** - what the integration does and which problem it solves.
- **Visual markers** - dashed ring = *part of the platform*, dashed line = *planned*.
- **Focus mode** - click the center to see the platform's internal components.
- **RU / EN** - full localization: texts, links, categories, screenshots.
- **Light / dark theme.**
- **Single file, no build, no dependencies** - works offline.

## Run locally

Open `index.html` in any modern browser. That's it.

> Offline note: the *Golos Text* font loads from Google Fonts. Without internet the page falls back to a system font; everything else works the same.

## Deploy on GitHub Pages

1. Make sure the main file is named `index.html` and sits in the repo root, next to the `img/` folder.
2. **Settings → Pages → Source:** *Deploy from a branch* → `main` / `(root)`.
3. Wait a minute, then open the URL shown on that page.

## Edit the content

All data lives at the top of the `<script>` block in `index.html`:

| Constant | What it holds |
|---|---|
| `GROUPS` | Categories and which products belong to them |
| `PRODUCTS` | Product cards (orbit nodes) |
| `CENTER_PRODUCT` | The central platform card |
| `PLATFORM_COMPONENTS` | Internal components shown in focus mode |
| `EDGES` | Integrations (one per product ↔ platform) |

Every text field has two versions - `...Ru` and `...En`:

```js
{ product: 'SIEM', future: false,
  descRu: '...',  descEn: '...',
  imgRu: 'img/osmp-siem/main.png',
  imgEn: 'img/osmp-siem/main_en.png',      // screenshots per language
  links: [
    { labelRu: '...', labelEn: '...',
      url:   'https://support.vendor.ru/...',
      urlEn: 'https://support.vendor.com/...' }   // optional; falls back to url
  ] }
```

- `future: true` → dashed line (planned integration).
- `platform: true` (in `PRODUCTS`) → dashed ring (part of the platform).
- `<b>…</b>` and `<br><br>` are supported inside descriptions.
- If an `...En` field is missing, the Russian text is shown instead .

## Contributing

Feedback and pull requests are welcome: fixes to descriptions, broken links, new integrations, new versions, translations. Open an issue first if you plan a bigger change.

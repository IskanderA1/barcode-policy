# Privacy Policy — Barcode Generator

_Last updated: 2026-06-17_

## English

**Barcode Generator** is a Chromium browser extension that renders
UPC-A, UPC-E, FNSKU, and Code128 barcodes by calling the
project's HTTPS API at `https://api.sellix.ru:8443`.

### Data the extension sends to the server

When you click "Generate", the extension sends:

- the **symbol type** (e.g. `EAN13`);
- the **input string** you typed (the barcode data);
- an **anonymous request ID** to correlate logs.

The server uses these values only to render the barcode image and to
enforce per-user quota. We do **not** collect names, emails, browsing
history, cookies, IP geolocation data, or any data unrelated to barcode
rendering.

### Data the extension stores locally

The extension stores in `chrome.storage` (on your device only):

- your UI preferences (selected symbol, appearance options);
- a **local history** of recently generated barcodes (metadata only —
  symbol + data — no images).

This data never leaves your device unless you explicitly trigger a new
"Generate" action, in which case only the symbol + data are sent.

### Transit and storage

All API calls use HTTPS (TLS 1.2+). Request logs on the server are
retained for **30 days** for abuse prevention and are then deleted.

### Third parties

We do not share any data with third parties, advertisers, or analytics
providers. There are no trackers in the extension.

### Permissions justification

- `storage` — saving UI preferences and local history on your device.
- `clipboardWrite` — the "Copy barcode" button.
- `downloads` — exporting the barcode as SVG or PNG.
- host permission `https://api.sellix.ru:8443/*` — the only network endpoint
  the extension talks to.

### Contact

Questions: <adiullov.iskander2000@gmail.com>.

---

## Русский

**Barcode Generator** — расширение для браузеров Chromium, которое
генерирует штрихкоды UPC-A, UPC-E, FNSKU и Code128,
обращаясь к HTTPS-API проекта по адресу `https://api.sellix.ru:8443`.

### Данные, которые расширение отправляет на сервер

При нажатии «Сгенерировать» отправляются:

- **тип символики** (например, `EAN13`);
- **введённая строка** (содержимое штрихкода);
- **анонимный идентификатор запроса** для корреляции логов.

Сервер использует эти данные только для рендеринга изображения
штрихкода и для подсчёта квоты. Мы **не собираем** имена, e-mail,
историю посещений, cookie, данные геолокации по IP и любые данные,
не относящиеся к генерации штрихкодов.

### Данные, которые расширение хранит локально

В `chrome.storage` (только на вашем устройстве):

- ваши настройки интерфейса (выбранная символика, параметры
  внешнего вида);
- **локальная история** недавно сгенерированных штрихкодов
  (только метаданные — символика + данные, без изображений).

Эти данные не покидают устройство, кроме случая, когда вы сами
нажимаете «Сгенерировать» — тогда отправляются только символика
и данные.

### Передача и хранение

Все обращения к API идут по HTTPS (TLS 1.2+). Логи запросов на сервере
хранятся **30 дней** для защиты от злоупотреблений, потом удаляются.

### Третьи стороны

Мы не передаём данные третьим сторонам, рекламным сетям или
аналитическим сервисам. В расширении нет трекеров.

### Обоснование разрешений

- `storage` — сохранение настроек интерфейса и локальной истории.
- `clipboardWrite` — кнопка «Скопировать штрихкод».
- `downloads` — экспорт штрихкода в SVG или PNG.
- host-разрешение `https://api.sellix.ru:8443/*` — единственный сетевой
  адрес, к которому обращается расширение.

### Контакты

Вопросы: <adiullov.iskander2000@gmail.com>.

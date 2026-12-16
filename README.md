# Browser Detection Lab

**Онлайн-демо:** [interview-ninja.com/browser-detection-lab](https://interview-ninja.com/browser-detection-lab)

**Browser Detection Lab** — открытый клиентский стенд на одном HTML-файле без трекеров, аналитики и серверной части. Позволяет проверить на практике, какие именно события и сигналы видит обычная веб-страница во время демонстрации экрана, созвона или браузерного тестирования.

Все проверки выполняются локально в вашем браузере. Данные никуда не отправляются.

---

## Что проверяет стенд

| Группа проверок | Браузерные API и события | Что фиксирует |
|---|---|---|
| **Фокус окна** | `window.blur`, `window.focus`, `document.hasFocus()` | Потеря и возврат фокуса активного окна браузера |
| **Видимость вкладки** | `visibilitychange`, `document.visibilityState` | Переключение на другую вкладку или сворачивание окна |
| **Клавиатура** | `keydown`, `keyup`, модификаторы | Утечка нажатий клавиш и горячих сочетаний на страницу |
| **Мышь и указатель** | `pointerleave`, `pointerenter`, `Pointer Lock` | Уход курсора за пределы окна и поведение блокировки указателя |
| **Ввод и буфер обмена** | `input`, `paste`, `copy`, `cut`, клики | Вставка текста, события ввода и взаимодействия с тестовым полем |
| **Захват экрана** | `navigator.mediaDevices.getDisplayMedia()` | Живой предпросмотр демонстрации всего экрана или окна + стоп-кадр |
| **Медиа, DOM и таймеры** | `enumerateDevices()`, таймеры, мутации DOM | Состояние медиаустройств, дрейф таймеров и диагностический отчёт **JSON v9** |

---

## Локальный запуск

Стенд не требует сборки, Node.js или внешних зависимостей — всё находится в одном файле [`index.html`](./index.html).

```bash
git clone https://github.com/appinterviewninja/browser-detection-lab.git
cd browser-detection-lab
python3 -m http.server 8080
```

После запуска откройте `http://localhost:8080` в браузере (для `getDisplayMedia` нужен `localhost` или `HTTPS`).

---

## Честные ограничения

Веб-страница работает в песочнице браузера. Стенд показывает ровно то, что доступно сайтам и браузерным системам прокторинга через стандартные Web API: он **не** сканирует список процессов ОС и не имеет доступа за пределы браузера.

---

## Связанные проекты

- **[Interview Ninja V3](https://github.com/appinterviewninja/interview-ninja-v3)** — официальный репозиторий релизов, changelog и контрольных сумм ИИ-помощника для технических собеседований ([interview-ninja.com](https://interview-ninja.com/)).

---

## English Summary

**Browser Detection Lab** is an open-source, zero-tracker, single-file client-side testbed that demonstrates what a web page can detect via standard Web APIs during screen sharing, video calls, and browser-based coding assessments (`window.blur`/`focus`, `visibilitychange`, `keydown`/`keyup`, `pointerleave`, clipboard events, `getDisplayMedia` screen capture preview, `enumerateDevices`, and local JSON v9 diagnostic export).

- **Live demo:** [https://interview-ninja.com/browser-detection-lab](https://interview-ninja.com/browser-detection-lab)
- **Run locally:** `python3 -m http.server 8080` and open `http://localhost:8080`
- **License:** [MIT](./LICENSE)

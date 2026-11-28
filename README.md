# MikroTik Scripts & Klipper Web Dashboards

В этом репозитории я собираю и храню скрипты для RouterOS (MikroTik) и автономные веб-дашборды для Klipper / Fluidd.

---

## 📡 Скрипты MikroTik (RouterOS)

### 1. Link Monitor ([link_monitor.rsc](link_monitor.rsc))
Скрипт для мониторинга состояния сетевого интерфейса. При переключении статуса (UP/DOWN) отправляет уведомление в Telegram.

### 2. BassDrive Manager ([bassDriveManager.rsc](bassDriveManager.rsc))
Основной скрипт для автоматической записи радио BassDrive на USB-флешку. Проверяет свободное место, получает название текущего шоу через API и управляет процессом записи.

### 3. BassDrive Recorder ([bassDriveRecorder.rsc](bassDriveRecorder.rsc))
Вспомогательный скрипт, который запускает `tool fetch` для захвата аудиопотока. Работает в паре с менеджером.

#### Как использовать скрипты MikroTik:
1. Скопируйте содержимое нужного `.rsc` файла.
2. Откройте терминал в WinBox или через SSH на вашем MikroTik.
3. Вставьте код или загрузите файл в `Files` и выполните `/import file-name.rsc`.
4. Настройте переменные (например, `botToken`, `userId` и т.д.) внутри скриптов под свои нужды.

---

## 📊 Веб-Дашборды Учёта Филамента и Виджеты Камер (Klipper / Fluidd)

Все HTML-страницы размещаются прямо в папке Fluidd на принтере (`~/fluidd/`) и подключаются по относительным ссылкам без указания IP-адресов.

### 1. Русский дашборд катушек филамента ([ruspools.html](ruspools.html))
* **Назначение**: Автономный учет расхода филамента по катушкам на русском языке.
* **Функционал**:
  * Считывает историю печатей напрямую из Moonraker API (`/server/history/list`).
  * Группирует катушки по наименованию в слайсере (формат: `id 1 Profile name W1000`).
  * **Учитывает реальный выдавленный филамент** (`job.filament_used`) из Klipper, а не абстрактный расчет слайсера (для отмененных печатей сгорают только реально выдавленные граммы).
  * Показывает индикатор остатка, метры, начальный вес, цвет катушки и дату последней печати.
  * Компактная верстка без горизонтального скролла для узких окон Fluidd.

### 2. English Filament Spool Tracker ([enspools.html](enspools.html))
* **Description**: Standalone English version of the Filament Spool Tracker dashboard for Fluidd/Klipper.
* **Features**: Pure English UI (`Used`, `Remaining`, `Start`, `Gauge`, `Last:`), real-time Moonraker API job history parsing, and exact extruded weight calculations.

### 3. GitHub Pages Spool Tracker ([spools.html](spools.html))
* **Назначение**: Универсальный онлайн-дашборд с полем ввода IP-адреса и WebSocket-фоллбэком для просмотра с любого устройства (ПК, смартфон).
* **Ссылка**: [https://safelogj.github.io/mikrotik_scripts/spools.html](https://safelogj.github.io/mikrotik_scripts/spools.html)

### 4. Виджет веб-камеры с радио Bassdrive 24/7 ([radiocam.html](radiocam.html))
* **Назначение**: Кастомная страница для виджета веб-камеры Fluidd.
* **Функционал**: Объединяет живой видеопоток с веб-камеры принтера (`/webcam/?action=stream`) и встроенный онлайн-плеер 24/7 Drum & Bass радио **Bassdrive.com** (с кнопками Play/Pause и ползунком громкости).

### 5. Виджет веб-камеры с ТВ-плеером Picture-in-Picture ([videocam.html](videocam.html))
* **Назначение**: Встраиваемый плеер HLS M3U8 видеопотоков прямо поверх камеры принтера.
* **Функционал**: Отображает видеопоток камеры и дочернее окно (480px PiP) с любимой HLS TV-трансляцией через библиотеку `HLS.js`.

#### Как установить дашборды на принтер (Fluidd):
1. Загрузите нужный `.html` файл во Fluidd в раздел **Конфигурация** (`~/printer_data/config/`).
2. В консоли PuTTY скопируйте файл в директорию Nginx:
   ```bash
   sudo cp ~/printer_data/config/ruspools.html ~/fluidd/ruspools.html
   ```
3. Во Fluidd добавьте новую камеру или веб-панель по относительной ссылке (например `ruspools.html`, `radiocam.html` или `videocam.html`).

---
*Дисклеймер: Все скрипты и веб-дашборды предоставляются "как есть". Перед использованием на продуктивных устройствах обязательно проверяйте их работу в тестовой среде.*

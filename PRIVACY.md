# Privacy

**English** · [По-русски](#приватность) · [Dynamic Audio](README.md) · [Permissions](SUPPORT.md#permissions)

Dynamic Audio has no account system, advertising or analytics. The author does not run a server that collects your activity. Some features contact third-party services directly from your Mac.

## On this Mac

- **Sound and camera.** The visualizer analyzes system sound as it plays. It does not save or upload audio. Mirror shows a live camera preview only while its tab is open, without recording.
- **Clipboard and shelf.** Clipboard history stays in memory. Pinned items persist on disk. You can exclude apps from history. The shelf keeps file references and may create local copies of temporary files. Sharing a file with AirDrop is your choice.
- **Calendar and Daylo.** The island reads events and plans locally to show reminders. Daylo plans are read-only. Opening a meeting link takes you to the meeting provider.
- **Claude Code and Codex.** Dynamic Audio reads local Codex session logs. With your approval, it adds hooks to Claude Code settings. These communicate through a local socket for your user account. Activity and usage limits are displayed locally. [Connection and removal](SUPPORT.md#agents)
- **Settings and history.** Preferences, listening statistics, diagnostic logs and caches are stored locally. [How to remove local data](SUPPORT.md#updates-and-removal)

## Online requests

A service receives a request only when the corresponding feature uses it. Lyrics and automatic update checks are enabled by default. As with any web request, a service can see the connecting IP address.

| Feature | Destination and data |
| --- | --- |
| Lyrics | Enabled providers receive the artist and title. LRCLIB can also receive album and duration. Other sources include NetEase Cloud Music and, after sign-in, Yandex Music. |
| Stage artwork | When **Sharp cover** is enabled and the artwork is small, the app looks up the artist and title. It tries Yandex Music if signed in, then Apple’s iTunes Search catalog if needed. It compares artwork locally. |
| Yandex Music | Sign-in happens on Yandex. The app stores an access token in the macOS Keychain and uses it for account, music and favorites requests. |
| Weather | Open-Meteo receives the city you enter, then that city’s coordinates for the forecast. The app does not need the Mac’s precise location. |
| Releases | GitHub receives requests for the latest version, release notes for a version or the archive you choose to download. |

Manage these options in **Settings** under **Lyrics**, **Music → Stage**, **Weather and Mac** and **About**. You can use the player without signing into Yandex Music.

## External links

[Tribute](https://web.tribute.tg/d/TQG) handles voluntary donations and payment details. The author may see information that Tribute shares, such as the amount and your message. [GitHub issues](https://github.com/5DHelLD5/dynamic-audio-releases/issues) are public. Remove personal information from screenshots and logs before posting. [Report a security issue privately](SECURITY.md).

---

# Приватность

[English](#privacy) · **Русский** · [Dynamic Audio](README.ru.md) · [Разрешения](SUPPORT.md#разрешения)

У Dynamic Audio нет своей системы аккаунтов, рекламы и аналитики. Автор не собирает данные о вашей работе на сервере. Для некоторых функций приложение обращается к сторонним сервисам напрямую с Mac.

## На этом Mac

- **Звук и камера.** Визуализатор анализирует системный звук во время воспроизведения. Запись звука не сохраняется и не отправляется в сеть. «Зеркало» показывает изображение с камеры только на открытой вкладке, без записи.
- **Буфер и полка.** История буфера хранится в памяти, закреплённые элементы — на диске. Отдельные приложения можно исключить из истории. Полка хранит ссылки на файлы и может создавать локальные копии временных файлов. Вы сами выбираете, что отправить через AirDrop.
- **Календарь и Daylo.** Остров читает события и планы на Mac, чтобы показывать напоминания. Планы Daylo остаются без изменений. При переходе по ссылке встречи открывается сервис видеосвязи.
- **Claude Code и Codex.** Dynamic Audio читает локальные журналы Codex. С вашего согласия приложение добавляет хуки в настройки Claude Code. Они передают события через локальный сокет вашей учётной записи. Действия и лимиты отображаются на Mac. [Подключение и отключение](SUPPORT.md#агенты)
- **Настройки и история.** Параметры приложения, статистика прослушивания, диагностические журналы и кеш хранятся на Mac. [Как удалить локальные данные](SUPPORT.md#обновление-и-удаление)

## Сетевые запросы

Приложение обращается к сервису, когда он нужен соответствующей функции. Поиск текстов и автоматическая проверка обновлений включены по умолчанию. Как и при любом веб-запросе, сервису виден IP-адрес подключения.

| Функция | Какие данные получает сервис |
| --- | --- |
| Текст песен | Включённые источники получают имя исполнителя и название трека. LRCLIB также может получить альбом и длительность. Среди других источников — NetEase Cloud Music и, после входа, Яндекс Музыка. |
| Обложка Сцены | Если включена **Чёткая обложка**, а исходное изображение маленькое, приложение ищет его по исполнителю и названию трека. После входа сначала запрашивает Яндекс Музыку, при необходимости — каталог Apple через iTunes Search. Сравнение изображений происходит на Mac. |
| Яндекс Музыка | Вход проходит на странице Яндекса. Токен доступа хранится в Связке ключей macOS и используется для запросов к аккаунту, музыке и избранному. |
| Погода | Open-Meteo получает введённый город, затем координаты этого города для прогноза. Точное местоположение Mac не требуется. |
| Релизы | GitHub получает запросы на проверку новой версии, описание изменений конкретного релиза или скачивание выбранного архива. |

Управлять этими функциями можно в разделах **Текст песен**, **Музыка → Сцена**, **Погода и Mac** и **О программе**. Плеер работает и без входа в Яндекс Музыку.

## Внешние ссылки

Добровольные пожертвования и платёжные данные обрабатывает [Tribute](https://web.tribute.tg/d/TQG). Автор видит сведения, которые показывает сервис, например сумму и ваше сообщение. [Обсуждения в GitHub Issues](https://github.com/5DHelLD5/dynamic-audio-releases/issues) открыты всем. Перед публикацией уберите личные данные со снимков экрана и из журналов. [Сообщить об уязвимости приватно](SECURITY.md#по-русски).

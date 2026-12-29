# Dynamic Audio support

**English** · [По-русски](#помощь) · [Download](https://github.com/5DHelLD5/dynamic-audio-releases/releases/latest) · [Back to the guide](README.md)

[First launch](#first-launch) · [Displays](#displays) · [Music](#playback) · [Permissions](#permissions) · [Agents](#agents) · [Updates and removal](#updates-and-removal) · [Get help](#get-help)

## First launch

1. Choose **Apple menu → About This Mac**. You need an Apple silicon Mac running macOS 27 or later.
2. Under **Assets** in the [latest release](https://github.com/5DHelLD5/dynamic-audio-releases/releases/latest), download the ZIP starting with `Dynamic-Audio-`. The **Source code** archives contain the files of this documentation repository.
3. Double-click the ZIP in Finder. Move **Dynamic Audio.app** to **Applications** and launch it from there. Look for the icon in the menu bar.

<details>
<summary><strong>Check that the download matches the release</strong></summary>

In Terminal type `shasum -a 256` followed by a space. Drag the downloaded ZIP onto the Terminal window and press Return. Compare the result with the **sha256** value next to that exact file on GitHub. A match confirms that the files are identical. If the values differ, discard the download.

</details>

**If Apple cannot verify the developer or check the app for malware**, confirm that the ZIP came from this project and matches the release. If you trust it, try opening the app once, then look in **System Settings → Privacy & Security** for **Open Anyway** next to Dynamic Audio. Review [Apple’s explanation of these alerts](https://support.apple.com/en-us/102445) before confirming.

**If macOS says the app is damaged, will harm your Mac or contains malware**, stop. Leave the protection in place. Discard the file and [report the warning privately](SECURITY.md) if it came from the official release.

## Displays

- **No notch or an external monitor.** Open **Settings → General**, choose **Screen for the island** and enable **On screens without a notch**. Move the pointer to the top center of the selected display. In **Appearance** you can choose a glass capsule or a dark notch.
- **Multiple displays.** Select **All displays** to show the island on each one. Expand the island on the screen with the pointer.
- **Missing in full screen.** Check **General → Hide in full-screen apps**. When enabled, notifications can still appear.

## Playback

- **No song appears.** Check **Now Playing** in Control Center while the song is playing. If it is empty, try another player. If the song appears there, check **Settings → Music → Apps** for hidden players.
- **The spectrum moves independently of the beat.** In **Visualizer → Sound** choose **Real system sound**. Check **System sound capture** in **Permissions**. If the signal is still missing, use **Restart audio capture** there. Simulation can appear when the app has no audio signal.
- **No lyrics.** Check **Settings → Lyrics** and the enabled sources. Some tracks have no timed lyrics. Try another song with an artist and title.
- **Stage won’t start automatically.** Check **Music → Stage** and the idle delay. Leave a track playing. To start it manually, hover over the artwork and choose **Stage**. Press <kbd>Esc</kbd> to exit.

## Permissions

Use **Settings → Permissions** to review access for the features you enable. Use <kbd>⌘ F</kbd> in Settings to search for an option.

- **System sound capture.** A spectrum that follows the actual sound on your Mac.
- **Accessibility.** Direct paste from history, copy and paste indicators, cutting files in Finder and replacing system indicators.
- **Calendar.** Meeting reminders and links to calls.
- **Camera.** A preview while the Mirror tab is open.

macOS may also ask to automate **Music** when you favorite an Apple Music track. To review access, open **System Settings → Privacy & Security → Automation**.

**Paste or media keys stopped working after an update?** Check that Dynamic Audio is allowed in **Privacy & Security → Accessibility**. If it is already allowed but the app reports otherwise, use **Settings → Permissions → Reset Accessibility** in Dynamic Audio and grant access again.

[See what stays on this Mac and what goes online](PRIVACY.md)

## Agents

Open **Settings → Claude and Codex**. Enable the agents you want to follow.

- For **Codex**, Dynamic Audio reads local session logs in `~/.codex/sessions`. Start a task on this Mac to populate the view.
- **Claude Code** uses local hooks. Choose **Connect…**, review the changes and restart open Claude Code sessions. Dynamic Audio saves a backup before its first edit to `~/.claude/settings.json`. Choose **Disconnect…** to remove the integration.
- **Limits** appear after an agent reports usage. Claude Code sends limits through its terminal status line. Dynamic Audio preserves an existing custom status line, so Claude limits can be unavailable even when activity is visible.

## Updates and removal

**Update.** Open **Settings → About** or use the menu bar icon. Automatic checks can notify you when a release is available. When you choose to update, the app checks the downloaded build’s signature, developer team and app identifier before installing. [Browse all releases](https://github.com/5DHelLD5/dynamic-audio-releases/releases)

**Remove the app.** If you connected Claude Code, choose **Settings → Claude and Codex → Disconnect…** first. Quit Dynamic Audio from its menu bar icon and move the app from Applications to the Trash.

<details>
<summary><strong>Also remove local app data</strong></summary>

Before quitting, save any pinned snippets and temporary shelf copies you want to keep. Choose **Settings → General → Reset all settings…** only if you want to delete preferences, the Yandex Music sign-in, pinned items, shelf copies, listening statistics and caches. Original files stay in place. The app restarts after the reset. Quit it and remove it as described above.

</details>

## Get help

- [Report a bug](https://github.com/5DHelLD5/dynamic-audio-releases/issues/new?template=bug_report.yml) in English or Russian. Include your app version from **Settings → About**, macOS version and steps to reproduce. Hide personal details, clipboard contents and project names in screenshots.
- [Suggest a feature](https://github.com/5DHelLD5/dynamic-audio-releases/issues/new?template=feature_request.yml). What were you trying to do?
- [Report a vulnerability privately](SECURITY.md). Public issues are visible to everyone.

Dynamic Audio is made by one person. There is no guaranteed response time. You can [support the author on Tribute](https://web.tribute.tg/d/TQG).

---

# Помощь

[English](#dynamic-audio-support) · **Русский** · [Скачать](https://github.com/5DHelLD5/dynamic-audio-releases/releases/latest) · [К описанию приложения](README.ru.md)

[Первый запуск](#первый-запуск) · [Экраны](#экраны) · [Музыка](#музыка) · [Разрешения](#разрешения) · [Агенты](#агенты) · [Обновление и удаление](#обновление-и-удаление) · [Обратная связь](#обратная-связь)

## Первый запуск

1. В меню Apple откройте **Об этом Mac**. Нужен Mac с чипом Apple и macOS 27 или новее.
2. В [последнем релизе](https://github.com/5DHelLD5/dynamic-audio-releases/releases/latest) раскройте **Assets** и скачайте ZIP, название которого начинается с `Dynamic-Audio-`. В архивах **Source code** лежат файлы этого репозитория с документацией.
3. Дважды нажмите на ZIP в Finder. Перетащите **Dynamic Audio.app** в **Программы** и откройте оттуда. Значок приложения появится в строке меню.

<details>
<summary><strong>Как проверить скачанный архив</strong></summary>

Введите в Терминале `shasum -a 256` и поставьте пробел. Перетащите скачанный ZIP в окно Терминала и нажмите Return. Сравните результат со значением **sha256** рядом с этим же архивом на GitHub. Совпадение подтверждает, что файлы идентичны. Если значения отличаются, удалите скачанный файл.

</details>

**Если Apple не удаётся проверить разработчика или приложение на наличие вредоносного ПО**, убедитесь, что ZIP скачан из этого репозитория и совпадает с архивом релиза. Если доверяете приложению, попробуйте открыть его один раз. Затем в **Системных настройках → Конфиденциальность и безопасность** найдите строку Dynamic Audio и кнопку подтверждения открытия. Перед подтверждением прочитайте [пояснения Apple к предупреждениям](https://support.apple.com/ru-ru/102445).

**Если macOS сообщает, что приложение повреждено, содержит вредоносное ПО или навредит Mac**, не запускайте его и оставьте защиту включённой. Удалите файл. Если он был из официального релиза, [сообщите о предупреждении приватно](SECURITY.md#по-русски).

## Экраны

- **Mac без выреза или внешний монитор.** Откройте **Настройки → Основное**, выберите **Экран для острова** и включите **На экранах без выреза**. Подведите курсор к середине верхнего края выбранного экрана. В разделе **Внешний вид** можно выбрать стеклянную капсулу или тёмный вырез.
- **Несколько мониторов.** Выберите **Все дисплеи**. Остров появится на каждом экране и раскроется там, где находится курсор.
- **В полноэкранном режиме остров пропадает.** Проверьте переключатель **Основное → Скрывать в полноэкранных приложениях**. При включённом переключателе уведомления по-прежнему могут появляться.

## Музыка

- **Нет трека.** Во время воспроизведения откройте **Пункт управления** macOS. Если там пусто, попробуйте другой плеер. Если трек виден, проверьте список скрытых плееров в **Настройки → Музыка → Приложения**.
- **Спектр не попадает в ритм.** В разделе **Визуализатор → Звук** выберите **Реальный звук системы**. В **Разрешениях** проверьте **Запись системного звука**. Если сигнала всё ещё нет, нажмите **Перезапустить аудио-захват**. Когда сигнала нет, может включаться имитация.
- **Нет слов песни.** Проверьте источники в разделе **Настройки → Текст песен**. Синхронный текст есть не у всех записей. Попробуйте другую песню с указанными исполнителем и названием.
- **Сцена не включается сама.** Проверьте время ожидания в **Музыка → Сцена** и оставьте музыку играть. Чтобы открыть Сцену вручную, наведите курсор на обложку и нажмите **Сцена**. Для выхода нажмите <kbd>Esc</kbd>.

## Разрешения

В **Настройки → Разрешения** видно, какой доступ нужен включённым функциям. Чтобы найти параметр в окне настроек, нажмите <kbd>⌘ F</kbd>.

- **Запись системного звука.** Спектр в такт музыке на Mac.
- **Универсальный доступ.** Вставка из истории, индикаторы копирования и вставки, вырезание файлов в Finder и замена системных индикаторов.
- **Календарь.** Напоминания о встречах и ссылки для подключения.
- **Камера.** Предпросмотр, пока открыта вкладка «Зеркало».

Для отметки «Нравится» в Apple Music macOS может запросить разрешение на управление приложением «Музыка». Проверить его можно в **Системные настройки → Конфиденциальность и безопасность → Автоматизация**.

**После обновления не работает вставка или не реагируют клавиши громкости?** Проверьте Dynamic Audio в разделе **Конфиденциальность и безопасность → Универсальный доступ**. Если доступ включён, а приложение его не видит, в Dynamic Audio выберите **Настройки → Разрешения → Сбросить универсальный доступ** и выдайте разрешение заново.

[Какие данные остаются на Mac и что уходит в сеть](PRIVACY.md#приватность)

## Агенты

Включите нужных агентов в разделе **Настройки → Claude и Codex**.

- **Codex.** Остров читает локальные журналы сессий в `~/.codex/sessions`. Запустите задачу на этом Mac, чтобы увидеть её в острове.
- **Claude Code.** Нажмите **Подключить…**, ознакомьтесь с изменениями и перезапустите открытые сессии Claude Code. Перед первым добавлением локальных хуков в `~/.claude/settings.json` Dynamic Audio сохраняет резервную копию. Чтобы убрать интеграцию, нажмите **Отключить…**.
- **Лимиты** появятся, когда агент передаст данные об использовании. Claude Code передаёт лимиты через строку состояния в терминале. Если для неё уже задана своя команда, Dynamic Audio сохранит её. В этом случае активность будет видна, а лимиты могут быть недоступны.

## Обновление и удаление

**Обновить.** Откройте **Настройки → О программе** или меню значка в строке меню. Если включена автоматическая проверка, приложение сообщит о новой версии. Когда вы выберете обновление, Dynamic Audio проверит подпись, команду разработчика и идентификатор приложения перед установкой. [Все версии](https://github.com/5DHelLD5/dynamic-audio-releases/releases)

**Удалить.** Если подключали Claude Code, сначала выберите **Настройки → Claude и Codex → Отключить…**. Завершите работу Dynamic Audio через значок в строке меню и переместите приложение из папки **Программы** в Корзину.

<details>
<summary><strong>Как удалить ещё и локальные данные</strong></summary>

До выхода из приложения сохраните нужные закреплённые записи и временные файлы с полки. Выберите **Настройки → Основное → Сбросить все настройки…**, только если хотите удалить настройки, вход в Яндекс Музыку, закреплённые записи, копии с полки, статистику прослушивания и кеш. Исходные файлы останутся на месте. После сброса приложение перезапустится. Завершите его работу и удалите, как описано выше.

</details>

## Обратная связь

- [Сообщить об ошибке](https://github.com/5DHelLD5/dynamic-audio-releases/issues/new?template=bug_report.yml) можно по-русски или по-английски. Укажите версию приложения из раздела **Настройки → О программе**, версию macOS и шаги для повторения ошибки. Скройте на снимках экрана личные данные, содержимое буфера и названия проектов.
- [Предложить идею](https://github.com/5DHelLD5/dynamic-audio-releases/issues/new?template=feature_request.yml). Расскажите, какую задачу вы хотели решить.
- [Сообщить об уязвимости приватно](SECURITY.md#по-русски). Обсуждения в Issues видны всем.

Dynamic Audio делает один человек, поэтому время ответа может различаться. [Поддержать автора на Tribute](https://web.tribute.tg/d/TQG).

# Privacy policy / Политика конфиденциальности

**Version 0.9.0 / Версия 0.9.0**

## English

### Who we are

PugShift File Manager (PSFM) is an Android application developed by PugShift Labs. Contact: **pugshiftlabs@gmail.com**. Official project: https://github.com/PugShiftLabs/Files.

### Data and file access

PSFM processes file and folder contents, names, paths, sizes, timestamps and other metadata as necessary to display folders, preview and play files, and carry out operations you initiate. Preferences, bookmarks, recent items, connection labels and authorization references may be stored on your device. Android file-access, network, update-installation and media-playback permissions are used for their corresponding functions. The app can be used without a cloud account.

### Cloud and network connections

Dropbox and Yandex Disk connections use their providers' authorization mechanisms. PSFM requests Dropbox's read-only file metadata and file content scopes. The registered Yandex application has read-only permission to the full Disk; PSFM uses read-only Disk operations in this version. Google Drive and OneDrive authorization are not enabled in this release.

When you connect Mail.ru Cloud through WebDAV, Nextcloud through WebDAV, or an SMB, WebDAV, FTP, FTPS or SFTP server, PSFM communicates with the server you select using credentials you supply or its authorization mechanism. Mail.ru Cloud and Nextcloud WebDAV connections are read-only in this version. For SMB, supported user-initiated file operations may include writing, renaming and deleting; network access is not an automatic backup or synchronization service. Plain FTP does not encrypt traffic. Prefer encrypted protocols and dedicated app passwords.

Credentials and cloud tokens managed by the app are encrypted using Android's secure key storage; provider SDKs may retain their own authorization-session information. Network and cloud requests go to the selected provider/server, which processes them according to its policies. PSFM does not operate a centralized service that uploads your files for browsing.

Cloud data is used only for the file-management functionality you request. When you copy files, the selected data is transmitted to the destination you chose. PSFM does not automatically sync or upload device files to a cloud account. We do not use cloud file contents or account data for advertising, profiling or training AI models, and do not sell these data.

### Updates, integrity and feedback

The app can check the public GitHub update manifest automatically at startup and when you request a check. GitHub may receive ordinary connection information such as your IP address and request metadata. The app downloads updates only when you choose to do so, checks package integrity and the signing certificate, and uses Android's installer after you request installation. The check of the installed app's signing certificate is local and works offline.

Feedback is optional and user-initiated. A feedback form can prepare a description plus device model, Android version and app version for your review. You choose whether to copy the text, send an email or visit GitHub Issues. Messages you send and issues you publish are processed by their respective services; public issues may be visible to anyone. Do not send passwords, access tokens or unrelated private files. The app's own code does not automatically transmit feedback or analytics reports to PugShift Labs.

### Retention and choices

You can forget connections and remove saved app data on your device. You can revoke cloud authorization from the applicable provider's account settings; where a server uses an app password, revoke it on that server if necessary. Files stored on the connected server are not automatically deleted when a connection is forgotten. Existing credentials may be retained by the provider until revoked. You can contact us with privacy questions or applicable rights requests.

Temporary local cache files may be used for previews, media and updates. Clearing app data or uninstalling removes app-private data but not files saved to shared device storage or external destinations. No storage or transmission method can be guaranteed completely secure. Depending on applicable law, you may have rights to access, correct or delete personal information, restrict processing or withdraw consent. Policy updates will be posted on the official project page.

## Русский

### Кто мы

PugShift File Manager (PSFM) — Android-приложение студии PugShift Labs. Контакт: **pugshiftlabs@gmail.com**. Официальный проект: https://github.com/PugShiftLabs/Files.

### Данные и доступ к файлам

PSFM обрабатывает содержимое, названия, пути, размеры, даты и другие метаданные файлов и папок, необходимые для отображения, просмотра, воспроизведения и запускаемых вами операций. На устройстве могут сохраняться настройки, закладки, недавние элементы, названия подключений и ссылки на учётные записи. Android-разрешения на доступ к файлам, сеть, установку обновлений и воспроизведение используются для соответствующих функций. Облачная учётная запись необязательна.

### Облачные и сетевые подключения

Подключения Dropbox и Яндекс Диска используют механизм авторизации соответствующего сервиса. PSFM запрашивает права Dropbox только на чтение метаданных и содержимого файлов. Зарегистрированному приложению Яндекса предоставлено право чтения всего Диска; в этой версии PSFM использует операции Диска только для чтения. Авторизация Google Диска и OneDrive в этой версии не включена.

При подключении Облака Mail.ru через WebDAV, Nextcloud через WebDAV либо сервера SMB, WebDAV, FTP, FTPS или SFTP PSFM обращается к выбранному вами серверу с предоставленными учётными данными или через его механизм авторизации. Подключения Облака Mail.ru и Nextcloud WebDAV в этой версии доступны только для чтения. Поддерживаемые операции SMB по инициативе пользователя могут включать запись, переименование и удаление. Это не автоматическая синхронизация или резервное копирование. Обычный FTP не шифрует трафик; предпочтительны защищённые протоколы и отдельные пароли приложений.

Учётные данные и облачные токены, которыми управляет приложение, хранятся в зашифрованном виде с использованием безопасного хранилища ключей Android. SDK поставщиков могут сохранять сведения о собственных сеансах авторизации. Запросы направляются выбранному поставщику или серверу, который обрабатывает их по своей политике. PSFM не использует централизованный сервис загрузки ваших файлов для их просмотра.

Облачные данные используются только для запрошенных вами функций файлового менеджера. При копировании выбранные данные передаются в указанное вами хранилище. PSFM не синхронизирует и не отправляет файлы устройства в облако автоматически. Мы не используем содержимое облачных файлов или данные учётных записей для рекламы, профилирования и обучения ИИ и не продаём эти данные.

### Обновления, проверка подписи и обратная связь

Приложение может проверять общедоступный файл сведений об обновлениях на GitHub при запуске и по вашему запросу. GitHub может получать обычные сетевые сведения, включая IP-адрес и метаданные запросов. Обновления скачиваются только по вашему выбору, проходят проверку целостности и сертификата, после чего по вашей команде открывается установщик Android. Проверка подписи установленного приложения выполняется локально, без Интернета.

Обратная связь необязательна и инициируется пользователем. Форма может подготовить для проверки вами описание, модель устройства, версию Android и приложения. Вы решаете, копировать ли текст, отправлять письмо либо открывать GitHub Issues. Отправленные сообщения и опубликованные обращения обрабатываются соответствующими сервисами; публичные обращения могут быть доступны всем. Не отправляйте пароли, токены и не относящиеся к проблеме личные файлы. Собственный код приложения не отправляет автоматически отчёты обратной связи или аналитические отчёты в PugShift Labs.

### Хранение данных и выбор пользователя

Можно забывать подключения и удалять сохранённые данные приложения на устройстве. Облачную авторизацию можно отозвать в настройках соответствующего сервиса, а отдельный пароль приложения — при необходимости на сервере. Файлы на подключённом сервере не удаляются автоматически при отключении. Выданные права могут оставаться действующими у поставщика до отзыва. Вопросы конфиденциальности и запросы в рамках применимых прав можно направлять нам по указанной почте.

Для предпросмотра, воспроизведения и обновлений могут создаваться временные файлы в локальном кэше. Очистка данных или удаление приложения удаляет его приватные данные, но не файлы в общей памяти устройства или внешних хранилищах. Ни один способ хранения или передачи не гарантирует полной безопасности. В зависимости от применимого законодательства у пользователя могут быть права на доступ, исправление, удаление информации, ограничение обработки или отзыв согласия. Изменения политики публикуются на официальной странице проекта.

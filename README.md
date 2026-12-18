# CRM Stat Report

Windows x64 — приложение для сбора и анализа статистики кампаний CRM.

[Скачать установщик v1.0.0](https://github.com/nicedevil96/CRM-Stat-Report-Releases/releases/download/v1.0.0/CRM-Stat-Report-Setup-x64.exe) · [Все релизы](https://github.com/nicedevil96/CRM-Stat-Report-Releases/releases)

## Первый запуск

1. Скачайте `CRM-Stat-Report-Setup-x64.exe` и установите приложение. Python отдельно устанавливать не требуется.
2. Запустите CRM Stat Report из меню «Пуск». Откройте Chrome, перейдите в `chrome://extensions`, включите режим разработчика и нажмите «Загрузить распакованное расширение». Выберите папку `CRM Session Bridge Extension` внутри папки установки (по умолчанию `%LOCALAPPDATA%\Programs\CRM Stat Report`).
3. Откройте CRM в Chrome, войдите в свой аккаунт и подключите сессию через расширение. Выберите период, авторов, теги и GEO в репортере.
4. Для записи в Google Sheets скопируйте `.env.example` в `.env` в папке приложения, укажите путь к своему JSON-ключу в `GOOGLE_SERVICE_ACCOUNT_FILE` и предоставьте сервисному аккаунту доступ на редактирование целевой таблицы.

Также доступна переносная версия ZIP. Распакуйте архив целиком и запустите `CRM Stat Report.exe`.

С каждой сборкой публикуются контрольные суммы SHA-256. Личные сессии CRM и ключи Google Sheets отсутствуют в установщике.

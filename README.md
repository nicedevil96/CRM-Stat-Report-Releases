# CRM Stat Report

Windows x64 — приложение для сбора и анализа статистики кампаний CRM.

[Скачать установщик](https://github.com/nicedevil96/CRM-Stat-Report-Releases/releases/latest/download/CRM-Stat-Report-Setup-x64.exe) · [Все релизы](https://github.com/nicedevil96/CRM-Stat-Report-Releases/releases)

## Первый запуск

1. Скачайте `CRM-Stat-Report-Setup-x64.exe` и установите приложение. Приложение открывается в собственном окне. Python отдельно устанавливать не требуется.
2. Запустите CRM Stat Report из меню «Пуск». Если потребуется WebView2 Runtime, приложение предложит установить его. Откройте Chrome, перейдите в `chrome://extensions`, включите режим разработчика и нажмите «Загрузить распакованное расширение». Выберите папку `CRM Session Bridge Extension` внутри папки установки (по умолчанию `%LOCALAPPDATA%\Programs\CRM Stat Report`).
3. Откройте CRM в Chrome, войдите в свой аккаунт и подключите сессию через расширение. Выберите период, авторов, теги и GEO в репортере.
4. Для выгрузки в Google Sheets укажите целевую таблицу с настроенным доступом.

Также доступна переносная версия ZIP. Распакуйте архив целиком и запустите `CRM Stat Report.exe`.

С каждой сборкой публикуются контрольные суммы SHA-256.

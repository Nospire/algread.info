# Algread.Info

Публичные релизы виджета **Algread.Info** для Windows. Этот репозиторий содержит только бинарные сборки — исходный код приватный.

## Установка / обновление

Используется TRMM Run-Script ([install.ps1](https://github.com/Nospire/algread-info-widget/blob/main/deploy/install.ps1)), который читает [latest release](https://github.com/Nospire/algread.info/releases/latest) и ставит / обновляет виджет.

## Ручная установка

```powershell
$tmp = "$env:TEMP\Algread.info.exe"
iwr "https://github.com/Nospire/algread.info/releases/latest/download/Algread.info.exe" -OutFile $tmp -UseBasicParsing
# install... (см. deploy/install.ps1 в приватном репо)
```

## Что в виджете

Тёмная карточка в правом верхнем углу с:

- именем компьютера, RustDesk/AnyDesk ID (кликабельны → копируются)
- метриками ЦП / ОЗУ / Сеть / Диск
- контактами поддержки + QR
- Telegram-прокси с QR-кодом и инструкцией ручной настройки

Конфигурация подтягивается с `widget.algread.com/widget.json` раз в час.

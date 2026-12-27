# Airlane v1.0.10 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/en.md) · **Русский** · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/es.md) · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/fr.md) · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/pt.md)

**Встречайте AirLane — прокси-клиент с раздельной маршрутизацией для всех платформ**: Android, iOS, Windows, macOS, Linux и роутеры с OpenWrt.

Для телефона, компьютера и роутера обычно нужны разные прокси-клиенты: функции и качество у них разные, а сложную настройку приходится повторять на каждом устройстве. AirLane решает эту проблему: один полнофункциональный клиент для всех платформ, единый интерфейс и синхронизация настроек через облако.

- **Одинаково на всех платформах**: одни и те же функции маршрутизации; освоив одну версию, вы освоите все
- **Синхронизация настроек через облако**: настройте одно устройство, сохраните копию в облако и восстановите её на других устройствах с тем же аккаунтом
- **Без ручных конфигов**: импортируйте подписку и выбирайте в интерфейсе маршрут для ИИ-сервисов, стриминга и игр
- **Инструменты уже внутри**: автовыбор маршрута, переключение при сбоях, трассировка маршрута, проверка доступности сервисов, проверка утечек и диагностика сети

> **Добро пожаловать в бета-версию.** Мы проверили и опробовали основные функции на всех платформах. Ждём вопросов и предложений: [создайте обращение на GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) или вступайте в нашу [группу в Telegram](https://t.me/airlanecloud).

Официальный сайт: [airlane.cloud](https://www.airlane.cloud/en) · Официальная страница загрузки: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Загрузка

| Платформа | Файл |
| --- | --- |
| Windows 10/11 (64-bit) | [.exe (рекомендуется)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane-1.0.10-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane-1.0.10-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_armv7.apk) |
| iPhone / iPad | Бета-тест в TestFlight, пока не в открытом доступе |

Файлы `.apk` для OpenWrt предназначены для роутеров, а не для телефонов Android.

## Что нового по сравнению с 1.0.8

- **Новый интерфейс** приложений для компьютера и страницы управления роутером; удобно и в узком окне, и в браузере телефона
- **Семь языков**: китайский, английский, русский, персидский, испанский, французский и португальский
- **Правила автоматизации**: переключение подключения, режима прокси и шаблона политик по Wi-Fi, типу сети и времени (Pro)
- **Переработан импорт шаблонов**: политики в предпросмотре совпадают с импортированными
- **Более полная облачная копия**: восстанавливает узлы, политики, наборы правил и шаблоны, в том числе на другой платформе
- **Пароль резервных копий**: облачные и WebDAV-копии можно зашифровать своим паролем, и даже мы не сможем их прочитать. Забытый пароль не восстановить; пока такие копии восстанавливаются только в новых пакетах для iOS, macOS, Linux и OpenWrt
- **Понятные ошибки**: приложение объясняет, почему не сработал TUN или системный прокси, а диагностика сети даёт советы для вашей платформы
- **macOS**: фоновая служба ядра обновляется вместе с приложением, без перезагрузки
- **Терпимее к неточным узлам**: узел с необычными или неверными параметрами исправляется или пропускается отдельно и больше не мешает запуску всего подключения; поддерживаются плагины обфускации Shadowsocks (obfs, v2ray-plugin) и смена портов Hysteria2 (в пакетах для iOS, macOS, Linux и OpenWrt)
- Аккаунт можно удалить прямо в приложении; ядро: sing-box 1.14.11

## Установка

- Windows: запустите `Airlane_1.0.10_x64-setup.exe`; бета-версия не имеет цифровой подписи, поэтому в окне SmartScreen выберите «Выполнить в любом случае»
- macOS: откройте DMG и перетащите Airlane в «Программы»
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.10_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.10-1.x86_64.rpm`
- OpenWrt: сначала скопируйте файл в `/tmp`; архитектуру процессора покажет `uname -m`
  - 22.03 – 24.10: `opkg update && opkg install /tmp/airlane_1.0.10_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.10_openwrt_x86_64.apk`
  - затем откройте LuCI: Services → AirLane
- Android: скачайте и установите `.apk`; если подпись не совпадает с установленной версией, сначала удалите старую

## Известные ограничения

- Версия для Windows не имеет цифровой подписи, а APK для Android подписан отладочным сертификатом
- `.rpm` для ARM не проверялся на установку; сборки OpenWrt для aarch64 и armv7 запускались только в эмуляторе, но не на реальных роутерах
- OpenWrt: если ядро аварийно завершится, локальная сеть перейдёт на прямое подключение, а прокси не восстановится автоматически

Снимки экрана и контрольные суммы SHA-256 — на [странице релиза](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta).

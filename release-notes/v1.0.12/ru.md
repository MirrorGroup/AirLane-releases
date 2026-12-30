# Airlane v1.0.12 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/en.md) · **Русский** · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/es.md) · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/fr.md) · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/pt.md)

**Встречайте AirLane — прокси-клиент с раздельной маршрутизацией для всех платформ**: Android, iOS, Windows, macOS, Linux и роутеры с OpenWrt.

Для телефона, компьютера и роутера обычно нужны разные прокси-клиенты: функции и качество у них разные, а сложную настройку приходится повторять на каждом устройстве. AirLane решает эту проблему: один полнофункциональный клиент для всех платформ, единый интерфейс и синхронизация настроек через облако.

- **Одинаково на всех платформах**: одни и те же функции маршрутизации; освоив одну версию, вы освоите все
- **Синхронизация настроек через облако**: настройте одно устройство, сохраните копию в облако и восстановите её на других устройствах с тем же аккаунтом
- **Без ручных конфигов**: импортируйте подписку и выбирайте в интерфейсе маршрут для ИИ-сервисов, стриминга и игр
- **Инструменты уже внутри**: автовыбор маршрута, переключение при сбоях, трассировка маршрута, проверка доступности сервисов, проверка утечек и диагностика сети

> **Вышла AirLane 1.0.12 Beta.** Подписки поддерживают больше протоколов, а для каждой политики можно выбрать регион. Обновлены версии для macOS, Linux, OpenWrt, Windows и Android. Ждём вопросов и предложений: [создайте обращение на GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) или вступайте в нашу [группу в Telegram](https://t.me/airlanecloud).

Официальный сайт: [airlane.cloud](https://www.airlane.cloud/en) · Официальная страница загрузки: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Загрузка

| Платформа | Файл |
| --- | --- |
| Windows 10/11 (64-bit) | [.exe (рекомендуется)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane-1.0.12-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane-1.0.12-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_armv7.apk) |
| iPhone / iPad (iOS 16+) | [Открытая бета в TestFlight](https://testflight.apple.com/join/8zT3f2ps) |

Файлы `.apk` для OpenWrt предназначены для роутеров, а не для телефонов Android.

## Что нового по сравнению с 1.0.11

### Обновление от 30 декабря (Windows, macOS, Linux, OpenWrt, Android)

Все пакеты собраны заново, номер версии прежний — 1.0.12.

- **IPv6 можно отключить, и по умолчанию он отключён**: реальный адрес IPv6 не обойдёт прокси, а узлы без IPv6 не мешают. Изменить можно в разделе «Настройки → Сеть» (в Android: «Инструменты → Параметры → Защита от утечек»). После обновления IPv6 отключается у всех, кто не выбирал его захват
- **Занятый порт заменяется автоматически**: если 7890, 9090 или другой нужный порт занят, AirLane возьмёт свободный и сообщит об этом. Порт API ядра теперь можно изменить в настройках
- **Точнее трафик за день**: учитывается общий счётчик ядра, поэтому короткие соединения не теряются
- **Точнее счётчики срабатываний**: каждая политика считает свои срабатывания за день; кнопка очистки больше не удаляет используемые классы с несколькими условиями и спрашивает подтверждение
- **Android считает и в фоне**: трафик за время работы в фоне учитывается, а время подключения не сбрасывается, если система закрыла приложение
- **OpenWrt**: настройки DNS, оставшиеся от другого прокси-плагина, больше не мешают разрешению имён

**Если 1.0.12 уже установлена**, уведомления об обновлении не будет: скачайте и установите пакет заново. В Windows запустите установщик; в macOS и Android установите поверх старой версии; в OpenWrt выполните шаги ниже; в Ubuntu / Debian — `sudo apt install --reinstall ./Airlane_1.0.12_amd64.deb`, в Fedora — `sudo dnf reinstall ./Airlane-1.0.12-1.x86_64.rpm`. Установка и подключение этих пакетов Linux не проверялись; сообщайте о проблемах.

### Импорт подписок

- **Поддержка AnyTLS**: импорт из ссылок, Base64, Clash, sing-box и Surge
- **Новые протоколы**: WireGuard, Snell (v4 / v5 / v6), SSH, HTTPS-прокси, Shadowsocks + ShadowTLS, а также Tailscale из подписок sing-box
- **Имена пользователей сохраняются**: узлы HTTP, SOCKS5 и подобные с учётной записью из подписок Clash и sing-box импортируются полностью
- **Понятно, что пропущено**: показано, сколько неподдерживаемых или неполных узлов пропущено и какие у них протоколы
- **Понятные имена узлов**: подписки sing-box показывают имена от провайдера, а не «адрес:порт»

### Политики и выходы

- **Регион для каждой политики**: Гонконг, Япония, США и другие группы выходов выбираются прямо на странице прокси, без правки политики
- **Понятный список выходов**: показаны только действующие группы; «узел по умолчанию» скрыт, а в глобальном режиме виден «глобальный выход»

### Исправления

- Резервная политика не учитывала выбранную группу выходов, и трафик без совпавшего правила шёл через прежний выход
- На телефонах не срабатывали переключатели Fake-IP и раздельного DNS

Изменения 1.0.11 — на [странице предыдущего выпуска](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta).

## Установка

- Windows: запустите `Airlane_1.0.12_x64-setup.exe`; установщик не имеет цифровой подписи, поэтому в окне SmartScreen выберите «Выполнить в любом случае»
- macOS: откройте DMG и перетащите Airlane в «Программы»
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.12_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.12-1.x86_64.rpm`
- OpenWrt: сначала скопируйте файл в `/tmp`; архитектуру процессора покажет `uname -m`
  - 22.03 – 24.10: `opkg update && opkg install /tmp/airlane_1.0.12_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.12_openwrt_x86_64.apk`
  - затем откройте LuCI: Services → AirLane
- Android: скачайте и установите `.apk`; если подпись не совпадает с установленной версией, сначала удалите старую
- iPhone / iPad: установите приложение Apple [TestFlight](https://apps.apple.com/app/testflight/id899247664), затем откройте на устройстве [ссылку на бета-версию](https://testflight.apple.com/join/8zT3f2ps) и нажмите «Принять» и «Установить»

## Известные ограничения

- Версия для Windows не имеет цифровой подписи, а APK для Android подписан отладочным сертификатом
- `.rpm` для ARM не проверялся на установку; сборки OpenWrt для aarch64 и armv7 запускались только в эмуляторе, но не на реальных роутерах
- OpenWrt: если ядро аварийно завершится, локальная сеть перейдёт на прямое подключение, а прокси не восстановится автоматически

Снимки экрана и контрольные суммы SHA-256 — на [странице релиза](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta).

# Airlane v1.0.11 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/en.md) · **Русский** · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/es.md) · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/fr.md) · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/pt.md)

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
| Windows 10/11 (64-bit), 1.0.10 | [.exe (рекомендуется)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_universal.dmg) |
| Android 8.0+ (64-bit), 1.0.10 | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane-1.0.11-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane-1.0.11-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_armv7.apk) |
| iPhone / iPad | Бета-тест в TestFlight, пока не в открытом доступе |

Для Windows и Android пока доступна версия 1.0.10.

Файлы `.apk` для OpenWrt предназначены для роутеров, а не для телефонов Android.

## Что нового по сравнению с 1.0.10

- **Реальный расход на главной**: соединения и трафик считаются по фактическому выходу, не пропадают после закрытия соединения и обновляются при долгой работе
- **Выход виден в прямом и глобальном режиме**: в прямом показаны внешний адрес и адреса локальных интерфейсов, в глобальном — текущий узел и его внешний адрес; узел меняется одним нажатием
- **Новая страница наборов правил**: видно, что внутри списка, куда идёт совпавший трафик и когда список обновлён; из него можно сразу создать класс трафика
- **Удобнее меню**: снимки, обмен, цепочка маршрутов и симуляция совпадений теперь в «Инструментах», анализ срабатываний — в «Аналитике»
- **Понятнее политики**: политика с группой выходов показывает только действующие узлы
- **macOS**: исправлена ошибка «ядро не найдено» в режиме TUN и настройка системного прокси; добавлен новый интерфейс, как в Linux и OpenWrt
- **Точнее статистика**: прямой трафик без совпавшего правила больше не считается проксируемым

Изменения 1.0.10 — на [странице предыдущего выпуска](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta).

## Установка

- Windows: запустите `Airlane_1.0.10_x64-setup.exe`; бета-версия не имеет цифровой подписи, поэтому в окне SmartScreen выберите «Выполнить в любом случае»
- macOS: откройте DMG и перетащите Airlane в «Программы»
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.11_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.11-1.x86_64.rpm`
- OpenWrt: сначала скопируйте файл в `/tmp`; архитектуру процессора покажет `uname -m`
  - 22.03 – 24.10: `opkg update && opkg install /tmp/airlane_1.0.11_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.11_openwrt_x86_64.apk`
  - затем откройте LuCI: Services → AirLane
- Android: скачайте и установите `.apk`; если подпись не совпадает с установленной версией, сначала удалите старую

## Известные ограничения

- Версия для Windows не имеет цифровой подписи, а APK для Android подписан отладочным сертификатом
- `.rpm` для ARM не проверялся на установку; сборки OpenWrt для aarch64 и armv7 запускались только в эмуляторе, но не на реальных роутерах
- OpenWrt: если ядро аварийно завершится, локальная сеть перейдёт на прямое подключение, а прокси не восстановится автоматически

Снимки экрана и контрольные суммы SHA-256 — на [странице релиза](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta).

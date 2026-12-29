# Airlane v1.0.12 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/en.md) · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/fa.md) · **Español** · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/fr.md) · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/pt.md)

**Le presentamos AirLane, un cliente proxy con enrutamiento selectivo para todas las plataformas**: Android, iOS, Windows, macOS, Linux y routers OpenWrt.

El teléfono, el ordenador y el router suelen necesitar clientes proxy distintos, con funciones y calidad desiguales y una configuración tediosa que hay que repetir en cada dispositivo. AirLane quiere resolverlo: un solo cliente completo para todas las plataformas, con una experiencia uniforme y la configuración sincronizada en la nube.

- **Igual en todas partes**: las mismas funciones de enrutamiento en las seis plataformas; si aprende una, las conoce todas
- **Configuración sincronizada en la nube**: configure un dispositivo, guarde una copia en la nube y restáurela en los demás con la misma cuenta
- **Sin escribir archivos de configuración**: importe una suscripción y elija en la interfaz la ruta para IA, streaming o juegos
- **Herramientas incluidas**: selección automática de ruta, conmutación por error, trazado de ruta, prueba de desbloqueo, prueba de fugas y diagnóstico de red

> **Ya está disponible AirLane 1.0.12 Beta.** Las suscripciones admiten más protocolos y puede elegir una región para cada política. macOS, Linux y OpenWrt están actualizados; la 1.0.12 para Windows y Android llegará más adelante, por lo que la tabla muestra de momento la 1.0.11. Agradecemos sus preguntas y sugerencias: [abra una incidencia en GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) o únase a nuestro [grupo de Telegram](https://t.me/airlanecloud).

Sitio web oficial: [airlane.cloud](https://www.airlane.cloud/en) · Página oficial de descargas: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Descargas

| Plataforma | Archivo |
| --- | --- |
| Windows 10/11 (64-bit), 1.0.11 | [.exe (recomendado)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_universal.dmg) |
| Android 8.0+ (64-bit), 1.0.11 | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane-1.0.12-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane-1.0.12-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_armv7.apk) |
| iPhone / iPad | En beta de TestFlight, aún no es pública |

Los archivos `.apk` de OpenWrt son para routers, no para teléfonos Android.

## Novedades respecto a la 1.0.11

### Importación de suscripciones

- **Compatible con AnyTLS**: se importa desde enlaces, Base64, Clash, sing-box y Surge
- **Más protocolos**: WireGuard, Snell (v4 / v5 / v6), SSH, proxy HTTPS, Shadowsocks + ShadowTLS y Tailscale desde suscripciones de sing-box
- **Se conservan los nombres de usuario**: los nodos HTTP, SOCKS5 y similares con cuenta en suscripciones de Clash y sing-box se importan completos
- **Se explica qué se omite**: verá cuántos nodos no compatibles o incompletos se han omitido y de qué protocolo son
- **Nombres de nodo más claros**: las suscripciones de sing-box muestran el nombre del proveedor en lugar de «dirección:puerto»

### Políticas y salidas

- **Región por política**: elija Hong Kong, Japón, EE. UU. y otros grupos de salida en la página de proxies, sin editar la política
- **Lista de salidas más clara**: solo aparecen los grupos que tienen efecto; el «nodo predeterminado» se oculta y el modo global muestra la «salida global»

### Correcciones

- La política de reserva ignoraba su grupo de salida y el tráfico sin regla seguía por la salida anterior
- En el móvil, los interruptores de Fake-IP y DNS nacional/extranjero no respondían (corregido en iPhone; en Android llega con el paquete 1.0.12)

Los cambios de la 1.0.11 están en la [versión anterior](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta).

## Instalación

- Windows: ejecute `Airlane_1.0.11_x64-setup.exe`; el instalador no tiene firma de código, así que pulse «Ejecutar de todas formas» si SmartScreen lo bloquea
- macOS: abra el DMG y arrastre Airlane a Aplicaciones
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.12_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.12-1.x86_64.rpm`
- OpenWrt: copie antes el archivo a `/tmp`; `uname -m` indica la CPU
  - 22.03 – 24.10: `opkg update && opkg install /tmp/airlane_1.0.12_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.12_openwrt_x86_64.apk`
  - después abra Services → AirLane en LuCI
- Android: descargue e instale el `.apk`; si la firma no coincide con la versión instalada, desinstálela primero

## Limitaciones conocidas

- La versión de Windows no tiene firma de código y el APK de Android usa un certificado de depuración
- No se ha probado la instalación del `.rpm` para ARM; las versiones aarch64 y armv7 de OpenWrt solo se han arrancado en emulación, no en routers reales
- OpenWrt: si el núcleo falla, la red local pasa a conexión directa y el proxy no se reconecta solo
- El botón para limpiar clases de tráfico sin uso, en los análisis, puede borrar clases propias con varias condiciones que siguen en uso; evítelo hasta que se corrija

Las capturas y las sumas SHA-256 están en la [página de la versión](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta).

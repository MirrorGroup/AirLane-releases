# Airlane v1.0.11 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/en.md) · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/fa.md) · **Español** · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/fr.md) · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/pt.md)

**Le presentamos AirLane, un cliente proxy con enrutamiento selectivo para todas las plataformas**: Android, iOS, Windows, macOS, Linux y routers OpenWrt.

El teléfono, el ordenador y el router suelen necesitar clientes proxy distintos, con funciones y calidad desiguales y una configuración tediosa que hay que repetir en cada dispositivo. AirLane quiere resolverlo: un solo cliente completo para todas las plataformas, con una experiencia uniforme y la configuración sincronizada en la nube.

- **Igual en todas partes**: las mismas funciones de enrutamiento en las seis plataformas; si aprende una, las conoce todas
- **Configuración sincronizada en la nube**: configure un dispositivo, guarde una copia en la nube y restáurela en los demás con la misma cuenta
- **Sin escribir archivos de configuración**: importe una suscripción y elija en la interfaz la ruta para IA, streaming o juegos
- **Herramientas incluidas**: selección automática de ruta, conmutación por error, trazado de ruta, prueba de desbloqueo, prueba de fugas y diagnóstico de red

> **Le damos la bienvenida a la beta.** Hemos probado las funciones principales en todas las plataformas. Agradecemos sus preguntas y sugerencias: [abra una incidencia en GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) o únase a nuestro [grupo de Telegram](https://t.me/airlanecloud).

Sitio web oficial: [airlane.cloud](https://www.airlane.cloud/en) · Página oficial de descargas: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Descargas

| Plataforma | Archivo |
| --- | --- |
| Windows 10/11 (64-bit), 1.0.10 | [.exe (recomendado)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_universal.dmg) |
| Android 8.0+ (64-bit), 1.0.10 | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane-1.0.11-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane-1.0.11-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_armv7.apk) |
| iPhone / iPad | En beta de TestFlight, aún no es pública |

Windows y Android siguen por ahora en la 1.0.10.

Los archivos `.apk` de OpenWrt son para routers, no para teléfonos Android.

## Novedades respecto a la 1.0.10

- **Uso real en la página de inicio**: las conexiones y el tráfico se cuentan por la salida que usan de verdad, se conservan al cerrarse la conexión y siguen actualizándose en sesiones largas
- **La salida visible en modo directo y global**: el modo directo muestra la IP pública y las direcciones locales; el global, el nodo actual y su IP pública, y se cambia con un clic
- **Nueva página de conjuntos de reglas**: cada lista indica qué contiene, por dónde sale el tráfico y cuándo se actualizó, y permite crear una clase de tráfico
- **Menús más ordenados**: instantáneas, compartir, cadena de rutas y simulación están en Herramientas; el análisis de coincidencias, en Análisis
- **Políticas más claras**: una política con grupo de salida muestra solo los nodos que se aplican
- **macOS**: corregidos el error «núcleo no encontrado» en modo TUN y el proxy del sistema; incluye la nueva interfaz de Linux y OpenWrt
- **Estadísticas más precisas**: el tráfico directo sin regla ya no cuenta como tráfico por proxy

Los cambios de la 1.0.10 están en la [versión anterior](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta).

## Instalación

- Windows: ejecute `Airlane_1.0.10_x64-setup.exe`; la beta no tiene firma de código, así que pulse «Ejecutar de todas formas» si SmartScreen la bloquea
- macOS: abra el DMG y arrastre Airlane a Aplicaciones
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.11_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.11-1.x86_64.rpm`
- OpenWrt: copie antes el archivo a `/tmp`; `uname -m` indica la CPU
  - 22.03 – 24.10: `opkg update && opkg install /tmp/airlane_1.0.11_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.11_openwrt_x86_64.apk`
  - después abra Services → AirLane en LuCI
- Android: descargue e instale el `.apk`; si la firma no coincide con la versión instalada, desinstálela primero

## Limitaciones conocidas

- La versión de Windows no tiene firma de código y el APK de Android usa un certificado de depuración
- No se ha probado la instalación del `.rpm` para ARM; las versiones aarch64 y armv7 de OpenWrt solo se han arrancado en emulación, no en routers reales
- OpenWrt: si el núcleo falla, la red local pasa a conexión directa y el proxy no se reconecta solo

Las capturas y las sumas SHA-256 están en la [página de la versión](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta).

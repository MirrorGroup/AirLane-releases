# Airlane v1.0.10 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/en.md) · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/fa.md) · **Español** · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/fr.md) · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/pt.md)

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
| Windows 10/11 (64-bit) | [.exe (recomendado)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane-1.0.10-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane-1.0.10-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_armv7.apk) |
| iPhone / iPad | En beta de TestFlight, aún no es pública |

Los archivos `.apk` de OpenWrt son para routers, no para teléfonos Android.

## Novedades respecto a la 1.0.8

- **Nueva interfaz** en las aplicaciones de escritorio y en la página de control del router, cómoda también en ventanas estrechas y en el navegador del móvil
- **Siete idiomas**: chino, inglés, ruso, persa, español, francés y portugués
- **Reglas de automatización**: cambian la conexión, el modo de proxy y la plantilla de políticas según la Wi-Fi, el tipo de red y la hora (Pro)
- **Importación de plantillas renovada**: las políticas de la vista previa son las que se importan
- **Copia en la nube más completa**: restaura nodos, políticas, conjuntos de reglas y plantillas, también en otra plataforma
- **Contraseña de copias**: cifra las copias en la nube y WebDAV con tu propia contraseña; ni siquiera nosotros podemos leerlas. Si la olvidas no se puede recuperar y, por ahora, estas copias solo se restauran con los nuevos paquetes de iOS, macOS, Linux y OpenWrt
- **Errores más claros**: la aplicación explica por qué fallaron TUN o el proxy del sistema, y el diagnóstico de red da consejos para cada plataforma
- **macOS**: el servicio del núcleo en segundo plano se actualiza solo, sin reiniciar
- **Más tolerante con nodos imperfectos**: un nodo con ajustes inusuales o no válidos se corrige o se omite por separado, sin impedir que se inicie toda la conexión; se admiten los plugins de ofuscación de Shadowsocks (obfs, v2ray-plugin) y el salto de puertos de Hysteria2 (incluido en los paquetes de iOS, macOS, Linux y OpenWrt)
- Puede eliminar su cuenta desde la aplicación; el núcleo es sing-box 1.14.11

## Instalación

- Windows: ejecute `Airlane_1.0.10_x64-setup.exe`; la beta no tiene firma de código, así que pulse «Ejecutar de todas formas» si SmartScreen la bloquea
- macOS: abra el DMG y arrastre Airlane a Aplicaciones
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.10_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.10-1.x86_64.rpm`
- OpenWrt: copie antes el archivo a `/tmp`; `uname -m` indica la CPU
  - 22.03 – 24.10: `opkg update && opkg install /tmp/airlane_1.0.10_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.10_openwrt_x86_64.apk`
  - después abra Services → AirLane en LuCI
- Android: descargue e instale el `.apk`; si la firma no coincide con la versión instalada, desinstálela primero

## Limitaciones conocidas

- La versión de Windows no tiene firma de código y el APK de Android usa un certificado de depuración
- No se ha probado la instalación del `.rpm` para ARM; las versiones aarch64 y armv7 de OpenWrt solo se han arrancado en emulación, no en routers reales
- OpenWrt: si el núcleo falla, la red local pasa a conexión directa y el proxy no se reconecta solo

Las capturas y las sumas SHA-256 están en la [página de la versión](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta).

# Airlane v1.0.12 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/en.md) · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/fa.md) · **Español** · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/fr.md) · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/pt.md)

**Le presentamos AirLane, un cliente proxy con enrutamiento selectivo para todas las plataformas**: Android, iOS, Windows, macOS, Linux y routers OpenWrt.

El teléfono, el ordenador y el router suelen necesitar clientes proxy distintos, con funciones y calidad desiguales y una configuración tediosa que hay que repetir en cada dispositivo. AirLane quiere resolverlo: un solo cliente completo para todas las plataformas, con una experiencia uniforme y la configuración sincronizada en la nube.

- **Igual en todas partes**: las mismas funciones de enrutamiento en las seis plataformas; si aprende una, las conoce todas
- **Configuración sincronizada en la nube**: configure un dispositivo, guarde una copia en la nube y restáurela en los demás con la misma cuenta
- **Sin escribir archivos de configuración**: importe una suscripción y elija en la interfaz la ruta para IA, streaming o juegos
- **Herramientas incluidas**: selección automática de ruta, conmutación por error, trazado de ruta, prueba de desbloqueo, prueba de fugas y diagnóstico de red

> **Ya está disponible AirLane 1.0.12 Beta.** Las suscripciones admiten más protocolos y puede elegir una región para cada política. macOS, Linux, OpenWrt, Windows y Android están actualizados. Agradecemos sus preguntas y sugerencias: [abra una incidencia en GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) o únase a nuestro [grupo de Telegram](https://t.me/airlanecloud).

Sitio web oficial: [airlane.cloud](https://www.airlane.cloud/en) · Página oficial de descargas: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Descargas

| Plataforma | Archivo |
| --- | --- |
| Windows 10/11 (64-bit) | [.exe (recomendado)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane-1.0.12-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane-1.0.12-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_armv7.apk) |
| iPhone / iPad (iOS 16+) | [Beta pública en TestFlight](https://testflight.apple.com/join/8zT3f2ps) |

Los archivos `.apk` de OpenWrt son para routers, no para teléfonos Android.

## Novedades respecto a la 1.0.11

### Última actualización: edición de nodos, más conjuntos de reglas, menos cortes

Todos los paquetes se han vuelto a compilar y siguen siendo la 1.0.12.

- **Edite los nodos añadidos a mano**: cambie nombre, servidor, puerto, credenciales, transporte y TLS de los nodos añadidos por enlace, código QR, proxy web o WireGuard, y elimine nodos sueltos en el teléfono; los de una suscripción no se pueden editar
- **Más conjuntos de reglas listos, actualizados en línea**: nuevos conjuntos para Google, Microsoft, Apple, Irán, Rusia y otros; en el teléfono ya se puede buscar y añadir varios a la vez
- **Las políticas integradas se mantienen al importar**: las políticas de la suscripción se guardan como plantilla para cambiar cuando quiera; al importar se ve cuántas reglas trae y cuántas sirven
- **Conversión más completa de conjuntos de reglas de Clash**: admite más formatos y muestra cuántas entradas se omitieron
- **Reconoce enlaces de suscripción incompletos**: un enlace sin https:// ya no da un error confuso
- **Los servicios de Google pasan por el proxy**: Google Play, la búsqueda y otros dominios de Google ya no salen en directo como si fueran sitios chinos; los conjuntos de reglas incluidos son los del 30 de diciembre y buscan actualizaciones poco después de instalar
- **Latencia de nodos más precisa (iPhone, Android)**: las páginas de inicio, políticas y proxy comparten los mismos resultados, así que menos nodos aparecen como no probados por error; tras restablecer las políticas, los conjuntos de reglas ya no figuran como no descargados
- **Los conjuntos de reglas pasan a las clases de tráfico**: las predefinidas, las tuyas y las de suscripciones están en una sola lista, y las políticas eligen de ella; las entradas de la página Políticas del teléfono ocupan todo el ancho
- **Los consejos de segundo plano en Android dependen de la marca del teléfono**; los iconos de GitHub, X y Telegram en Herramientas ya se abren en iPhone
- **Android**: menos cortes en segundo plano, sin falsos avisos de «no conectado» ni red equivocada al cambiar de red, y una guía de ajustes en segundo plano
- **Windows**: corregidas las conexiones en tiempo real que fallaban en algunos sitios con el proxy del sistema activado
- **OpenWrt**: al conectar y en el diagnóstico de red se avisa si un plugin de proxy desactivado sigue compitiendo por el tráfico
- **iPhone / iPad**: corregido el corte de la VPN al probar muchos nodos; se pueden guardar hasta 1000. Disponible en la nueva versión de TestFlight

**Si ya tiene la 1.0.12**, no verá un aviso de actualización: descargue e instale de nuevo. En Windows, ejecute el instalador; en macOS y Android, instale encima de la versión anterior; en OpenWrt, los pasos de abajo la actualizan; en Ubuntu / Debian use `sudo apt install --reinstall ./Airlane_1.0.12_amd64.deb` y en Fedora `sudo dnf reinstall ./Airlane-1.0.12-1.x86_64.rpm`. Avise de cualquier problema.

### Actualización del 30 de diciembre (Windows, macOS, Linux, OpenWrt, Android)

Todos los paquetes se han vuelto a compilar y siguen siendo la 1.0.12.

- **IPv6 se puede bloquear, y lo está por defecto**: su dirección IPv6 real no elude el proxy y los nodos sin IPv6 no dan problemas. Se cambia en Ajustes → Red (en Android: Herramientas → Ajustes → Protección contra fugas). Al actualizar, IPv6 queda bloqueado salvo que hubiera elegido capturarlo
- **Los puertos ocupados se sustituyen solos**: si otro programa usa 7890, 9090 u otro puerto necesario, AirLane elige uno libre y le avisa. El puerto de la API del núcleo ya se puede cambiar en Ajustes
- **Tráfico diario más preciso**: se usan los totales del núcleo, así que no se pierden las conexiones muy cortas
- **Recuento de coincidencias más preciso**: cada política cuenta las suyas por día; el botón de limpieza ya no borra clases con varias condiciones en uso y pide confirmación
- **Android también cuenta en segundo plano**: se suma el tráfico usado en segundo plano y el tiempo de conexión no vuelve a cero si el sistema cierra la app
- **OpenWrt**: los ajustes de DNS que deja otro plugin de proxy ya no impiden resolver nombres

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
- En el móvil, los interruptores de Fake-IP y DNS nacional/extranjero no respondían

Los cambios de la 1.0.11 están en la [versión anterior](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta).

## Instalación

- Windows: ejecute `Airlane_1.0.12_x64-setup.exe`; el instalador no tiene firma de código, así que pulse «Ejecutar de todas formas» si SmartScreen lo bloquea
- macOS: abra el DMG y arrastre Airlane a Aplicaciones
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.12_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.12-1.x86_64.rpm`
- OpenWrt: copie antes el archivo a `/tmp`; `uname -m` indica la CPU
  - 22.03 – 24.10: `opkg update && opkg install /tmp/airlane_1.0.12_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.12_openwrt_x86_64.apk`
  - después abra Services → AirLane en LuCI
- Android: descargue e instale el `.apk`; si la firma no coincide con la versión instalada, desinstálela primero
- iPhone / iPad: instale la app [TestFlight](https://apps.apple.com/app/testflight/id899247664) de Apple, abra el [enlace de la beta](https://testflight.apple.com/join/8zT3f2ps) en el dispositivo y toque Aceptar e Instalar

## Limitaciones conocidas

- La versión de Windows no tiene firma de código y el APK de Android usa un certificado de depuración
- No se ha probado la instalación del `.rpm` para ARM; las versiones aarch64 y armv7 de OpenWrt solo se han arrancado en emulación, no en routers reales
- OpenWrt: si el núcleo falla, la red local pasa a conexión directa y el proxy no se reconecta solo

Las capturas y las sumas SHA-256 están en la [página de la versión](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta).

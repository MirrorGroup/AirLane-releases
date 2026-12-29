# Airlane v1.0.11 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/en.md) · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/fa.md) · **Español** · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/fr.md) · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/pt.md)

**Le presentamos AirLane, un cliente proxy con enrutamiento selectivo para todas las plataformas**: Android, iOS, Windows, macOS, Linux y routers OpenWrt.

El teléfono, el ordenador y el router suelen necesitar clientes proxy distintos, con funciones y calidad desiguales y una configuración tediosa que hay que repetir en cada dispositivo. AirLane quiere resolverlo: un solo cliente completo para todas las plataformas, con una experiencia uniforme y la configuración sincronizada en la nube.

- **Igual en todas partes**: las mismas funciones de enrutamiento en las seis plataformas; si aprende una, las conoce todas
- **Configuración sincronizada en la nube**: configure un dispositivo, guarde una copia en la nube y restáurela en los demás con la misma cuenta
- **Sin escribir archivos de configuración**: importe una suscripción y elija en la interfaz la ruta para IA, streaming o juegos
- **Herramientas incluidas**: selección automática de ruta, conmutación por error, trazado de ruta, prueba de desbloqueo, prueba de fugas y diagnóstico de red

> **AirLane 1.0.11 Beta ya está disponible oficialmente**, con todas las plataformas en la misma versión. Si ya había instalado la 1.0.11, descárguela e instálela de nuevo: el número de versión es el mismo y la aplicación no le avisará. Hemos probado las funciones principales en todas las plataformas. Agradecemos sus preguntas y sugerencias: [abra una incidencia en GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) o únase a nuestro [grupo de Telegram](https://t.me/airlanecloud).

Sitio web oficial: [airlane.cloud](https://www.airlane.cloud/en) · Página oficial de descargas: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Descargas

| Plataforma | Archivo |
| --- | --- |
| Windows 10/11 (64-bit) | [.exe (recomendado)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane-1.0.11-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane-1.0.11-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_armv7.apk) |
| iPhone / iPad | En beta de TestFlight, aún no es pública |

Los archivos `.apk` de OpenWrt son para routers, no para teléfonos Android.

## Novedades respecto a la 1.0.10

### Interfaz y apariencia

- **Nueva interfaz de escritorio**: diseño, tipografía y tarjetas renovados. Llega por primera vez a macOS y mejora en Linux y OpenWrt
- **Cambios desde el inicio**: modo de reglas, global o directo, proxy del sistema y TUN se aplican al momento, sin reconectar
- **Apariencia a su gusto**: colores de tema o uno propio, cuatro estilos (suave, ambiental, vivo, mono) y modo negro puro para OLED
- **Guía de bienvenida**: aparece una vez tras instalar cada versión nueva y explica cómo se clasifica y dirige el tráfico; en el primer uso también ayuda a añadir una suscripción o restaurar una copia
- **Colores de latencia ajustables**: usted decide qué es verde, amarillo o rojo

### Datos de la página de inicio

- **Uso exacto por ruta**: las conexiones y el tráfico se cuentan por la salida real; las rutas activas ya no muestran 0
- **El tráfico se conserva al cerrarse la conexión** y sigue actualizándose en sesiones largas; las conexiones activas ya no se limitan a 200
- **El modo directo** muestra la IP pública, la ubicación, el proveedor y las direcciones locales
- **El modo global** muestra el nodo actual, su IP pública, la latencia y el tráfico; haga clic en un nodo para cambiar
- **Su dirección se muestra primero como IPv4**, no como una larga cadena IPv6; en redes solo IPv6 se sigue mostrando IPv6

### Suscripciones y salidas

- **Actualizar una suscripción la sincroniza de verdad**: nodos nuevos, modificados y retirados, con el recuento de altas y bajas
- **Sus ajustes se conservan**: salidas elegidas, grupos y cadenas siguen funcionando, y los grupos regionales mantienen modo y selección
- **Los nodos actuales se protegen** si el proveedor devuelve una suscripción vacía
- **Salidas de otras suscripciones**: sus nodos aparecen por origen y se pueden elegir directamente

### Políticas y conjuntos de reglas

- **Nueva página de conjuntos de reglas**: agrupados por origen, con su contenido, la ruta de las coincidencias y la última actualización
- **Tres formas de añadirlos**: ya preparados, desde una URL (.list / .txt / .srs, actualización diaria) o propios; varios a la vez, o para crear una clase de tráfico
- **Si falla una actualización** se explica el efecto y la solución, y antes de borrar se ve dónde se usa
- **Las políticas muestran solo los nodos que se aplican**: manda el grupo de salida y se confirman los cambios que afectan a otras

### Herramientas y análisis

- **Página de Herramientas rediseñada**: 13 herramientas en tres tarjetas (enrutamiento, pruebas, configuración), con icono y breve descripción; se cambia entre las del mismo grupo sin volver atrás
- Instantáneas, compartir y exportar, cadena de rutas, simulación y ruta de reenvío están en Herramientas; el análisis de coincidencias, en Análisis
- Las pestañas de Políticas y Proxies siguen el orden de uso

### Correcciones

- macOS: el modo TUN no arrancaba por el error «núcleo no encontrado»
- macOS: el proxy del sistema dejaba de funcionar al pasar de Wi-Fi a cable; ahora sigue a la red y avisa de los fallos
- Añadir un conjunto de reglas fallaba siempre
- El modo global seguía en directo con algunas plantillas importadas
- El tráfico directo sin regla contaba como proxy y Análisis podía contar tráfico dos veces
- Texto superpuesto en la tarjeta de tráfico en ventanas estrechas

Los cambios de la 1.0.10 están en la [versión anterior](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta).

## Instalación

- Windows: ejecute `Airlane_1.0.11_x64-setup.exe`; el instalador no tiene firma de código, así que pulse «Ejecutar de todas formas» si SmartScreen lo bloquea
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

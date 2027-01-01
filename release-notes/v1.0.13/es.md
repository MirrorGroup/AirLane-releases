# Airlane v1.0.13 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.13-beta) · [English](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/en.md) · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/fa.md) · **Español** · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/fr.md) · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/pt.md)

**Le presentamos AirLane, un cliente proxy con enrutamiento selectivo para todas las plataformas**: Android, iOS, Windows, macOS, Linux y routers OpenWrt.

El teléfono, el ordenador y el router suelen necesitar clientes proxy distintos, con funciones y calidad desiguales y una configuración tediosa que hay que repetir en cada dispositivo. AirLane quiere resolverlo: un solo cliente completo para todas las plataformas, con una experiencia uniforme y la configuración sincronizada en la nube.

- **Igual en todas partes**: las mismas funciones de enrutamiento en las seis plataformas; si aprende una, las conoce todas
- **Configuración sincronizada en la nube**: configure un dispositivo, guarde una copia en la nube y restáurela en los demás con la misma cuenta
- **Sin escribir archivos de configuración**: importe una suscripción y elija en la interfaz la ruta para IA, streaming o juegos
- **Herramientas incluidas**: selección automática de ruta, conmutación por error, trazado de ruta, prueba de desbloqueo, prueba de fugas y diagnóstico de red

> **Ya está disponible AirLane 1.0.13 Beta.** El balanceo de carga usa varios nodos a la vez, las salidas muestran la reputación de su IP y las suscripciones con más de 1000 nodos ya no bloquean la aplicación. Agradecemos sus preguntas y sugerencias: [abra una incidencia en GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) o únase a nuestro [grupo de Telegram](https://t.me/airlanecloud).

Sitio web oficial: [airlane.cloud](https://www.airlane.cloud/en) · Página oficial de descargas: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Descargas

| Plataforma | Archivo |
| --- | --- |
| Windows 10/11 (64-bit) | [.exe (recomendado)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane-1.0.13-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane-1.0.13-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_armv7.apk) |
| iPhone / iPad (iOS 16+) | [Beta pública en TestFlight](https://testflight.apple.com/join/8zT3f2ps) · ahora 1.0.12 (40), mismas funciones |

Los archivos `.apk` de OpenWrt son para routers, no para teléfonos Android.

## Novedades respecto a la 1.0.12

### Balanceo de carga (Pro)

- **Varios nodos a la vez**: las políticas y los grupos de salidas tienen un nuevo modo «Balanceo de carga» que reparte las conexiones por igual entre 2, 4 u 8 nodos (4 por defecto), útil para descargas y vídeo
- **Solo se sustituye el nodo que falla**: si uno deja de funcionar, los demás siguen en uso
- **Se ve adónde va cada conexión**: la página de inicio indica cuántos nodos se usan; selecciona la salida para ver las conexiones y la latencia de cada uno
- **Cuándo usarlo**: las conexiones a un mismo sitio salen por IP distintas, así que no conviene para IA, bancos ni otros sitios con cuenta; una conexión aislada no será más rápida. Las rotaciones ya configuradas siguen igual

### Nodos, grupos y pruebas de velocidad

- **Sin bloqueos con más de 1000 nodos**: la interfaz sigue respondiendo tras importar una suscripción grande y las listas se desplazan con más fluidez
- **Tabla de nodos en el móvil**: país, nombre, protocolo, latencia, reputación y calidad; toca un encabezado para ordenar
- **Progreso de la prueba en el móvil**: el botón del rayo muestra el avance y permite detenerla; al final indica cuántos nodos se probaron, funcionan o agotaron el tiempo. Cada grupo puede probarse por separado
- **El iPhone prueba todos los nodos**: la prueba se hace dentro de la aplicación y ya no se omiten nodos por falta de memoria de la VPN
- **Intervalo de prueba por grupo de salidas**: cada grupo puede tener el suyo o seguir el general
- **Elegir nodos por condiciones (Pro)**: región, nombre, suscripción, protocolo, latencia y reputación IP; los miembros se actualizan con la suscripción. También al editar una política
- **Grupos grandes más ligeros**: cada grupo de prueba automática usa como máximo 100 candidatos, con prioridad para los de menor latencia

### Reputación IP y página de inicio

- **«Salud de la salida» pasa a ser «Reputación IP»**: consulta la puntuación de la IP de salida actual y abre el informe completo
- **Reputación en las listas de nodos**: tras una prueba manual, los nodos se consultan uno a uno en segundo plano y el resultado se guarda una semana
- **Tú decides qué se consulta**: en ahorro de energía elige todos los nodos, solo los que están en uso o ninguno. La consulta pasa por el propio nodo hasta `ip.airlane.cloud`
- **IP de salida y tiempo de uso**: la página de inicio muestra la IP pública de cada ruta y cuánto tiempo lleva en uso
- **Clic en una salida en el inicio de escritorio**: primero la selecciona y muestra su reputación y calidad; otro clic abre los detalles

### Políticas y clases de tráfico

- **Ordenar arrastrando en el móvil**: toca «Ordenar» en la página de políticas y arrastra; en el escritorio, las flechas funcionan también con prioridades iguales
- **Guarda tus plantillas**: guarda las clases y políticas actuales como plantilla (1 en el plan gratuito, sin límite en Pro); las importadas y las propias se pueden renombrar
- **«Todos» en los conjuntos de reglas en línea**: todos en una sola lista, separados por categoría
- **Clases predefinidas en políticas de terceros**: las políticas de una suscripción también pueden usar las clases de AirLane y las conservan al actualizar la plantilla
- **Descargas de conjuntos de reglas más fiables**: si un origen no responde se prueban otros; los no compatibles o sin usar se indican como tales en lugar de aparecer siempre como error
- **Editor de políticas más claro**: el mismo orden en todas las plataformas: nombre, prioridad, clase, acción, modo de selección de salida, salida
- **Mira antes las funciones Pro**: el plan gratuito puede abrirlas y ajustarlas; solo al guardar se pide mejorar el plan

### Suscripciones e importación

- **Pausar una suscripción**: sus nodos no participan en conexiones, pruebas ni selección automática y no se actualiza; al reanudarla todo vuelve como estaba
- **Editar una suscripción**: nombre, enlace e intervalo de actualización; si el enlace nuevo falla, se conservan los nodos existentes
- **Importar códigos QR desde el álbum (móvil)**: la imagen se lee en el dispositivo y no hace falta acceso a la cámara
- **Puertos mejor interpretados**: se leen los puertos entre comillas; los nodos con un puerto no válido se omiten con aviso en lugar de pasar a 443 sin decirlo
- **«Añadir suscripción» ahora está encima de la lista (móvil)**: ya no hay que bajar hasta el final

### DNS

- **El DNS para China puede seguir al sistema**: los dominios chinos usan el DNS de la red actual y se adapta al cambiar de red
- **Dominios de la red interna**: los sitios de una empresa o universidad usan el DNS de la red actual y conexión directa; escribe `dominio=dirección DNS` para indicar uno concreto. Funciona en todos los modos de enrutamiento
- **DNS de reserva para los nodos**: cuando el DNS para China sigue al sistema, los dominios de los nodos se buscan primero en un DNS público y, tras 2 segundos, en el de la red actual

### Copias de seguridad y compartir

- **Copias completas en WebDAV y archivo**: incluyen políticas, clases, grupos y ajustes; WebDAV conserva las últimas 10 copias de cada dispositivo y las antiguas se pueden seguir restaurando
- **WebDAV y archivo en el móvil**: sin necesidad de cuenta de AirLane
- **Compartir nodos, rehecho**: los enlaces usan formatos comunes a otros clientes; se corrigen el error al generarlos y los códigos QR que no aparecían

### Interfaz

- **Escritorio más sencillo**: desaparecen las barras de estadísticas de las páginas de proxies y políticas, la comprobación de configuración y la red Mesh; las plantillas pasan a la página de políticas; los campos de texto tienen colores nuevos
- **Móvil**: las pestañas inferiores abren siempre la página principal de su sección; los títulos del editor de políticas destacan más

### Correcciones

- Las conexiones directas a una IP aparecían vacías o como «?»; ahora muestran la IP de destino y su tráfico se cuenta por separado
- El núcleo no arrancaba con un intervalo de prueba superior a 30 minutos
- El núcleo no arrancaba si la salida predeterminada usaba conmutación por error o balanceo de carga
- Las páginas de políticas y de salidas mostraban modos de selección distintos
- En el iPhone, el tiempo de conexión volvía a cero al reabrir la aplicación

### Actualización

- **Cómo actualizar**: instala sobre la versión anterior; la configuración se conserva. Al buscar actualizaciones en la 1.0.12 aparece la nueva versión
- **No vuelvas a una versión anterior**: las contraseñas de los nodos se cifran de otra forma y se convierten en el primer arranque; la 1.0.12 y anteriores no pueden leerlas y habría que actualizar de nuevo las suscripciones
- **iPhone / iPad**: la 1.0.13 está pendiente de la revisión de Apple; TestFlight ofrece ahora la 1.0.12 (40), con las mismas funciones

Los cambios de la 1.0.12 están en la [versión anterior](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta).

## Instalación

- Windows: ejecute `Airlane_1.0.13_x64-setup.exe`; el instalador no tiene firma de código, así que pulse «Ejecutar de todas formas» si SmartScreen lo bloquea
- macOS: abra el DMG y arrastre Airlane a Aplicaciones
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.13_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.13-1.x86_64.rpm`
- OpenWrt: copie antes el archivo a `/tmp`; `uname -m` indica la CPU
  - 22.03 – 24.10: `opkg update && opkg install /tmp/airlane_1.0.13_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.13_openwrt_x86_64.apk`
  - después abra Services → AirLane en LuCI
- Android: descargue e instale el `.apk`; si la firma no coincide con la versión instalada, desinstálela primero
- iPhone / iPad: instale la app [TestFlight](https://apps.apple.com/app/testflight/id899247664) de Apple, abra el [enlace de la beta](https://testflight.apple.com/join/8zT3f2ps) en el dispositivo y toque Aceptar e Instalar

## Limitaciones conocidas

- La versión de Windows no tiene firma de código y el APK de Android usa un certificado de depuración
- No se ha probado la instalación del `.rpm` para ARM; las versiones aarch64 y armv7 de OpenWrt solo se han arrancado en emulación, no en routers reales
- OpenWrt: si el núcleo falla, la red local pasa a conexión directa y el proxy no se reconecta solo

Las capturas y las sumas SHA-256 están en la [página de la versión](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.13-beta).

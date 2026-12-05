# Registro de cambios

Los cambios de WebOS Entware en español, para la pantalla Novedades de la aplicación.  Los títulos de sección (`### Added`, `### Changed`, `### Fixed`) quedan en inglés para que coincidan con el [CHANGELOG.md](../CHANGELOG.md) original, que tiene todas las versiones: la aplicación los traduce sola.

## [2.17.7] - 2026-12-05

### Fixed

- **La página de cada paquete se abre en webOS 6 y anteriores** («Couldn't read about htop: There's no package called htop in Entware's list», [#5](https://github.com/ohmybahgosh/WEBOS-ENTWARE-INSTALLER/issues/5), gracias SiriosDev).  Ahí fallaban todas las páginas de paquetes, y también quitar un paquete desde la aplicación, que pasa por la misma página.  El awk del BusyBox del propio televisor (1.29 en webOS 6) lee un nombre seguido de un espacio y un paréntesis como una llamada a una función con ese nombre, y una línea del script de la página lo tenía, así que awk se detenía.  Ahora está escrito de otra forma, igual que el mismo patrón en `ent info` por SSH.  Una prueba comprueba que el patrón no vuelva.
- **Una página de paquete que no se puede leer dice por qué,** en vez de decir siempre que el paquete no existe.  «There's no package called ...» solo aparece ahora cuando de verdad no está en la lista de Entware.

### Changed

- **La prueba del emulador de webOS 6 ejecuta ahora lo que ejecuta la aplicación del televisor** con el propio BusyBox del firmware: el estado, los complementos, los paquetes instalados, Explorar (con y sin bibliotecas), las actualizaciones, las páginas de paquetes (instalado, no instalado y uno con lo que necesita), la búsqueda, los registros, e instalar y quitar un paquete.

## [2.17.6] - 2026-12-04

### Fixed

- **Explorar carga la lista de paquetes de Entware en webOS 6 y anteriores** («Couldn't read Entware's package list», [#5](https://github.com/ohmybahgosh/WEBOS-ENTWARE-INSTALLER/issues/5), gracias SiriosDev por la salida de SSH que llevó a la causa).  La lista ocupa unos 240 KB, y el Homebrew Channel ejecuta los comandos de las aplicaciones con el propio Node.js del televisor, que deja de leer a los 200 KB en webOS 6 y anteriores (1 MB después), así que la aplicación la recibía cortada.  Ahora la pantalla Paquetes hace que el instalador escriba su respuesta en un archivo en `/tmp` y la lee en trozos de 100 KB, y después borra el archivo.  Por SSH siempre funcionó.

## [2.17.5] - 2026-12-03

### Fixed

- **La lista de paquetes vuelve a cargarse en la aplicación del televisor** («Couldn't read Entware's package list», [#5](https://github.com/ohmybahgosh/WEBOS-ENTWARE-INSTALLER/issues/5), gracias SiriosDev).  El paquete badvpn de Entware tiene ahora comillas en su descripción, y el BusyBox que trae Entware (1.37 y posteriores) no respeta la forma en que el instalador las escapaba en `awk`, así que la lista que envía a la aplicación no era válida.  Ahora las comillas y las barras invertidas se escapan carácter a carácter, lo que funciona igual en cualquier awk.  La misma corrección vale para la página de cada paquete y los registros de las tareas de la aplicación.  Una prueba nueva pasa la lista por el awk de BusyBox, tal como lo instala Entware.

## [2.17.4] - 2026-11-29

### Changed

- **Un icono nuevo para la aplicación,** de la misma familia que LG-USB-2-ETH0, SSH Doctor, FW Block y USB Audio: `#ent` (el comando de Entware) en el azul de Entware, con el contorno de una caja de paquete.  Lo usan la aplicación del televisor, la ficha en el Homebrew Channel y el panel del móvil.

## [2.17.3] - 2026-11-23

### Fixed

- **Quitar el servidor multimedia (DLNA), Transmission, Samba o File Browser ya no muestra errores de opkg** («Collected errors: file_sha256sum_alloc: Failed to open file /opt/etc/minidlna.conf» y «Not deleting modified conffile»).  El archivo de ajustes que escribió el instalador se borraba antes de que opkg quitara el paquete, y opkg comprueba ese archivo primero.  Ahora se borra justo después del paquete, y no se muestra el aviso de opkg de que lo conserva, ya que desaparece al momento.  Lo mismo vale para `ent remove`.

## [2.17.2] - 2026-11-23

### Fixed

- **Los inicios de sesión por SSH en un televisor sin /opt ya no listan todas las variables** como líneas `export ...` ([#5](https://github.com/ohmybahgosh/WEBOS-ENTWARE-INSTALLER/issues/5), gracias SiriosDev).  El propio perfil de inicio de sesión de webOS exporta lo que imprime `systemctl show-environment`, y en la raíz propia de Entware systemctl veía un chroot y no imprimía nada, así que el perfil ejecutaba un `export` vacío.  Ahora systemctl responde ahí igual que fuera, y solo ahí el perfil se salta una respuesta vacía.  Funciona tras el siguiente reinicio, o al momento tras una instalación nueva.

## [2.17.1] - 2026-11-22

### Fixed

- **Desinstalar también desmonta la raíz propia de Entware** en un televisor sin /opt (webOS 4 a 6), en vez de dejar su marco vacío en la RAM hasta el siguiente reinicio.  Se hace desde fuera del marco cuando ya no hay nada funcionando dentro: justo después de desinstalar por SSH, o en la siguiente comprobación de la aplicación tras una desinstalación lanzada desde ella.  No queda nada en `/tmp` ni en `/var/lib`, y las comprobaciones de la aplicación después de desinstalar no lo vuelven a crear.

## [2.17.0] - 2026-11-22

### Added

- **Ya funcionan los televisores sin /opt (webOS 4, 5 y 6, modelos de 2018 a 2021).**  Su firmware no tiene `/opt` y el sistema es de solo lectura, así que la instalación se detenía con «This firmware has no /opt folder» ([#5](https://github.com/ohmybahgosh/WEBOS-ENTWARE-INSTALLER/issues/5), gracias SiriosDev).  En esos televisores, Entware se monta ahora en una raíz propia.  **Entware no está en la RAM:** se instala en el almacenamiento del televisor, igual que en cualquier otro, y los paquetes, ajustes y archivos se conservan tras reiniciar.  En la RAM solo hay un pequeño marco para él (un tmpfs con las carpetas del propio televisor montadas dentro y un `/opt` para Entware), y el script de arranque lo vuelve a crear tras cada reinicio.  No cambia nada en el sistema del televisor.  El instalador, la aplicación, sus tareas en segundo plano, el script de arranque y los inicios de sesión por SSH entran solos; para un solo comando por SSH está `sh /var/lib/webos-entware/webos-entware-root run COMMAND`.  Los entornos aislados de las aplicaciones no entran, nada montado dentro se ve fuera, y las unidades USB aparecen, también las que se conectan después.  Probado con el firmware webOS 6.5.3 (LM21A) arrancado en un emulador: una instalación, un complemento de Entware, un reinicio, un inicio de sesión por SSH, doctor y una desinstalación.  Pruebas nuevas lo comprueban en cada push.

### Fixed

- **El README decía que webOS 4 y posteriores deberían funcionar,** cuando webOS 4 a 6 no podían hasta ahora.  Ahora los enumera con cómo funcionan.

## [2.16.1] - 2026-11-21

### Added

- **Novedades en tu idioma.**  Después de que la aplicación se actualice, sus cambios se muestran en español o ruso si la aplicación está en uno de ellos, con los títulos Añadido, Cambiado y Corregido, igual que LG-USB-2-ETH0 y FW Block.  Los registros de cambios traducidos están en [`docs/changelog.es.md`](changelog.es.md) y [`docs/changelog.ru.md`](changelog.ru.md).
- **Ayuda, Novedades** muestra los cambios de esta versión en cualquier momento, no solo una vez después de actualizar.
- **La aplicación muestra qué trae una actualización antes de instalarla,** en su idioma cuando la versión tiene esa traducción.  Cada versión lleva ahora sus registros de cambios, comprobados con su SHA256SUMS igual que la propia aplicación.

### Security

- **Las versiones van firmadas, y la aplicación solo se actualiza a una firmada.**  El `SHA256SUMS` de cada versión se firma con la clave del proyecto en el ordenador del autor, nunca en GitHub, y el instalador comprueba la firma con `openssl` contra la clave que lleva dentro (o su copia de respaldo sin conexión) antes de ofrecer, mostrar o instalar una actualización.  Cada archivo que la aplicación toma de una versión se comprueba con esas sumas firmadas, así que una versión subida por otra persona no se instala.  Las claves están en [`release-signing-key.pub`](../release-signing-key.pub) y [`SECURITY.md`](../SECURITY.md#release-signing), igual que en LG-USB-2-ETH0.

## [2.16.0] - 2026-11-20

### Added

- **La aplicación del televisor y el panel del móvil en español y ruso,** además de inglés.  La aplicación sigue el idioma del televisor, o elige uno en **Ayuda**, **Idioma**; el panel del móvil sigue el del móvil.  Están traducidos los complementos, las categorías y los consejos de Paquetes, la referencia de comandos SSH, y los problemas y notas que la comprobación completa encuentra en la pantalla principal.  Los registros de tareas, la propia comprobación completa y los informes para GitHub quedan en inglés, igual que por SSH.  Una prueba nueva, `tests/check-i18n.js`, hace fallar el CI si algún texto de la aplicación o del panel no tiene traducción.

### Changed

- **El menú de la aplicación tiene pestañas y letra más grande,** como LG-USB-2-ETH0, SSH Doctor y FW Block, para que se lea bien en un televisor pequeño: **Paquetes** (actualizaciones de paquetes, paquetes, complementos), **Entware** (una actualización de la aplicación, comprobar y reparar, mover, desinstalar) y **Ayuda** (comandos SSH, la comprobación completa y los registros, informes para GitHub, idioma).  Los botones miden 40px en vez de 27px, y la tarjeta de estado, las ventanas emergentes y la pantalla Paquetes también son más grandes.  La tarjeta de estado muestra lo que importa, y deja nano, los certificados y locate para cuando alguno necesita atención.  La aplicación se abre en Paquetes, o en Entware cuando hace falta instalar, reparar o actualizar la aplicación.
- **Una lista en una ventana emergente nunca muestra una fila cortada por la mitad:** empieza en el borde superior de una fila, y la fila que no cabe queda para el siguiente desplazamiento.

### Fixed

- **Desinstalar limpia todo lo suyo:** detiene el panel del móvil y cualquier programa que siga ejecutándose desde Entware (como `tv serve` o tmux) antes de quitarlo, para que nada siga funcionando desde archivos borrados.  Los scripts de inicio creados con `tv autostart` se desactivan (usan `tv`, que se va con Entware) pero se conservan, y sus archivos temporales en `/tmp` se borran.  La sesión SSH de otra persona no se toca.
- **Dos tareas iniciadas en el mismo momento ya no pueden ejecutarse las dos donde `mkdir` informa de éxito al perder una carrera,** como hace uutils coreutils de la 0.8 a la 0.10 (Ubuntu 26.04).  El bloqueo de tareas y el de inicio se toman ahora con un archivo que solo un proceso puede crear, no solo con `mkdir`.

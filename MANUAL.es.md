<p align="center">
  <a href="MANUAL.md">English</a> · <strong>Español</strong>
</p>

# Manual de usuario de bridge by kope

**Android 11 o posterior · Alfa 0.7.0** · [Descargar APK](https://github.com/pavillavic/bridge-by-kope/releases/download/v0.7.0-dev/bridge-by-kope-0.7.0-dev.apk) · [Ver las 39 capturas](GALLERY.es.md) · [Inicio](README.es.md) · [Historial](CHANGELOG.es.md)

[Primera apertura e inicio](#primera-apertura-e-inicio) · [Actualizar Bridge](#actualizar-bridge) · [Duplicación de pantalla y control remoto](#duplicación-de-pantalla-y-control-remoto) · [ADB y Platform Tools](#adb-y-platform-tools) · [Samsung DeX y pantallas secundarias](#samsung-dex-y-pantallas-secundarias) · [Instalador](#instalador) · [Duplicados](#duplicados) · [Apps y tiendas](#apps-y-tiendas) · [Monitor](#monitor) · [Archivos](#archivos) · [Diagnóstico](#diagnóstico) · [Actividad y registros](#actividad-y-registros) · [Ajustes, permisos y ayuda](#ajustes-permisos-y-ayuda) · [Referencia de operaciones ADB](#referencia-de-operaciones-adb)

### Elige una conexión

| Quiero… | Abre | Necesitas |
| --- | --- | --- |
| Ver o controlar otro Android por Wi-Fi | [Control → Duplicar pantalla](#vincular-otro-android-por-wi-fi) | Ambos equipos en la misma red privada y la depuración inalámbrica activa en el otro Android. |
| Ver o controlar otro Android por cable | [Control → Conectar por USB OTG](#conectar-por-usb-otg) | El celular que usas como visor debe funcionar como anfitrión USB. Necesitas un cable de datos y la depuración USB activa en el otro equipo. |
| Trabajar con dos equipos remotos | [Control → Dos equipos](#pantalla-virtual-y-multivista) | Dos equipos vinculados por separado mediante Wi-Fi. |
| Usar ADB en este celular | [Equipos → Depuración inalámbrica](#vincular-este-teléfono-con-adb-local) | Wi-Fi y una vinculación inicial con Bridge en este teléfono. |
| Instalar mediante ADB en este celular | [Instalador → ADB local](#instalar-en-este-teléfono-con-adb-local) | Perfil principal, Wi-Fi y vinculación local. |
| Instalar desde el almacenamiento | [Instalador → Android](#seleccionar-y-revisar-paquetes) | Acceso al archivo elegido y permiso de Android para instalar apps. |
| Instalar con la vinculación de Termux | [Instalador → Termux](#elegir-el-método-de-instalación) | Termux, su paquete de herramientas de Android y permiso para que Bridge ejecute comandos en Termux. |
| Usar un monitor o televisor conectado | [Samsung DeX y pantallas secundarias](#samsung-dex-y-pantallas-secundarias) | Una pantalla activa donde Android permita abrir apps. |
| Gestionar apps en otro Android | [Apps → Elegir equipo](#gestionar-apps-en-otro-android) | Un Android vinculado o un equipo USB autorizado. |
| Enviar fotos o documentos | [Archivos → Enviar](#enviar-a-otro-equipo) | El menú Compartir de Android o un equipo vinculado. |

## Primera apertura e inicio

Busca **Bridge** en la lista de aplicaciones. Dentro de la app verás el logotipo completo de **bridge by kope**.

- **Bienvenida.** Primero se forma la «b» verde limón. El resto del nombre se desliza hasta completar el logotipo y este se mueve a la cabecera. Toca la pantalla para saltar la animación. Usa el sol o la luna para cambiar de tema y el globo para elegir el idioma.
- **Empezar** ofrece tres opciones. **Uso básico → Ir al inicio** abre las herramientas locales. **ADB local → Conectar ADB** abre la configuración de depuración inalámbrica para este celular. **Otro Android → Control** abre las herramientas remotas. Toca **Configurar después** para omitir este paso. Puedes volver desde **Ajustes → Primera apertura**.
- **Equipo.** La fila superior muestra el nombre del celular, el perfil y el estado Local o ADB. Tócala para abrir Equipos. Elige **Otro Android** para ir a Control o **Conectar por USB OTG** para usar un cable.
- **Lecturas.** Las tarjetas de batería, RAM y almacenamiento muestran los cambios recientes. Toca esa zona para abrir Monitor. Una raya indica que el dato no está disponible.
- **Accesos principales.** Debajo de las lecturas están Control, Instalador y Duplicados. Desplázate hacia abajo para ver Apps y Tiendas, Equipos y Avanzadas, y al final Archivos y Actividad.
- **Navegación.** La barra inferior da acceso a Inicio, Control, Instalar y Apps. En el instalador con ADB local, el botón inferior cambia según el paso actual. Toca el logotipo de la cabecera para ir al inicio, **Buscar herramientas** para encontrar otra función o Atrás para volver un paso. Desactiva **Barra de cristal líquido** en Ajustes si prefieres un fondo sólido.
- **Cabecera.** En Inicio, toca el ícono de información para abrir Información o el engrane para entrar a Ajustes. Dentro de una herramienta, estos íconos muestran un panel de ayuda o de configuración. Toca **Cerrar** para seguir donde estabas.

## Actualizar Bridge

**Si usas la 0.6.0 o una anterior**, descarga [la APK de la 0.7.0](https://github.com/pavillavic/bridge-by-kope/releases/download/v0.7.0-dev/bridge-by-kope-0.7.0-dev.apk) en el celular, ábrela y toca **Actualizar**. Si Android lo solicita, permite que la app con la que abriste el archivo instale aplicaciones. Puedes conservar la instalación actual. Cuando termine, abre **Bridge**.

### Buscar una versión nueva

- **Búsqueda automática.** Al abrir Bridge o volver a la app, se consulta la última versión pública en GitHub. Si hay una nueva, el aviso espera a que termine la animación de entrada y la pantalla de Inicio esté libre. Si la consulta automática falla, puedes seguir trabajando sin interrupciones.
- **Búsqueda manual.** Abre **Ajustes → Actualizaciones → Buscar actualizaciones**. La tarjeta muestra tu versión y el resultado. Desactiva **Buscar al abrir bridge** para limitar la búsqueda a las consultas manuales.
- **Más tarde.** Cierra el aviso para seguir usando Bridge. Toca **Ver actualización** en Ajustes para volver a abrirlo. También puede aparecer la próxima vez que abras la app.

### Descargar y confirmar

1. Revisa las novedades, la versión y el tamaño de la descarga. Toca **Actualizar ahora**.
2. Si se solicita permiso, toca **Abrir ajustes**, permite que Bridge instale aplicaciones y vuelve a la app.
3. Sigue el progreso desde Bridge. Durante la descarga puedes tocar **Cancelar**. La APK se guarda temporalmente en la caché privada de la app.
4. Bridge comprueba el tamaño, la suma SHA-256, el ID del paquete, la versión, el número de compilación y el certificado de firma. Cuando Android lo solicite, confirma la actualización.

**Si algo falla.** Si GitHub no responde, revisa tu conexión y vuelve a intentarlo más tarde. Si falla la descarga, comprueba también el espacio libre. Si la verificación falla, Bridge detiene la instalación. Consulta de nuevo la versión y vuelve a descargarla. Si Android cierra el instalador, comprueba la versión instalada en **Ajustes → Acerca de**.

[Ver el actualizador en ambos temas](GALLERY.es.md#actualizaciones-en-la-app) · [Notas de la versión en inglés](https://github.com/pavillavic/bridge-by-kope/releases/tag/v0.7.0-dev) · [SHA-256](https://github.com/pavillavic/bridge-by-kope/releases/download/v0.7.0-dev/SHA256SUMS.txt)

## Duplicación de pantalla y control remoto

**Inicio → Control → Duplicar pantalla** abre el visor de Android a Android basado en **scrcpy 5.1**. El celular con Bridge es el visor. El otro Android es el equipo que quieres ver o controlar. Usa un equipo tuyo o uno que tengas permiso para manejar.

### Vincular otro Android por Wi-Fi

1. Conecta ambos equipos a la misma red Wi-Fi privada. Desbloquea el otro Android, que debe tener Android 11 o posterior, y abre **Opciones de desarrollador → Depuración inalámbrica**.
2. En Bridge, abre **Control → Duplicar pantalla → Equipo 1**. En el otro equipo, toca **Vincular dispositivo con código de vinculación** y deja abierto el cuadro.
3. En Bridge, escribe en campos separados la dirección IPv4 privada del otro equipo, el puerto de vinculación y el código de seis dígitos. La dirección lleva puntos. En los otros dos campos escribe solo números. Toca **Vincular equipo**. Puedes cancelar mientras se conecta.
4. Vuelve a la pantalla principal de **Depuración inalámbrica** del otro equipo. Escribe en Bridge el **Puerto de conexión** que aparece junto a la dirección IP. El cuadro de vinculación usa otro puerto.
5. Elige la calidad de video y las opciones de control, audio y grabación. Toca **Conectar**. En una vinculación nueva, compara el número de Bridge con el de la notificación de Bridge en el otro equipo. Si coinciden, toca **Los números coinciden** antes de que pasen 60 segundos. Si no puedes comprobarlo, desconéctate.

**Equipos guardados.** Cada pestaña recuerda su destino y sus credenciales. Toca **Reconectar** para volver a un equipo. Si Android asigna otro puerto de conexión, actualízalo. Si cambia la dirección o la identidad, toca **Volver a vincular**. Desde el formulario de vinculación, **Usar equipo vinculado** recupera la conexión guardada. **Olvidar aquí** borra el destino de esa pestaña. Para revocar el acceso en el otro equipo, elimina la vinculación en sus ajustes de depuración inalámbrica.

*Interfaz en inglés con datos de conexión y vinculación de ejemplo.*

| **Duplicar pantalla**<br><a href="images/0.7.0/pairing.png"><img src="images/0.7.0/pairing.png" width="240" alt="Vinculación por Wi-Fi y acceso a la conexión por USB OTG"></a> | **Control remoto**<br><a href="images/0.7.0/remote-control.png"><img src="images/0.7.0/remote-control.png" width="240" alt="Opciones de video, controles táctiles, teclado, audio, grabación y pantalla virtual"></a> |
| :---: | :---: |

**Si no puedes vincular**, verifica que la dirección corresponda a otro dispositivo de la red privada. Bridge admite direcciones IPv4 privadas y puertos del 1024 al 65535. Si el cuadro muestra `192.168.2.20:41234`, escribe `192.168.2.20` en la dirección y `41234` en el puerto de vinculación. Usa el código vigente de ese mismo cuadro. Después de vincular, cambia al puerto de la pantalla principal de depuración inalámbrica.

### Ver y controlar la otra pantalla

| Control | Cómo usarlo |
| --- | --- |
| Solo ver | Deja desactivado **Permitir toques y teclado**. El visor ajusta el video al espacio disponible y sigue los cambios de tamaño y orientación de la otra pantalla. |
| Toques | Activa **Permitir toques y teclado** antes de conectar. Toca la imagen para enviar un toque. Mantén el dedo en el mismo sitio para una pulsación larga. |
| Gestos | Arrastra un elemento para moverlo, desliza para desplazarte o cambiar de página y usa varios dedos para acercar o alejar la imagen en apps compatibles. |
| Navegación | **Atrás**, **Inicio** y **Recientes** en la barra del visor actúan sobre el otro Android. |
| Volumen | Ajusta el otro equipo con **Volumen −** y **Volumen +**. Desliza la barra hacia los lados para ver más controles. |
| Texto | Selecciona un campo en la pantalla remota, toca **Teclado**, escribe una línea y elige **Enviar** o **Cancelar**. El límite por envío es de 300 bytes en UTF-8. Los caracteres admitidos dependen del teclado remoto. |
| Edición | **Intro** envía la tecla Intro y **Borrar** elimina el carácter anterior. |
| Estado | El visor indica si se está conectando, espera confirmación, inicia la sesión, muestra video o está grabando. Los errores de audio y grabación aparecen por separado. |
| Finalizar | Toca **Desconectar** en el visor. Al cerrar el visor terminan sus sesiones. Si Bridge pasa a segundo plano, deja de compartir la pantalla. |

### Calidad de video, audio y grabación

En el panel del equipo vinculado, desliza **Calidad de video** hacia los lados para ver los tres perfiles H.264. La medida corresponde al límite del lado más largo de la imagen. La fluidez real depende de los equipos y la conexión.

| Perfil | Lado más largo | Límite de cuadros por segundo | Tasa de bits |
| --- | ---: | ---: | ---: |
| Bajo | 720 px | 30 fps | 2 Mbps |
| Estándar, predeterminado | 1080 px | 30 fps | 5 Mbps |
| Alto | 1920 px | 60 fps | 10 Mbps |

- **Reproducir aquí el audio remoto** envía el sonido al visor en PCM estéreo de 16 bits a 48 kHz. El otro equipo puede dejar de sonar. Android y algunas apps restringen la captura de audio.
- **Grabar video sin sonido** guarda clips MP4 en `Movies/bridge` en el celular que usas como visor. Un indicador aparece al grabar. Si cambia la orientación o se reinicia el codificador, se crea otro clip. Desconecta la sesión para terminar de guardar el video actual.
- **Privacidad.** El visor pide a Android que proteja su ventana. La sincronización automática del portapapeles está desactivada. El servidor incluido se ejecuta temporalmente en el otro equipo. Toca el crédito de **scrcpy 5.1** en la pantalla de conexión para leer la licencia.

### Pantalla virtual y multivista

- **Control → Pantalla virtual (experimental)** abre la conexión con una pantalla remota independiente seleccionada. También puedes activarla en las opciones del equipo. Bridge solicita un escritorio de 1280 × 720 a 240 dpi con controles habilitados. El Android remoto necesita un lanzador que pueda ejecutarse en una pantalla secundaria.
- En **Control → Dos equipos**, configura **Equipo 1** y **Equipo 2** con direcciones distintas. Elige por separado la calidad, los toques, el audio, la grabación y las opciones de pantalla.
- **Multivista · Conectar ambos** aparece cuando los dos están listos. Confirma cada sesión por separado. En vertical, las vistas se apilan. En horizontal quedan lado a lado. Cada panel tiene sus controles y su botón **Desconectar**. Toca **Reconectar** en un panel detenido para volver a intentarlo sin cerrar la otra sesión. Cierra el visor para finalizar ambas.

### Conectar por USB OTG

1. Abre **Control → Conectar por USB OTG**, el acceso USB de **Equipos** o el panel USB de **Duplicar pantalla**. Usa un celular que admita el modo anfitrión USB y un cable de datos. Desbloquea el otro equipo y activa allí la depuración USB.
2. Toca **Actualizar lista USB**, elige el Android y pulsa **Solicitar acceso USB**. Concede el permiso de Android para ese equipo. La autorización ADB por USB es independiente de las vinculaciones Wi-Fi.
3. Elige la calidad de video y las opciones de toques y teclado, audio, grabación sin sonido o pantalla virtual. Toca **Iniciar conexión USB**. Revisa y acepta la solicitud de depuración en el otro equipo.
4. Toca **Desconectar** antes de retirar el cable. Si se suelta, vuelve a conectarlo, actualiza la lista y selecciona el equipo otra vez. **Ocultar opciones USB** cierra el panel.

## ADB y Platform Tools

Bridge incluye un cliente ADB para Android. **Equipos** conecta este teléfono, **Control** conecta otro Android y **Instalador → Termux** utiliza las herramientas de Android que instalaste en Termux. Aquí se explican las operaciones de ADB disponibles en Bridge 0.7.0. La terminal acepta comandos de la shell de Android en el celular conectado.

### Vincular este teléfono con ADB local

1. En Inicio, abre **Equipos** o toca el nombre del celular. Revisa el equipo, el modelo, la versión de Android, el perfil actual o de trabajo y la conexión. **Avanzadas → Conexiones** abre la misma página.
2. Toca **Opciones de desarrollador**. Conéctate a Wi-Fi y activa **Depuración inalámbrica**. Abre Ajustes y Bridge en pantalla dividida para mantener abierto el cuadro de vinculación.
3. En Android, toca **Vincular dispositivo con código de vinculación**. En Bridge, toca **Detectar puerto** o escribe los números que aparecen después de los dos puntos en ese cuadro. Introduce el código de seis dígitos, incluido el cero inicial si lo hay, y toca **Vincular**. El código es temporal.
4. Si ya lo habías vinculado, toca **Ya vinculé este teléfono**. Detecta o escribe el **Puerto de conexión** de la pantalla principal de depuración inalámbrica y toca **Conectar**. Usa **Volver a vincular** para repetir la configuración inicial.
5. Espera a que aparezca **ADB conectado**. Bridge comprueba que la conexión corresponde a este mismo teléfono. Toca **Abrir Monitor** para consultar las lecturas de todo el equipo.

| Acción | Resultado |
| --- | --- |
| Conectar automáticamente | Busca el servicio ADB local al abrir Bridge o volver a la app y reintenta si se pierde la conexión. |
| Detectar puerto | Busca el servicio de vinculación o conexión que corresponde al paso actual. Si falla la detección, escribe el puerto de la pantalla correspondiente de Android. |
| Recuperar la conexión | Comprueba la red Wi-Fi, el cuadro abierto y el puerto. Al abrir un cuadro nuevo cambia el código y también puede cambiar el puerto. Los avisos distinguen entre puerto cerrado, espera agotada, conexión rechazada y errores de identidad. |
| Desconectar | Cierra ADB local y pausa la reconexión automática. Vuelve a activar **Conectar automáticamente** para reanudarla. |
| Revocar el acceso | En **Depuración inalámbrica → Dispositivos vinculados** de Android, olvida la entrada de bridge by kope. Si la creaste antes del cambio de nombre, puede aparecer como DeployX Mobile. |

### ADB avanzado

Abre **Avanzadas → Herramientas ADB**. Conecta ADB local desde **Equipos** para consultar el sistema, leer el Logcat del sistema y usar los controles ADB locales.

| Herramienta | Pasos y resultado |
| --- | --- |
| Pantalla y sistema | Toca **Consultar ajustes** para ver la resolución y densidad originales, los valores personalizados, el ID del usuario activo, los ID de usuarios y perfiles, el estado de la depuración inalámbrica y el ahorro de batería. Toca de nuevo para actualizar. |
| Logcat del sistema | Toca **Leer registro del sistema** para consultar hasta 100 entradas recientes del registro de Android. Busca en la copia, activa **Solo advertencias y errores** y elige **Actualizar** o **Borrar y cerrar**. Al cerrar se borra la copia local. |
| Resolución y densidad | En **Controles ADB locales**, toca **Consultar ajustes**. Escribe el ancho en píxeles y la densidad en dpi. Bridge calcula la altura para conservar la proporción original y muestra las dimensiones propuestas. |
| Probar y conservar | Elige **Probar 20 segundos**, revisa el cambio y confirma. El ajuste afecta a toda la pantalla del teléfono. Toca **Conservar cambios** para aceptarlo o **Deshacer** para volver. Si se agota el tiempo, Bridge solicita restaurar los ajustes anteriores. |
| Restablecer valores de Android | Quita la resolución y la densidad personalizadas. Revisa los valores predeterminados y confirma la prueba. |
| Redirección TCP local | En **Controles ADB locales**, escribe dos puertos distintos entre 1024 y 65535. Toca **Conectar** para redirigir el puerto de entrada de 127.0.0.1 al puerto de destino del mismo celular. Revisa la redirección activa. Se cierra al tocar **Desconectar** o salir de la pantalla. |
| Terminal ADB | Escribe una línea de hasta 2048 bytes en UTF-8, por ejemplo `wm size`. Toca **Revisar**, comprueba el comando y elige **Ejecutar** o **Cancelar**. Puedes leer hasta 128 KiB de salida durante un máximo de 15 segundos, desplazarte o seleccionar texto para copiarlo. Al cerrar se borra la salida. El comando puede seguir ejecutándose en Android. |
| Reiniciar teléfono | Guarda tu trabajo y detén las redirecciones. Toca **Reiniciar teléfono** y revisa el aviso. Confirma para solicitar el reinicio de este celular o cancela para seguir conectado. |
| Pantallas secundarias | Revisa las pantallas disponibles, abre sus ajustes o elige una app para iniciarla en la pantalla seleccionada. Consulta la sección de Samsung DeX. |

### Dónde encontrar las demás operaciones ADB

| Operación | Herramienta |
| --- | --- |
| Instalar una APK o un paquete dividido | **Instalador → ADB local** crea una sesión de instalación de Android, transfiere las partes, confirma la sesión y comprueba la versión instalada para el usuario 0. Si falla antes de confirmar, abandona la sesión. |
| Archivos de expansión | **Instalador** revisa los manifiestos XAPK compatibles y las rutas de destino OBB. ADB local copia esos datos por separado e informa del resultado. |
| Conexión e instalación por Termux | **Instalador → Termux** usa la vinculación ADB de Termux. Comprueba la conexión y el usuario activo, transfiere y verifica el paquete y devuelve el resultado. |
| CPU, memoria, gráficos, sensores térmicos y procesos | **Monitor** añade lecturas del sistema y una lista de procesos con buscador cuando ADB local y el equipo lo permiten. |
| Vinculación remota, transferencia del servidor y transmisión | **Control** gestiona la vinculación Wi-Fi o la autorización USB, transfiere el servidor scrcpy incluido y abre los canales de video, audio y control elegidos para la sesión. |

## Samsung DeX y pantallas secundarias

- En equipos Samsung, abre **Control → Samsung DeX** o **Avanzadas → Samsung DeX**. Consulta si One UI informa que DeX está apagado, activo, en el propio equipo o en una pantalla externa. Si el estado no está disponible, Android no indicó el modo.
- **Abrir ajustes de DeX** utiliza el acceso disponible en Samsung. Si se abre **Dispositivos conectados**, elige **Samsung DeX**. Si aparecen los ajustes generales, busca DeX. Puedes iniciar o detener DeX desde el panel de ajustes rápidos de Samsung.
- **Pantallas secundarias** muestra el nombre, ID y resolución de cada pantalla pública disponible para presentaciones. La lista cambia al conectar o desconectar pantallas. **Ajustes de pantalla** abre las preferencias de Android.
- **Abrir una app aquí** permite elegir una aplicación para esa pantalla. Busca por nombre o paquete, elige una app habilitada o cancela. Android decide si puede abrirla o moverla allí.
- **Abrir bridge by kope en esta pantalla** inicia el lanzador de escritorio de Bridge en la pantalla elegida. Usa **Abrir una app aquí** o toca **Cerrar** para salir. Si desconectas esa pantalla, se cierra su lanzador.

*Interfaz en inglés con datos de equipo de ejemplo.*

| **Samsung DeX**<br><a href="images/0.7.0/dex.png"><img src="images/0.7.0/dex.png" width="240" alt="Ajustes de Samsung DeX y controles de pantallas secundarias"></a> | **ADB avanzado**<br><a href="images/0.7.0/adb-tools.png"><img src="images/0.7.0/adb-tools.png" width="240" alt="Conexión ADB local y pantallas secundarias"></a> |
| :---: | :---: |

## Instalador

Abre **Inicio → Instalador** o toca **Instalar** en la barra inferior. Revisa primero el método y el destino. Bridge recuerda el último método de este teléfono. Si aparece **ADB local** arriba, tócalo para cambiar a **Android** o **Termux**, o para elegir otro equipo.

### Instalar en este teléfono con ADB local

1. **Conexión.** En el perfil principal, elige **ADB local**. La primera vez, abre **Conexión manual** y sigue los [pasos de vinculación](#vincular-este-teléfono-con-adb-local). Usa el puerto y el código de seis dígitos del mismo cuadro. Después, deja activo **Conectar automáticamente** para que Bridge encuentre el puerto de conexión vigente.
2. **Archivo.** Al conectarse, el instalador abre **Descargas**. Escribe parte del nombre en **Buscar instalador** o elige **APK**, **XAPK**, **APKM** o **APKS**. Toca **Todos** para quitar el filtro. Si acaba de terminar una descarga, toca la flecha de actualización.
3. **Instalar.** Toca un archivo para prepararlo. Revisa el destino, el ID del paquete, el código de versión, el tamaño y el número de partes APK. Toca **Instalar** una vez. Esta operación puede actualizar una app existente. Mantén Bridge abierto mientras se procesa la cola.

| **ADB local**<br><a href="images/0.7.0/install.png"><img src="images/0.7.0/install.png" width="240" alt="ADB local"></a> | **Archivos del instalador**<br><a href="images/0.7.0/downloads.png"><img src="images/0.7.0/downloads.png" width="240" alt="Archivos del instalador"></a> |
| :---: | :---: |
| **Selección múltiple**<br><a href="images/0.7.0/multiple.png"><img src="images/0.7.0/multiple.png" width="240" alt="Selección múltiple"></a> | **Lista para instalar**<br><a href="images/0.7.0/review.png"><img src="images/0.7.0/review.png" width="240" alt="Lista para instalar"></a> |

**¿Ya habías vinculado el celular?** Toca **Abrir depuración inalámbrica**, actívala en Android y vuelve a Bridge. Si hace falta, toca **Ya la activé · Reintentar**. Para volver a conectar manualmente, usa el puerto de la pantalla principal de depuración inalámbrica. El cuadro de vinculación muestra otro puerto.

### Seleccionar y revisar paquetes

- Con **Elegir varios** puedes marcar más de un archivo. Toca **Añadir archivos** para incorporarlos a la cola. Puedes preparar hasta 20. Si instalas varios, revisa el número en **Instalar**. También puedes instalar un solo elemento que esté listo.
- **Cambiar carpeta** abre el selector de carpetas de Android. Elige una y concede acceso. La lista de Bridge muestra carpetas y nombres de instaladores compatibles. Usa **Subir una carpeta** para volver al nivel superior o **Descargas** para regresar a la lista local cuando esté disponible.
- **¿No aparece tu archivo? → Explorar con Android** abre el selector del sistema. Un XAPK puede tener ícono de ZIP. Elígelo si el nombre real termina en `.xapk`. El selector del sistema también puede mostrar otros tipos de archivo. Bridge comprueba el nombre antes de añadirlo a la cola.
- Si usas **Android**, **Termux** o un destino remoto, toca **Elegir archivo**. Si aparece **Revisar instalación**, confirma el equipo, el método y los paquetes seleccionados antes de continuar. Android puede pedir permiso o confirmación.
- Para elegir **otro Android**, toca la fila del equipo y selecciona uno vinculado por Wi-Fi o autorizado por USB. Antes de enviar archivos, comprueba que diga **ADB remoto · Perfil principal**. Elige **Este teléfono** para regresar a los métodos locales.

| Formato | Qué seleccionar |
| --- | --- |
| APK | Un paquete de Android independiente. Android comprueba la firma de la app antes de instalarla. |
| APKM | Un archivo compatible con una sola APK base y sus partes correspondientes. |
| APKS | Un conjunto de APK compatible, incluidos los que exporta Bridge. Elige una sola variante para el equipo. Los índices complejos como `toc.pb` no son compatibles. |
| XAPK | Un paquete compatible con partes APK que correspondan entre sí. El índice puede omitir la base si Android la identifica dentro del paquete. Para usar archivos de expansión, el XAPK debe incluir el manifiesto correspondiente. Si ves archivos OBB en la revisión, selecciona **ADB local**. |

**Comprobación de paquetes.** Bridge revisa el contenedor, los nombres internos, la APK base, las partes repetidas, los identificadores, las versiones y la información de firma. Elige las partes reconocidas de arquitectura de CPU, densidad e idioma para el destino. Incluye solo una versión de cada app por lote. Cada conjunto admite hasta 128 APK y dos archivos OBB dentro del límite de 2 GiB. El espacio libre puede reducir ese límite. Se rechazan archivos cifrados y variantes ambiguas.

### Elegir el método de instalación

| Método | Pasos |
| --- | --- |
| Android | Si se solicita, toca **Revisar permiso**. Permite que Bridge instale apps desconocidas en los ajustes de Android. Vuelve a la cola, que conserva tu selección, y confirma cada instalación en el sistema. |
| ADB local | Usa el perfil principal de Android, usuario 0. Vincula desde **Conexión manual** o **Equipos**. Revisa la cola antes de tocar **Instalar**. |
| ADB remoto | Elige el otro Android, comprueba su nombre y usa su perfil principal. Para un XAPK con archivos de expansión, usa ADB local en el celular de destino. |
| Termux | Usa el perfil principal y una instalación de Termux que incluya herramientas de Android y permita devolver resultados de comandos. Sigue los pasos de abajo. Termux usa su propia vinculación ADB. |

**Configurar Termux**

1. Elige **Termux**. Toca **Abrir Termux** si está disponible. Si hace falta, instala las herramientas de Android en Termux con `pkg install android-tools`.
2. Activa **Depuración inalámbrica**. La primera vez, abre el cuadro de vinculación de Android junto a Termux. En `adb pair 127.0.0.1:PAIRING_PORT`, sustituye `PAIRING_PORT` por el puerto del cuadro y ejecuta el comando. Escribe el código cuando se solicite.
3. Termux debe aceptar comandos externos. Activa `allow-external-apps=true` en `~/.termux/termux.properties` y aplica el cambio con `termux-reload-settings`. Concede acceso a comandos solo a apps de confianza.
4. En Bridge, elige **Autorizar a bridge by kope para usar Termux**. Puedes revisar o revocar ese permiso de Android en **Ajustes de la aplicación**.
5. Deja **Puerto de conexión** vacío para que se detecte automáticamente o escribe el que aparece en la pantalla principal de depuración inalámbrica. Revisa y confirma la instalación. Mantén Bridge abierto hasta que Termux devuelva el resultado.

### Gestionar la cola y resolver errores

La cola se detiene si falla un elemento. Las apps que ya se instalaron permanecen en el equipo. Lee el mensaje de la fila correspondiente antes de continuar.

| Qué ves | Qué hacer |
| --- | --- |
| El archivo falta o no se puede leer | Toca **Reintentar lectura**. Si el archivo cambió de sitio o caducó el permiso, usa **Elegir otro archivo** para sustituirlo en esa fila. |
| La firma es distinta o hay una versión más reciente instalada | En **Ajustes de la app**, revisa la aplicación instalada. Busca en la fuente original una actualización que coincida con la firma y cumpla los requisitos de versión. |
| Poco espacio | Toca **Gestionar almacenamiento**. Libera espacio para el paquete y los archivos extraídos y vuelve al instalador. |
| CPU o versión de Android incompatible, o faltan partes APK | Elige un paquete completo para el equipo de destino. Incluye la base y las partes correspondientes. |
| Se perdió la conexión antes de recibir la respuesta final | Toca **Reconectar y comprobar**. Si hay una confirmación local pendiente, Bridge comprueba el ID del paquete y la versión en el perfil principal. **Comprobar versión instalada** repite la consulta. Si la versión ya está instalada, puedes dejarla así. Si falta, revisa la selección y toca **Instalar**. |
| Estado pendiente | **Descartar sin comprobar** borra la comprobación pendiente. Revisa la app en Android antes de repetir la instalación. **Reintentar** en una fila de ADB local inicia otro intento directamente. |
| Datos de expansión | Comprueba los datos OBB por separado. La coincidencia de versión solo confirma la versión de la app. Los OBB existentes se conservan. |
| Quitar o detener | Toca **×** o **Quitar** para eliminar una fila de la cola. **Cancelar operación** detiene el trabajo actual. |

| **Firmas distintas**<br><a href="images/0.7.0/conflict.png"><img src="images/0.7.0/conflict.png" width="240" alt="Firmas distintas"></a> | **Instalador de Android**<br><a href="images/0.7.0/android.png"><img src="images/0.7.0/android.png" width="240" alt="Instalador de Android"></a> |
| :---: | :---: |

### Añadir el acceso al instalador

Abre **Ajustes → Apariencia → Añadir instalador a Ajustes rápidos** o usa la misma acción en la pantalla de conexión. Acepta el aviso de Android si aparece. También puedes editar el panel de ajustes rápidos y arrastrar **bridge · ADB** al área activa. Toca el botón para abrir el instalador. El interruptor de depuración inalámbrica sigue en los ajustes de Android.

## Duplicados

1. Abre **Inicio → Duplicados → Elegir carpeta** y concede el acceso que pide Android. Usa **Cambiar carpeta** para elegir otra ubicación.
2. Toca **Analizar carpeta** y confirma la ruta. El análisis incluye las subcarpetas y revisa hasta 10 000 entradas. Toca **Detener** para interrumpirlo. Si alcanza el límite, elige una carpeta más pequeña.
3. Sigue los contadores de archivos revisados, comparaciones y verificaciones. Bridge agrupa los archivos por tamaño, compara su contenido y verifica las coincidencias. Si hay resultados parciales, lee el aviso sobre archivos inaccesibles o carpetas incompletas.
4. Revisa el número de archivos y grupos, las rutas y el tamaño de cada archivo. Marca las copias que quieras quitar o usa **Marcar todas menos la primera de cada grupo**. **Quitar selección** permite empezar de nuevo. Conserva al menos una copia verificada de cada grupo. Los archivos cuya identidad no se pueda verificar pueden quedar en modo de solo lectura.
5. Comprueba cuántas copias elegiste y el espacio estimado. Toca **Revisar selección** para comparar las rutas que vas a conservar con las que vas a quitar. Toca **Cancelar** para modificar la selección.

| Opción | Resultado |
| --- | --- |
| Enviar a la papelera | Solicita a Android el envío de los archivos multimedia compatibles a la papelera, hasta 2000 elementos por solicitud. Confirma o cancela en Android. Recuperas el espacio al vaciar la papelera. |
| Eliminar definitivamente | Revisa la segunda confirmación. Esta acción omite la papelera. Bridge comprueba cada copia de nuevo antes de eliminarla y omite los archivos que cambiaron o a los que ya no tiene acceso. |
| Detener y revisar | Usa **Detener** si la operación permite cancelarla. Revisa el número de archivos eliminados y omitidos, así como los bytes liberados. Vuelve a analizar la carpeta después de detener la operación o de enviar los archivos a la papelera. |

## Apps y tiendas

### Gestionar apps en otro Android

1. Abre **Apps → Elegir equipo**. Elige un Android guardado, conecta otro por Wi-Fi o autoriza la conexión por USB OTG.
2. Comprueba el nombre del equipo. Elige apps de usuario o del sistema, actualiza la lista y usa **Buscar paquete** para filtrar los resultados.
3. Toca un paquete para abrir la app o sus ajustes de Android en el equipo seleccionado. Antes de confirmar la desinstalación de una app de usuario, revisa tanto el paquete como el equipo. **Al desinstalarla se borran sus datos en ese dispositivo.**
4. Vuelve a **Este teléfono** para trabajar con las apps locales.

### Gestionar apps en este teléfono

**Inicio → Apps** muestra las aplicaciones visibles para el lanzador de Android en el perfil actual. Toca un resultado para abrir sus detalles.

| Acción | Pasos |
| --- | --- |
| Buscar una app | Busca por nombre o ID del paquete. Elige **Todas**, **Usuario**, **Sistema** o **Desactivadas**. Revisa el número de coincidencias y las etiquetas de apps desactivadas. |
| Consultar detalles | Revisa el ID del paquete, cómo está empaquetada la app y los permisos que declara. Un permiso solicitado no implica que esté concedido. |
| Abrir o gestionar | Toca **Abrir** para iniciar una app compatible, **Ajustes de la app** para abrir su página en Android o **Cerrar** para salir de los detalles. |
| Exportar APK | Si la app consta de una sola APK, toca **Exportar APK** y elige un destino en el selector de Android. Se guarda únicamente el instalador. |
| Exportar APKS | Para una instalación dividida, toca **Exportar APKS**. Se guardan la base y las partes instaladas para este equipo. Los datos privados de la aplicación se quedan en el celular. Sigue el progreso o cancela y revisa si quedó un archivo incompleto en el destino. |
| Desinstalar | Para una app de usuario que admita la acción, toca **Desinstalar**. Revisa el aviso de Android y confirma o cancela. |
| Accesos | Abre **Tiendas** para explorar catálogos o **Instalador** para elegir un paquete del almacenamiento. |

**Inicio → Tiendas** reúne seis catálogos. Cada enlace muestra su dominio y se abre en el navegador. Comprueba la fuente y el paquete antes de descargar. Vuelve a **Instalador** para elegir el archivo.

| Catálogo | Destino |
| --- | --- |
| APKPure | apkpure.com |
| APKMirror | www.apkmirror.com |
| F-Droid | f-droid.org |
| IzzyOnDroid | apt.izzysoft.de |
| Uptodown | www.uptodown.com/android |
| APKCombo | apkcombo.com |

## Monitor

Toca las lecturas de batería, RAM o almacenamiento en Inicio, busca **Monitor** en **Buscar herramientas** o toca **Abrir Monitor** en Equipos. Elige un componente para cambiar la gráfica principal. Abre sus detalles para ver las mediciones y su explicación. **Cerrar** vuelve a la gráfica.

### Gráficas y frecuencia de lectura

- **Periodo.** Elige **1 min**, **5 min**, **15 min** o **60 min**. Monitor conserva hasta una hora de muestras mientras mantengas abierta la pantalla.
- **Opciones → Intervalo de lectura.** Elige 1, 2 o 5 segundos. El valor inicial es de 2 segundos. Algunos sensores se actualizan con menor frecuencia. Para calcular velocidades hacen falta varias lecturas consecutivas.
- **Pausar** detiene las mediciones. Toca **Reanudar** en Opciones o **Reanudar lecturas** en la pantalla del monitor. **Listo** cierra Opciones.
- **Compactar** reduce la altura de las tarjetas. **Ampliar** recupera las tarjetas grandes y sus gráficas pequeñas.
- **Conectar ADB** abre Equipos para consultar datos de todo el teléfono. Si pierdes la conexión, toca **Volver a conectar**. Bajo cada valor se indica a qué corresponde. La disponibilidad depende de Android, del equipo y de sus controladores.

### Detalles de los componentes

| Componente | Lecturas y acciones |
| --- | --- |
| CPU | Consulta el uso de CPU de Bridge y los núcleos disponibles. Con las lecturas de todo el equipo puedes ver el uso total, las gráficas por núcleo, las frecuencias actuales, mínimas y máximas disponibles y el sensor de temperatura de la CPU. |
| GPU | Consulta el modelo gráfico, la actividad, la frecuencia y su historial, así como la temperatura cuando el equipo la proporcione. |
| Memoria RAM | Revisa la RAM usada, disponible y total, el historial de caché de archivos, la RAM física que ocupa ZRAM y el tamaño de los datos antes de comprimirlos en ZRAM. |
| Batería | Consulta el porcentaje y estado de carga, la temperatura, el voltaje, la corriente neta y la potencia neta estimada. Una corriente positiva indica que la batería está cargando. |
| Almacenamiento | Compara el espacio usado, libre y total del volumen de datos de Android. Este volumen puede ser menor que la capacidad anunciada del celular. |
| Red | Identifica la conexión activa, como Wi-Fi, datos móviles, Ethernet o VPN. Consulta la velocidad de descarga y subida y el total de bytes recibidos y enviados por las interfaces desde el último reinicio. |
| Procesos | Consulta la memoria proporcional y el uso de CPU de Bridge. Con ADB local puedes abrir la lista de procesos, buscar por nombre o PID y ordenar por CPU o RAM. Cada fila muestra nombre, PID, CPU y memoria residente. La memoria compartida puede aparecer en varios procesos. |
| Temperaturas | Revisa las temperaturas de batería, procesador, GPU y superficie y el nivel de limitación por calor que indica Android. La gráfica sigue la temperatura de la batería. Abre los detalles para ver el historial de CPU, GPU y superficie. Se usa la lectura del sensor más caliente disponible para cada componente. |

### Exportar lecturas

- **Exportar muestra CSV** guarda una sola medición. **Exportar historial CSV** guarda las muestras conservadas. El botón del historial indica cuántas hay.
- Elige una ubicación de Android donde puedas guardar archivos. El CSV excluye los identificadores del equipo y los nombres de procesos. Exporta el historial antes de salir de Monitor. Los nombres de columna antiguos, como `CPU_DeployX_pct` y `RAM_DeployX_PSS_B`, corresponden a Bridge.

## Archivos

### Enviar a otro equipo

1. Abre **Archivos → Enviar → Elegir archivos**. Marca uno o varios y revisa la lista.
2. Toca **Compartir cerca** para abrir el menú Compartir de Android. Elige Quick Share si está disponible u otra app. Completa el envío en la app elegida.
3. Si prefieres una copia directa, elige el destino en **Equipos vinculados**. Usa **Vincular equipo** para añadir otro. Revisa el nombre y confirma la copia.
4. Mantén abierta la transferencia. El mensaje final indica el nombre de la nueva carpeta en **Descargas** del Android receptor. Si tocas **Detener**, revisa esa carpeta antes de volver a enviar.

El selector de Android concede acceso al archivo o a las carpetas que elijas. Mantén esta pantalla abierta hasta que termine la transferencia.

### Copiar un archivo

1. Abre **Archivos → Copiar**. En **Origen**, toca **Elegir archivo**. Revisa el nombre y el tamaño.
2. En **Destino**, toca **Guardar una copia**. Elige la ubicación y confirma el nombre del archivo en Android.
3. Sigue el progreso o toca **Detener**. Si interrumpes la copia, revisa si quedó un archivo incompleto en el destino.

### Copiar varios archivos entre carpetas

1. Abre **Archivos → Carpetas**. Usa **Elegir carpeta** para el origen y el destino. Elige dos carpetas distintas. **Intercambiar carpetas** invierte el sentido de la copia.
2. Toca una subcarpeta para abrirla. **Subir una carpeta** vuelve al nivel anterior dentro de la ubicación autorizada. Activa **Mostrar archivos ocultos** si los necesitas y toca **Actualizar** para recargar la lista.
3. Revisa los nombres y los tamaños disponibles. Toca archivos concretos o usa **Marcar todos**. **Quitar selección** desmarca el grupo actual. Selecciona los archivos de cada subcarpeta por separado.
4. Toca **Copiar archivos nuevos**. Revisa el origen, el destino y los nombres. Confirma con **Copiar archivos nuevos** o elige **Cancelar**.
5. Sigue el recuento de archivos y bytes copiados. **Detener** cancela el trabajo restante. El resumen separa los archivos copiados, los nombres que ya existían y las transferencias incompletas. Los archivos con nombres ya existentes se omiten.

## Diagnóstico

### Guardar un informe del equipo

Abre **Avanzadas → Diagnóstico**. Revisa el modelo, la versión de Android, el nivel de API, el parche de seguridad, las arquitecturas de CPU compatibles, los núcleos disponibles, la RAM del sistema y el espacio libre en el volumen de datos. Toca **Guardar informe** y elige la ubicación. El archivo de texto contiene los campos de esta pantalla.

## Actividad y registros

| Vista | Acciones |
| --- | --- |
| **Inicio → Actividad** o **Avanzadas → Actividad** | Consulta las últimas 80 acciones registradas en la sesión y la hora de cada una. Toca **Limpiar actividad** para vaciar la lista. |
| **Avanzadas → Logcat de bridge by kope** | Lee hasta 150 líneas recientes del proceso de Bridge. La vista se actualiza cada tres segundos. Puedes **Pausar**, **Reanudar** o **Actualizar**. Si falla la lectura, la vista anterior puede seguir visible. |
| **Buscar en el registro** | Escribe texto para filtrar sin distinguir mayúsculas de minúsculas. Compara el número de coincidencias con el total. Borra la búsqueda para ver la lectura completa. |
| **Exportar TXT** | La vista se detiene en las líneas filtradas para que revises cuántas son. Toca **Elegir destino** para guardarlas como texto o **Cancelar** para salir. Toca **Reanudar** cuando quieras continuar la lectura. |
| **Avanzadas → Herramientas ADB → Logcat del sistema** | Con ADB local conectado, lee el registro del sistema Android, busca, filtra advertencias y errores, actualiza o borra y cierra la copia local. |

**Antes de compartir.** Ambos lectores acortan los mensajes extensos y ocultan algunos datos delicados, como credenciales y rutas reconocidas. Revisa si queda información personal antes de guardar o compartir el texto.

## Ajustes, permisos y ayuda

| Dónde | Qué puedes hacer |
| --- | --- |
| **Ajustes → Apariencia** | Elige **Sistema** para seguir el modo de Android, **Claro** para la paleta clara u **Oscuro** para la paleta Ónix. Bridge guarda la preferencia. |
| **Ajustes → Apariencia → Ícono de la aplicación** | **Automático** sigue el modo claro u oscuro del teléfono independientemente del tema de la interfaz. Elige **Claro** para fijar Ópalo u **Oscuro** para fijar Ónix. El lanzador puede tardar un momento en actualizarse. |
| **Ajustes → Apariencia → Añadir instalador a Ajustes rápidos** | [Añade el botón bridge · ADB](#añadir-el-acceso-al-instalador) para abrir el instalador desde el panel de notificaciones. |
| **Ajustes → Actualizaciones** | [Busca una versión nueva](#actualizar-bridge), revisa los cambios o activa y desactiva la búsqueda automática. |
| **Ajustes → Idioma** | Elige **Usar idioma del dispositivo**, inglés, español, francés, alemán, portugués de Brasil, chino simplificado, japonés o ruso. Si falta una traducción, se usa inglés. |
| **Ajustes → Permisos** | **Ajustes de la aplicación** abre los permisos y el almacenamiento de Android. **Instalador** abre el permiso para instalar apps desconocidas. **ADB local** abre Equipos, **USB** muestra el panel USB y **Termux** abre el instalador para autorizar comandos. |
| **Ajustes → Acerca de** | Revisa la versión, el requisito de Android y el aviso de derechos de autor. Abre **Términos de uso**, **Avisos de terceros**, **DM Sans** o **scrcpy** para leerlos sin conexión. Toca **Cerrar** para volver. |
| **Ajustes → Ayuda** o **Inicio → Información** | Abre Primera apertura, Guías por módulo, Permisos, Conectar ADB o Acerca de. Cada guía tiene un enlace a su herramienta. |
| **Ajustes → Primera apertura** | Repite la bienvenida y la elección de conexión. **Configurar después** vuelve a la pantalla desde la que abriste la guía. |
| **Ajustes → Ver arranque** | Vuelve a Inicio y reproduce la animación de entrada. |
| **Dentro de una herramienta → Información** | Consulta las instrucciones de la tarea actual. Los paneles de pantalla compartida explican la privacidad de la sesión. El instalador explica la confirmación de Android. |
| **Dentro de una herramienta → Ajustes** | Cambia la apariencia o el idioma y abre los ajustes de Bridge en Android. Cierra el panel para regresar a la herramienta. |

| **Ajustes**<br><a href="images/0.7.0/settings.png"><img src="images/0.7.0/settings.png" width="240" alt="Ajustes"></a> | **Ícono de la aplicación**<br><a href="images/0.7.0/icons.png"><img src="images/0.7.0/icons.png" width="240" alt="Ícono de la aplicación"></a> |
| :---: | :---: |

## Referencia de operaciones ADB

Esta tabla relaciona las acciones del manual con los servicios y comandos de Android. Al tocar los botones, Bridge gestiona la conexión y los parámetros. En **Terminal ADB**, escribe directamente el comando que ejecutarías en el dispositivo, por ejemplo `wm density`. Revísalo antes de ejecutarlo.

| Operación | Interfaz de Android | Dónde se usa |
| --- | --- | --- |
| Buscar el servicio de vinculación | `_adb-tls-pairing._tcp` | Equipos → Detectar puerto durante la vinculación |
| Buscar el servicio de conexión | `_adb-tls-connect._tcp` | Equipos → Detectar puerto después de vincular y durante la reconexión automática |
| Autorizar e identificar este teléfono | Código de vinculación, TLS y comprobación temporal de identidad local | Equipos → Vincular y Conectar |
| Consultar usuario activo y perfiles | `am get-current-user`, `pm list users` | ADB avanzado y comprobaciones de instalación |
| Consultar interruptores del sistema | `settings get global adb_wifi_enabled`, `settings get global low_power` | Estado de la depuración inalámbrica y del ahorro de batería |
| Consultar dimensiones y densidad | `wm size`, `wm density` | Pantalla y sistema, Controles ADB locales |
| Probar y restaurar ajustes de pantalla | Cambios de tamaño y densidad del gestor de ventanas de Android, valores predeterminados y reversión con temporizador | Resolución y densidad |
| Leer eventos del sistema | `logcat` con el registro del sistema, un límite de 100 líneas y marcas de tiempo | Logcat del sistema |
| Leer eventos de la app | `logcat` local de Android con el ID del proceso actual y un límite de 150 líneas | Logcat de bridge by kope, disponible sin conexión ADB |
| Ejecutar un comando de la shell | Canal de ejecución de ADB | Controles ADB locales → Terminal ADB |
| Redirigir tráfico TCP | Puerto de escucha local y canal TCP de ADB | Redirección TCP local |
| Solicitar un reinicio normal | Servicio de reinicio de ADB | Controles ADB locales → Reiniciar teléfono |
| Enumerar paquetes remotos | `pm list packages` | Apps → Elegir equipo → Buscar paquete |
| Copiar a un Android vinculado | Sincronización de archivos de ADB | Archivos → Enviar → Equipos vinculados |
| Enumerar instaladores en Descargas | `find` y metadatos del directorio público Download del teléfono | Nombre, formato, tamaño y fecha cuando están disponibles |
| Crear una sesión de instalación | `pm install-create` | Instalaciones por ADB local y Termux |
| Transferir las partes APK | `pm install-write` | APK base y partes de la app |
| Terminar o abandonar una sesión | `pm install-commit`, `pm install-abandon` | Resultado de instalación y limpieza |
| Verificar la instalación | `pm list packages --user 0 --show-versioncode` | Confirmar el paquete y la versión esperados, incluso si se perdió la respuesta |
| Gestionar la expansión de un XAPK | Validación de destinos, creación de carpetas y de archivos sin sobrescribir, transferencia y comprobación de tamaño | Paso de archivos de expansión en ADB local |
| Usar el cliente ADB de Termux | `adb connect`, `get-state`, `shell -T` y comprobación SHA-256 de cada parte | Instalador → Termux |
| Leer contadores y frecuencias de CPU | `/proc/stat` y entradas de frecuencia de CPU | Uso total de CPU, actividad y frecuencias por núcleo |
| Leer datos de memoria | `/proc/meminfo` y estadísticas de ZRAM | Caché de archivos y memoria comprimida |
| Consultar el hardware gráfico | Modelo, frecuencia y actividad que informa el controlador de GPU | Detalles de GPU |
| Leer sensores térmicos | Servicio térmico de Android | Temperaturas de CPU, GPU y superficie |
| Enumerar y medir procesos | `ps` y contadores por proceso | Nombre, PID, CPU y RAM residente |
| Verificar el otro celular | Servicio de notificaciones de Android | Primera conexión Wi-Fi a un Android remoto |
| Transferir el servidor scrcpy | Sincronización de archivos de ADB | Sesiones de pantalla por Wi-Fi y USB |
| Iniciar el servidor | Lanzador `app_process` de Android | scrcpy 5.1 en la sesión elegida |
| Transmitir los canales seleccionados | Canales de conexión ADB por sesión | Video H.264, salida de audio y eventos de entrada |
| Finalizar una conexión | Desconexión de la sesión elegida y cierre de sus canales | ADB local, visor remoto o sesión USB |

[Volver al índice del manual](#manual-de-usuario-de-bridge-by-kope) · [Galería de capturas](GALLERY.es.md)

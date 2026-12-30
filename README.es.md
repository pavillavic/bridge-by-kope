<p align="center">
  <a href="README.md">English</a> · <strong>Español</strong>
</p>

<picture>
  <source media="(max-width: 600px)" srcset="images/brand/es/bridge-mobile.jpg">
  <img width="100%" src="images/brand/es/bridge-cover.jpg" alt="bridge by kope — Duplica pantallas, instala apps y gestiona equipos desde tu celular.">
</picture>

<p align="center">
  <a href="https://github.com/pavillavic/bridge-by-kope/releases/download/v0.7.0-dev/bridge-by-kope-0.7.0-dev.apk"><img src="images/brand/es/download-apk.svg" width="213" alt="Descargar APK"></a>
</p>

<p align="center">
  <img alt="Versión 0.7.0" height="23" src="images/brand/es/badges/version.svg"> <img alt="Plataforma Android 11+" height="23" src="images/brand/es/badges/platform.svg"> <img alt="APK 45,3 MB" height="23" src="images/brand/es/badges/apk.svg"> <img alt="Licencia Freeware" height="23" src="images/brand/es/badges/license.svg"> <img alt="Estado Alfa" height="23" src="images/brand/es/badges/status.svg"> <img alt="Idiomas 8" height="23" src="images/brand/es/badges/languages.svg">
</p>

<p align="center">
  <a href="GALLERY.es.md">Capturas</a> · <a href="MANUAL.es.md">Manual de usuario</a> · <a href="CHANGELOG.es.md">Historial de cambios</a> · <a href="https://github.com/pavillavic/bridge-by-kope/releases/tag/v0.7.0-dev">Notas de la versión en inglés</a>
</p>

**Bridge** reúne scrcpy y ADB en tu celular Android. Puedes ver y controlar otro Android, instalar aplicaciones, enviar archivos y consultar el rendimiento del equipo. En la lista de aplicaciones aparece como **Bridge**.

**¿Vienes de la versión 0.6.0 o una anterior?** [Descarga la APK](https://github.com/pavillavic/bridge-by-kope/releases/download/v0.7.0-dev/bridge-by-kope-0.7.0-dev.apk) una vez y toca **Actualizar** en Android. A partir de la 0.7.0, Bridge puede [buscar actualizaciones en GitHub](MANUAL.es.md#actualizar-bridge) al abrirse.

[Primeros pasos](#primeros-pasos) · [Control remoto](#duplicación-de-pantalla-y-control-remoto) · [ADB local](MANUAL.es.md#instalar-en-este-teléfono-con-adb-local) · [Todas las funciones](#todas-las-funciones) · [SHA-256](https://github.com/pavillavic/bridge-by-kope/releases/download/v0.7.0-dev/SHA256SUMS.txt) · [DeployX para Windows](https://github.com/pavillavic/DeployX)

## Capturas

*Interfaz en inglés con datos de ejemplo de equipos, paquetes y actualizaciones.*

| **Inicio**<br><a href="images/0.7.0/home.png"><img src="images/0.7.0/home.png" width="238" alt="Inicio"></a> | **Control**<br><a href="images/0.7.0/screen.png"><img src="images/0.7.0/screen.png" width="238" alt="Control"></a> | **Instalador**<br><a href="images/0.7.0/downloads.png"><img src="images/0.7.0/downloads.png" width="238" alt="Instalador"></a> |
| :---: | :---: | :---: |
| **Monitor**<br><a href="images/0.7.0/monitor.png"><img src="images/0.7.0/monitor.png" width="238" alt="Monitor"></a> | **Transferencia de archivos**<br><a href="images/0.7.0/files.png"><img src="images/0.7.0/files.png" width="238" alt="Transferencia de archivos"></a> | **Actualizaciones**<br><a href="images/0.7.0/update.png"><img src="images/0.7.0/update.png" width="238" alt="Actualizaciones"></a> |

[Ver las 39 capturas](GALLERY.es.md) · [Guía de instalación](MANUAL.es.md#instalador) · [Cambiar el ícono de la app](MANUAL.es.md#ajustes-permisos-y-ayuda)

## Primeros pasos

1. Instala [**bridge-by-kope-0.7.0-dev.apk**](https://github.com/pavillavic/bridge-by-kope/releases/download/v0.7.0-dev/bridge-by-kope-0.7.0-dev.apk) en Android 11 o posterior. Abre **Bridge** y elige una forma de conexión o toca **Configurar después**.
2. Abre **Instalador** y revisa el equipo de destino. Para usar el instalador de Android, selecciona **Android → Elegir archivo**. Elige el paquete y revísalo. Si Android pide permiso para instalar aplicaciones, concédelo y confirma la instalación.
3. Para usar ADB en este mismo celular, elige **ADB local**. La primera vez, [vincula el teléfono](#adb-inalámbrico). Cuando se conecte, selecciona un paquete en **Descargas**, revisa los datos y toca **Instalar**.

## Duplicación de pantalla y control remoto

Para conectar otro Android por Wi-Fi, abre **Control → Duplicar pantalla → Equipo 1**. Si usas un cable, elige **Control → Conectar por USB OTG**. Al principio solo puedes ver la pantalla. Para enviar gestos, escribir y navegar en el otro equipo, activa **Permitir toques y teclado** antes de conectarte.

[Vincular otro Android](MANUAL.es.md#vincular-otro-android-por-wi-fi) · [Controles del visor](MANUAL.es.md#ver-y-controlar-la-otra-pantalla) · [Video y audio](MANUAL.es.md#calidad-de-video-audio-y-grabación) · [Pantalla virtual y multivista](MANUAL.es.md#pantalla-virtual-y-multivista)

## Todas las funciones

El [manual de usuario](MANUAL.es.md) detalla los pasos, los requisitos de conexión y los ejemplos de uso.

| Herramienta | Qué puedes hacer |
| --- | --- |
| [Duplicación y control remoto](MANUAL.es.md#duplicación-de-pantalla-y-control-remoto) | Configura scrcpy 5.1 por Wi-Fi o USB OTG. Vincula un equipo, comprueba su identidad, cambia los puertos, vuelve a conectar o vincular, olvida el equipo o desconéctalo. |
| [Toques y teclado](MANUAL.es.md#ver-y-controlar-la-otra-pantalla) | Pasa de solo ver a controlar. Toca, mantén pulsado, desliza, arrastra, usa varios dedos, envía texto, pulsa Intro o Borrar, ajusta el volumen y usa Atrás, Inicio o Recientes. |
| [Video y audio](MANUAL.es.md#calidad-de-video-audio-y-grabación) | Elige 720 px a 30 fps, 1080 px a 30 fps o 1920 px a 60 fps. Sigue la rotación del equipo, escucha el audio remoto y graba videos MP4 sin sonido. |
| [Pantalla virtual y multivista](MANUAL.es.md#pantalla-virtual-y-multivista) | Abre un escritorio independiente de 1280 × 720 o configura dos equipos por Wi-Fi. Ajusta cada uno por separado, conecta ambos, alterna entre paneles apilados o en paralelo y cierra cada sesión por separado. |
| [USB OTG](MANUAL.es.md#conectar-por-usb-otg) | Actualiza la lista, elige el equipo, solicita acceso, configura video, controles, audio y grabación e inicia o termina la sesión de depuración por USB. |
| [Equipos y ADB local](MANUAL.es.md#adb-y-platform-tools) | Consulta el equipo y el perfil. Abre las opciones de desarrollador, detecta o escribe los puertos, vincula con un código, conecta, activa la reconexión automática, desconecta o revoca el acceso en Android. |
| [ADB avanzado](MANUAL.es.md#adb-avanzado) | Revisa ajustes del sistema, usuarios, perfiles, depuración inalámbrica y ahorro de batería. Filtra el Logcat del sistema. Prueba, conserva, deshaz o restablece la resolución y la densidad. Redirige puertos TCP locales, ejecuta comandos y revisa solicitudes de reinicio. |
| [Samsung DeX y pantallas secundarias](MANUAL.es.md#samsung-dex-y-pantallas-secundarias) | Consulta el estado de DeX, abre los ajustes de Samsung e identifica las pantallas por nombre, ID y tamaño. Abre Bridge u otra app en una pantalla compatible y cierra el lanzador del escritorio. |
| [Instalador](MANUAL.es.md#instalador) | Elige el equipo y el método de instalación. Busca por nombre, filtra APK, XAPK, APKM y APKS y añade hasta 20 archivos a la cola. Revisa las partes de cada paquete, instala, comprueba resultados pendientes y reintenta o quita elementos. |
| [Duplicados](MANUAL.es.md#duplicados) | Analiza una carpeta y sus subcarpetas. Compara archivos idénticos, revisa rutas y espacio, elige qué conservar, marca las copias sobrantes y envíalas a la papelera cuando sea posible o confirma su eliminación definitiva. |
| [Apps y tiendas](MANUAL.es.md#apps-y-tiendas) | Elige este celular u [otro Android vinculado](MANUAL.es.md#gestionar-apps-en-otro-android). Busca y filtra apps, consulta permisos, abre una app o sus ajustes, solicita su desinstalación, exporta APK o APKS y explora seis catálogos. |
| [Monitor](MANUAL.es.md#monitor) | Consulta gráficas de CPU, GPU, RAM, batería, almacenamiento, red, procesos y temperaturas. Revisa núcleos y sensores, busca y ordena procesos, ajusta el intervalo, pausa, reanuda, compacta tarjetas y exporta datos CSV. |
| [Archivos](MANUAL.es.md#archivos) | [Envía archivos](MANUAL.es.md#enviar-a-otro-equipo) mediante Android o a un equipo vinculado. Copia uno o varios archivos, intercambia carpetas, navega por subcarpetas, muestra archivos ocultos, actualiza la lista, selecciona o desmarca archivos, omite nombres existentes y detén una transferencia. |
| [Diagnóstico](MANUAL.es.md#diagnóstico) | Revisa la información del celular y del sistema y guarda un informe de texto. |
| [Actividad y registros](MANUAL.es.md#actividad-y-registros) | Consulta y limpia la actividad de la sesión. Pausa, actualiza, busca y exporta registros de Bridge. Usa ADB para leer, filtrar y borrar la copia local del registro del sistema. |
| [Primera apertura e inicio](MANUAL.es.md#primera-apertura-e-inicio) | Elige Uso básico, ADB local u Otro Android. También puedes aplazar la configuración, consultar lecturas en vivo, volver atrás o al inicio y abrir la ayuda de cada herramienta. |
| [Actualizaciones](MANUAL.es.md#actualizar-bridge) | Consulta GitHub al abrir la app o cuando quieras. Revisa los cambios, descarga o cancela una actualización y confirma en Android. |
| [Ajustes, permisos y ayuda](MANUAL.es.md#ajustes-permisos-y-ayuda) | Elige el tema, el ícono y el idioma por separado. Añade el acceso al instalador, revisa los permisos, abre las guías, consulta los créditos y las licencias sin conexión, repite la configuración o vuelve a ver la animación de entrada. |
| [Referencia de operaciones ADB](MANUAL.es.md#referencia-de-operaciones-adb) | Consulta los servicios y comandos de Android que intervienen en la vinculación, los ajustes de pantalla, la terminal, los puertos, la instalación, los registros, las mediciones y las sesiones de scrcpy. |

## ADB inalámbrico

Para usar las herramientas en este celular, vincúlalo desde **Equipos**. Para vincular otro teléfono, usa [Control](MANUAL.es.md#vincular-otro-android-por-wi-fi). La vinculación local es opcional y permite instalar mediante ADB en el perfil principal y consultar el uso total de CPU.

1. Conéctate a una red Wi-Fi de confianza. Abre **Equipos** y los ajustes de Android en pantalla dividida. Entra en **Opciones de desarrollador → Depuración inalámbrica**.
2. Toca **Vincular dispositivo con código de vinculación** y deja abierto el cuadro. En Bridge, toca **Detectar puerto** o escribe solo los dígitos que aparecen después de los dos puntos. Introduce el código de seis dígitos del mismo cuadro y toca **Vincular**.
3. Espera a que aparezca **ADB conectado**. Para reconectarte manualmente, usa el puerto que aparece en la pantalla principal de depuración inalámbrica. Puede ser distinto del puerto de vinculación. Apaga la depuración inalámbrica al terminar.

## Compatibilidad e idiomas

De forma predeterminada, Bridge usa el idioma del dispositivo. En Ajustes puedes elegir inglés, español, francés, alemán, portugués de Brasil, chino simplificado, japonés o ruso.

- El instalador admite archivos APK y paquetes XAPK, APKM y APKS compatibles. Los paquetes divididos requieren una APK base y partes compatibles. No se admiten archivos cifrados ni índices APKS complejos como `toc.pb`.
- Monitor indica qué lecturas ofrece el celular. Puedes exportar una muestra CSV o guardar el historial.
- Duplicados compara los archivos de una carpeta y sus subcarpetas. Revisa qué copia quieres conservar antes de confirmar la eliminación.

## Privacidad y distribución

Al abrir Bridge, la app consulta GitHub para buscar versiones nuevas. Si prefieres buscar a mano, desactiva **Ajustes → Actualizaciones → Buscar al abrir bridge**. La descarga comienza cuando eliges **Actualizar ahora**.

ADB local muestra los instaladores de Descargas en el celular conectado. Para acceder a otras carpetas o archivos, elige qué compartir en el selector de Android. Si se pierde la respuesta final, Bridge guarda el ID del paquete, el código de versión y si hay archivos de expansión para comprobar el resultado después. Los códigos de vinculación son temporales. Los enlaces de las tiendas se abren en el navegador. Revisa los informes antes de compartirlos y evita publicar códigos de vinculación, identificadores de equipos o registros privados.

Puedes usar Bridge gratis. El código fuente es privado. Los archivos que GitHub genera automáticamente contienen documentación y capturas. Para instalar la app, descarga la APK de la sección **Assets** de la versión.

---

<p align="center">
  Una app de <strong>kope™</strong><br>
  D. R. © 2026 Pablo Villavicencio
</p>

<p align="center">
  <a href="FREEWARE.txt">Términos de uso en inglés</a> · <a href="THIRD-PARTY-NOTICES.txt">Avisos de terceros en inglés</a>
</p>

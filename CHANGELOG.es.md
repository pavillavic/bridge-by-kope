<p align="center">
  <a href="CHANGELOG.md">English</a> · <strong>Español</strong>
</p>

# Historial de cambios de bridge by kope

[Inicio](README.es.md) · [Manual de usuario](MANUAL.es.md) · [Todas las versiones](https://github.com/pavillavic/bridge-by-kope/releases)

## [0.7.0 Alfa](https://github.com/pavillavic/bridge-by-kope/releases/tag/v0.7.0-dev) · 30 de diciembre de 2026

### Novedades

- Bridge busca actualizaciones en GitHub al abrir la app. También puedes buscarlas en **Ajustes → Actualizaciones**.
- El aviso muestra las novedades, el tamaño y el progreso de descarga. Puedes posponer, cancelar o reintentar.
- Bridge verifica el paquete y la firma antes de pedirte que confirmes la actualización en Android.

### Cambios

- La app aparece como **Bridge** en la lista de aplicaciones de Android. El logotipo dentro de la app conserva **by kope**.
- En **Ajustes → Acerca de** encontrarás el crédito de kope™, el aviso de derechos de autor, los términos de uso gratuito y los avisos de terceros junto con las licencias de DM Sans y scrcpy.

[Guía de actualización](MANUAL.es.md#actualizar-bridge) · [Capturas](GALLERY.es.md#actualizaciones-en-la-app)

## [0.6.0 Alfa](https://github.com/pavillavic/bridge-by-kope/releases/tag/v0.6.0-dev)

- **ADB local** te guía por **Conexión → Archivo → Instalar**. Al conectarte puedes explorar Descargas y revisar el destino antes de instalar.
- **Buscar instalador** permite buscar por nombre o filtrar por APK, XAPK, APKM o APKS. Usa **Elegir varios** para añadir a la cola archivos de la misma carpeta.
- **Selección de XAPK.** La vista de carpetas usa el nombre del archivo. El selector de documentos de Android también permite abrir un XAPK que el proveedor identifica como ZIP.
- **Recuperación de conexión.** Si falla la conexión, Bridge busca el puerto actual de ADB local. Si se pierde la respuesta final, comprueba el paquete instalado y su versión antes de que decidas si quieres reintentar.
- **Errores de instalación.** Según el problema, puedes elegir otro archivo, abrir los ajustes de la app o gestionar el almacenamiento.
- **Ajustes rápidos** incluye el acceso opcional **bridge · ADB** para abrir el instalador.
- **Ícono de la aplicación** ofrece Automático, Claro y Oscuro, independientemente del tema de la app. La nueva animación de entrada dibuja la inicial y mueve el logotipo completo a la cabecera.

[Guía del instalador](MANUAL.es.md#instalador) · [Galería de capturas](GALLERY.es.md)

## [0.5.0 Alfa](https://github.com/pavillavic/bridge-by-kope/releases/tag/v0.5.0-dev)

- KopeLab pasa a llamarse **bridge by kope**. Instala la actualización sobre KopeLab para conservar los ajustes y las vinculaciones.
- Inicio muestra primero las lecturas del equipo, Control, Instalador y Duplicados. Apps y Tiendas comparten fila.
- La barra de navegación de cristal permanece fija al desplazarte. Se corrigieron los tirones y parpadeos durante la navegación en el Galaxy S21+.
- La vista de carpetas del instalador filtra los archivos APK, APKM, APKS y XAPK. Los paquetes listos para ADB local ofrecen la acción directa **Instalar**.
- Apps e Instalador incorporan un selector de equipo. Revisa el Android elegido antes de abrir los detalles de una app o iniciar una instalación.
- Archivos abre en **Enviar** y reúne las opciones de envío cercano y los equipos vinculados. **Copiar** y **Carpetas** siguen disponibles para transferencias locales.
- Avanzadas conserva el diagnóstico y la exportación de informes. Para hacer capturas de pantalla, usa el acceso de Android.

## [0.4.0 Alfa · KopeLab](https://github.com/pavillavic/bridge-by-kope/releases/tag/v0.4.0-dev)

- **DeployX Mobile pasa a llamarse KopeLab.** Busca la «k» verde limón sobre fondo oscuro en el cajón de aplicaciones. La animación de entrada mueve el nombre KopeLab a la cabecera.
- **Primera apertura** permite elegir Uso básico, ADB local u Otro Android. Puedes aplazar la configuración y retomarla desde Ajustes. Cada herramienta solicita acceso cuando la usas.
- **Inicio** muestra las tendencias de batería, RAM y almacenamiento sobre Control, Instalador y Duplicados. Toca las lecturas para abrir Monitor o el nombre del celular para abrir Equipos. Apps, Monitor, Equipos y Avanzadas aparecen sobre los accesos a Archivos, Tiendas y Actividad.
- **Control** reúne los menús de duplicación de pantalla, pantalla virtual, dos equipos y USB OTG. En Samsung también permite abrir las herramientas de DeX.
- **Instalador** reúne Android, ADB local y Termux en un panel. Si Android pide permiso, toca **Revisar permiso** y vuelve a la cola. **Apps** enlaza directamente al instalador y a las tiendas.
- **Avanzadas** abre con Captura de pantalla y Diagnóstico. También incluye el Logcat de KopeLab, Conexiones y las herramientas ADB.
- **Navegación** incorpora selecciones deslizantes y paneles animados. Toca la flecha para retroceder o el logotipo de KopeLab para ir a Inicio. Abre Información o Ajustes dentro de una herramienta para consultar la ayuda o cambiar el tema sin perder tu lugar.
- **Apariencia** añade la paleta Ónix, la tipografía DM Sans y el tema del sistema además de Claro y Oscuro. KopeLab sigue el idioma del dispositivo por defecto y ofrece ocho idiomas en Ajustes.
- **Exportaciones.** Los datos del monitor, informes y registros usan el nombre KopeLab. Los videos se guardan en `Movies/KopeLab`.

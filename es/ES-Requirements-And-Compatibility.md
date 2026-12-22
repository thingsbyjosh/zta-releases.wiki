# Requisitos y compatibilidad

Qué necesita Zero to Apex en tu PC, contra qué versiones de Automobilista 2 está validado, y qué hace cuando tu configuración no es una de las que conoce.

## Qué necesitas

| | |
|---|---|
| Windows 10 u 11, de 64 bits | La app es un programa de Windows. No hay versión para Linux ni para macOS. |
| Automobilista 2 comprado e instalado a través de Steam | El botón **Jugar** arranca el juego a través de Steam, así que Steam tiene que estar instalado y ser capaz de lanzar AMS2. |
| El juego arrancado al menos una vez | AMS2 solo crea su carpeta de usuario la primera vez que se ejecuta, y la app lee de ahí tus ajustes de pantalla. |
| Unos 10 GB libres en la unidad que Windows usa para archivos temporales, y unos 450 MB que se quedan después | La primera ejecución genera las fotos de los coches y los mapas de los circuitos a partir de tu propia instalación. Los 10 GB son temporales y se liberan solos cuando termina el paso. |
| El Runtime de .NET para Windows de 64 bits | Solo para ese paso de las imágenes. Sin él sale un mensaje con la página de descarga, y puedes saltarte el paso y jugar con imágenes de relleno. |

En Steam tu juego tiene que estar en AMS2 1.7.0 (ver más abajo). También hay dos ajustes dentro de AMS2 que tienen que estar bien: **Shared Memory** en **Project CARS 2**, y la ventana sin bordes. [Ajustes necesarios en AMS2](ES-Required-AMS2-Settings) cubre los dos; el del modo sin bordes lo comprueba por ti el asistente de la primera ejecución.

Todo lo que hace el mod es para un jugador. Escribe tu carrera en la **Carrera Personalizada** del propio juego y lee el resultado; no tiene nada que ver con las salas en línea.

No necesitas cuenta. **Conectar Patreon**, en **Ajustes**, es solo para las funciones de mecenas. Tampoco necesitas todos los DLC: las series cuyo contenido no tienes muestran **Requiere DLC** y se quedan bloqueadas, y el resto de la carrera sigue sin ellas.

## Encontrar tu juego

El paso 2 del asistente de la primera ejecución, **Buscando Automobilista 2**, muestra dos filas: **Instalación del juego** y **Carpeta de usuario del juego**. Cada una termina en un **Encontrado** verde o un **No encontrado** rojo, con **Elegir carpeta…** al lado. **Continuar** sigue atenuado hasta que las dos estén en verde.

La búsqueda solo conoce las dos carpetas estándar de Steam en C:. Dónde esté el *juego* da igual: una biblioteca de Steam en un segundo disco se encuentra con normalidad, porque la app lee tu lista de bibliotecas y la sigue. Lo que no se encuentra solo es un cliente de Steam que hayas movido a otro sitio; entonces **Instalación del juego** sale **No encontrado** y le señalas esa carpeta tú. Las dos filas son independientes: la carpeta de usuario se busca en tus Documentos, así que puede estar en verde mientras la instalación está en rojo.

Cuando una fila sale **No encontrado** en la búsqueda automática, la línea de debajo dice qué estaba buscando: **No he encontrado AMS2AVX.exe ahí.** para la instalación, y **No he encontrado graphicsconfigdx11.xml ahí. Ejecuta el juego una vez y vuelve a intentarlo.** para la carpeta de usuario. Esta segunda casi siempre es un juego instalado pero nunca abierto. Si después eliges una carpeta a mano y no es la correcta, la fila muestra la ruta que elegiste y se queda en rojo.

## Tu pantalla

AMS2 tiene que correr en ventana sin bordes. El asistente explica por qué en el paso **Requisito de pantalla**: **La app tapa la ventana del juego en modo gestión, así que AMS2 debe correr en ventana sin bordes.** Lee tu ajuste y muestra o bien **La ventana sin bordes está activada.** o bien **AMS2 no está en modo sin bordes.**, y **Continuar** no se enciende hasta que lee lo primero.

**Corregirlo por mí** hace el cambio y guarda una copia de la configuración de pantalla original al lado. Necesita el juego cerrado: con AMS2 abierto sale **Cierra AMS2 antes para que pueda editar la configuración de pantalla.** y el botón queda desactivado. Si prefieres cambiarlo dentro de AMS2, hazlo ahí y pulsa **Re-comprobar**.

Este paso es lo que suele frenar a un equipo de triple pantalla, porque esas configuraciones se quedan normalmente en algún modo de pantalla completa y el paso no se pone en verde hasta que lee la ventana sin bordes.

Por lo demás, la resolución y la relación de aspecto son libres. Las triples pantallas, las ultrapanorámicas y las relaciones de aspecto poco habituales están contempladas: cuando el mod recorre los menús del juego para preparar tu carrera, mide la banda en la que el juego dibuja realmente su menú, en lugar de dar por hecho que el menú llena la pantalla, así que un escritorio ancho donde AMS2 centra el menú con bandas negras funciona igual que un solo monitor 16:9.

La app en sí es una ventana normal en una de tus pantallas. Recuerda dónde la dejaste —posición, tamaño, monitor y si estaba maximizada— y se abre ahí la próxima vez; si ese monitor ya no está conectado, se abre en uno que sí lo esté. En modo gestión se pone a pantalla completa en la pantalla donde esté, y el botón ❐ de la esquina superior derecha la devuelve a ventana. Esa elección se mantiene: la app vuelve a la de las dos que elegiste por última vez.

## Qué versiones de AMS2 funcionan

Cada versión del mod se valida contra builds concretas del juego. Zero to Apex 0.8.3 necesita **Automobilista 2 V1.7.0**: builds 1.7.0.24 y 1.7.0.25. Si sigues en la rama `previousbuild` de Steam, quédate en Zero to Apex 0.8.2. La lista que manda es la que imprime la app.

Cuando pulsas **Jugar** con una versión que no está en esa lista, la app se detiene antes de arrancar nada y muestra un panel ámbar, **Versión de AMS2 no soportada**, que nombra la versión que ha leído de tu juego y las que admite esta versión del mod. Tienes dos salidas. **Buscar actualización del mod** busca un Zero to Apex más reciente, y se convierte en **Instalar ahora** cuando lo hay. **Continuar igualmente (bajo tu responsabilidad)** juega igualmente, y el panel dice qué estás aceptando: correr sobre una versión sin validar puede colgar el juego.

Si la versión no se puede leer en absoluto, no se te bloquea y el juego arranca con normalidad.

Hay un segundo caso, más silencioso: el juego arranca y se enlaza, pero el mod no puede engancharse a esa versión. **Inicio** muestra entonces **Modo seguro: esta versión de AMS2 no es compatible; las acciones del juego están desactivadas.** en ámbar. Puedes mirar tu carrera, pero nada que toque el juego funcionará hasta que el mod se ponga al día.

## Controladores gráficos y superposiciones

Si otro programa mete su propia capa entre AMS2 y tu pantalla, el panel del mod dentro del juego se puede quedar sin sitio donde dibujarse: las carreras se preparan bien, pero tú no ves nada en el juego.

El mod detecta esa envoltura cuando arranca el juego y escribe una línea en el registro de soporte con el nombre del programa responsable. Cuando reconoce NVIDIA Smooth Motion, la línea lleva la solución: NVIDIA App > Gráficos > Automobilista 2 > Smooth Motion desactivado, y reiniciar el juego. Para cualquier otra cosa te dice que cierres tus herramientas de captura y superposición, o que desactives su enganche de DirectX para AMS2, y reinicies el juego. El registro se lee desde **Ajustes**, **Soporte**, **Ver log**.

## Memoria

Algunas máquinas se quedan congeladas un buen rato al lanzar una carrera, con el uso de memoria del juego subiendo mientras no pasa nada. El interruptor para eso está abajo a la izquierda de la pantalla de **Jugar**: **RAM baja (experimental)**. Su propia descripción emergente dice el trato: evita que el mod haga una búsqueda pesada por toda la memoria mientras carga la carrera. Se aplica la próxima vez que lances el juego.

## Convivir con otros mods

Para meterse dentro del juego, el mod pone un archivo llamado `dinput8.dll` en tu carpeta de AMS2 antes de lanzarlo, y el juego lo carga al arrancar. Tres consecuencias que conviene conocer.

El archivo se quita cuando cierras la app —si AMS2 sigue abierto, la app espera un poco a que el juego se cierre, porque Windows no borra un archivo que el juego tiene cargado— y, si no se pudo quitar entonces, se limpia la próxima vez que arranca la app. Así que AMS2 lanzado directamente desde Steam, con Zero to Apex cerrado, es tu juego sin modificar.

Si otro programa había puesto su propio `dinput8.dll` en tu carpeta de AMS2 (las herramientas de volante y force feedback lo hacen), se aparta, nunca se sobrescribe, y vuelve cuando se quita el nuestro. Mientras el nuestro está en su sitio, el mod pasa todo por el archivo de ese programa, así que sigue funcionando.

Windows solo lee ese archivo cuando arranca el juego. Por eso, si lanzas AMS2 por tu cuenta y luego abres la app, sale **AMS2 está en marcha pero no enlazado con la app.** y el botón principal pasa a ser **Reiniciar AMS2**. Pulsarlo no cierra nada todavía: se explica con **AMS2 ya está abierto. Windows solo lee el archivo de superposición cuando arranca el juego, así que hay que reiniciarlo. Se perderá cualquier carrera en curso.** y espera a una segunda pulsación en **Sí, cerrar y reiniciar**.

El resto de tu instalación queda intacto. El mod escribe sus parrillas de IA en la carpeta de pilotos de IA del propio juego, haciendo copia de seguridad de cualquier archivo que ya tuvieras. **Restaurar originales** te los devuelve y borra lo que escribió el mod. Está abajo a la izquierda de la pantalla de **Jugar**, junto al número de versión, y pide dos pulsaciones: la segunda dice **Confirmar restauración**. Solo funciona con el juego cerrado; si no, sale **Cierra Automobilista 2 antes: sus archivos están en uso mientras el juego corre.** El mod vuelve a escribir sus parrillas la próxima vez que pulses **Jugar**.

Las libreas reales opcionales se instalan en la carpeta `Overrides` del juego, el mismo sitio que usa una instalación manual de skins.

## Antivirus

A veces el software de seguridad se interesa por ese archivo, o por la propia app. Si lo pone en cuarentena, **Jugar** falla con el panel **No se pudo iniciar el puente de AMS2** y una línea que nombra lo que falta, seguida de tres pasos: mirar en el historial de protección de Seguridad de Windows si hay algo de Zero to Apex en cuarentena, reinstalar solo desde la publicación oficial y verificar su SHA-256 publicado, y enviar el archivo a tu proveedor de seguridad como falso positivo si fue bloqueado. El paso de generación de imágenes puede sufrir lo mismo, y lo dice: **La herramienta de extracción que viene con la app (PCarsTools.exe) está dañada, así que no puede arrancar.**

## Linux, Proton y la Steam Deck

No hay soporte. Lo único que se publica es un instalador de Windows, y lo único probado es Windows 10 u 11 de 64 bits. Una Steam Deck corre la misma base de Linux y recibe la misma respuesta.

Proton ejecuta programas de Windows, así que la pregunta vuelve una y otra vez. El problema es que Zero to Apex no funciona *al lado* de tu juego. Lee tu biblioteca de Steam, mete un archivo en la carpeta del juego, lanza el juego a través de Steam, se engancha a él mientras corre, y lee y escribe la carpeta de usuario del propio juego todo el rato. Cada una de esas cosas cruza la frontera entre la app y el juego, y dentro de una capa de compatibilidad los dos son mundos separados salvo que alguien los haga compartir uno. Nada en la app intenta arreglar eso, y ninguna de sus partes está probada ahí. Si consigues que funcione parte, no podemos ayudarte con las partes que no.

## VR

VR está soportado y tiene sus propias páginas. En resumen: la fila de la pantalla de **Jugar** cambia entre **Pantalla** y **VR**, y bajo **VR** la elección de runtime es **SteamVR**, **Oculus VR** o **Elegir en Steam** para lo que necesite el selector de lanzamiento del propio Steam. El panel flotante dentro del casco funciona en SteamVR y en Oculus. OpenComposite (con VDXR, PimaxXR, WMR u OpenXR de Meta) se detecta solo, y el panel aparece también en el casco.

## Si algo parece raro

- **«Dice No encontrado y mi juego está ahí mismo, en la unidad D:»**: la unidad no es el problema. La app encuentra cualquier biblioteca de Steam; lo único que busca solo en el sitio estándar es el propio cliente de Steam. Usa **Elegir carpeta…** en la fila **Instalación del juego** y señálale la carpeta donde está AMS2AVX.exe o AMS2.exe.
- **«Continuar está atenuado y no puedo pasar del asistente»**: una de las dos filas del paso de detección no está en verde, o el paso de pantalla todavía no ha leído la ventana sin bordes. Las dos puertas están en el paso que tienes delante.
- **«Con tres pantallas no arranca»**: las triples pantallas están soportadas. Revisa primero el paso **Requisito de pantalla**: esos equipos se dejan a menudo en algún modo de pantalla completa, y el asistente no continúa hasta que lee **La ventana sin bordes está activada.** Después comprueba si la ventana de la app se abrió en una pantalla que no estás mirando; se reabre donde la dejaste.
- **«AMS2 no ha arrancado a tiempo.»**: la app espera dos minutos a que aparezca el juego. Steam actualizándose, una recompilación de sombreadores o un disco lento pueden pasarse de ahí. Vuelve a pulsar **Jugar** cuando el juego esté arriba.
- **«El panel ámbar dice que mi versión de AMS2 no es compatible»**: tu juego no está en la 1.7.0, o se ha actualizado antes que el mod. Comprueba la versión que indica y después **Buscar actualización del mod**. **Continuar igualmente (bajo tu responsabilidad)** está ahí si aceptas el riesgo de cuelgue.
- **«Inicio dice Modo seguro y no funciona nada relacionado con el juego»**: el mod está enlazado pero no puede engancharse a esa versión de AMS2. Misma causa, misma solución: actualizar el mod.
- **«La generación ha fallado y habla de .NET»**: la herramienta que lee los archivos del juego necesita el Runtime de .NET de 64 bits. Instálalo y pulsa **Reintentar**, o pulsa **Continuar** y genera las imágenes más tarde desde **Ajustes**.
- **«No hay suficiente espacio temporal en disco (~10 GB necesarios durante la generación).»**: el espacio hace falta en la unidad donde Windows guarda los archivos temporales, normalmente en la que está instalado el propio Windows, no en la que tiene el juego.
- **«AMS2 corre pero no veo nunca la pantalla del mod dentro del juego»**: lo más probable es que algo esté envolviendo el renderizador. Lee primero el registro de soporte: nombra el programa. NVIDIA Smooth Motion y las anulaciones de NVIDIA App para Automobilista 2 son lo habitual; las herramientas de captura y superposición, lo otro. Desactiva al culpable y reinicia el juego.
- **«He lanzado AMS2 desde Steam y la app no se enlaza»**: el juego lee el archivo del mod solo al arrancar, así que hay que reiniciarlo. El botón te ofrece exactamente eso.

## Ver también

- [Instalación](ES-Installing)
- [Enlazar con AMS2](ES-Linking-With-AMS2)
- [Ajustes necesarios en AMS2](ES-Required-AMS2-Settings)
- [Actualizar y desinstalar](ES-Updating-And-Uninstalling)
- [Jugar en VR](ES-Playing-In-VR)
- [DLC y contenido que falta](ES-DLC-And-Missing-Content)
- [Dónde vive tu partida](ES-Where-Your-Save-Lives)
- [Versiones y actualizaciones](ES-Versions-And-Updates)
- [Resolución de problemas](ES-Troubleshooting)
- [Limitaciones conocidas](ES-Known-Limitations)

---

[English](Requirements-And-Compatibility) · **Español** · [Português](PT-Requirements-And-Compatibility) · [Italiano](IT-Requirements-And-Compatibility) · [Deutsch](DE-Requirements-And-Compatibility) · [Français](FR-Requirements-And-Compatibility) · [Русский](RU-Requirements-And-Compatibility) · [한국어](KO-Requirements-And-Compatibility)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

# Instalación

Zero to Apex se instala como cualquier otro programa de Windows, y la primera vez que lo abres un asistente de cinco pasos encuentra tu juego, comprueba un ajuste del juego y prepara sus imágenes.

## Antes de descargar

Zero to Apex 0.8.3 necesita **Automobilista 2 V1.7.0** (builds 1.7.0.24 y 1.7.0.25). En la rama `previousbuild` de Steam, quédate en la 0.8.2. Si estás actualizando, haz antes copia de `%LocalAppData%\ZeroToApex\saves`, no vuelvas a abrir con la 0.8.2 una carrera actualizada y, después de instalar, ve a **Ajustes** → **Assets del juego** → **Regenerar**. Consulta [Versiones y actualizaciones](ES-Versions-And-Updates).

Arranca Automobilista 2 una vez y déjalo llegar a los menús. El paso 2 del asistente busca la carpeta de usuario del juego por el archivo de configuración de pantalla que el juego escribe la primera vez que se ejecuta, así que en una máquina donde el juego nunca ha arrancado no hay nada que encontrar.

Comprueba también tu espacio libre. El paso 4 genera las fotos de los coches y los mapas de los circuitos a partir de tu propia copia del juego: necesita unos 10 GB de espacio temporal mientras trabaja y se queda con unos 450 MB cuando termina. El espacio temporal tiene que estar libre en la unidad que Windows usa para los archivos temporales, que suele ser la de Windows aunque el juego esté en otro sitio.

## Conseguir el instalador

Coge el instalador de la página oficial de publicaciones de GitHub y de ningún otro sitio. Cada publicación sube un `SHA256SUMS.txt` junto al instalador, así que puedes confirmar el archivo antes de ejecutarlo. En PowerShell, `Get-FileHash <el instalador> -Algorithm SHA256` imprime el hash de lo que tienes; si coincide con el publicado, has descargado los bytes publicados. Eso es lo que demuestra un hash. Por sí solo no demuestra que ningún archivo sea seguro.

Ejecútalo y después abre **Zero to Apex** desde el menú Inicio.

## Avisos de Windows y antivirus

La descarga está firmada. Una autoridad de certificación comprobó la identidad que hay detrás, así que el aviso de instalación nombra a un editor en vez de decir «desconocido». Lo que nombra es el nombre legal del desarrollador, no la marca: ese tipo de certificado se emite a una persona, así que «Zero to Apex» no es el nombre que vas a leer ahí.

Aun así puedes encontrarte la pantalla azul de **Windows protegió su PC** en las primeras descargas de una versión nueva. Esa pantalla cuenta cuánta gente ha ejecutado ya ese archivo exacto, no lo que hay dentro, y no la salta ningún certificado. Pulsa **Más información** y después **Ejecutar de todas formas**.

Algunos antivirus van más allá y actúan sobre los propios archivos. Hay dos cosas de la app que invitan a ello. Sus archivos son completamente nuevos en cada publicación y casi nadie los ha ejecutado todavía, lo que ya basta para un motor que puntúa por reputación. Y, para meterse dentro del juego, pone un archivo llamado `dinput8.dll` en tu carpeta de Automobilista 2 antes de lanzarlo, que es una carpeta de mod escribiendo en una carpeta de juego. Ninguna de las dos cosas es un veredicto sobre el contenido. Los veredictos además se mueven solos, sin que nadie toque el código, así que una versión que salió limpia puede quedar marcada un mes después por un motor y por ningún otro. Si el tuyo protesta, mándanos el texto exacto y el nombre del motor que lo dijo.

Si algo se bloquea o desaparece, resuélvelo en este orden:

1. Abre el **Historial de protección** en Seguridad de Windows y lee qué se llevó y cómo lo llamó.
2. Comprueba el SHA-256 del instalador contra la lista publicada con esa versión.
3. Si no coincide, bórralo y vuelve a descargarlo de la página oficial de publicaciones.
4. Si coincide y crees que el bloqueo es un error, repórtalo a tu proveedor de antivirus como falso positivo. Eso es lo que hace que se arregle para todos, no solo para ti.

Restaura cualquier cosa que ya esté en cuarentena antes de abrir la app. Un archivo puesto en cuarentena y devuelto luego a medias es la causa habitual del error de herramienta de extracción dañada del paso 4.

Si después de todo eso decides hacer una excepción, hay tres carpetas que cubren los archivos que escribe la app: la carpeta donde la instalaste, `%LOCALAPPDATA%\ZeroToApex`, donde viven tu carrera, tus ajustes y tus registros, y tu carpeta de juego de Automobilista 2, donde está ese cargador mientras juegas, junto a los archivos de parrilla de IA que escribe el mod y las skins que instales desde la app. Excluye esas carpetas, no una unidad entera, y nunca en lugar de comprobar antes el hash.

## Los cinco pasos

La cabecera los va contando, de **Paso 1 de 5** a **Paso 5 de 5**, con puntos al lado. **Continuar**, abajo a la derecha, está atenuado hasta que el paso en el que estás queda resuelto, y **Atrás** te lleva al anterior.

**1. Idioma.** Elige uno; la app arranca en el idioma de tu sistema. Toda la app cambia en el momento en que lo pulsas, asistente incluido. Más adelante lo cambias con el botón de la bandera de la barra superior.

**2. Buscando Automobilista 2.** Dos filas, **Instalación del juego** y **Carpeta de usuario del juego**. Cada una muestra la ruta que encontró a la izquierda y una chapa de estado a la derecha; un **Encontrado** verde en las dos y aquí has terminado. La detección solo busca a Steam en sus dos ubicaciones estándar dentro de Archivos de programa de tu unidad C:; el juego puede estar después en cualquier unidad, porque la app sigue desde ahí tu lista de bibliotecas de Steam. Un cliente de Steam instalado en un sitio poco habitual es lo que hace que la búsqueda vuelva vacía. Cuando una fila dice **No encontrado**, pulsa **Elegir carpeta…** y señálala tú. El asistente comprueba lo que elegiste y te dice si es la carpeta equivocada: **No he encontrado AMS2AVX.exe ahí.** para la instalación, y **No he encontrado graphicsconfigdx11.xml ahí. Ejecuta el juego una vez y vuelve a intentarlo.** para la carpeta de usuario, que es el mensaje que sale cuando el juego no se ha abierto nunca. **Continuar** sigue apagado hasta que las dos filas estén en verde.

**3. Requisito de pantalla.** Aquí la app se explica: **La app tapa la ventana del juego en modo gestión, así que AMS2 debe correr en ventana sin bordes.** Si ya lo tienes, sale **La ventana sin bordes está activada.** y puedes seguir. Si no, sale **AMS2 no está en modo sin bordes.** y dos botones. **Corregirlo por mí** cambia el ajuste por ti, guardando antes una copia de tu configuración de pantalla original. **Re-comprobar** relee el ajuste, que es lo que pulsas después de cambiarlo tú dentro del juego. El juego tiene que estar cerrado para que la app toque ese archivo, y mientras esté abierto sale **Cierra AMS2 antes para que pueda editar la configuración de pantalla.** y el botón de arreglar queda desactivado. **Continuar** no se enciende hasta que la app lee la ventana sin bordes, y no hay forma de pasar de este paso sin ella.

**4. Preparar recursos del juego.** Pulsa **Generar ahora** y se pone en marcha, con una barra de progreso y una línea que dice qué está descomprimiendo y convirtiendo, con un botón **Cancelar** debajo. Tarda entre tres y seis minutos, más o menos. Las imágenes se hacen a partir de tu propia instalación; no se redistribuye nada del juego. Puedes saltarte el paso entero pulsando **Continuar**, y entonces la app funciona con imágenes de relleno y generas las de verdad más tarde desde **Ajustes**, en **Assets del juego**, con **Regenerar**; esa pestaña solo aparece una vez la app está enlazada con el juego. Lo que no puedes hacer es avanzar mientras se está ejecutando.

**5. Tu carrera.** Tres tarjetas, y la tarjeta es el botón: en este paso no hay **Continuar**. Aquí solo hace algo **Importar save existente**. Abre un selector de carpetas para que traigas una carrera de una versión anterior: elige la carpeta que contiene el `career.sav`, no la de encima, y la app copia ese archivo a su propia carpeta bajo `%LOCALAPPDATA%\ZeroToApex`. Si la carpeta que elegiste no tiene ninguna partida, el asistente te lo dice al momento, aunque lo que imprime hoy es un código corto, no una frase. Si la partida es de una versión que el motor ya no puede leer, eso lo descubres después, cuando intenta cargarla. **Nueva carrera** y **Solo explorar** se limitan a cerrar el asistente y dejarte en la misma pantalla, que es donde se crea la carrera en sí.

Todo lo que elegiste se escribe en `%LOCALAPPDATA%\ZeroToApex`. El asistente no vuelve a ejecutarse salvo que esa configuración desaparezca, vuelva ilegible o deje de tener una ruta a tu juego.

## Cuando falla el paso 4

Los fallos salen en rojo bajo el paso, y la app sustituye el volcado técnico en bruto por algo con lo que puedes actuar. Hay tres que reconoce por su nombre.

| Qué dice | Qué hacer |
|---|---|
| **La herramienta de extracción necesita el Runtime de .NET para Windows de 64 bits, y no está instalado en este PC.** | Instala el Runtime de .NET, asegurándote de coger la versión x64. El mensaje enlaza la página de descarga. |
| **No hay suficiente espacio temporal en disco (~10 GB necesarios durante la generación).** | Libera espacio en la unidad que Windows usa para los archivos temporales, que no es necesariamente la unidad donde instalaste. |
| Un mensaje que dice que la herramienta de extracción que viene con la app está dañada y no puede arrancar | Una instalación interrumpida, o un antivirus que puso parte en cuarentena. El mensaje termina con qué hacer: **Reinstala la app —y si tu antivirus la marca, permite la carpeta de instalación— y vuelve a intentarlo.** |

Cualquier otra cosa aparece como **La generación ha fallado:** seguido del motivo de fondo. Copia esa línea roja antes de salir del paso: el asistente la muestra, no la archiva en ningún sitio. La misma ejecución lanzada más tarde desde **Ajustes** lo reporta como **Fallo:**, y esa sí queda anotada en el **Registro de actividad**; **Ajustes**, **Soporte**, **Ver log** abre la carpeta con los archivos que hay que adjuntar a un informe de fallo.

**Reintentar** repite el paso entero. Es seguro ejecutarlo más de una vez: las imágenes que ya existen se conservan y solo se crean las que faltan. Los archivos temporales se limpian en cada salida, incluso cuando cancelas.

## Qué ves después

Terminar el asistente no te mete en una carrera. Te deja en la pantalla de lanzamiento, que dice **Sin conexión con el juego** y no muestra pestañas, porque nada de la carrera funciona hasta que la app y Automobilista 2 estén enlazados.

Tus carreras viven aquí, bajo **Perfil de piloto**, en tres ranuras. Una ranura vacía dice **+ NUEVA CARRERA**; púlsala y la ranura se convierte en **Ritmo de carrera**, y al elegir **Fácil**, **Normal** o **Difícil** se crea la carrera. Se puede cambiar después en **Ajustes**: escala el dinero, la REP y la XP que ganas, y no toca a la IA en pista. Hasta que no seleccionas una ranura, **Jugar** está atenuado y la línea de debajo dice **Elige una carrera, o crea una, para empezar**.

**Jugar** es la única entrada. Mete el archivo del mod en tu carpeta de juego y después arranca AMS2 a través de Steam. Un juego que hayas arrancado tú desde Steam es Automobilista 2 a secas, y la app se ofrecerá a reiniciarlo.

Una vez enlazado, cuando la app muestre sus pestañas, mira la esquina superior derecha. Muestra tu nombre y, debajo, **RATING** con un número de cuatro cifras. Los puntos de reputación son un número aparte, que se muestra como **REP** en **Resultados**.

## Si algo parece raro

- **«El asistente ha vuelto a salir después de tenerlo todo configurado»**: la app solo se lo salta cuando su archivo de configuración se lee sin problemas, así que un `%LOCALAPPDATA%\ZeroToApex` que falte o esté corrupto te manda otra vez a la casilla de salida. Tu partida es un archivo aparte y esto no la pierde.
- **«El paso 2 no encuentra mi juego y lo tengo, seguro»**: la detección solo busca en las dos ubicaciones estándar de instalación de Steam. Usa **Elegir carpeta…** y señala la carpeta que contiene el juego.
- **«La fila de la carpeta de usuario se queda en rojo»**: esa fila busca un archivo que el juego escribe en su primer arranque. Arranca Automobilista 2, llega a los menús, ciérralo y pulsa **Elegir carpeta…** otra vez.
- **«Arreglarlo por mí no hace nada»**: el botón está desactivado mientras el juego está corriendo, con **Cierra AMS2 antes para que pueda editar la configuración de pantalla.** debajo. Cierra el juego y pulsa **Re-comprobar**.
- **«El paso de importación me ha mostrado un código corto en vez de una frase»**: significa que la carpeta que elegiste no tiene ningún `career.sav`. Elige la carpeta que contiene el archivo, no la de encima.
- **«La generación de recursos se ha parado casi al principio»**: lee la línea roja en vez de reintentar a ciegas. Runtime que falta, sin espacio temporal y herramienta de extracción dañada lo dicen cada uno por su nombre, y cada uno necesita una solución distinta.
- **«Se ha instalado todo, pero todos los coches tienen la misma foto»**: te saltaste o cancelaste el paso 4, así que estás con imágenes de relleno. **Ajustes**, **Assets del juego**, **Regenerar**.
- **«Mi antivirus borró algo durante la instalación»**: restáuralo primero desde la cuarentena y después verifica el SHA-256 del instalador contra la lista de la publicación antes de volver a instalar.
- **«Mi antivirus dice que es un virus. ¿Es seguro?»**: comprueba primero el hash contra `SHA256SUMS.txt`: eso te dice que nadie cambió el archivo por el camino. Después reporta la detección a tu proveedor como falso positivo, y mándanos el texto y el nombre del motor. Solo después de eso merece la pena hacer una excepción, y solo para las tres carpetas de más arriba.

## Ver también

- [Requisitos y compatibilidad](ES-Requirements-And-Compatibility)
- [Enlazar con AMS2](ES-Linking-With-AMS2)
- [Ajustes necesarios en AMS2](ES-Required-AMS2-Settings)
- [Crear tu piloto](ES-Creating-Your-Driver)
- [Dónde vive tu partida](ES-Where-Your-Save-Lives)
- [Actualizar y desinstalar](ES-Updating-And-Uninstalling)
- [Ajustes](ES-Settings)
- [Resolución de problemas](ES-Troubleshooting)
- [Reportar un fallo](ES-Reporting-A-Bug)
- [Glosario](ES-Glossary)

---

[English](Installing) · **Español** · [Português](PT-Installing) · [Italiano](IT-Installing) · [Deutsch](DE-Installing) · [Français](FR-Installing) · [Русский](RU-Installing) · [한국어](KO-Installing)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

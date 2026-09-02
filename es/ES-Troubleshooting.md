# Resolución de problemas

Los problemas que la gente reporta de verdad, qué es cada uno y qué hacer con él. Cuando hay otra página que cubre algo a fondo, esta lo nombra y te manda allí.

## Empieza por el registro

**Ajustes** → **Soporte** → **Ver registro** abre `%LOCALAPPDATA%\ZeroToApex\logs`. Ahí viven dos archivos, `zta_support.log` y `zta_engine.log`, y un reporte quiere los dos.

Está todo dentro: cada intento de lanzamiento, cada carpeta encontrada o ausente al arrancar, cada carrera liquidada, cada compra, cada cambio de dificultad y cada orden que la app envió y el juego rechazó, con el motivo escrito. Entra una línea cuando abres la carrera de calibración, la tienda de cartas, la previa de un evento, la creación de piloto, una negociación, tus resultados o el fin de temporada, así que un fallo se puede situar dentro del flujo. Los errores internos de la app también entran, hasta treinta por sesión, y a partir de ahí el registro avisa de que ha dejado de anotarlos. Una foto que no carga deja escrita la ruta exacta que falló.

Léelo antes de escribir nada. Varios fallos nombran ahí su propia solución, en castellano llano: qué pack de libreas tiró tu parrilla, qué programa se ha sentado encima del renderizador del juego, qué ajustes de carrera no entraron. La mitad de esta página termina en «lee el registro» porque el registro conoce causas que la pantalla no puede enseñar. [Reportar un fallo](ES-Reporting-A-Bug) cuenta qué más conviene enviar.

Apúntate la ruta de la carpeta. Es la que importa los días en que la app no llega ni a abrir **Ajustes**.

## La propia app

**Algo ha ido mal** — *La app ha encontrado un error inesperado. Ha quedado registrado en el registro de soporte (Ajustes, sección Soporte). Reiniciar suele arreglarlo.* — con un botón **Reiniciar la app**. Eso es una pantalla que no ha conseguido dibujarse, capturada para que la app no se quede en blanco y en silencio. En un fallo muy temprano el texto aparece en inglés aunque tengas la app en español.

Una app que **se cierra sola sin ningún cuadro de error**, siempre en el mismo punto, es otro animal, y donde más se reporta es en la creación de piloto. Eso no está resuelto. Lo que sí está resuelto es el silencio: cuando muere la parte nativa de la app, escribe todo el detalle técnico en `app_panic.log`, dentro de la carpeta de registros, y deja una referencia en el registro de soporte antes de caer. Si te pasa a ti, ejecuta la versión actual una vez, deja que se cierre y envía ese archivo. Es la investigación entera.

La ventana vuelve a abrirse donde la dejaste, en el monitor donde la dejaste y del tamaño que la dejaste, y recurre a un monitor conectado si ese ya no está. Así que una app que «no ha abierto» es de vez en cuando una app que abrió en una pantalla que no estabas mirando.

## Entrar en el juego

El enlace lo hace **Jugar** y nada más. [Enlazar con AMS2](ES-Linking-With-AMS2) tiene la secuencia completa. Estas son las cinco formas en que sale mal.

**AMS2 no ha arrancado a tiempo.** La app espera unos dos minutos a que aparezca el juego. El antivirus no es la causa de esta: el antivirus te da otro panel distinto, más abajo. Las causas son Steam actualizándose, una reconstrucción de shaders tras un parche de AMS2, un disco frío y lento, o el propio selector de arranque de Steam esperando abierto una respuesta. El mensaje tampoco es el final del intento: la app sigue escuchando, así que si el juego todavía está cargando, déjalo en paz y la app se abre sola cuando el juego conteste.

**Se queda en Conectando…, o dice que no está conectada.** El enlace es una conversación, y puede ser lenta, ser rechazada o estar ya ocupada. Lo lento es lo habitual. **AMS2 está en marcha pero no vinculado a la app. Pulsa Vincular para engancharlo.** aparece tras unos pocos segundos sin respuesta, y Automobilista 2 tarda muchísimo más que eso en llegar a su menú principal, así que ver ese mensaje sobre las pantallas de carga del juego no significa que pase nada. En VR el motor puede tardar unos quince segundos más todavía. Déjalo: la app viene al frente en cuanto el juego contesta, y se reconecta sola si el enlace se cae más tarde. Trátalo como un problema real solo cuando AMS2 lleve un rato parado en su propio menú principal.

El rechazo tiene una causa que conviene conocer: solo una copia del juego puede tener el enlace. Un segundo Automobilista 2 ya abierto con el mod lo ocupa, y el nuevo no tiene con quién hablar. Cierra todas las copias y pulsa **Jugar** una vez. Reabrir o recargar la app, en cambio, es seguro —la conexión nueva sustituye a la vieja en vez de ponerse en cola detrás— y cada conexión se anota en el registro de soporte según se hace.

**No se ha podido iniciar el puente con AMS2.** El software de seguridad se ha llevado los archivos del mod. El panel enumera tres pasos por orden: **Abre Seguridad de Windows > Protección antivirus y contra amenazas > Historial de protección y comprueba si Zero to Apex acabó en cuarentena.**, **Reinstala solo desde la release oficial de GitHub y verifica después el SHA-256 de la release.** y **Si fue bloqueado, envía el archivo a tu proveedor de seguridad como falso positivo.** La línea de encima nombra lo que faltaba: **Falta la DLL de Zero to Apex necesaria.**, **La DLL de Zero to Apex no es válida o está dañada.**, **Windows denegó el acceso mientras arrancaba el puente con AMS2.**, y una docena más. Copia esa línea en tu reporte; es la diferencia entre un archivo borrado y un problema de permisos. La siguiente sección cubre las exclusiones.

**Versión de AMS2 no compatible.** Tu juego se ha parcheado y el mod no ha llegado todavía. **Buscar una actualización del mod** suele ser la respuesta. **Continuar de todos modos (bajo tu responsabilidad)** juega igualmente y, si el mod no puede engancharse a esa versión, aterrizas en la app con **Modo seguro: esta versión de AMS2 no es compatible; las acciones del juego están desactivadas.**

**Con tres pantallas no se vincula nada.** Las configuraciones de tres pantallas están soportadas. Cuando el mod recorre los menús del juego, mide la banda en la que el juego dibuja realmente su menú, así que los laterales negros y las relaciones de aspecto raras están contemplados, y además recuerda lo que midió para la próxima vez. Lo que pilla a los equipos de tres pantallas es el ajuste que hay detrás: suelen quedarse en un modo de pantalla completa, y el paso **Requisito de pantalla** del asistente no se pone en verde hasta que lee ventana sin bordes. **Arreglarlo por mí** lo configura con el juego cerrado, guardando antes una copia de tu configuración de pantalla. Ver [Ajustes necesarios en AMS2](ES-Required-AMS2-Settings).

## Antivirus: ¿es seguro y qué excluyo?

Dos cosas de esta app invitan a una detección, y ninguna de las dos dice nada sobre lo que hay dentro. Sus archivos son nuevos en cada release y casi nadie los ha ejecutado todavía, lo que basta por sí solo para un motor que puntúa por reputación. Y para entrar en el juego pone un archivo llamado `dinput8.dll` en tu carpeta de Automobilista 2 antes de lanzarlo: una carpeta de mod escribiendo en una carpeta de juego, que es exactamente la forma que un antivirus está hecho para detectar. Los veredictos además se mueven sin que nadie toque el código, así que una versión que salió limpia puede quedar marcada un mes después por un motor y por ningún otro.

Comprueba antes de excluir. Lee el **Historial de protección** de Seguridad de Windows para ver qué se llevó y con qué nombre, y coteja después el SHA-256 del instalador con la lista publicada junto a esa release. Si el hash no coincide, bórralo y descárgalo otra vez desde la página oficial de releases: esa es la comprobación que te dice que nadie cambió el archivo por el camino. Si coincide, reporta la detección a tu proveedor como falso positivo y mándanos el texto exacto y el nombre del motor.

Solo entonces merece la pena hacer una excepción, y tres carpetas cubren todo lo que la app toca:

| Carpeta | Qué hay dentro |
|---|---|
| La carpeta donde instalaste la app | La app y los archivos que trae |
| `%LOCALAPPDATA%\ZeroToApex` | Tus carreras profesionales, ajustes, imágenes generadas y registros |
| Tu carpeta de Automobilista 2 | El único archivo extra que se queda ahí mientras juegas, y las parrillas de IA |

Excluye esas carpetas, no una unidad entera. Restaura lo que ya esté en cuarentena antes de lanzar, porque un archivo que estuvo en cuarentena y volvió a medias es la causa habitual del error de herramienta de extracción dañada que verás más abajo. [Instalación](ES-Installing) tiene el resto.

## El paso de imágenes del primer arranque

**Fallo en la generación:** con un motivo detrás. Tres de esos motivos tienen nombre, y cada uno necesita su propia solución.

| Lo que pone | Qué hacer |
|---|---|
| **La herramienta de extracción necesita el .NET Runtime para Windows de 64 bits** | Instala el .NET Runtime, en su versión x64, y pulsa **Reintentar**. |
| **No hay suficiente espacio temporal en disco (hacen falta ~10 GB durante la generación).** | Libera espacio en la unidad donde Windows guarda los archivos temporales, que suele ser la de Windows y no la que contiene el juego. |
| **La herramienta de extracción que viene con la app (PCarsTools.exe) está dañada y no puede arrancar.** | Reinstala y permite la carpeta de instalación en tu antivirus. Una instalación interrumpida o un archivo en cuarentena provocan esto. |

Nada de esto es grave. Puedes saltarte el paso y jugar con fotos de relleno, y **Ajustes** → **Recursos del juego** → **Regenerar** hace el trabajo más tarde. Conserva lo que ya existe y crea solo lo que falta, así que un segundo intento no son otros tres a seis minutos.

## Mientras se prepara la carrera

Pulsar **Carrera** o **Alquilar** le entrega el juego al mod durante unos segundos. **Aparta las manos unos segundos** explica por qué: *Vamos a recorrer los menús de Automobilista 2 y a escribir tu carrera en Custom Race. Mientras eso pasa, el juego no distingue nuestros clics de los tuyos, así que danos unos segundos.* También pide las dos cosas que de verdad rompen una configuración: **No toques el ratón, el teclado ni el volante hasta que veas TODO LISTO en pantalla. Un clic tuyo cae en el mismo menú y deshace lo que acabamos de escribir.** y **Tampoco hagas Alt+Tab a mano. La app se aparta sola y vuelve cuando la carrera ha terminado.**

Ese aviso tiene una cuenta atrás y un botón **Continuar**, y lanza la carrera él solo cuando termina la cuenta. **Nunca bloquea.** Así que si te has quedado mirándolo, el lanzamiento ya salió y lo atascado está detrás, en el juego: comprueba que AMS2 esté realmente en marcha y lee los dos párrafos siguientes. **No volver a mostrar** apaga el aviso para siempre y **Ajustes** → **Aviso previo a la carrera** lo vuelve a encender.

**Preparando tu carrera…** es la cortina que el mod dibuja dentro del juego mientras escribe. Antes podía quedarse ahí mucho rato —unos segundos en una máquina holgada, minutos en una justa de memoria— porque el mod buscaba en toda la memoria del juego los contenedores donde viven tus ajustes, y lo hacía en el mismo hilo que el juego necesita para seguir dibujando. Por debajo todo seguía adelante: los ajustes se aplicaban y la carrera arrancaba, simplemente no lo veías. Esa búsqueda ya no existe; el mod toma esos contenedores del juego según construye cada carrera. En una versión anterior, **Poca RAM (experimental)**, al pie de la pantalla **Jugar**, es el mismo remedio y se aplica desde el siguiente lanzamiento: *Actívalo si AMS2 se congela mucho rato (y su consumo de RAM se dispara) al dar a Carrera.*

Cuando la cortina se levanta, la píldora que hay encima te dice cómo ha ido. Léela, no le eches un vistazo.

| Píldora | Qué significa |
|---|---|
| **TODO LISTO** | *Tu carrera está configurada. Parte de ella no se verá aquí hasta que la carrera cargue, así que no te preocupes si algo parece mal: déjalo y dale a Start.* Tómatelo al pie de la letra. Varios valores no aparecen en la pantalla de Custom Race hasta que la carrera carga, y «corregirlos» a mano es la forma de convertir una buena carrera en una mala. |
| **REVISA LA CONFIGURACIÓN** | *No hemos podido aplicarlo todo. Revisa esto antes de dar a Start:* seguido de los grupos que no entraron: **CARRERA**, **RIVALES**, **DIFICULTAD IA**, **CLIMA**, **HORA DE INICIO**, **SALIDA**, **REGLAS DE BOXES**, **LIBRES / CLASIFICACIÓN**, **COCHE**, **CIRCUITO**. **COCHE** o **CIRCUITO** en esa línea significa que la carrera no es la que dice tu calendario, y de esa merece la pena salirse. |
| **SHARED MEMORY DESACTIVADA** | *Esta carrera NO se puntuará: el mod no puede ver ni su inicio ni su final.* Esta gana a las otras dos, porque es la única que deja la carrera entera sin sentido. La solución viene con ella: *AMS2 > Options > System > Shared Memory = "Project CARS 2", y reinicia el juego*. |

Hay tres cosas que hacen que los ajustes entren solo a medias, y las tres parecen que el mod se porta mal.

**Un preajuste activo en tu juego.** Un preajuste filtra la lista de circuitos y escribe sus propias reglas en la misma pantalla de Custom Race en la que escribe el mod. Con uno puesto, la lista de localizaciones es corta y aparecen dos botones extra bajo la foto del circuito. Quita el filtro del preajuste antes de lanzar desde la app. Esto es lo primero que hay que mirar cuando una carrera sale con una regla o un circuito que no elegiste, y se combina con cualquier campo puesto en **Heredado** en **Ajustes** → **Configuración de carrera**, que por diseño deja lo que Custom Race tuviera puesto la última vez, restos del preajuste incluidos.

**Cambiar cosas a mano en el juego entre lanzamientos.** Si elegiste tú otro coche u otro circuito, o abriste el editor de rivales, la siguiente configuración automática podía escribir en un sitio que el juego nunca lee: todas las comprobaciones en verde, la pantalla enseñando todavía tus elecciones manuales, y cargando la combinación equivocada. Ahora el mod se da cuenta de que hubo un cambio manual y toma el camino largo en lugar del atajo. Salir de la pantalla de carrera del juego y volver a aplicar la misma carrera también producía antes un **REVISA LA CONFIGURACIÓN** falso; eso también se acabó.

**Un lanzamiento en VR con la ventana de escritorio fuera de la vista.** El mod maneja la ventana de escritorio del juego. Minimizada, escondida o nunca dibujada, la escritura entra a medias. Mantén el espejo de AMS2 en pantalla mientras corre la configuración. [Problemas en VR](ES-VR-Troubleshooting) tiene el resto.

Un aviso que no es tal aviso: en un fin de semana multiclase el juego toma el control de cómo se reparten los rivales entre las clases, así que es normal que **RIVALES** se lea distinto. El registro lo dice en una línea tranquila en vez de dar la alarma.

## Tirones, congelaciones y frames

Una ventana de AMS2 bloqueada mientras la app trabaja por detrás es la búsqueda de memoria de más arriba. Ese es el grande, y está arreglado.

El microtirón cíclico *mientras la app está en marcha*, que desaparece en cuanto no lo está, ha tenido tres causas distintas y las tres están cerradas. El tablero del mercado se reconstruía entero cada vez que la app refrescaba su estado —más o menos una vez y media por segundo, en el propio hilo del juego, durante toda una carrera— solo para contar un contador. La navegación automática de menús seguía intentando llegar a la pantalla de Custom Race con la carrera ya en marcha. Y un enganche que no conseguía instalarse se reintentaba dentro del bucle de render del juego, lo que podía partir tu tasa de frames por la mitad.

En VR la causa suele ser el panel del casco. Con el panel retirado, la app se seguía capturando y copiando frame tras frame para nadie; en Oculus, una captura que no conseguía arrancar se reintentaba cada segundo en el hilo de render del casco; y una copia vieja de los datos compartidos del juego dejaba el panel desplegado durante toda una carrera, enviando una ventana que nadie veía. Las tres están arregladas, y ahora el panel sigue la verdad: retirado cuando arranca la sesión, de vuelta cuando regresas al menú.

El tirón que llega acompañado de **otras utilidades de simracing** es otro problema, y la vía de entrada es el registro. Cualquier cosa que envuelva el renderizador del juego —capas de captura y streaming, NVIDIA Smooth Motion, sustituciones de la app de NVIDIA— compite con el panel del mod dentro del juego. Cuando el mod encuentra ese envoltorio al arrancar, escribe la solución en el registro de soporte con nombre y apellidos, hasta el interruptor exacto: *NVIDIA App > Graphics > Automobilista 2 > Smooth Motion OFF, y reinicia el juego*. Ese mismo envoltorio es lo que hace que la cortina de carga y la píldora no lleguen a aparecer, así que una carrera que parece configurarse sola sin cortina y sin píldora es el mismo hallazgo.

Si tu máquina sencillamente no puede mover una parrilla completa, eso no es un fallo y hay un ajuste para ello: **Ajustes** → **Rendimiento** → **Máximo de coches en pista**, con **Sin límite**, **32**, **24**, **20** y **16**. *Las parrillas más grandes se recortan a este número. Las más pequeñas se dejan como están, y un fin de semana multiclase reparte el límite entre sus clases.* Se aplica desde el siguiente lanzamiento, y la línea ámbar que sale al cambiarlo lo dice: **Nuevo límite guardado. AMS2 lo lee al arrancar: si el juego está abierto ahora mismo, reinícialo para correr con este límite.**

## La carrera no ha contado

Dos reglas explican la mayoría de estos casos.

**Una carrera se puntúa a través de Shared Memory.** Con ella apagada el mod nunca ve empezar la sesión ni te ve cruzar la meta, así que no hay resultado, ni premio, ni XP, ni puntos de campeonato. La condujiste igual; simplemente no existe. La app lo dice en un aviso naranja, **Shared Memory desactivada en AMS2** — *Sin ella el mod no puede leer resultados ni liquidar tus carreras. Actívala en AMS2: Options → System → Shared Memory = "Project CARS 2", y reinicia el juego.* — y el juego lo dice en la píldora antes de que des a Start. Ver [Ajustes necesarios en AMS2](ES-Required-AMS2-Settings).

**Los resultados esperan a que salgas de la carrera.** Cruzar la meta no abre **Resultados**; salir de la sesión, sí. Mientras conduces, la app muestra **Carrera lanzada** con **Esperando a que termine la carrera…**. Sal al menú principal de AMS2 y la app viene al frente con tu resultado. Dos cosas se saltan esa espera: una carrera simulada, que no tiene sesión de la que salir, y un juego que ha dejado de contestar, donde la app le da unos segundos y abre el resultado igualmente en vez de pedirte que salgas de una carrera que ya no existe.

**La carrera que termina tiene que ser la carrera que se lanzó.** El mod compara el circuito y la clase de la sesión que está acabando con los que escribió. Si cambiaste cualquiera de los dos en los menús del propio juego después de la configuración, esa es otra carrera, y a propósito no se puntúa: sin resultado, sin ronda consumida, sin nada escrito en tu carrera profesional. El registro nombra los dos lados del desajuste cuando ocurre.

Hay además un fallo más raro que merece nombrarse, porque produjo el reporte de «me pasa cada cierto tiempo»: el juego reinicia un contador interno al cambiar de sesión, y el mod usaba ese contador para saber si había pillado un frame a medio escribir. Si caías del lado malo de ese reinicio, todas y cada una de las lecturas se rechazaban, en silencio, durante el resto de la carrera: una carrera ganada y nada registrado. Eso está arreglado.

**La carrera de calibración se sigue pidiendo.** Su puerta se abre cuando la carrera se liquida, así que todo lo anterior se le aplica. Además, el líder tiene que cruzar la meta. [La carrera de calibración](ES-The-Calibration-Race) tiene el detalle.

**El resultado salió mal después de volver a boxes.** Retirarse al garaje es un abandono: AMS2 te marca como retirado, el mod registra un **DNF** y no te llevas puntos en vez del puesto en el que ibas. Si has terminado antes de tiempo y quieres que la carrera se liquide con honradez, usa el **Simulate to end** del propio juego antes de salir de la sesión: para eso está el consejo de carga *¿Has terminado antes? Pulsa "Simulate to end" para liquidar la carrera*. Si te sales mientras la carrera sigue en marcha, el mod liquida a partir de la foto que tenía, y refresca esa foto hasta el momento mismo en que te sales, así que lo que se escribe es la última clasificación que vio y no el instante en que te bajaste del coche. Hay una rareza relacionada que está arreglada: en la meta AMS2 gira su cámara hacia otro coche, y el resultado se podía leer de aquel sobre el que hubiera aterrizado la cámara —el puesto de otro, la mejor vuelta de otro, un DNF que no era tuyo—. Ahora tu fila se busca por tu propio nombre. [Leer tus resultados](ES-Reading-Your-Results) cuenta lo que la liquidación puede ver y lo que no.

**Ganas todo sin conducir.** Eso es **Simulación de carrera (debug)**, haciendo exactamente lo que dice: *las carreras no se lanzan en el juego; el mod genera el resultado (casi siempre podios, puede fallar) para probar la progresión de la carrera profesional*. Busca **Simulación de carrera: ACTIVADA** en la pantalla **Jugar**, o el distintivo **SIM**; el mismo interruptor está en **Ajustes**. Apágalo y la siguiente carrera se lanza de verdad.

## Números que se leen mal

**El REP de la esquina superior derecha no es tu reputación.** Debajo de tu nombre la app imprime **REP** seguido de un número de cuatro cifras, y ese número es tu **Rating**. La etiqueta está en el sitio equivocado. Se corregirá; hasta entonces, lee esa esquina como tu Rating. Tus puntos de reputación son el número de dos o tres cifras que hay en **Mercado**, bajo **REPUTACIÓN**. La misma etiqueta equivocada está en cada oferta, donde **REPUTACIÓN NECESARIA** es una cifra en la escala del Rating: compárala con la esquina, no con el panel de **REPUTACIÓN**. [Glosario](ES-Glossary) pone los dos números uno al lado del otro.

**P0 y 0 puntos en un campeonato en el que estás inscrito.** No es una temporada borrada. **MIS CAMPEONATOS** imprime tu puesto en la tabla de la serie, y no estás en esa tabla hasta que se liquida una de sus rondas, así que una serie a la que te has apuntado pero en la que no has corrido se lee como un cero. Se rellena con tu primera ronda liquidada; si has corrido una y sigue en cero, esa ronda no se liquidó y la sección anterior es donde mirar. Todas las tablas se limpian en el cambio de año por diseño: el resultado de la temporada pasada queda archivado, no perdido.

**Daños cobrados en un coche con el que nunca corriste.** Eso lo provocan dos cosas distintas, y [Dinero](ES-Money) las separa. La **Prima del seguro** de **Fin de temporada** se factura por cada contrato que tengas cuando cambia el año, incluido uno firmado en la ventana de fichajes para una temporada que aún no ha empezado, así que puede llegar antes de la primera ronda de ese asiento. Los daños de un intento que reiniciaste son otra cosa y ya no se cobran: la factura de reparación se mide desde una referencia nueva tomada en cada línea de salida, así que solo se factura la carrera que cuenta y una tanda final limpia cuenta como limpia.

**Todas las carreras son más largas que el depósito.** Eso fue un fallo real: el multiplicador se medía contra una vara fija en lugar de contra la carrera que estabas corriendo de verdad, así que una carrera de catorce vueltas pedía combustible para veintiuna. Ahora sigue solo tu elección de distancia y nunca puede pedir más de un depósito.

**La carrera de calibración tiene combustible para una vuelta.** Mismo fallo, misma solución. La calibración es una carrera corta y fija que siempre corre su distancia completa, así que no se escala nada para ella. Si lo sigues viendo, pon **Consumo de combustible** en **Desactivado**, en **Ajustes** → **Configuración de carrera** → **Multiplicadores automáticos de carrera**.

**Los neumáticos no se desgastan nunca.** Con **Desgaste de neumáticos** en **Activado**, *la distancia completa se queda en x1 y las más cortas escalan hasta x5*, así que una carrera a distancia completa corre con desgaste auténtico y una corta se sube para igualarla. Que los neumáticos aguanten verdes toda la carrera significa que el interruptor está en **Desactivado** y lo que corre es tu propio ajuste de Automobilista 2. En cualquiera de los dos casos, tu ajuste global se restaura después de cada carrera. [Clima y formato de carrera](ES-Weather-And-Race-Format) tiene la línea de previsualización que te dice los dos ejes antes de lanzar.

## La parrilla en pista

Automobilista 2 asocia cada piloto de la IA a un coche por el nombre de la librea. Si ese nombre no coincide con una librea realmente instalada, el juego tira toda la entrada de ese coche y mete a uno de sus propios pilotos con habilidades por defecto: sin error, sin aviso, y lo único que notas es que la IA se comporta raro y los nombres son desconocidos. El mod compara la parrilla real con la que escribió, en cada carrera, y escribe la causa y la solución en el registro de soporte cuando son demasiado pocos los coches nuestros de entre los que puede juzgar. Se queda callado con una parrilla corta o con un solo relleno genérico, que son normales las dos cosas.

| Síntoma | Qué es |
|---|---|
| Los nombres de la carrera no son los que enseña la app | El juego está corriendo la parrilla que leyó al arrancar. AMS2 solo lee parrillas al lanzarse. El aviso **Las parrillas en pista están desactualizadas** ofrece **Reiniciar AMS2 ahora** y lo hace por ti. |
| Todo el pelotón son los pilotos anónimos del propio juego | La parrilla se descartó. Normalmente por un pack de libreas que renombró las pinturas a las que apunta nuestra parrilla. Quítalo o desactívalo, o regenera las parrillas desde **Ajustes**, y reinicia el juego. El registro lista los pilotos que no reconoció. |
| Solo pasa en ciertos circuitos: Monza, Le Mans, los óvalos | Esos circuitos usan otro kit aerodinámico y el juego busca la parrilla bajo otro nombre de clase. Este hallazgo es distinto del anterior y el registro lo dice sin rodeos, porque mandarte a desinstalar skins que no tenían nada que ver era el error de antes. La parrilla se escribe para todas las variantes que conocemos; si se cuela alguna, el registro imprime el nombre de clase que hay que reportar. |
| El mismo piloto aparece dos veces, con un número detrás del nombre | Una clase que la carrera profesional nunca corre no tiene un plantel de campeonato detrás, así que su parrilla repite un reparto corto entre las libreas y los numera para que los nombres no se repitan. En una clase de carrera profesional cada persona aparece una vez, y la clasificación puntúa a un piloto una vez por ronda, con su mejor resultado, por muchas veces que una parrilla lo liste. |
| Un rival muestra un identificador en lugar de un nombre: un prefijo corto y un número largo | Un piloto que el mundo inventó en un cambio de temporada y cuyo nombre no llegó a construirse, así que aparece a partir de tu segunda temporada. Merece reportarse con la temporada y la serie. |

[Rivales y parrillas](ES-Rivals-And-Grids) explica de dónde sale cada campo y por qué el tamaño de la parrilla está fijado.

## Botones que no hacen nada

**El botón de aceptar de una oferta.** La firma pasa por una serie de comprobaciones, y una que falla se nombra en pantalla: **Ya tienes un contrato con esta serie para esa temporada**, **Tu contrato en exclusiva impide firmar para esa temporada**, **No puedes cubrir la entrada de este asiento**, **Necesitas antes la superlicencia de este campeonato**, **La ventana de fichajes está cerrada**, **Esta oferta ya no está disponible**, **El acuerdo se ha caído: actualiza el mercado e inténtalo otra vez**, **No se ha podido completar la acción: actualiza e inténtalo otra vez**. Las dos últimas son las que no tienen una causa concreta: vuelve a **Mercado** y abre la oferta de nuevo. Ver [Ofertas](ES-Offers) y [La pantalla de Mercado](ES-Market).

**Cancelar un contrato de entre varios.** No hay un solo botón que los termine todos, y es a propósito. Cada ficha de contrato lleva su propio **Rescindir contrato**, en **Paddock** → **MIS CONTRATOS**. Si falta la pestaña entera, la cabecera pone **SEMANA DE DECISIÓN** y vuelve cuando esa semana termina. Ver [Contratos](ES-Contracts).

**Rondas del calendario que rechazan el clic.** Catorce campeonatos —Formula One, WEC, IMSA GTP, Indycar y las parrillas GT y de prototipos de la era oficial— son parrillas cerradas en las que no puedes entrar por tu cuenta, y el calendario las pintaba antes como disponibles para luego rechazar en silencio. Ahora dicen **Por invitación**, con el camino de entrada: *Parrilla cerrada: los equipos contratan desde el Mercado. Firma un contrato para correr aquí.* Las rondas de Recuerdos de esas mismas clases quedaron atrapadas en esa red por error y vuelven a estar abiertas, porque la entrada a un recuerdo es el coche, no un contrato. Las rondas también pueden llevar **Requiere superlicencia**, **Requiere DLC** o **Una carrera al día**.

**Eventos especiales en los que no puedes entrar.** La tarjeta de un evento solo se puede pulsar mientras está en marcha, es jugable y su contenido está instalado. Las tarjetas próximas y las terminadas no se pueden pulsar a propósito, y el distintivo dice cuál es el caso. **NECESITA {producto}** o **FALTA CONTENIDO** significa que el evento corre en un circuito o una clase que no tienes, y en cuanto lo tengas el evento se abre solo. Un evento solo para mecenas sí se puede pulsar y te lleva a Patreon. Uno que no se puede construir te da **No se ha podido preparar este evento**. Ver [Eventos especiales](ES-Special-Events).

**Abrir evento en un correo de invitación y que no hiciera nada.** Eso fue real. El botón buscaba el evento en la lista cargada al arrancar, y esa lista se leía una sola vez, mientras la copia fresca todavía se estaba descargando: si perdías esa carrera, el botón quedaba muerto durante toda la sesión, sin ningún error en ninguna parte. Ahora la lista se vuelve a leer en cuanto llega la descarga, y un evento que aun así no aparece se escribe en el registro de soporte con lo que se pidió. Ojo también: un evento recién descargado no aparece dentro de un AMS2 que ya esté en marcha; está ahí después de reiniciar el juego.

**Un pack de skins instalado que no llega a poner INSTALADO.** El distintivo no habla del archivo que soltaste, sino de las pinturas de tu juego: cuenta cuántas de las libreas del pack encuentra de verdad. Reinicia AMS2 primero, porque el juego solo lee libreas al arrancar, y ni el distintivo ni la vista previa real aparecen hasta que lo hagas. Si sigue negándose, las pinturas de tu juego no llevan los nombres que ese pack trae, o se instaló un segundo pack para el mismo coche después de él: con dos packs para un coche, el distintivo se lo lleva el que cuadre con más pinturas. Tener 7-Zip instalado solo afecta a descomprimir el archivo, y el caso de 7-Zip ausente lo dice sin rodeos: **Para descomprimir el archivo hace falta 7-Zip, y no se ha encontrado en este PC. Instálalo y vuelve a soltar el pack.** Ver [Skins](ES-Skins).

## Nombres y etiquetas que parecen equivocados

**Correos con un nombre interno de circuito.** El correo posterior a la carrera, **Tiempos** y el registro de carreras imprimían antes la localización y la variante pegadas: «Silverstone Silverstone_Intl_2019». Ahora se unen bien y te queda el nombre legible. Las entradas ya escritas en una carrera antigua conservan el texto viejo.

**Una clase archivada en la disciplina equivocada.** La disciplina es lo que agrupa las series en familias y las colorea en **Carreras** y en **Árbol**. Se deduce de la serie donde eso funciona y se declara de forma explícita donde la deducción fallaba, y toda una tanda de series que antes caía en monoplazas —copas de turismos, escalones de iniciación, monomarcas de GT, prototipos— ahora está nombrada explícitamente. El kartcross es rallycross, los Caterham son la escalera de iniciación, y las dos cosas cuadran en todas partes. Si alguna sigue cayendo en la familia equivocada, reporta el nombre de la serie. Ver [Series y épocas](ES-Series-And-Eras).

**Recuerdos que decían que tuviste varios padres.** Arreglado. **Recuerdos** deduce el sitio de cada época en tu árbol familiar a partir del año de nacimiento de tu ficha de piloto, y dos épocas que caían en la misma generación se llamaban las dos tu padre. Ahora solo la década más reciente de una generación es la línea directa —padre, abuelo, bisabuelo— y el resto de esa generación son tus tíos y tíos abuelos, de modo que el árbol se lee como una sola familia. Un año de nacimiento distinto en tu ficha mueve el árbol entero, y eso es intencionado, no un fallo. Ver [Recuerdos](ES-Memories).

## Volantes, mandos y entrada

**Tu volante ha dejado de funcionar en el juego.** Empieza por aquí, porque casi siempre es lo mismo. El mod entra en Automobilista 2 mediante un archivo que deja junto al ejecutable del juego antes de lanzarlo, y ese archivo es `dinput8.dll`: precisamente la biblioteca de Windows que el juego usa para leer volantes y pedales. El nuestro pasa todas las llamadas directamente a la copia propia de Windows, así que la entrada pasa intacta, pero una copia vieja o dañada de ese archivo es un volante muerto.

Tres hechos hacen obvia la solución:

- La app retira ese archivo cuando la cierras, Alt+F4 incluido, y limpia un resto en su siguiente arranque si la mataron en vez de cerrarla. Windows no borra un archivo que el juego tenga abierto, así que si AMS2 sigue en marcha la app espera a que salga; si el juego dura más que esa espera, lo hace el siguiente arranque de la app.
- Pulsar **Jugar** escribe una copia nueva cada vez. Una actualización de AMS2 que lo borre no pone nada en riesgo: el siguiente **Jugar** lo devuelve.
- Lanzar AMS2 directamente desde Steam, con la app cerrada y ese archivo fuera, es tu juego sin modificar. Esa es la prueba para saber si el mod tiene algo que ver.

Así que: cierra AMS2, abre y cierra la app una vez, arranca AMS2 desde Steam y comprueba el volante. Si funciona, vuelve a lanzar por **Jugar**. Si el archivo sigue en la carpeta del juego con la app cerrada, bórralo a mano. Y si ya tenías un `dinput8.dll` propio de otro mod, el nuestro nunca lo sobrescribe: el tuyo se aparta con el mismo nombre y `.ztobak` al final, y se devuelve cuando el nuestro se va; pero mientras el nuestro está puesto, ese otro mod es el que no se carga. [Actualizar y desinstalar](ES-Updating-And-Uninstalling) enumera todo lo que el mod escribe en tu carpeta de juego y quién retira cada cosa.

**Tu volante no aparece en la lista de la app.** Eso es algo completamente distinto, y no es un fallo. **Ajustes** → **Mando / volante** enseña lo que la app puede ver, y un dispositivo se lee como ausente hasta que lo tocas: **Todavía no se ha detectado ningún dispositivo. Pulsa un botón de tu mando o volante con esta ventana delante: el navegador no revela un dispositivo hasta que lo haces.** Pulsa algo con la app en primer plano y aparece, con el botón o el eje que estés pulsando en vivo como **Botón** o **Eje** y un número. Las asignaciones se guardan por dispositivo, así que un equipo con volante, mando y botonera tiene tres juegos separados y **Restaurar valores por defecto** deshace solo el que estés mirando. La cruceta de un volante llega como un eje y se acepta como tal. Ver [Navegar sin ratón](ES-Navigating-Without-A-Mouse).

**Una regla más de entrada, para la propia configuración.** Mientras está en pantalla **Preparando tu carrera…**, el juego no distingue tus clics de los del mod, y un toque al volante cae en el mismo menú. Eso es lo que pide **No toques el ratón, el teclado ni el volante hasta que veas TODO LISTO en pantalla.**

## Si algo parece mal

- **«Dice que AMS2 no ha arrancado a tiempo, y eso que tenía el antivirus apagado y todo»** - el antivirus produce el panel **No se ha podido iniciar el puente con AMS2.**, nunca un tiempo agotado. Un tiempo agotado es Steam yendo lento, un selector de arranque esperando respuesta o un lanzamiento cancelado. Deja la app abierta; se vincula sola cuando el juego conteste por fin.
- **«Se queda en Conectando… para siempre»** - comprueba que AMS2 esté de verdad en su menú principal y no detrás del selector de arranque de Steam, y que solo haya una copia del juego abierta. Con dos copias no se vincula ninguna.
- **«Mi antivirus lo llama virus. ¿Es seguro y qué excluyo?»** - comprueba antes el SHA-256 del instalador contra la lista de la release, y después reporta la detección a tu proveedor. Si aun así quieres una excepción, son tres carpetas: la de instalación, `%LOCALAPPDATA%\ZeroToApex` y tu carpeta de Automobilista 2.
- **«El juego se quedó congelado en el menú principal varios minutos al dar a Carrera»** - la búsqueda de memoria que había detrás de **Preparando tu carrera…**. Ya no existe. En una versión anterior, activa **Poca RAM (experimental)** y vuelve a lanzar.
- **«Me he quedado atascado en la pantalla de apartar las manos»** - ese aviso nunca bloquea: cuenta atrás y lanza la carrera él mismo, y **Continuar** se lo salta. Lo atascado es el lanzamiento que hay detrás. Comprueba que AMS2 esté en marcha y lee el registro de soporte.
- **«La píldora dice REVISA LA CONFIGURACIÓN»** - lee la segunda línea, que nombra los grupos que no entraron. Un preajuste activo en el juego, un cambio manual que hiciste en sus menús, o una ventana de escritorio escondida en VR son las tres causas habituales.
- **«No hubo ni cortina ni píldora»** - algo está envolviendo el renderizador del juego. El registro de soporte lo nombra, y para NVIDIA Smooth Motion nombra también el interruptor.
- **«Gané y no se registró nada»** - Shared Memory. La píldora anterior a la salida habría puesto **SHARED MEMORY DESACTIVADA**. Actívala en AMS2 y reinicia el juego.
- **«La app sigue esperando y yo terminé hace siglos»** - cruzar la meta no es salir de la sesión. Sal al menú principal de AMS2 y la app viene al frente con tu resultado.
- **«Volví a boxes y me escribió un DNF»** - retirarse al garaje es un abandono. Usa **Simulate to end** cuando quieras terminar antes de tiempo.
- **«Mi campeonato marca P0»** - todavía no has liquidado ninguna ronda de esa serie. No es una temporada perdida.
- **«El REP de la esquina tiene cuatro cifras y mi reputación no»** - esa esquina es tu Rating. La etiqueta está mal y se corregirá.
- **«No paro de ganar sin conducir»** - **Simulación de carrera (debug)** está encendida. Apágala en la pantalla **Jugar** o en **Ajustes**.
- **«La IA se comporta raro y no reconozco los nombres»** - reinicia AMS2 desde la app primero, porque las parrillas solo se leen al lanzar. Si sigue, la parrilla se descartó y el registro de soporte dice por qué.
- **«Una ronda de campeonato no se abre»** - busca **Por invitación**, **Requiere superlicencia**, **Requiere DLC** o **Una carrera al día** en ella.
- **«La app se cierra sola sin ningún error»** - ejecuta la versión actual una vez, deja que se cierre y envía `app_panic.log` de la carpeta de registros con tu reporte.
- **«Mi volante murió en el juego después de una actualización»** - cierra AMS2, abre y cierra la app una vez para que retire el archivo que deja en la carpeta del juego, y prueba el juego directamente desde Steam.
- **«Mi volante no sale en Ajustes»** - pulsa un botón con la ventana de la app delante. No aparece nada hasta que lo hagas.
- **«Ahora quiero correr en línea»** - cierra la app y reinicia el juego antes. Los consejos de carga dicen lo mismo.

## Ver también

- [Reportar un fallo](ES-Reporting-A-Bug)
- [Enlazar con AMS2](ES-Linking-With-AMS2)
- [Requisitos y compatibilidad](ES-Requirements-And-Compatibility)
- [Ajustes necesarios en AMS2](ES-Required-AMS2-Settings)
- [Instalación](ES-Installing)
- [Actualizar y desinstalar](ES-Updating-And-Uninstalling)
- [Leer tus resultados](ES-Reading-Your-Results)
- [Rivales y parrillas](ES-Rivals-And-Grids)
- [Clima y formato de carrera](ES-Weather-And-Race-Format)
- [La carrera de calibración](ES-The-Calibration-Race)
- [Dinero](ES-Money)
- [Eventos especiales](ES-Special-Events)
- [Skins](ES-Skins)
- [Recuerdos](ES-Memories)
- [Navegar sin ratón](ES-Navigating-Without-A-Mouse)
- [Problemas en VR](ES-VR-Troubleshooting)
- [Limitaciones conocidas](ES-Known-Limitations)
- [Glosario](ES-Glossary)

---

[English](Troubleshooting) · **Español** · [Português](PT-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Русский](RU-Troubleshooting) · [한국어](KO-Troubleshooting)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

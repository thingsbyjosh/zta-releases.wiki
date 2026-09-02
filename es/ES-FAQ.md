# Preguntas frecuentes

Respuestas cortas a lo que más se pregunta, cada una apuntando a la página que lo cuenta en condiciones.

## El REP de la esquina es tu Rating

Debajo de tu nombre, en la esquina superior derecha de todas las pantallas, la app imprime **REP** y un número de cuatro cifras. Ese número es tu Rating: tu nivel deportivo, con el que te mide un equipo. No son tus puntos de reputación. La etiqueta está en el sitio equivocado. Se corregirá y, hasta entonces, esa esquina hay que leerla como tu Rating.

Tus puntos de reputación son otro número. Empiezan en 0, se quedan en dos o tres cifras durante mucho tiempo y viven en **Paddock** → **OPORTUNIDADES**, bajo el epígrafe **REPUTACIÓN**. Después de una carrera, **Resultados** te pone los dos delante a la vez, como una tarjeta **ELO** y una tarjeta **REP**, cada una con su antes, su después y su variación. Esa pareja es la prueba más rápida de que son dos cosas.

Saber cuál es cuál decide cómo lees un requisito. Una oferta que muestra **REPUTACIÓN NECESARIA** con un número de cuatro cifras está pidiendo Rating, así que compáralo con la esquina. Un asiento bloqueado con **Requiere reputación de Título (REP 400)** está pidiendo puntos de reputación, así que compáralo con el panel de **REPUTACIÓN**. Una oferta que pide 1400 mientras el panel dice que tienes 85 no está rota: son dos escalas distintas.

Ninguno de los dos números abre categorías. Eso lo hace tu nivel de carrera profesional, y lo único que lo sube es la XP. [Glosario](ES-Glossary) separa los cuatro y dice qué mueve cada uno.

## Antes de instalar

Necesitas Windows 10 u 11 de 64 bits, y Automobilista 2 comprado en Steam y arrancado al menos una vez para que el juego haya escrito su carpeta de usuario. Linux, Proton y la Steam Deck no están soportados y no se prueban. [Requisitos y compatibilidad](ES-Requirements-And-Compatibility) explica por qué esa respuesta es más firme que un «es solo una app de Windows».

No necesitas todos los DLC. En **Árbol**, 27 de las 102 tarjetas llevan la etiqueta morada **DLC** y las otras 75 categorías corren con contenido que el juego ya te dio. Un circuito que falte no cancela una ronda, la mueve, y la tarjeta de **Carreras** lo dice con **⇄ sustituido**; una categoría sin ningún coche que puedas usar se bloquea, con **Requiere DLC** y el nombre del pack. [DLC y contenido que falta](ES-DLC-And-Missing-Content)

Las configuraciones de tres pantallas están soportadas. Lo que frena a un equipo de tres pantallas es casi siempre el modo de pantalla que hay detrás, porque esos montajes suelen quedarse en pantalla completa y el paso **Requisito de pantalla** del asistente de primer arranque no se pone en verde hasta que lee ventana sin bordes. **Arreglarlo por mí** lo configura con el juego cerrado.

Los antivirus reaccionan a veces a la app, porque darte un modo carrera significa acoplar una capa al juego mientras corre. La descarga está firmada y cada release publica una lista de hashes SHA-256, así que puedes comprobar el archivo que tienes antes de ejecutarlo. Si decides hacer una excepción, dos carpetas cubren todo lo que es de la app: la carpeta donde instalaste y `%LOCALAPPDATA%\ZeroToApex`. [Instalación](ES-Installing) tiene el orden completo, empezando por la cuarentena. El antivirus tiene su propia pantalla, **No se ha podido iniciar el puente con AMS2.**, así que nunca es la causa de que un lanzamiento agote el tiempo.

Todo lo que hace la carrera profesional es de un jugador. Tu carrera se escribe en el propio Custom Race de Automobilista 2 y el resultado se lee de ahí, así que nada de esto toca las salas en línea, y no hay cooperativo ni carrera compartida en los planes. [Limitaciones conocidas](ES-Known-Limitations)

## El juego lo tiene que lanzar la app

Pulsa **Jugar**. La app pone su archivo puente en tu carpeta de Automobilista 2, arranca el juego a través de Steam y se queda conversando con él. Lanzar AMS2 tú, desde Steam o desde un acceso directo, te da AMS2 a secas: Windows solo lee ese archivo cuando el juego arranca, así que a un juego ya en marcha no se le puede uno unir después. No hay ningún ajuste que cambie esto, y el botón te ofrece **Reiniciar AMS2** en su lugar. [Enlazar con AMS2](ES-Linking-With-AMS2)

Dos ajustes dentro del juego tienen que estar bien. **Shared Memory** tiene que estar en **Project CARS 2** en las opciones de sistema del juego, con un reinicio después: sin eso, el mod nunca ve empezar ni terminar tu carrera, así que no se puntúa nada. Y AMS2 tiene que correr en ventana sin bordes, porque la app tapa la ventana del juego mientras gestionas tu carrera profesional y te devuelve la pantalla cuando conduces. El asistente de primer arranque comprueba las dos cosas. [Ajustes necesarios en AMS2](ES-Required-AMS2-Settings)

**AMS2 no ha arrancado a tiempo.** no es el final del intento. La app espera unos dos minutos, y las causas habituales están del lado de Steam: una actualización, una construcción de shaders tras un parche del juego, un disco frío, o el propio selector de arranque de Steam abierto esperando una respuesta que nadie le dio. Deja la app abierta: se vincula sola cuando el juego conteste por fin.

**Conectando…** durante un rato no significa nada por sí solo, porque AMS2 tarda muchísimo más que unos segundos en llegar a su menú principal, y todavía más en VR. Trátalo como un problema real solo cuando el juego lleve un rato parado en su menú principal. La causa que conviene conocer es que solo una copia del juego puede tener el enlace: con dos AMS2 abiertos no conecta ninguno. [Resolución de problemas](ES-Troubleshooting)

## Preparar la carrera

Mientras el mod escribe tu carrera, no toques el ratón, el teclado ni el volante hasta que la cortina se levante. Un clic tuyo cae en el mismo menú y lo deshace. Y luego lee la píldora, no le eches un vistazo.

| Píldora | Qué hacer |
|---|---|
| **TODO LISTO** | Empieza. Varios valores no aparecen en la pantalla de Custom Race hasta que la carrera carga, así que no «corrijas» nada. |
| **REVISA LA CONFIGURACIÓN** | Parte no entró, y la línea de debajo nombra los grupos. **COCHE** o **CIRCUITO** ahí significa que la carrera no es la que dice tu calendario. Sal y vuelve a lanzar. |
| **SHARED MEMORY DESACTIVADA** | Esta carrera no se puntuará en absoluto. Arregla el ajuste en AMS2 y reinicia el juego antes de conducir. |

Tres cosas hacen que una configuración entre a medias: un preajuste activo en el juego, que filtra la lista de circuitos y escribe sus propias reglas en la misma pantalla en la que escribe el mod; un coche o un circuito que cambiaste a mano en los menús del juego entre lanzamientos; y, en VR, una ventana de escritorio minimizada o escondida mientras el mod la maneja. En un fin de semana multiclase es normal que **RIVALES** se lea distinto: el juego toma el control de cómo se reparten los coches entre las clases.

El número que importa para saber cuánto vas a estar en pista es el grande de **DURACIÓN DE CARRERA**, no la cabecera de la ronda: una ronda de seis horas al 25 % sigue siendo una hora y media. Acortar una carrera de calendario no te cuesta nada, porque el premio es el premio de la ronda corras la distancia que corras. Los eventos especiales son la excepción y lo dicen debajo de los botones. Si el selector está en gris, busca el candado dorado de la cabecera: **EVALUACIÓN: TODO FIJO**, **PRUEBA: COCHE DEL EQUIPO** y una suplencia aceptada fijan la duración, mientras que **FIJADO POR CONTRATO** y **LIBREA DE CAMPEONATO** no. [Clima y formato de carrera](ES-Weather-And-Race-Format) · [La pantalla de precarrera](ES-Pre-Race)

## Resultados que no llegan y resultados que se leen mal

Cruzar la meta y salir de la carrera son dos pasos distintos, y la app espera al segundo. Lee el título de la pantalla de espera: **Carrera lanzada** significa que la carrera todavía no está puntuada; **Carrera puntuada** significa que tu resultado existe y lo que se espera es que salgas de la sesión y vuelvas al menú principal del juego.

Una carrera que no ha contado en absoluto es casi siempre **Shared Memory**. Antes de la salida, la píldora del juego habría puesto **SHARED MEMORY DESACTIVADA**. La otra causa es una carrera que no es la que preparó la app: cambia el circuito o la clase en los menús del propio juego después de que el mod escribiera tu carrera y el resultado se tira. Eso vale también para la carrera de calibración, y por eso puede seguir pidiéndose después de haberla conducido.

Volver al garaje es un abandono, así que te llevas un **DNF** en vez del puesto en el que ibas. Si has terminado antes de tiempo, usa el **Simulate to end** del propio juego antes de salir de la sesión. Las penalizaciones no se leen en absoluto: el mod vigila los toques, las vueltas invalidadas, las banderas negras y los daños, así que una sanción por exceso de velocidad en el pit lane solo te llega a través del puesto en el que acabas, y una penalización de tiempo que el juego añade tras la bandera llega demasiado tarde para verse. [Leer tus resultados](ES-Reading-Your-Results) · [Limitaciones conocidas](ES-Known-Limitations)

**P0** y cero puntos en un campeonato al que te has apuntado no es una temporada borrada. **MIS CAMPEONATOS** imprime tu puesto en la tabla de la serie, y no estás en esa tabla hasta que se liquida una de sus rondas. En **Tiempos**, un guion en **GAP** significa «aquí no hay una diferencia fiable» y nunca «doblado», y el registro guarda tus últimas 80 carreras. [Campeonatos](ES-Championships) · [Tiempos de carrera](ES-Times)

## Dinero

Empiezas con 20.000 créditos. Estar sin blanca no acaba con una carrera profesional: el saldo no puede bajar de cero, el botón de lanzar se convierte en **Faltan · Cr N** y sencillamente no hace nada, y la prima del seguro de temporada se salta en vez de cobrarse, y se cobra más tarde, cuando puedas cubrirla.

No puedes vender un coche. **Garaje** marca todo lo que tienes como **◆ De colección** y no hay acción de venta en ninguna parte. Las cartas de patrocinador son lo único que puedes volver a convertir en créditos, al 40 % de lo que pusiste en ellas; y entregar una a un equipo durante una negociación la destruye a cambio de nada, así que si lo que necesitas es dinero, vende en vez de regalar.

La tienda de patrocinadores no es una pestaña. Es un paso posterior a **Resultados**, y solo se abre cuando terminas entre los tres primeros de tu clase. Una que dejaste atrás te espera: **Sponsors** lleva **Tienda pendiente de tu última carrera — Abrir** hasta que la uses. [La tienda de sponsors](ES-Card-Shop) · [Cartas de sponsor](ES-Sponsor-Cards)

Hay dos facturas que se confunden. La **Franquicia** de **Resultados** es lo que te toca pagar de las reparaciones de ese fin de semana, y crece con la dureza de los golpes. La **Prima del seguro** de **Fin de temporada** es la anual, y se factura una vez por cada contrato que tengas cuando cambia el año, incluido un asiento que firmaste en la ventana de fichajes y que aún no ha corrido ninguna ronda: por eso los daños pueden parecer cobrados en un coche que nunca condujiste.

Una serie que parece no pagar nada suele tener un problema de coche más que de bolsa. Las categorías de época y los prototipos de arriba corren con bolsas escasas a propósito: alquilar ahí puede costar más de lo que paga ganar, y esa misma serie se vuelve rentable con un coche tuyo. Merece la pena hacer esa misma cuenta antes de un evento especial, donde la bolsa encoge en proporción a la duración de carrera que elijas y el alquiler no. [Dinero](ES-Money) · [Eventos especiales](ES-Special-Events)

## Contratos, ofertas y calendario

No hay pestaña de Mercado. Las ofertas están en **Paddock** → **OPORTUNIDADES**, y todos los botones de «ve a ver las ofertas» de la app llevan ahí.

Hay dos botones que dicen solicitar y hacen cosas opuestas. **Solicitar** en un asiento de **EL PADDOCK** te mete en la puja por él: no cuesta nada, no firma nada y se resuelve en diciembre, y por eso puedes solicitar un asiento cuyo requisito no cumples. **SOLICITAR** dentro de una oferta firma el contrato en el acto, y es el mismo botón que pone **ACEPTAR CONTRATO** cuando el equipo vino a ti. Un rechazo siempre se nombra en pantalla: **La ventana de fichajes está cerrada**, **No puedes cubrir la entrada de este asiento**, **Necesitas antes la superlicencia de este campeonato** y los demás. [Ofertas](ES-Offers) · [Negociar](ES-Negotiating)

Los equipos solo firman entre el 1 de septiembre y la semana de decisión del 15 de diciembre, y dentro de esa ventana contratan para la temporada siguiente. Firma en octubre y terminarás el año en curso en el asiento que ya tienes. Tu primer año de carrera profesional es la excepción: empieza en pretemporada con la ventana ya abierta, y su semana de decisión cae el 15 de febrero. Fuera de la ventana, **OPORTUNIDADES** está vacía a propósito y lo dice.

El reloj solo avanza cuando lo avanzas tú, y nunca va hacia atrás. Correr una ronda lleva la fecha a esa ronda; todo lo demás pasa por un salto que nombra lo que te vas a perder antes de mover nada. Una ronda perdida en la que estabas inscrito es un DNF en la clasificación y, bajo contrato, cuesta Rating y cuenta en tu contra al final del año.

Rescindir un contrato termina el acuerdo, no la inscripción. Esas rondas siguen en tu calendario hasta que cambie el año, y saltárselas sigue escribiendo un DNF. Cada contrato tiene su propio botón **Rescindir contrato** en **MIS CONTRATOS**; no hay un solo botón que los termine todos. Dos rondas el mismo día en circuitos distintos chocan, y una de ellas se convierte en DNF conduzcas la que conduzcas: el diálogo **Conflicto de calendario** lo dice antes de que lances. Bajo cualquier contrato firmado, el coche y la librea son del equipo, marcados como **FIJADO POR CONTRATO** en la pantalla previa a la carrera. [Contratos](ES-Contracts) · [El mercado de pilotos](ES-The-Driver-Market) · [El reloj y el calendario](ES-The-Clock-And-The-Calendar)

## La IA y el pelotón que te rodea

El **Ritmo de carrera** —la elección **Fácil** / **Normal** / **Difícil** que haces al crear la carrera profesional— escala en un cuarto, arriba o abajo, el dinero, la REP y la XP que ganas. No toca a la IA. Queda fijado de por vida para esa carrera, y **Ajustes** lo muestra en solo lectura.

El nivel de la IA es un bloque aparte en **Ajustes**, en la escala de 70 a 120 del propio AMS2. **Media** nunca baja de 80 porque 80 es el suelo de su banda; **Fácil** es el preajuste que corre por debajo, y **Adaptativa** y **Fija** llegan las dos a 70. En un preajuste el número sale del nivel de la serie en la que entras, así que una serie de nivel bajo se mantiene suave por muy alta que esté la banda: **Fija** es el modo que corre exactamente el número que escribas, en todas partes. El cambio de año no sube nada de esto.

En **Adaptativa**, el número grande de la tarjeta es tu nivel —la media de tus categorías más tu **Ajuste manual**—, mientras que una carrera corre con el número propio de esa categoría, y por eso la app y el juego pueden discrepar. Pasa el ratón sobre el número y lee **POR CATEGORÍA**.

La **Agresividad** en **Baja** no desarma al pelotón. Rebaja lo fuerte que ataca y defiende todo el mundo; el rival escrito como agresivo sigue siendo el coche más agresivo de la pista, y por encima de **Media** el juego aplana a todos los pilotos en el mismo valor. Hay una carrera que ignora el ajuste por completo: un **Test de superlicencia** corre siempre al máximo. [Dificultad e IA adaptativa](ES-Difficulty-And-Adaptive-AI)

Los pilotos que hay en pista son los que el juego leyó al arrancar. Cuando un fichaje o una retirada los deja anticuados, la app lo dice con **Las parrillas en pista están desactualizadas** y un botón **Reiniciar AMS2 ahora**. Si directamente no reconoces los nombres, la parrilla se descartó en vez de quedarse vieja, y la causa habitual es un pack de libreas que renombró las pinturas a las que apunta la parrilla. Tus propios archivos de Custom AI Drivers nunca se destruyen: la primera vez que el mod toca una clase aparta tu archivo y lo guarda, y **Restaurar originales** te los devuelve todos. Esa restauración dura hasta el siguiente lanzamiento, porque **Jugar** vuelve a escribir las parrillas. [Rivales y parrillas](ES-Rivals-And-Grids)

## Contenido, skins y eventos

Un coche que desaparece del **Garaje** la primera vez que conectas no se ha borrado. Antes de que AMS2 haya corrido una vez junto a la app, no se filtra nada; la primera lectura de tu instalación retira lo que no puedes usar. **Ajustes** → **Contenido y DLC** → **Gestionar** nombra el pack y cuál de las tres razones se aplica: **No detectado**, **No está en tu cuenta de Steam**, o una fila que pusiste tú en **Desactivado**. [Garaje](ES-Garage) · [DLC y contenido que falta](ES-DLC-And-Missing-Content)

Un pack de skins que no llega a poner **INSTALADO** se está juzgando por las pinturas que encuentra en tu juego, no por el archivo que soltaste. Reinicia AMS2 primero, porque el juego solo lee libreas al arrancar. Tener 7-Zip instalado solo importa para descomprimir el archivo, y la app lo dice sin rodeos cuando falta. [Skins](ES-Skins) · [Libreas y packs de skins](ES-Skins-And-Liveries)

Los eventos especiales corren con el reloj del mundo real, no con la fecha de tu carrera profesional, así que avanzar el reloj ni abre ni cierra ninguno. Solo se puede pulsar una tarjeta **EN DIRECTO**; **NECESITA {PRODUCTO}** significa que el evento corre con contenido que no tienes y se abre solo en cuanto lo tengas; un velo rayado de **CONTENIDO PARA MECENAS** te manda a Patreon en lugar de a la carrera. Los créditos son lo único que se anuncia por adelantado: la bolsa de REP aparece en **Resultados**, y la XP es pequeña a propósito, porque un evento se puntúa como una carrera de iniciación. [Eventos especiales](ES-Special-Events)

## Con el casco puesto

Hay dos interruptores que se confunden. **Modo de lanzamiento del juego** es el que arranca el juego en VR —**Plano** o **VR**, con la elección de runtime al lado como **SteamVR**, **Oculus VR** o **Elegir en Steam**—. **Panel VR** es otra cosa: el panel flotante que enseña la app dentro del casco. Apagar el panel no te impide jugar en VR, y encenderlo no es lo que hace que la VR funcione.

El panel arranca cuando pulsas **Jugar**, no cuando abres la app, así que el orden que funciona es pulsar **Jugar** y ponerte el casco mientras carga el juego. Se despliega en los menús y se retira mientras conduces, y nada lo trae de vuelta mientras estás en pista. **Elegir en Steam** es la vía que necesita la compensación de plataformas de movimiento, y no arma nada dentro del casco, porque la app no puede saber qué opción pulsaste en el selector del propio Steam. [Jugar en VR](ES-Playing-In-VR) · [Navegar sin ratón](ES-Navigating-Without-A-Mouse) · [Problemas en VR](ES-VR-Troubleshooting)

## Tu partida, las actualizaciones y pedir ayuda

Tu carrera profesional vive en `%LOCALAPPDATA%\ZeroToApex`, no dentro de tu partida de AMS2, y las actualizaciones no la tocan nunca. Puedes tener tres carreras a la vez, una por ranura, cada una con su dinero, sus contratos y su dificultad por categoría. Para hacer copia de una, cierra el juego y saca su carpeta de la carpeta de partidas. [Dónde vive tu partida](ES-Where-Your-Save-Lives)

La app comprueba si hay una versión nueva cada vez que se abre. **Más tarde** esconde ese panel hasta la próxima vez que abras la app, no es un no definitivo, e **Instalar ahora** descarga, instala y reinicia la app por ti. Reinicia AMS2 después también, para que el juego vuelva a leer las parrillas. [Versiones y actualizaciones](ES-Versions-And-Updates)

Desinstalar deja tus carreras profesionales en paz salvo que marques **Borrar los datos de la aplicación** en la página de confirmación del desinstalador. Devuelve tus archivos de IA originales y quita el archivo por el que se carga; lo que a propósito no toca es la carpeta de libreas del juego, porque esas pinturas son contenido del juego y ahí viven también los packs de otra gente. [Actualizar y desinstalar](ES-Updating-And-Uninstalling)

La app está en inglés y en español, y se cambia con el botón **EN**/**ES** de la barra superior. [Ayudar con tu idioma](ES-Helping-With-Your-Language) cuenta cómo añadir otro idioma.

Cuando reportes algo, los archivos que hay que adjuntar son los que están detrás de **Ajustes** → **Soporte** → **Ver registro**, y la versión que hay que citar está en **Ajustes** → **Actualizaciones**, como **Versión actual:**. Cada intento de lanzamiento, cada cobro, cada cambio de dificultad y cada enlace caído se escriben en esa carpeta. [Reportar un fallo](ES-Reporting-A-Bug)

## Si algo parece mal

- **«Gano todas las carreras sin conducir y los resultados parecen falsos»** - **Simulación de carrera (debug)** está encendida. Busca el distintivo ámbar **SIM** en la barra superior; el interruptor está en **Ajustes** → **Preferencias de la app**, con una copia en la pantalla **Jugar**.
- **«Han desaparecido mis pestañas»** - se esconden mientras hay una carrera lanzada. **Atrás** te devuelve a **Inicio**, y vuelven cuando llega el resultado.
- **«Me he quedado atascado en la pantalla de apartar las manos»** - nunca bloquea: cuenta atrás y lanza la carrera ella misma, y **Continuar** se la salta. Lo que esté atascado está detrás, en el juego.
- **«Me han puesto un DNF en una carrera en la que nunca entré»** - estabas inscrito. Un contrato te inscribe en la temporada entera al firmar, y la inscripción sobrevive al contrato.
- **«Dos carreras con días de diferencia y la app dice que chocan»** - una ronda ocupa su fin de semana, no solo su fecha, y cuanto más grande es la categoría, más fin de semana se lleva.
- **«Firmé dos asientos en la misma ventana y chocan todo el año»** - el distintivo de conflicto de una oferta solo compara con las temporadas en las que ya estás inscrito, y un acuerdo firmado en la ventana no queda inscrito hasta que cambia el año. Fíjate en los avisos de **Carreras** y **Campeonatos**.
- **«Ya no puedo elegir mi librea»** - un contrato fija el coche y la pintura. La cabecera previa a la carrera pone **FIJADO POR CONTRATO**.
- **«La clasificación me cuenta dos veces»** - las tablas se archivan bajo el nombre que reporta el juego, no el de tu ficha de piloto, así que un cambio de nombre las parte hasta que el siguiente fin de semana las vuelve a unir.
- **«Tengo la superlicencia y las rondas siguen bloqueadas»** - ese campeonato es además una parrilla cerrada. La licencia abre sus ofertas; el asiento sigue viniendo de un contrato. [Superlicencias](ES-Superlicenses)
- **«Una ronda del calendario rechaza el clic»** - busca **Por invitación**, **Requiere superlicencia**, **Requiere DLC** o **Una carrera al día** en la tarjeta.
- **«P4 está archivada por debajo de P3»** - correcto. Las clases de prototipos cuentan hacia abajo, así que P4 es la de entrada. Lee el nivel en la columna de **Árbol**.
- **«Todos los coches de la app son iguales»** - las fotos de los coches se construyen con tu propia copia del juego y te saltaste ese paso. **Ajustes** → **Recursos del juego** → **Regenerar**.
- **«Hay safety car en todas las carreras»** - **Safety car / Full Course Yellow** viene en **Activado** y fuerza la regla en todo el calendario. **Desactivado** la quita.
- **«Mis neumáticos no se desgastan nunca»** - **Desgaste de neumáticos** está en **Desactivado**, así que lo que corre es tu propio ajuste de Automobilista 2. Con él en **Activado**, una carrera a distancia completa corre con desgaste auténtico.
- **«Dentro del juego no aparece nada: ni cortina ni píldora»** - algo está envolviendo el renderizador del juego, y NVIDIA Smooth Motion es el caso conocido. El registro de soporte lo nombra.
- **«La app me está tapando la ventana del juego»** - eso es el modo de gestión, y es la razón de que AMS2 tenga que correr en ventana sin bordes. Se aparta sola cuando se lanza una carrera.
- **«La app se cierra sola sin ningún cuadro de error»** - ejecuta la versión actual una vez, deja que se cierre y envía el registro de caída de la carpeta de registros con tu reporte.

## Ver también

- [Glosario](ES-Glossary)
- [Resolución de problemas](ES-Troubleshooting)
- [Limitaciones conocidas](ES-Known-Limitations)
- [Tu primera carrera, de principio a fin](ES-Your-First-Race-Start-To-Finish)
- [Ajustes necesarios en AMS2](ES-Required-AMS2-Settings)
- [Enlazar con AMS2](ES-Linking-With-AMS2)
- [Leer tus resultados](ES-Reading-Your-Results)
- [Dinero](ES-Money)
- [Contratos](ES-Contracts)
- [Dificultad e IA adaptativa](ES-Difficulty-And-Adaptive-AI)
- [Dónde vive tu partida](ES-Where-Your-Save-Lives)
- [Reportar un fallo](ES-Reporting-A-Bug)

---

[English](FAQ) · **Español** · [Português](PT-FAQ) · [Italiano](IT-FAQ) · [Deutsch](DE-FAQ) · [Français](FR-FAQ) · [Русский](RU-FAQ) · [한국어](KO-FAQ)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

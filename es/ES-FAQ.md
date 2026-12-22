# Preguntas frecuentes

Respuestas cortas a lo que más se pregunta, cada una apuntando a la página que lo cuenta en condiciones.

## Rating y REP son dos números

Debajo de tu nombre, en la esquina superior derecha de todas las pantallas, la app imprime **RATING** y un número de cuatro cifras. Ese es tu nivel deportivo, con el que te mide un equipo.

Tus puntos de reputación son otro número. Empiezan en 0, se quedan en dos o tres cifras durante mucho tiempo y aparecen en **Resultados** como la tarjeta **REP**, junto a la tarjeta **ELO**, cada una con su antes, su después y su cambio.

Saber cuál es cuál decide cómo lees un requisito. Un requisito de cuatro cifras pide Rating. Un asiento bloqueado con **Requiere reputación de Título (REP 400)** pide puntos de reputación.

Ninguno de los dos números abre categorías. Eso lo hace tu nivel de carrera profesional: lo sube la XP, y cada nivel pide además una licencia de piloto. [Glosario](ES-Glossary) los separa y dice qué mueve cada uno.

## ¿Qué necesita la versión 0.8.3?

Automobilista 2 **1.7.0** (builds 1.7.0.24 y 1.7.0.25). En builds anteriores la app responde **Versión de AMS2 no soportada**. Si sigues en la rama `previousbuild` de Steam, quédate en Zero to Apex 0.8.2. Haz una copia de `%LocalAppData%\ZeroToApex\saves` antes de instalar, no vuelvas a abrir con la 0.8.2 una carrera actualizada y después ve a **Ajustes** → **Assets del juego** → **Regenerar**. [Versiones y actualizaciones](ES-Versions-And-Updates)

## Licencias de piloto

Desde la 0.8.3 consigues licencias corriendo, desde la licencia Nacional hasta las superlicencias, y los pilotos de la IA también las necesitan. **Perfil** → **Licencias de piloto** muestra lo que tienes, lo que viene después y lo que está a punto de caducar. Un equipo que no puede ficharte dice qué licencia te falta. Las carreras que ya tienes reciben las licencias que sus resultados hayan ganado. Los campeonatos de fórmula anteriores a 2015 no piden ninguna: compra el coche y paga la carrera. [Glosario](ES-Glossary) tiene los requisitos.

## Niveles de Patreon

Los mecenas de niveles superiores se reconocen desde la 0.8.3. Cierra la sesión de Patreon en la app (**Desconectar**) y vuelve a conectarte para actualizar tu nivel.

## Antes de instalar

Necesitas Windows 10 u 11 de 64 bits, y Automobilista 2 comprado en Steam y arrancado al menos una vez para que el juego haya escrito su carpeta de usuario. Linux, Proton y la Steam Deck no están soportados y no se prueban. [Requisitos y compatibilidad](ES-Requirements-And-Compatibility) explica por qué esa respuesta es más firme que un «es solo una app de Windows».

No necesitas todos los DLC. En **Árbol**, las categorías que necesitan contenido de pago llevan una etiqueta morada **DLC**; las demás corren con contenido que el juego ya te dio. Un circuito que falte no cancela una ronda, la mueve, y la tarjeta de **Carreras** lo dice con **⇄ sustituido**; una categoría sin ningún coche que puedas usar se bloquea, con **Requiere DLC** y el nombre del pack. [DLC y contenido que falta](ES-DLC-And-Missing-Content)

Las configuraciones de tres pantallas están soportadas. Lo que frena a un equipo de tres pantallas es casi siempre el modo de pantalla que hay detrás, porque esos montajes suelen quedarse en pantalla completa y el paso **Requisito de pantalla** del asistente de primer arranque no se pone en verde hasta que lee ventana sin bordes. **Corregirlo por mí** lo configura con el juego cerrado.

Los antivirus reaccionan a veces a la app, porque darte un modo carrera significa acoplar una capa al juego mientras corre. La descarga está firmada y cada release publica una lista de hashes SHA-256, así que puedes comprobar el archivo que tienes antes de ejecutarlo. Si decides hacer una excepción, tres carpetas cubren todo lo que toca la app: la carpeta donde instalaste, `%LOCALAPPDATA%\ZeroToApex` y la carpeta del juego Automobilista 2. [Instalación](ES-Installing) tiene el orden completo, empezando por la cuarentena. El antivirus tiene su propia pantalla, **No se pudo iniciar el puente de AMS2.**, así que nunca es la causa de que un lanzamiento agote el tiempo.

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

El número que importa para saber cuánto vas a estar en pista es el grande de **DURACIÓN DE CARRERA**, no la cabecera de la ronda: una ronda de seis horas al 25 % sigue siendo una hora y media. Acortar una carrera de calendario no te cuesta nada, porque el premio es el premio de la ronda corras la distancia que corras. Los eventos especiales son la excepción y lo dicen debajo de los botones. Si el selector está en gris, busca el candado dorado de la cabecera: **EVALUACIÓN: TODO FIJO**, **PRUEBA: COCHE DEL EQUIPO** y una suplencia aceptada fijan la duración, mientras que **FIJADO POR CONTRATO** y **Librea del campeonato** no. [Clima y formato de carrera](ES-Weather-And-Race-Format) · [La pantalla de precarrera](ES-Pre-Race)

## Resultados que no llegan y resultados que se leen mal

Cruzar la meta y salir de la carrera son dos pasos distintos, y la app espera al segundo. Lee el título de la pantalla de espera: **Carrera lanzada** significa que la carrera todavía no está puntuada; **Carrera registrada** significa que tu resultado existe y lo que se espera es que salgas de la sesión y vuelvas al menú principal del juego.

Una carrera que no ha contado en absoluto es casi siempre **Shared Memory**. Antes de la salida, la píldora del juego habría puesto **SHARED MEMORY DESACTIVADA**. La otra causa es una carrera que no es la que preparó la app: cambia el circuito o la clase en los menús del propio juego después de que el mod escribiera tu carrera y el resultado se tira. Eso vale también para la carrera de calibración, y por eso puede seguir pidiéndose después de haberla conducido.

Volver al garaje es un abandono, así que te llevas un **DNF** en vez del puesto en el que ibas. Si has terminado antes de tiempo, usa el **Simulate to end** del propio juego antes de salir de la sesión. Las penalizaciones no se leen en absoluto: el mod vigila los toques, las vueltas invalidadas, las banderas negras y los daños, así que una sanción por exceso de velocidad en el pit lane solo te llega a través del puesto en el que acabas, y una penalización de tiempo que el juego añade tras la bandera llega demasiado tarde para verse. [Leer tus resultados](ES-Reading-Your-Results) · [Limitaciones conocidas](ES-Known-Limitations)

**P0** y cero puntos en un campeonato al que te has apuntado no es una temporada borrada. **MIS CAMPEONATOS** imprime tu puesto en la tabla de la serie, y no estás en esa tabla hasta que se liquida una de sus rondas. En **Tiempos**, un guion en **GAP** significa «aquí no hay una diferencia fiable» y nunca «doblado», y el registro guarda tus últimas 80 carreras. [Campeonatos](ES-Championships) · [Tiempos de carrera](ES-Times)

## Dinero

Empiezas con 20.000 créditos. Estar sin blanca no acaba con una carrera profesional: el saldo no puede bajar de cero, el botón de lanzar se convierte en **Faltan · Cr N** y sencillamente no hace nada, y la prima del seguro de temporada se salta en vez de cobrarse, y se cobra más tarde, cuando puedas cubrirla.

Puedes vender los coches que tengas en propiedad desde **Garaje**. Un coche se vende por una parte de su precio que baja con la distancia que hayas corrido con él, y paga según lo que pagaste. No puedes vender un coche inscrito en una carrera sin resolver, el único coche que cubre un contrato activo ni un regalo. Los coches comprados antes de la 0.8.3 se siguen revendiendo a la antigua.

La tienda de patrocinio no es una pestaña. Es un paso posterior a **Resultados**, y solo se abre cuando terminas entre los tres primeros de tu clase. Una que dejaste atrás te espera: **Sponsors** lleva **Tienda pendiente de tu última carrera — Abrir** hasta que la uses. [La tienda de sponsors](ES-Card-Shop) · [Cartas de sponsor](ES-Sponsor-Cards)

Hay dos facturas que se confunden. La **Franquicia** de **Resultados** es lo que te toca pagar de las reparaciones de ese fin de semana, y crece con la dureza de los golpes. La **Prima del seguro** de **Fin de temporada** es la anual, y se factura por tus contratos cuando cambia el año.

Una serie que parece no pagar nada suele tener un problema de coche más que de bolsa. Las categorías de época y los prototipos de arriba corren con bolsas escasas a propósito: alquilar ahí puede costar más de lo que paga ganar, y esa misma serie se vuelve rentable con un coche tuyo. Merece la pena hacer esa misma cuenta antes de un evento especial. [Dinero](ES-Money) · [Eventos especiales](ES-Special-Events)

## Contratos, ofertas y calendario

No hay pestaña de Mercado ni mesa de negociación. Todo lo de los asientos vive en **Paddock**, en cuatro pestañas: **Ofertas** (lo que propone un equipo; firmas o rechazas), **Se busca piloto** (asientos libres a los que te postulas frente a otros candidatos), **Mis contratos** y **El paddock**.

Al postularte entras en una preselección y el equipo decide tras dos de tus carreras o tres semanas, lo que llegue antes. Si pide una prueba, ganarla te da el asiento. Una negativa dice el motivo, incluida una licencia que te falte.

Cada campeonato abre su propia ventana de fichajes cuando quedan tres rondas y la cierra dos semanas después de su ronda final. Tu primera temporada empieza con ofertas tras la carrera de calibración.

El reloj solo avanza cuando tú lo mueves, y nunca vuelve atrás. Inscribirte en una ronda que está a semanas vista avanza el tiempo día a día, tras una confirmación que te dice las rondas que perderás y las ofertas que caducan por el camino. **Avanzar el tiempo** tiene además **+1 día** y **+1 semana**.

Saltarte una ronda de una serie contratada cuenta como incomparecencia, hasta tres: el aviso muestra cuántas llevas, y en el límite el equipo rescinde el contrato, cobra la cláusula de rescisión y te quita reputación. Unirte a mitad de temporada cierra las rondas anteriores sin contarlas. Dos rondas el mismo día chocan. Con contrato, el coche y la librea son del equipo, y la pantalla previa los marca como **FIJADO POR CONTRATO**. [Contratos](ES-Contracts) · [El mercado de pilotos](ES-The-Driver-Market) · [El reloj y el calendario](ES-The-Clock-And-The-Calendar)

## La IA y el pelotón que te rodea

El **Ritmo de carrera** —la elección **Fácil** / **Normal** / **Difícil** que haces al crear la carrera profesional— escala en un cuarto, arriba o abajo, el dinero, la REP y la XP que ganas. No toca a la IA. Puedes cambiarlo después en **Ajustes**, y se aplica a partir de tu siguiente resultado.

El nivel de la IA es un bloque aparte en **Ajustes**, en la escala de 70 a 120 del propio AMS2. **Media** nunca baja de 80 porque 80 es el suelo de su banda; **Fácil** es el preajuste que corre por debajo, y **Adaptativa** y **Fija** llegan las dos a 70. En un preajuste el número sale del nivel de la serie en la que entras, así que una serie de nivel bajo se mantiene suave por muy alta que esté la banda: **Fija** es el modo que corre exactamente el número que escribas, en todas partes. El cambio de año no sube nada de esto.

En **Adaptativa**, el número grande de la tarjeta es tu nivel —la media de tus categorías más tu **Ajuste manual**—, mientras que una carrera corre con el número propio de esa categoría, y por eso la app y el juego pueden discrepar. Pasa el ratón sobre el número y lee **POR CATEGORÍA**.

La **Agresividad** en **Baja** no desarma al pelotón. Rebaja lo fuerte que ataca y defiende todo el mundo; el rival escrito como agresivo sigue siendo el coche más agresivo de la pista, y por encima de **Media** el juego aplana a todos los pilotos en el mismo valor. Hay una carrera que ignora el ajuste por completo: un **Test de superlicencia** corre siempre al máximo. [Dificultad e IA adaptativa](ES-Difficulty-And-Adaptive-AI)

Cuando cambian las parrillas de pilotos, la app las recarga en el juego en marcha, también después de abandonar una carrera antes de tiempo. Solo te pide reiniciar si eso falla, con **Las parrillas en pista están desactualizadas** y un botón **Reiniciar AMS2 ahora**. Si directamente no reconoces los nombres, la parrilla se descartó en vez de quedarse vieja, y la causa habitual es un pack de libreas que renombró las pinturas a las que apunta la parrilla. Tus propios archivos de Custom AI Drivers nunca se destruyen: la primera vez que el mod toca una clase aparta tu archivo y lo guarda, y **Restaurar originales** te los devuelve todos. Esa restauración dura hasta el siguiente lanzamiento, porque **Jugar** vuelve a escribir las parrillas. [Rivales y parrillas](ES-Rivals-And-Grids)

## Contenido, skins y eventos

Un coche que desaparece del **Garaje** la primera vez que conectas no se ha borrado. Antes de que AMS2 haya corrido una vez junto a la app, no se filtra nada; la primera lectura de tu instalación retira lo que no puedes usar. **Ajustes** → **Contenido y DLC** → **Gestionar** nombra el pack y cuál de las tres razones se aplica: **No detectado**, **No está en tu cuenta de Steam**, o una fila que pusiste tú en **Desactivado**. [Garaje](ES-Garage) · [DLC y contenido que falta](ES-DLC-And-Missing-Content)

Un pack de skins que no llega a poner **INSTALADO** se está juzgando por las pinturas que encuentra en tu juego, no por el archivo que soltaste. Reinicia AMS2 primero, porque el juego solo lee libreas al arrancar. Tener 7-Zip instalado solo importa para descomprimir el archivo, y la app lo dice sin rodeos cuando falta. [Skins](ES-Skins) · [Libreas y packs de skins](ES-Skins-And-Liveries)

Los eventos especiales corren con el reloj del mundo real, no con la fecha de tu carrera profesional, así que avanzar el reloj ni abre ni cierra ninguno. Solo se puede pulsar una tarjeta **EN DIRECTO**; **NECESITA {PRODUCTO}** significa que el evento corre con contenido que no tienes y se abre solo en cuanto lo tengas; un velo rayado de **CONTENIDO SUPPORTER** te manda a Patreon en lugar de a la carrera. Los créditos son lo único que se anuncia por adelantado: la bolsa de REP aparece en **Resultados**, y la XP es pequeña a propósito, porque un evento se puntúa como una carrera de iniciación. [Eventos especiales](ES-Special-Events)

## Con el casco puesto

Hay dos interruptores que se confunden. **Modo de lanzamiento del juego** es el que arranca el juego en VR —**Pantalla** o **VR**, con la elección de runtime al lado como **SteamVR**, **Oculus VR** o **Elegir en Steam**—. **Panel overlay en VR** es otra cosa: el panel flotante que enseña la app dentro del casco. Apagar el panel no te impide jugar en VR, y encenderlo no es lo que hace que la VR funcione.

El panel arranca cuando pulsas **Jugar**, no cuando abres la app, así que el orden que funciona es pulsar **Jugar** y ponerte el casco mientras carga el juego. Se despliega en los menús y se retira mientras conduces, y nada lo trae de vuelta mientras estás en pista. **Elegir en Steam** es la vía que necesita la compensación de plataformas de movimiento, y no arma nada dentro del casco, porque la app no puede saber qué opción pulsaste en el selector del propio Steam. [Jugar en VR](ES-Playing-In-VR) · [Navegar sin ratón](ES-Navigating-Without-A-Mouse) · [Problemas en VR](ES-VR-Troubleshooting)

## Tu partida, las actualizaciones y pedir ayuda

Tu carrera profesional vive en `%LOCALAPPDATA%\ZeroToApex`, no dentro de tu partida de AMS2, y las actualizaciones no la tocan nunca. Puedes tener tres carreras a la vez, una por ranura, cada una con su dinero, sus contratos y su dificultad por categoría. Para hacer copia de una, cierra el juego y saca su carpeta de la carpeta de partidas. [Dónde vive tu partida](ES-Where-Your-Save-Lives)

La app comprueba si hay una versión nueva cada vez que se abre. **Más tarde** esconde ese panel hasta la próxima vez que abras la app, no es un no definitivo, e **Instalar ahora** descarga, instala y reinicia la app por ti. Reinicia AMS2 después también, para que el juego vuelva a leer las parrillas. [Versiones y actualizaciones](ES-Versions-And-Updates)

Desinstalar deja tus carreras profesionales en paz salvo que marques **Borrar los datos de la aplicación** en la página de confirmación del desinstalador. Devuelve tus archivos de IA originales y quita el archivo por el que se carga; lo que a propósito no toca es la carpeta de libreas del juego, porque esas pinturas son contenido del juego y ahí viven también los packs de otra gente. [Actualizar y desinstalar](ES-Updating-And-Uninstalling)

La app está disponible en trece idiomas: inglés, español, alemán, francés, italiano, portugués (Portugal y Brasil), ruso, coreano, chino simplificado, turco, polaco y húngaro. Elige el tuyo desde la bandera de la barra superior. [Ayudar con tu idioma](ES-Helping-With-Your-Language) explica cómo corregir una traducción o añadir otra.

Cuando reportes algo, los archivos que hay que adjuntar son los que están detrás de **Ajustes** → **Soporte** → **Ver log**, y la versión que hay que citar está en **Ajustes** → **Actualizaciones**, como **Versión actual:**. Cada intento de lanzamiento, cada cobro, cada cambio de dificultad y cada enlace caído se escriben en esa carpeta. [Reportar un fallo](ES-Reporting-A-Bug)

## Si algo parece raro

- **«Gano todas las carreras sin conducir y los resultados parecen falsos»** - **Simulación de carreras (debug)** está encendida. Busca el distintivo ámbar **SIM** en la barra superior; el interruptor está en **Ajustes** → **Preferencias de la app**, con una copia en la pantalla **Jugar**.
- **«Han desaparecido mis pestañas»** - se esconden mientras hay una carrera lanzada. **Atrás** te devuelve a **Inicio**, y vuelven cuando llega el resultado.
- **«Me he quedado atascado en la pantalla de apartar las manos»** - nunca bloquea: cuenta atrás y lanza la carrera ella misma, y **Continuar** se la salta. Lo que esté atascado está detrás, en el juego.
- **«Me han puesto un DNF en una carrera en la que no entré»** - estabas inscrito. Un contrato te inscribe en la temporada para la que firmas.
- **«Dos carreras con días de diferencia y la app dice que chocan»** - una ronda ocupa su fin de semana, no solo su fecha, y cuanto más grande es la categoría, más fin de semana se lleva.
- **«Ya no puedo elegir mi librea»** - un contrato fija el coche y la pintura. La cabecera previa a la carrera pone **FIJADO POR CONTRATO**.
- **«La clasificación me cuenta dos veces»** - las tablas se archivan bajo el nombre que reporta el juego, no el de tu ficha de piloto, y después de un cambio de nombre el mod une tus filas; consulta [Limitaciones conocidas](ES-Known-Limitations).
- **«Tengo la superlicencia y las rondas siguen bloqueadas»** - ese campeonato es además una parrilla cerrada. La licencia la abre; el asiento sigue viniendo de un contrato. [Superlicencias](ES-Superlicenses)
- **«Una ronda del calendario rechaza el clic»** - busca **Por invitación**, **Requiere superlicencia**, **Requiere DLC** o **Una carrera por día** en la tarjeta.
- **«P4 está archivada por debajo de P3»** - correcto. Las clases de prototipos cuentan hacia abajo, así que P4 es la de entrada. Lee el nivel en la columna de **Árbol**.
- **«Todos los coches de la app son iguales»** - las fotos de los coches se construyen con tu propia copia del juego y te saltaste ese paso. **Ajustes** → **Assets del juego** → **Regenerar**.
- **«Hay safety car en todas las carreras»** - **Safety car / Full Course Yellow** viene en **Activado** y fuerza la regla en todo el calendario. **Desactivado** la quita.
- **«Mis neumáticos no se desgastan nunca»** - **Desgaste de neumáticos** en **Heredado** significa que corre tu propio ajuste de Automobilista 2. Con él en **Activado**, el mod escala el desgaste para carreras más cortas.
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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

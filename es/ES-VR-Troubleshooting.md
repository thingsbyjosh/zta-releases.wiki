# Problemas en VR

Qué comprobar cuando el casco se queda vacío, cuando una carrera sale a medio escribir, o cuando las herramientas de tu plataforma dejan de funcionar justo al lanzar desde la app.

## Conectado en la app, nada en el casco

**Conectado** en la pantalla **Jugar** significa una sola cosa: que la app y el juego se han encontrado. El panel de dentro del casco es otra máquina, con su propio interruptor, sus propias condiciones y sus propias formas de fallar. **Conectado** con el casco vacío no es una contradicción. Significa que la mitad que lleva tu carrera profesional funciona y la mitad que la dibuja delante de ti no.

Dale un momento al enlace antes de dar nada por supuesto. En VR el motor tarda unos quince segundos más en contestar que en un lanzamiento plano, porque el juego todavía está cargando mientras la app pregunta. Durante ese hueco puedes ver **AMS2 está en marcha pero no vinculado a la app. Pulsa Vincular para engancharlo.** y no significa absolutamente nada. Se despeja solo.

Después baja por esta lista. Los dos primeros puntos explican casi todos los casos.

**Pulsa Jugar primero, y ponte el casco después.** El panel arranca cuando pulsas **Jugar**, no cuando abres la app. Ese orden es deliberado: una app abierta antes de tener el casco puesto no encuentra ningún casco, falla una vez y te dejaría sin nada durante el resto de la sesión. Atado a **Jugar**, el orden natural pasa a ser el correcto: púlsalo y ponte el casco mientras carga Automobilista 2. La app sigue buscando unos dos minutos desde que lo pulsas.

**El interruptor se lee al lanzar.** Junto a **Jugar**, **Modo de lanzamiento del juego** tiene que estar en **VR**, lo que abre el bloque de opciones de debajo, y **Panel VR** en ese bloque tiene que poner **Activado**. Su propia descripción termina con la parte que la gente se salta: *Se despliega en los menús y se retira mientras conduces. Se aplica la próxima vez que lances el juego.* Encenderlo con el juego ya abierto no cambia nada hasta que vuelvas a lanzar. Con la **Tecla de confirmación en VR** pasa lo mismo.

**Elegir en Steam no arma nada en el casco.** De las tres entradas de **Runtime VR**, solo **SteamVR** y **Oculus VR** ponen algo dentro del casco. **Elegir en Steam** le entrega la decisión a la propia ventana de arranque de Steam y, como la app no puede saber qué entrada elegiste allí, no arma nada de la maquinaria del casco: ni panel, ni teclado en pantalla, ni pantalla de configuración de carrera. Ese es el modo para plataformas de movimiento, y tiene su propia sección más abajo.

**Deja la app abierta y sin minimizar.** Lo que ves en el casco es una copia en vivo de la propia ventana de la app. Cierra la app con el juego en marcha y el panel se retira a propósito, en lugar de quedarse colgado sobre tu carrera como una foto congelada.

**Y luego lee el registro.** **Ajustes** → **Soporte** → **Ver registro** lleva una línea por cada motivo por el que el panel no arrancó: el interruptor estaba apagado en tus preferencias, no hay runtime de SteamVR en este PC, el runtime es uno al que no puede engancharse, o el panel del propio juego tomó el relevo. Cuatro causas que desde dentro de un casco son idénticas, nombradas de una en una. Léelo antes de ponerte a cambiar de runtime.

## Quest 3: el botón del runtime no decide qué panel te toca

Detrás de ese único interruptor hay dos paneles. Uno lo dibuja la app a través de SteamVR. El otro lo dibuja el mod dentro del juego, y es el que te toca cuando el juego va por la vía nativa de Meta/Oculus. No eliges entre ellos, y desde dentro del casco son iguales: mismo interruptor, misma tecla de confirmación, misma imagen.

Cuál te toca lo decide lo que el juego cargó de verdad, no el botón que pulsaste. En unas Quest 3 eso importa, porque el mismo botón va por un lado o por otro según cómo esté conectado el casco: por Link el juego suele cargar la vía nativa, mientras que ese mismo casco por Steam Link o Virtual Desktop va por SteamVR. Por eso la app se lo pregunta al juego en lugar de fiarse del botón, y cuando el panel del juego está vivo el de SteamVR se apaga en vez de pelearse con él por el mismo sitio.

Lo que el botón del runtime decide de verdad es cómo arranca Steam el juego. **SteamVR**, con la pista *Cualquier casco — recomendado*, le pide a Steam la entrada de arranque de SteamVR del juego. **Oculus VR**, con la pista *Meta/Oculus nativo (Link) — menos latencia*, le pide la de Oculus. Las dos llevan la etiqueta **Experimental**. Así que si el síntoma es que el juego no llega a abrirse en VR —y no que falte el panel dentro de una sesión de VR que sí funciona—, ese emparejamiento es lo que hay que cambiar: vuelve a lanzar con el otro y mira qué entrada acepta tu transporte.

Hay una pista para saber con qué panel te has quedado. Pulsa **−** y **+** en **Tamaño del panel** o en **Distancia** con el casco puesto. Si el panel se mueve mientras miras, estás en el de SteamVR. Si no pasa nada, estás en el panel que el mod dibuja dentro del juego, donde esos dos todavía no están conectados. El interruptor y la **Tecla de confirmación en VR** funcionan en los dos.

## OpenComposite: el panel se salta a propósito

Si tu runtime de OpenVR activo es OpenComposite, la app lo comprueba antes de tocar el runtime siquiera y no arranca su panel de SteamVR. El juego sigue corriendo en VR, el enlace sigue funcionando y tu carrera profesional se sigue registrando. La app se queda en el monitor, sin más, y escribe el motivo en el registro.

Esa comprobación existe porque aquí no hay ningún fallo elegante disponible: pedirle una superposición a ese runtime termina el proceso de la app de golpe. Nos llegó como *AMS2 abre bien en VR, pero la app se cierra cuando pulso OK*. Detectarlo primero y apartarse es la solución entera, así que si ese es el cierre que recuerdas, esto es lo que lo sustituyó.

Solo cuenta el runtime que esté activo ahora mismo. Haber probado OpenComposite una vez y haber vuelto a SteamVR no bloquea nada.

Tienes dos salidas:

- Apunta tu runtime activo de vuelta a SteamVR con el selector del propio OpenComposite, vuelve a lanzar y el panel regresa.
- O quédate con OpenComposite y pon el **Panel VR** en **Desactivado**. Eso no es rebajarse a nada. Con el panel apagado, la app se comporta exactamente igual que en juego plano: viene al frente cuando el juego llega a su menú, se aparta en cuanto arranca tu carrera y vuelve con tu resultado. Eso es **Cambio de foco automático**, en **Ajustes** → **Preferencias de la app**, y solo se suprime mientras el panel del casco está encendido, porque quitarle el foco al juego en VR puede atascar su carga.

## Plataformas de movimiento y el modo OpenXR de AMS2

Las herramientas de compensación de movimiento se enganchan al modo OpenXR del juego. Ni **SteamVR** ni **Oculus VR** arrancan ese modo —piden a Steam las entradas de SteamVR y de Oculus—, y por eso una plataforma que compensa perfectamente cuando arrancas Automobilista 2 desde tu biblioteca de Steam se queda muerta en cuanto lo arrancas desde la app. No se está bloqueando nada. El juego está corriendo en un modo distinto del que vigilan tus herramientas.

El camino es **Runtime VR** → **Elegir en Steam**, con la pista *Abre el selector de arranque de Steam — OpenXR, plataformas de movimiento, OpenComposite*. Pulsa **Jugar**, Steam te enseña la misma ventana de arranque que sale desde tu biblioteca, eliges la entrada OpenXR y tu plataforma funciona como siempre. La app sigue poniendo antes su archivo en su sitio y sigue vinculándose después, así que la parte de la carrera profesional no se ve afectada.

Esa elección trae dos cosas consigo. La app no arma nada dentro de tu casco, por el motivo de más arriba. Y **Jugar** queda esperándote a ti: la ventana de Steam está abierta, la app va contando, y si dejas el selector sin contestar el tiempo suficiente te sale **AMS2 no ha arrancado a tiempo.** Ese mensaje no es el final del intento: contesta al selector y, cuando el juego arranque por fin, la app se vincula sola.

No hay forma de arrancar tú el juego y engancharte después, ni en VR ni en plano. El que lo lanza tiene que ser la app.

## Una carrera que sale a medio escribir

Esta es la que parece que el mod se porta mal y casi siempre es una ventana.

Tu carrera se escribe en el propio Custom Race de Automobilista 2 recorriendo los menús del juego, y esos clics sintéticos solo se despachan mientras la ventana de escritorio del juego está en primer plano. El mod trae esa ventana al frente él mismo y espera unos cinco segundos a que el foco aterrice antes de seguir de todas formas. En VR ese paso es frágil, porque la copia del escritorio es la ventana que nadie está mirando: queda detrás de la app, o minimizada, o pulsas otra cosa mientras corre la configuración. Los clics que caen en otro sitio se pierden, y la carrera se construye con lo que el menú tuviera puesto en ese momento.

**OpenXR lo empeora, y conviene entender por qué.** El ajuste de pantalla que el asistente de primer arranque comprueba y corrige es el que el juego usa para su ventana de escritorio, y es el único que la app toca. Un lanzamiento en VR —**SteamVR**, **Oculus VR** u OpenXR a través del selector— construye su ventana a partir de los ajustes de pantalla de VR del propio juego, que la app ni lee ni escribe. Así que un **Requisito de pantalla** en verde en el asistente no promete nada sobre la ventana que produce un lanzamiento en VR, y una ventana espejo que nunca llega a dibujarse bien es exactamente la condición que deja la escritura a medias.

Puedes ver el resultado antes de comprometerte. El panel muestra **Preparando tu carrera…** con la lista de lo que va entrando, y después un veredicto:

- **TODO LISTO** — *Tu carrera está configurada. Parte de ella no se verá aquí hasta que la carrera cargue, así que no te preocupes si algo parece mal: déjalo y dale a Start.*
- **REVISA LA CONFIGURACIÓN**, en ámbar — *No hemos podido aplicarlo todo. Revisa esto antes de dar a Start:* — seguido de los grupos que no llegaron, con los mismos nombres que usa la lista de configuración: **CARRERA**, **RIVALES**, **DIFICULTAD IA**, **CLIMA**, **HORA DE INICIO**, **SALIDA**, **REGLAS DE BOXES**, **LIBRES / CLASIFICACIÓN**, **COCHE**, **CIRCUITO**.

**COCHE** o **CIRCUITO** en esa línea significa que la carrera que se está construyendo no es la que dice tu calendario. Sal en vez de empezarla.

Así que, antes de dar a **Carrera**: deja la ventana de escritorio de Automobilista 2 visible y delante, y luego no la toques. El aviso ámbar que sale mientras ocurre dice las dos cosas, y en VR dice una tercera: *No toques el ratón, el teclado ni el volante hasta que veas TODO LISTO en pantalla. Un clic tuyo cae en el mismo menú y deshace lo que acabamos de escribir.*, *Tampoco hagas Alt+Tab a mano. La app se aparta sola y vuelve cuando la carrera ha terminado.* y *Con el casco puesto, intenta no dejar la mirada fija en un punto: Automobilista 2 dispara el puntero donde miras si te quedas quieto el tiempo suficiente, y eso cuenta como un clic sobre lo que haya debajo.*

Este último es el puntero de mirada del propio juego, un ajuste de sus opciones de VR y no nada nuestro, y es la razón de que una carrera pueda estropearla alguien que no ha tocado nada.

Si descartaste el aviso con **No volver a mostrar**, vuelve desde **Ajustes** → **Preferencias de la app** → **Aviso previo a la carrera**.

## El puntero que se sale de la ventana del juego

El síntoma es inconfundible: pulsas dentro de Automobilista 2 y, unos segundos después, el foco parpadea y tu puntero vuelve a estar fuera de la ventana del juego.

Eso es que el juego no está en ventana sin bordes. Es un requisito de la pantalla plana más que de VR —la app tapa la ventana del juego en modo de gestión y le devuelve el foco cuando arranca una carrera, y ninguna de las dos cosas funciona sobre una ventana que el juego posee en exclusiva—. Aun así, los jugadores de VR se topan con esto más a menudo, por lo que dice la sección anterior: la comprobación del asistente solo miraba el lado de la ventana de escritorio, y un lanzamiento en VR no lee ese ajuste.

La comprobación además se hace una vez, en el asistente, y nunca más. Si meses después vuelves a pantalla completa, nada te avisa; te enteras por el puntero. [Ajustes necesarios en AMS2](ES-Required-AMS2-Settings) cuenta la parte del asistente, incluidos **Arreglarlo por mí** y **Volver a comprobar**.

## Shared Memory, leída desde dentro del casco

El aviso que más importa en VR es el que deja la carrera entera sin sentido. En el panel, en ámbar, antes de que des a Start: **SHARED MEMORY DESACTIVADA** — *Esta carrera NO se puntuará: el mod no puede ver ni su inicio ni su final.* — con la solución debajo: *AMS2 > Options > System > Shared Memory = "Project CARS 2", y reinicia el juego*.

En esa pantalla gana a **REVISA LA CONFIGURACIÓN** porque es el único que no tiene arreglo posible. Puedes correr una carrera con la regla de boxes equivocada y quedarte igualmente con el resultado; una carrera que el mod nunca vio no existe. El reinicio forma parte del ajuste: el juego solo abre ese canal al arrancar.

## Cuando el panel se va, y cuándo eso es correcto

Tres de las formas en que el panel desaparece no son fallos.

Nunca se muestra mientras conduces, y no lo anula nada: ni la tecla de confirmación, ni el mando. Desde que tu carrera se lanza y hasta que estás de vuelta en el menú principal del juego, la regla automática lo mantiene retirado incluso en los menús internos del evento, porque esos siguen siendo tu carrera. La tecla de confirmación sí lo trae de vuelta ahí si lo quieres, que es el Alt+Tab del casco.

Se aparta unos segundos después de que tu carrera quede configurada, y lo dice al irse: **Carrera lanzada** — *Conduce en Automobilista 2. Este panel se aparta ahora y vuelve solo con tu resultado cuando la carrera se liquide.* — y luego **Esperando a que termine la carrera…** y un botón **Atrás**. Cuando la carrera se liquida, vuelve solo.

Y se aparta igualmente, al cabo de unos cuarenta segundos, si la configuración no llega a confirmarse: un intento abortado, o un juego que nunca contestó. Eso también es a propósito: un panel aparcado sobre el botón **Start** que nunca puedes alcanzar sería peor que no tener panel.

## Una etiqueta del panel que hay que leer con cuidado

El panel es una copia de la ventana de la app, así que la barra superior viene con ella, error incluido. Debajo de tu nombre, la esquina muestra **REP** seguido de un número de cuatro cifras. **Ese número es tu Rating, no tus puntos de reputación.** La etiqueta está en el sitio equivocado y se corregirá. Hasta entonces, lee esa esquina como tu Rating; tus puntos de reputación son el número de dos o tres cifras que hay en **Mercado**, bajo **REPUTACIÓN**.

## Si algo parece mal

- **«La app dice Conectado pero en mi casco no hay nada»** - el enlace y el panel son cosas distintas. Comprueba que pulsaste **Jugar** con **Modo de lanzamiento del juego** en **VR**, que **Panel VR** pone **Activado**, y que **Runtime VR** está en **SteamVR** u **Oculus VR** y no en **Elegir en Steam**. Después, **Ajustes** → **Soporte** → **Ver registro**, que nombra el motivo.
- **«Encendí el panel con el juego ya abierto y no pasó nada»** - se lee al lanzar. La **Tecla de confirmación en VR**, también. Vuelve a lanzar desde **Jugar**.
- **«Quest 3: funciona por cable y no en inalámbrico»** - o al revés. El botón del runtime solo decide cómo arranca Steam el juego; el panel que te toca lo decide lo que el juego cargó, y Link y Steam Link no cargan lo mismo. Los dos están cubiertos, así que empieza por leer el registro y no por cambiar el botón.
- **«Elegí SteamVR pero el juego no llegó a abrirse en VR»** - eso es la entrada de arranque, no el panel. Vuelve a lanzar con **Oculus VR** y mira qué entrada acepta tu transporte.
- **«Tamaño del panel y Distancia no hacen nada»** - solo mueven el panel de SteamVR, y lo mueven mientras miras. Si no se mueve nada, estás en el panel que el mod dibuja dentro del juego, donde esos dos todavía no están conectados.
- **«No hay nada en el casco y uso OpenComposite»** - allí el panel se salta a propósito, porque pedirle una superposición a ese runtime cerraría la app. Vuelve a apuntar tu runtime activo a SteamVR, o pon el **Panel VR** en **Desactivado** y usa el flujo de escritorio, que entonces se comporta exactamente como el juego plano.
- **«Antes la app se cerraba al pulsar OK con OpenComposite»** - era la misma causa, y ahora se detecta antes de tocar el runtime.
- **«Mi plataforma compensa cuando arranco el juego desde Steam pero no desde la app»** - tus herramientas vigilan el modo OpenXR, y ninguna de las dos opciones de runtime lo arranca. Usa **Runtime VR** → **Elegir en Steam** y elige la entrada OpenXR en la propia ventana de Steam. En ese modo no va nada al casco.
- **«Jugar decía que AMS2 no había arrancado a tiempo, y Steam tenía una ventana abierta»** - esa ventana es el selector de arranque de Steam esperando una respuesta. La app no puede contestarlo, y sigue escuchando después del mensaje.
- **«REVISA LA CONFIGURACIÓN, y el coche o el circuito están mal»** - la ventana de escritorio del juego no estaba delante mientras corría la configuración, o se pulsó algo durante ella. Sal en vez de empezar esa carrera, pon la ventana de Automobilista 2 delante y vuelve a lanzar.
- **«Puse la ventana sin bordes en el asistente y en VR las carreras siguen saliendo a medio aplicar»** - el asistente lee el ajuste de pantalla de la ventana de escritorio. Un lanzamiento en VR construye su ventana a partir de los ajustes de pantalla de VR del propio juego, que la app no toca.
- **«El ratón se sale de la ventana del juego a los pocos segundos»** - Automobilista 2 no está en ventana sin bordes. La comprobación del asistente se hace una vez y solo cubre el lado del escritorio, así que un visto bueno de hace meses no prueba nada hoy.
- **«No pulsé nada y la carrera salió mal igual»** - el puntero de mirada del propio juego dispara donde miras si te quedas quieto el tiempo suficiente. Mueve la mirada hasta que veas **TODO LISTO**.
- **«La carrera no ha contado»** - el panel habría mostrado **SHARED MEMORY DESACTIVADA** antes de que dieras a Start. Ponlo en las opciones del juego y reinícialo una vez.
- **«El panel desapareció justo al empezar la carrera»** - comportamiento correcto. Vuelve solo con tu resultado. Para verlo a mitad del fin de semana, pulsa tu tecla de confirmación.
- **«El panel muestra una imagen congelada de la app»** - es una copia en vivo de la ventana de la app, así que comprueba que siga abierta y sin minimizar.
- **«En la esquina del panel pone REP y ese número parece mi rating»** - es tu Rating. La etiqueta está mal y se corregirá. Tus puntos de reputación están en **Mercado**, bajo **REPUTACIÓN**.

## Ver también

- [Jugar en VR](ES-Playing-In-VR)
- [Navegar sin ratón](ES-Navigating-Without-A-Mouse)
- [Ajustes necesarios en AMS2](ES-Required-AMS2-Settings)
- [Enlazar con AMS2](ES-Linking-With-AMS2)
- [Ajustes](ES-Settings)
- [La pantalla de precarrera](ES-Pre-Race)
- [Limitaciones conocidas](ES-Known-Limitations)
- [Resolución de problemas](ES-Troubleshooting)
- [Reportar un fallo](ES-Reporting-A-Bug)

---

[English](VR-Troubleshooting) · **Español** · [Português](PT-VR-Troubleshooting) · [Italiano](IT-VR-Troubleshooting) · [Deutsch](DE-VR-Troubleshooting) · [Français](FR-VR-Troubleshooting) · [Русский](RU-VR-Troubleshooting) · [한국어](KO-VR-Troubleshooting)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

# Jugar en VR

La misma carrera profesional desde dentro del casco: la app se dibuja como un panel flotante delante de ti, la pulsas mirándola o apuntándola con el mando, y se aparta cuando conduces.

## El interruptor que te mete en VR no es el que se llama Panel VR

Estos dos se confunden constantemente, así que empecemos por aquí.

**Modo de lanzamiento del juego** es el que te mete en VR. Ponlo en **VR** y **Jugar** arranca Automobilista 2 en realidad virtual. Si lo dejas en **Pantalla**, el juego se abre en el monitor por mucho que cambies lo demás.

**Panel overlay en VR** decide una sola cosa: si la app se dibuja dentro del casco. Apágalo y el juego sigue corriendo en VR exactamente igual que antes; la app se queda en el monitor y te levantas el casco para usarla. Tu carrera profesional, tus parrillas y tus resultados son idénticos de las dos maneras. El interruptor se describe solo: *Muestra un panel flotante con la app dentro del casco cuando juegas en VR, con un puntero para pulsarlo. Funciona igual en SteamVR y en Oculus. Se despliega en los menús y se retira mientras conduces. Se aplica la próxima vez que lances el juego.*

Los dos viven en la pantalla **Jugar**, debajo del botón. La fila dice **Modo de lanzamiento del juego**, con **Pantalla** y **VR**; al pulsar **VR** se abre debajo un bloque con el runtime, el interruptor del panel, su tamaño, su distancia y su tecla de confirmación. **Ajustes** → **Preferencias de la app** también tiene una fila **Modo de lanzamiento del juego**, pero allí son cuatro botones planos —**Pantalla**, **SteamVR**, **Oculus VR**, **Elegir en Steam**— y no hay nada sobre el panel. El panel y sus ajustes solo existen junto a **Jugar**.

## Elegir un runtime

Con **VR** seleccionado, **Runtime de VR** ofrece tres opciones, cada una con su propia línea:

| Opción | Lo que dice la app de ella |
|---|---|
| **SteamVR** | **Cualquier casco — recomendado**, con la etiqueta **Experimental** |
| **Oculus VR** | **Meta/Oculus nativo (Link) — menos latencia**, con la etiqueta **Experimental** |
| **Elegir en Steam** | **Abre el selector de arranque de Steam — OpenXR, plataformas de movimiento, OpenComposite** |

Si juegas a través de OpenComposite (con VDXR de Virtual Desktop, PimaxXR, WMR u OpenXR de Meta), el mod lo detecta solo: elige **SteamVR** u **Oculus VR** como siempre, el juego arranca directamente en OpenComposite y el panel está en tu casco.

Esta elección le dice a Steam cómo arrancar el juego. No decide del todo por qué vía renderiza el juego después: en unas Quest, una sesión por cable y otra inalámbrica pueden acabar en vías distintas partiendo de la misma opción. No pasa nada. Hay dos versiones del panel del casco, una por vía, y la app le cede el testigo a la que tu sesión esté usando de verdad. Desde dentro del casco no se distinguen, y tampoco tendrías por qué distinguirlas.

**Elegir en Steam** es la excepción que conviene conocer. Le entrega la decisión a la propia ventana de arranque de Steam, que es el único camino hacia la entrada OpenXR de AMS2: la que necesitan las herramientas de compensación de plataformas de movimiento. Como la app no puede saber qué pulsaste en esa ventana, no arma nada dentro del casco en ese modo: ni panel, ni teclado en pantalla, ni pantalla de lanzamiento de carrera. También significa que **Jugar** puede quedarse en **AMS2 no ha arrancado a tiempo.** mientras el selector de Steam espera una respuesta que nadie le dio. Contesta al selector y la app se vincula igualmente.

## Estar vinculado y tener panel son dos cosas distintas

**Conectado** en la pantalla **Jugar** significa que la app y el juego se han encontrado. No dice nada del casco, así que **Conectado** con el casco vacío no es una contradicción.

El panel arranca cuando pulsas **Jugar**, no cuando abres la app. Es deliberado: abrir la app antes de ponerte el casco no encontraría ningún casco, fallaría una vez y te dejaría sin nada durante el resto de la sesión. Así que el orden que funciona es el natural: pulsa **Jugar** y ponte el casco mientras carga AMS2. Sigue buscando durante unos dos minutos.

Si aun así no aparece nunca, **Ajustes** → **Soporte** → **Ver log** nombra el motivo con todas las letras, en vez de dejarte adivinar entre causas que desde dentro de un casco son idénticas: el interruptor del panel estaba apagado, no hay SteamVR en este PC, el runtime es uno al que no puede engancharse, o el panel del propio juego tomó el relevo.

## Tamaño del panel, distancia y la tecla que hace clic

Debajo del interruptor del panel, **Tamaño del panel** y **Distancia** aparecen en metros con un **−** y un **+**. Empiezan en **2,8 m** de ancho y **1,50 m** de distancia, y los botones se apagan en los extremos: de 1,2 m a 5,0 m de ancho, y de 0,75 m a 4,00 m de distancia. Con el casco puesto puedes ver cómo cambia el panel según los pulsas, porque estos dos se aplican al momento y no en el siguiente lanzamiento. Mueven la versión del panel de SteamVR; en el que el mod dibuja dentro del juego todavía no están conectados.

**Tecla de confirmación en VR** es la tecla que hace de clic, apuntes con la mirada o con un mando. Empieza siendo **M**. También puedes confirmar con un botón de tu volante, botonera o mando, que funciona junto a la tecla. Pulsa **Cambiar**, el botón pasa a **Pulsa una tecla…** y la siguiente tecla que pulses será la nueva. Si eliges una que Automobilista 2 también usa —Intro, Espacio, Esc, Retroceso—, aparece un aviso al lado: **{tecla} también confirma en AMS2. Al pulsarla probablemente haga algo más aparte del clic.** No se bloquea nada, pero entonces una sola pulsación hace dos cosas a la vez, y la gente acaba en las Opciones del juego preguntándose por qué. Esta se aplica la próxima vez que lances el juego.

## Cuándo aparece el panel y cuándo no

No tienes que gestionarlo. Se despliega mientras estás en los menús del juego y se retira mientras conduces.

Mientras estás en pista no aparece nunca, y no hay nada que lo traiga de vuelta: ni la tecla, ni el mando. Es una regla dura, no un descuido: una pantalla colgada delante de ti a 200 km/h no es una función.

Hay un caso intermedio. Una vez abierto uno de nuestros fines de semana de carrera —estás en el garaje, en boxes, leyendo los tiempos de la clasificación—, esos son menús del juego, pero el panel se mantiene apartado a propósito, porque en juego plano la app también está minimizada durante todo ese tramo. **Insert** lo saca ahí y lo vuelve a esconder, y en el panel de SteamVR el botón de menú de tu mando hace lo mismo. Piénsalo como el Alt+Tab del casco: funciona en los menús, nunca se salta la regla de la pista, y le devuelve el control al automático en cuanto cambias de contexto.

Después de la carrera el panel vuelve solo con tu resultado. No hace falta que lo llames.

También se va para siempre si cierras la app, porque lo que estás mirando es una copia en vivo de la propia ventana de la app. Cuando la app ya no está no hay nada que copiar, así que se retira en lugar de quedarse colgado sobre tu partida como una foto congelada.

Al ser una copia de esa ventana, la barra superior viene con ella. Bajo tu nombre, la esquina muestra **RATING** con un número de cuatro cifras, que es tu Rating. Los puntos de reputación son un número aparte, que se muestra como **REP** en **Resultados**.

## Apuntar, pulsar, escribir

Dos formas de apuntar, y no eliges entre ellas. Mueve un mando y su láser toma el control, con SteamVR dibujándote el haz y su punto. Deja los mandos quietos un momento —que es lo que pasa con las dos manos en el volante— y el apuntado pasa a tu mirada: un aro blanco marca dónde estás mirando, y se rellena en el instante en que la tecla de confirmación entra, así que distingues un clic que salió de uno que no.

En los dos casos, quien hace clic es la tecla de confirmación. El gatillo por sí solo no basta en el panel de SteamVR, porque allí el foco de entrada lo tiene el juego; la tecla funciona en los dos, y por eso solo hay un gesto que aprender.

Las pantallas largas se desplazan de tres maneras. El stick de un mando desplaza la lista que estés apuntando; la barra de desplazamiento se puede agarrar —apúntala, mantén el clic y mueve—; y contra el borde derecho de la app hay dos flechas que solo aparecen cuando queda algo por desplazar y se atenúan en cada extremo. En el modo de mirada puedes desplazarte mirando una de ellas. Los desplegables —los campos de fecha al crear un piloto, por ejemplo— se abren dentro de la ventana con filas grandes, para poder acertarles con un láser.

Pulsa un campo de texto y se abre un **Teclado en pantalla** a lo largo del borde inferior: letras, cifras, **⇧** para una mayúscula suelta, **⌫**, y **espacio**, **borrar** y **hecho**. El campo en el que estás escribiendo queda perfilado en color, porque con la app en segundo plano no hay cursor parpadeante que te diga adónde van las letras. No hay Ñ ni acentos, a propósito: cuantas menos teclas, menos sitios donde fallar con los ojos. Úsalo para el nombre de tu piloto, el de tu equipo, el de un perfil o la caja de búsqueda de libreas.

## Lanzar una carrera con el casco puesto

El orden es siempre el mismo, y saberlo es lo que evita que toques algo que no debes.

Primero el aviso ámbar **Aparta las manos unos segundos**: *Vamos a recorrer los menús de Automobilista 2 y a escribir tu carrera en Custom Race. Mientras eso pasa, el juego no distingue nuestros clics de los tuyos, así que danos unos segundos.* En VR enumera tres cosas en lugar de dos: *No toques el ratón, el teclado ni el volante hasta que veas TODO LISTO en pantalla*, *Tampoco hagas Alt+Tab a mano*, y la que solo importa dentro de un casco: *Con el casco puesto, intenta no dejar la mirada fija en un punto: Automobilista 2 dispara el puntero donde miras si te quedas quieto el tiempo suficiente, y eso cuenta como un clic sobre lo que haya debajo.*

Esa pantalla no bloquea nada. Va contando en su propio botón —**Continuar · 5**— y se suelta sola tanto si lo pulsas como si no. **No volver a mostrar** la oculta para siempre, y **Ajustes** → **Preferencias de la app** → **Aviso antes de la carrera** la devuelve.

Después el panel se vuelve opaco con **Preparando tu carrera…**, un indicador de espera, la línea *No cambies los ajustes que hemos configurado para esta carrera.* y la lista completa de lo que se está escribiendo: **CARRERA**, **RIVALES**, **DIFICULTAD IA**, **CLIMA**, **HORA DE INICIO**, **Empezar**, **REGLAS DE BOXES**, **LIBRES / CLASIFICACIÓN**, **COCHE** y **CIRCUITO**. Lo que el mod no fuerza pone **Sin forzar**; lo que decidiste tú en **Ajustes** pone **Tu configuración**. En juego plano, la propia ventana del juego queda tapada por esta misma pantalla; con el casco puesto esa cortina nunca te llega, así que el que tapa es el panel.

Luego el veredicto, en una de estas tres formas:

- **TODO LISTO** — *Tu carrera está configurada. Parte de ella no se verá aquí hasta que la carrera cargue, así que no te preocupes si algo parece mal: déjalo y dale a Start.*
- **REVISA LA CONFIGURACIÓN** — *No hemos podido aplicarlo todo. Revisa esto antes de dar a Start:*, seguido de los grupos que no entraron. **COCHE** o **CIRCUITO** en esa línea significa que la carrera que se está preparando no es la que dice tu calendario, y merece la pena salirse.
- **SHARED MEMORY DESACTIVADA** — *Esta carrera NO se puntuará: el mod no puede ver ni su inicio ni su final.*, con la solución debajo: *AMS2 > Options > System > Shared Memory = "Project CARS 2", y reinicia el juego*. Este gana a los otros dos, porque deja la carrera entera sin sentido.

Unos segundos después el panel se aparta solo y te deja mirando a Automobilista 2, con **Carrera lanzada** —*Conduce en Automobilista 2. Este panel se aparta ahora y vuelve solo con tu resultado cuando la carrera se liquide.*— y luego **Esperando a que termine la carrera…** y un botón **Atrás** por si cambias de idea antes de conducir. Si le das a **Atrás**, el panel vuelve a decidir por sí mismo.

Si la configuración no llega a confirmarse —el intento se abortó, o el juego nunca contestó—, el panel se aparta igualmente al cabo de unos cuarenta segundos, en vez de quedarse encima del botón **Empezar** donde no podrías alcanzarlo.

## Por qué la app deja de saltar al frente

**Cambio de foco automático** trae normalmente a Automobilista 2 al frente cuando empieza una carrera, y devuelve la app cuando termina. Con el panel del casco encendido se suprime a propósito: quitarle el foco al juego en VR puede atascar su carga, y de todos modos tienes el panel delante, así que no hay nada a lo que cambiar. El panel sustituye a ese cambio.

Así que si estás en VR, tienes el panel encendido y te encuentras haciendo Alt+Tab en el escritorio, la solución es quedarte con una de las dos vías:

- Usar el panel. **Insert** lo despliega y lo esconde en los menús, y vuelve solo con tu resultado. No deberías necesitar el escritorio para nada.
- O poner **Panel overlay en VR** en **Desactivado**. Con él apagado, un lanzamiento en VR se comporta exactamente como uno plano: la app viene al frente cuando el juego llega a su menú, en el modo de ventana en el que la dejaste, y se aparta cuando arranca una carrera. Para eso hace falta **Ajustes** → **Preferencias de la app** → **Cambio de foco automático** en **Automático**, que es como viene de fábrica.

Esos son los dos únicos estados. No hay ninguna combinación en la que el panel esté encendido y además la ventana del escritorio ande cambiando de sitio.

## Arrancar el juego en VR sin la app

No sirve para la carrera profesional. El archivo del mod solo está en la carpeta del juego mientras la app está abierta, y Automobilista 2 lo lee al arrancar; así que lanzar el juego desde Steam, desde un acceso directo o desde la carpeta del juego te da AMS2 a secas en VR: sin carrera profesional, sin tus parrillas y sin resultado registrado. No hay ningún ajuste que cambie esto ni forma de engancharse después.

Lo que sí puedes elegir es cómo arranca. **Elegir en Steam** te entrega la propia ventana de arranque de Steam, así que el punto de entrada lo eliges tú mientras la app sigue poniendo antes su archivo en su sitio y vinculándose después. Es la vía admitida para llegar al modo OpenXR de AMS2.

## Si algo parece raro

- **«La app dice Conectado pero en el casco no aparece nada»** - **Conectado** habla de que la app y el juego se han encontrado; no dice nada del panel. Pulsa **Jugar** y ponte el casco mientras carga AMS2, porque el panel sube con el juego y sigue buscando unos dos minutos. Si no aparece nunca, **Ajustes** → **Soporte** → **Ver log** nombra el motivo.
- **«He encendido el Panel VR y el juego ha arrancado igualmente en plano»** - ese interruptor no lanza nada. El que tiene que estar en **VR** es **Modo de lanzamiento del juego**.
- **«He encendido el panel con el juego ya abierto y no ha pasado nada»** - se lee al lanzar. La **Tecla de confirmación en VR**, también. Vuelve a lanzar desde **Jugar**.
- **«He elegido Oculus VR pero parece que va por SteamVR»** - la opción le dice a Steam cómo arrancar el juego; la vía por la que acaba renderizando depende también de cómo esté conectado tu casco. Las dos vías están cubiertas, así que el panel funciona igual.
- **«El panel ha desaparecido e Insert no hace nada»** - si estás en pista, esa es la regla y no la anula nada. En los menús de un fin de semana de carrera que sigue abierto, vuelve a pulsar **Insert**, o el botón de menú de tu mando; si no funciona ninguno de los dos, el interruptor del panel estaba apagado en este lanzamiento.
- **«Tamaño del panel y Distancia no hacen nada»** - mueven el panel de SteamVR. En el panel que el mod dibuja dentro del juego todavía no están conectados.
- **«El panel muestra una imagen fija y los clics llegan uno por detrás»** - eso es la imagen quedándose vieja, no el puntero portándose mal. Comprueba que la app siga abierta y sin minimizar, y vuelve a lanzar desde **Jugar**; si se repite, repórtalo con el registro adjunto.
- **«Pulso un campo de texto y no sale ningún teclado»** - el teclado en pantalla solo se arma en los lanzamientos con **SteamVR** y **Oculus VR**, no con **Elegir en Steam**. Mira cuál está seleccionado en la pantalla **Jugar**.
- **«Al pulsar mi tecla de confirmación se abre algo en AMS2»** - elegiste una tecla que el juego también usa, y el aviso que hay debajo lo dice por su nombre. Pulsa **Cambiar**, elige una letra y vuelve a lanzar.
- **«Hago clic en cosas sin querer solo con mirarlas»** - es el puntero de mirada del propio Automobilista 2. **Clic por mirada de AMS2**, junto a los ajustes de VR, decide si lo hace: está desactivado por defecto y se aplica al lanzar el juego.
- **«Me he quedado atascado en la pantalla de apartar las manos»** - es una cuenta atrás, no una puerta. Se suelta sola a los pocos segundos y **Continuar** se la salta. Si en lo que estás atascado pone **Preparando tu carrera…**, esa es la siguiente pantalla y se despeja con un veredicto; si la configuración no llega a confirmarse, el panel se aparta igualmente al cabo de unos cuarenta segundos y te deja en el juego.
- **«El panel me avisa de que Shared Memory está desactivada»** - la carrera no se puntuará en absoluto. Arréglalo antes de dar a Start: **AMS2 > Options > System > Shared Memory = "Project CARS 2"**, y reinicia el juego.
- **«En VR la app nunca viene al frente y no paro de hacer Alt+Tab»** - es a propósito mientras el panel del casco está encendido. Usa el panel, o pon **Panel overlay en VR** en **Desactivado** para recuperar el comportamiento plano.
- **«He lanzado desde Steam en VR y la app no ha conectado nunca»** - el juego tiene que arrancarlo la app. Usa **Jugar**, y **Elegir en Steam** si necesitas escoger tú el punto de entrada.
## Ver también

- [Problemas en VR](ES-VR-Troubleshooting)
- [Navegar sin ratón](ES-Navigating-Without-A-Mouse)
- [Enlazar con AMS2](ES-Linking-With-AMS2)
- [Ajustes necesarios en AMS2](ES-Required-AMS2-Settings)
- [Ajustes](ES-Settings)
- [Tu primera carrera, de principio a fin](ES-Your-First-Race-Start-To-Finish)
- [Glosario](ES-Glossary)
- [Resolución de problemas](ES-Troubleshooting)

---

[English](Playing-In-VR) · **Español** · [Português](PT-Playing-In-VR) · [Italiano](IT-Playing-In-VR) · [Deutsch](DE-Playing-In-VR) · [Français](FR-Playing-In-VR) · [Русский](RU-Playing-In-VR) · [한국어](KO-Playing-In-VR)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

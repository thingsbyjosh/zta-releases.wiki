# DLC y contenido que falta

Qué hace la carrera con los packs de Automobilista 2 que no tienes, y cómo comprobar qué cree ella que tienes.

## No necesitas nada de eso

Zero to Apex está hecho para funcionar con el AMS2 base. En el **Árbol**, las categorías que necesitan contenido de pago llevan una etiqueta morada **DLC**; las demás corren con contenido que el juego ya te dio. Puedes subir los siete niveles, ganar campeonatos y retirarte sin comprar un solo pack.

El contenido que falta no detiene nunca la carrera, la desvía. Una cita en un circuito que no tienes se muda a otro circuito. Una categoría sin ningún coche que puedas usar se bloquea, y la escalera sigue por su lado. Los eventos especiales son el único sitio donde no hay ni mudanza ni desvío.

Dos cosas que conviene tener claras antes que nada. La etiqueta **DLC** de una ficha del **Árbol** es un hecho sobre la categoría — *esto es contenido de pago* — y no comprueba nunca si lo tienes, así que ahí sale de todos modos. Y un pack que tengas comprado pero nunca instalado cuenta como que falta: la carrera lee tu instalación, no tus recibos.

## Dónde te dice la app lo que ha encontrado

**Ajustes** → **Contenido y DLC** → **Gestionar**. La fila de Ajustes pone *Packs detectados en tu instalación de AMS2. Desactiva uno para simular que te falta.*

La ventana lista todos los packs, una línea cada uno: el nombre del pack, luego **Pack de circuitos**, **Pack de coches** o **Coches y circuitos**, luego **Detectado** o **No detectado**, y luego tres botones.

| Botón | Qué hace |
|---|---|
| **Auto** | Lo predeterminado. El pack sigue lo que la app encuentra en tu instalación, y la línea dice por dónde ha salido: **activo por detección** o **inactivo por detección**. |
| **Sí** | Le estás diciendo a la app que lo tienes, piense lo que piense. |
| **No** | Le estás diciendo a la app que juegue como si no lo tuvieras. |

La nota de debajo del título dice lo mismo: *Auto sigue lo que la app encuentra en tu instalación. Sí y No los decides tú y se mantienen aunque el juego se actualice.* Un **Sí** o un **No** son tuyos hasta que devuelvas la fila a **Auto**: ni un parche del juego ni una detección nueva los revocan.

La app solo puede leer tu instalación con AMS2 en marcha, así que una instalación recién hecha empieza sin saber nada y lo dice: **Esperando al catálogo del juego: abre AMS2 una vez para detectar tu contenido.** Mientras esa línea esté puesta, todos los packs muestran **No detectado** y no se bloquea ni se sustituye nada en toda la carrera: sin pruebas, la app no bloquea nada. Abre AMS2 y déjalo en los menús un minuto o dos; si al volver la línea sigue ahí, entra una vez en la pantalla de Custom Race del propio juego, que es lo que le hace cargar sus listas completas de coches y circuitos. Una vez las ha visto, se acuerda, y todos los arranques posteriores de la app ya lo saben.

Volver a abrir **Gestionar** vuelve a preguntar. La lectura no se congela en el momento en que te conectaste, así que si abriste la ventana a los pocos segundos de arrancar el juego y salía algo raro, dale a **Cerrar** y ábrela otra vez.

## Detectado no es lo mismo que en propiedad

AMS2 pone los ficheros de todos los packs en todas las instalaciones. Comprar un pack es lo que lo desbloquea en los menús del propio juego, no lo que lo descarga. Así que «los ficheros están en el disco» te acreditaría la tienda entera, y por eso la app le pregunta además a Steam qué packs tiene tu cuenta.

Cuando Steam responde que un pack no es tuyo, la fila lleva un **No está en tu cuenta de Steam** en ámbar bajo el nombre del pack y su contenido se trata como ausente, incluso cuando esa misma fila dice **Detectado**, porque que los ficheros estén ahí es exactamente para lo que sirve esa comprobación. Comprar un circuito suelto que se vende por separado dentro de un pack más grande cuenta: esa compra te acredita su parte del pack.

En esas filas el botón **Sí** está en gris. Si pasas el ratón por encima te explica el motivo: *Steam dice que este pack no está en tu cuenta, así que no se puede activar. Sus circuitos se sustituyen por otros que sí tienes.* La propiedad es la respuesta de Steam, no un interruptor de esta app, así que aquí no hay ningún botón que te deje correr contenido que no has comprado. **Auto** y **No** siguen funcionando en esas filas.

Ese bloqueo solo cae con un *no* claro. Si Steam no responde nunca — la app no puede llegar hasta él, o ese pack no tiene nada contra lo que comprobar —, la app no afirma nada, **Auto** vuelve a seguir solo la detección, y **Sí** se puede volver a pulsar. Ese es el caso que importa si tienes un pack por compartición familiar o por una segunda cuenta y la app no lo ve: sin respuesta, el interruptor queda en tus manos y se queda donde lo pongas.

## Un pack de circuitos que no tienes

La cita se muda en vez de desaparecer. En su ficha de **Carreras**, un pequeño **⇄ sustituido** se pone junto al nombre del circuito, y al pasar el ratón te cuenta la historia entera: *Se corre aquí en lugar de* el circuito original, *: ese circuito pertenece a* el pack, *, que no está en tu cuenta de Steam.* **Campeonatos** lista el mismo suplente en esa cita, así que las dos pantallas coinciden. Ese distintivo te sale sea cual sea la forma en que faltara el circuito, incluido un pack que hayas puesto en **No** tú mismo.

El suplente es elegido, no aleatorio, y a una misma cita le toca siempre el mismo. La app busca primero el mismo recinto en una época que sí tengas — una versión más antigua o más nueva de ese circuito vale, y coge la más cercana a la época de la propia serie —, y luego cualquier trazado de ese recinto. Si eso falla, coge otro circuito del mismo tipo: un trazado de carretera se sustituye por otro de carretera, un óvalo por un óvalo, un circuito de karting por otro de karting, y prefiere uno de categoría parecida en el mismo continente antes de preocuparse por cuadrar la época o el país. Los trazados monstruosos, el Nordschleife y el Gesamtstrecke completo, no se usan nunca como suplentes de la cita de otro; se corren cuando el calendario los pide de verdad.

Dentro de una temporada el suplente tampoco se repite. La app recorre las citas del campeonato en orden y se salta los circuitos que el campeonato ya visita y los que ya ha dado a una cita anterior, mientras quede otro circuito adecuado. Solo cuando están todos los del tipo cogidos se repite un recinto, y eso puede pasar en las categorías con pocos circuitos entre los que elegir, como el rallycross.

Lo único que cambia es el recinto. La fecha, el formato, la duración de la carrera, el tamaño de la parrilla, los puntos y el premio son los de la cita que escribió el campeonato. Cuando un fin de semana junta varias clases, se muda entero a un mismo suplente, así que una cita multiclase nunca se parte entre dos circuitos.

Cuando no hay nada apropiado instalado, la cita se bloquea en su lugar. Su etiqueta de estado pone **Bloqueada**, la ficha lleva **Requiere DLC** seguido del nombre del pack, y no se puede entrar. El filtro **Bloqueadas**, arriba de **Carreras**, las reúne todas. Ese bloqueo vive en **Carreras**: **Campeonatos** es una vista informativa y sigue imprimiendo el nombre original del circuito de la cita.

## Un pack de coches que no tienes

Los coches no se sustituyen. Si una categoría se queda sin ningún coche que puedas usar, se bloquea la serie entera — todas sus citas, toda la temporada —, marcadas **Bloqueada** y **Requiere DLC** con el pack que necesita. Esta comprobación va antes que la de los circuitos, así que una serie bloqueada por sus coches sigue bloqueada fuera donde fuese a correr.

Ese bloqueo llega más lejos que el calendario. **Paddock** deja de ofrecer asientos en esa serie, porque una oferta que no podrías correr es una trampa, y ningún ascenso de cantera te encamina hacia ella. Los rivales del pack también desaparecen: una parrilla se construye solo con los modelos que puedes usar, así que un coche que te falta no se pone nunca a tu lado.

Cuando una categoría conserva parte de sus coches, no se bloquea nada. La parrilla sencillamente usa los que tienes.

Hay dos matices que conviene conocer. Poner un pack en **No** quita exactamente los coches que vende ese pack, así que desactivar un pack que añade un solo coche a una categoría por lo demás base quita ese coche y deja la categoría en paz. Y cuando varios packs alimentan la misma categoría — las clases de arriba son así —, un *no es tuyo* de Steam no le saca coches, porque no puede saber de qué pack venían los coches de una categoría compartida y se llevaría por delante coches que sí tienes.

## Eventos especiales

Un evento es su circuito y su coche, así que ahí no se sustituye nada. La comprobación se hace antes de entrar, no mientras se prepara la carrera.

En la ficha de la rejilla de eventos, donde un evento en marcha pondría **ENTRAR**, uno bloqueado pone **NECESITA** y el nombre del pack, y la ficha no abre. Cuando la app sabe que falta algo pero no puede nombrar el producto, pone **FALTA CONTENIDO**. El mismo bloqueo aparece en el adelanto del evento en **Inicio**.

Si llegas a la pantalla de precarrera del evento, está explicado del todo: **Necesitas {pack}**, con *Este evento usa contenido que aún no tienes: {pack}. En cuanto lo tengas, el evento se abre solo.* La versión sin nombre pone **Falta contenido** — *Este evento usa contenido que no tienes instalado.*

Un evento multiclase solo se bloquea cuando no tienes coche para ninguna de sus clases. Si tienes coche para una de ellas, entras y la corres; la clase que te falta se queda fuera de la parrilla.

## Probar un pack antes de comprarlo

Para eso está el **No**. Pon un pack en **No** y la carrera se juega exactamente como se jugaría para alguien que no lo tiene: sus circuitos se sustituyen, sus series se bloquean, sus coches desaparecen de las parrillas. Corre una temporada así para ver cuánto calendario te estarías perdiendo, y luego devuelve la fila a **Auto** y todo vuelve.

Tus decisiones viven con la app, no con tu carrera, así que sobreviven a una actualización del juego y se leen igual desde todos los perfiles.

## Cuando desaparece un coche de tu Garaje

Antes de que AMS2 se haya abierto una vez, la app no filtra nada, así que el **Garaje** y las listas de coches muestran el catálogo completo. La primera vez que la app lee tu instalación, todo lo que decide que no puedes usar cae de todas las listas en las que salía, **Garaje** incluido. La línea de debajo del título, **{n} en propiedad · {m} clases**, baja con ello, y un garaje que se queda sin nada muestra **Necesitas un coche de esta clase**.

Lo provocan tres cosas, y **Ajustes** → **Contenido y DLC** te dice cuál:

- El pack de ese coche pone **No detectado**. AMS2 ya no está listando ese coche, lo que suele significar verificar o reinstalar los ficheros del juego.
- La fila pone **No está en tu cuenta de Steam**. Los ficheros están, pero tu cuenta no tiene el pack.
- Pusiste ese pack en **No** tú mismo.

El coche no está vendido, ni perdido, ni devuelto. La propiedad vive en tu partida, intacta. Instala el pack, cómpralo, o devuelve la fila a **Sí** donde eso esté permitido, y el coche vuelve a estar en la estantería con la misma librea que le pusiste. En la partida no se mueve nada más en ningún sentido.

## Si algo parece raro

- **«Una cita se está corriendo en un circuito que no está en el calendario del campeonato»** - no tienes el original. Pasa el ratón por el distintivo **⇄ sustituido** que hay junto al nombre del circuito para ver a qué circuito suple y qué pack quería.
- **«Todas y cada una de las citas de una serie ponen Requiere DLC»** - eso es el bloqueo de coches, no el de circuitos: la categoría no tiene ningún coche que puedas usar. El nombre del pack está en el distintivo.
- **«Un pack que tengo pone No detectado»** - la app aún no ha leído tu instalación, o AMS2 no lo está listando. Abre AMS2, deja que llegue a los menús, entra una vez en su pantalla de Custom Race y vuelve. Si sigue poniendo **No detectado**, pon la fila en **Sí**.
- **«Una fila pone Detectado y No está en tu cuenta de Steam a la vez»** - los ficheros están instalados, la compra no está en tu cuenta. AMS2 reparte los ficheros de todos los packs a todo el mundo, así que esa pareja es el aspecto normal de un pack que no has comprado.
- **«El botón Sí no se deja pulsar»** - Steam ha respondido que el pack no está en tu cuenta, y aquí no hay interruptor que se imponga a eso. Compra el pack, o usa **No** y **Auto**, que sí funcionan en esa fila.
- **«Un pack está puesto en Sí y su contenido no aparece igualmente»** - lo mismo: la fila recogió un *no es tuyo* de Steam después de que tú la pusieras. Pulsa **Auto** para dejar la fila ordenada.
- **«Compré el pack y la cita sigue bloqueada»** - la app lee tu instalación y pregunta a Steam con AMS2 en marcha. Abre el juego una vez para que recoja el contenido nuevo, luego abre **Gestionar** otra vez y comprueba que la fila pone **Detectado** sin línea ámbar.
- **«Ha desaparecido un coche de mi Garaje»** - mira el apartado de arriba. Sigue en tu partida y vuelve con su pack.
- **«El Árbol muestra una etiqueta DLC en una categoría que tengo»** - esa etiqueta significa que la categoría es contenido de pago y no comprueba nunca tu instalación. **Ajustes** → **Contenido y DLC** es la pantalla que sabe lo que tienes.
- **«Un evento especial no me deja entrar, pero una cita normal en ese circuito sí funciona»** - las citas normales reciben un circuito suplente; los eventos no. Un evento es su propio circuito y su propio coche.
- **«Al empezar no se bloqueaba nada y ahora se me están bloqueando citas»** - en ese primer arranque la app no había visto tu instalación, así que no bloqueaba nada. Lo que estás viendo ahora es el estado real.
- **«Campeonatos sigue mostrando el circuito original de una cita que Carreras dice que está Bloqueada»** - esa vista imprime el calendario tal y como se escribió. El bloqueo, y la entrada, viven en **Carreras**.
- **«Puse un pack en No y quiero recuperarlo todo»** - pon la fila en **Auto**. La detección vuelve a mandar y las sustituciones y bloqueos que causó desaparecen.

## Ver también

- [El Árbol](ES-Tree)
- [Carreras](ES-Race)
- [Campeonatos](ES-Championships)
- [Garaje](ES-Garage)
- [Ajustes](ES-Settings)
- [Eventos especiales](ES-Special-Events)
- [Circuitos ficticios](ES-Fictional-Tracks)
- [Series y épocas](ES-Series-And-Eras)
- [Rivales y parrillas](ES-Rivals-And-Grids)
- [El mercado de pilotos](ES-The-Driver-Market)
- [Resolución de problemas](ES-Troubleshooting)

---

[English](DLC-And-Missing-Content) · **Español** · [Português](PT-DLC-And-Missing-Content) · [Italiano](IT-DLC-And-Missing-Content) · [Deutsch](DE-DLC-And-Missing-Content) · [Français](FR-DLC-And-Missing-Content) · [Русский](RU-DLC-And-Missing-Content) · [한국어](KO-DLC-And-Missing-Content)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

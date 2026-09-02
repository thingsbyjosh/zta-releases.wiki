# El reloj y el calendario

Tu carrera deportiva corre sobre un calendario real con fechas, y la fecha solo se mueve cuando la mueves tú.

## Dónde vive la fecha

**Carreras** es el calendario. Su cabecera pone **Series reales · Calendario** con la línea **Reloj continuo · gestiona tu agenda**, y la píldora de la derecha muestra el día de hoy: día de la semana, fecha y año. Pulsa esa píldora y la lista vuelve al día de hoy; la barra de acento etiquetada **HOY** marca ese mismo punto en la lista. **Inicio** repite la fecha junto a **Próximas carreras**.

Las fechas son fechas reales. Existen los años bisiestos, cada cita cae en un día de la semana real, y cuando una temporada da la vuelta, cada cita conserva su sitio en el mes en vez de su número: una carrera que cae el tercer domingo de junio sigue siendo el tercer domingo de junio el año que viene, aunque eso sea otra fecha.

La lista se agrupa por días, del más antiguo al más reciente, con el número y el mes en la columna izquierda. Los días pasados quedan por encima de **HOY**, apagados. Al final, tras un separador de **TEMPORADA {{year}}**, tienes un adelanto de las primeras citas del año que viene, cada una marcada **PRÓXIMA TEMPORADA**; están apagadas y no se pueden pulsar.

## El reloj solo lo mueves tú

El tiempo real no toca la fecha de tu carrera deportiva. Deja la app abierta una semana y sigue siendo el mismo día cuando vuelvas. Dos cosas la mueven: correr y saltar.

Terminar una cita mueve la fecha al día de esa cita. Si la cita que corres está semanas por delante de donde estabas, el reloj salta esas semanas contigo, y se aplica todo lo que viene más abajo sobre carreras perdidas.

Todo lo demás pasa por el mismo diálogo, **Saltar hacia delante en el tiempo**, al que se llega desde:

| Control | Dónde | Adónde lleva |
|---|---|---|
| **SIGUIENTE DISPONIBLE** | Cabecera de **Carreras**, y **Inicio** mientras estés inscrito en algo | La siguiente carrera en la que podrías entrar de verdad, o el primer día de la semana de decisión, si llega antes |
| **SIGUIENTE INSCRITA** | Cabecera de **Carreras** | La siguiente cita de una serie en la que ya estás |
| **IR A LA FECHA** | Cabecera de **Carreras**, tras los selectores de día / mes / año | La primera carrera en la fecha elegida o después de ella |
| **Saltar al año {{year}}** | **Carreras**, al acercarte al final de la lista | La primera cita de esa temporada |
| **IR A LA SIGUIENTE PRUEBA** | Una tarjeta de **RESULTADO DE TEMPORADA** | La siguiente cita de ese campeonato |
| **Ir a la siguiente prueba de este campeonato** | **Fin de temporada** | Lo mismo |

El reloj no va nunca hacia atrás. No hay ningún control que te lleve a ayer, el selector de año empieza en el año actual y llega hasta ocho años más adelante, y las listas de mes y de día se encogen para que no puedas elegir un día que ya ha pasado. Si consigues fijar uno igualmente, **IR A LA FECHA** se apaga y te lo dice: *Elige una fecha futura, no una que ya ha pasado.*

Dos detalles de **IR A LA FECHA** que se escapan con facilidad. Elegir una fecha no hace nada por sí solo: el diálogo lo abre el botón, así que puedes cambiar de idea en los selectores tantas veces como quieras. Y la fecha que eliges es un suelo, no un destino: si ese día no hay carrera, aterrizas en la primera carrera a la que puedas asistir después de esa fecha. El diálogo siempre nombra el día en el que vas a aterrizar de verdad, así que lee esa línea en vez de dar nada por hecho.

Aterrizas al inicio del fin de semana de carrera, no el día de la carrera. Una cita de **Karting y club** te deja el día de carrera; un fin de semana **Profesional** u **Oficial** te deja dos días antes. Es a propósito: llegas a tiempo de inscribirte, no la mañana de una carrera que ya te has perdido. Un salto siempre mueve el reloj al menos un día y nunca más allá del día de carrera, así que un fin de semana ya empezado te deja dentro de él.

## El diálogo de salto, línea a línea

Hacen falta dos clics a propósito. La primera pantalla te dice lo que cuesta el salto, y solo la segunda mueve algo.

La primera línea es siempre **Aterrizas el {{weekday}} {{date}} de {{year}}.** Debajo, cuando corresponde:

- **Eso cruza a una temporada nueva.** El cambio de año y todo lo que trae consigo ocurre dentro de este salto. Ver [Fin de temporada](ES-Season-Rollover).
- **Vas a saltarte la semana de decisión del {{date}}, cuando se reparten los asientos en juego. Se decide sin ti.** La semana se resuelve igual en su fecha; tú simplemente lees el resultado al llegar.
- **Carreras que te vas a perder**, un bloque rojo que lista cada cita que te saltarías, agrupada por clase, cada una con su serie, su circuito y su fecha.

Si no te fueras a saltar nada, sale **De aquí a esa fecha no estás inscrito en nada. No pierdes nada por saltar.** en su lugar.

**Continuar** te lleva a **¿Saltar al {{weekday}} {{date}} de {{year}}? Esto no se puede deshacer.**, y **Confirmar salto** es el clic que mueve el reloj. **Atrás** vuelve a la primera pantalla.

Puede decir otras dos cosas. **Ahora mismo no hay ninguna carrera por delante a la que saltar.** significa que no se ha resuelto nada: en **SIGUIENTE INSCRITA** suele querer decir que no estás inscrito en nada, y en **SIGUIENTE DISPONIBLE**, que no queda ni una carrera ni una semana de decisión por delante. **El salto no se ha completado. Inténtalo otra vez.** es un comando fallido, no una regla; vuelve a pulsar el botón.

## Lo que cuesta una carrera perdida

El aviso lo dice sin rodeos: *Estas carreras contarán como ausencia. Cada una supone un DNF en la clasificación, un golpe a tu reputación y una penalización de contrato. Si te pierdes suficientes, te arriesgas a perder el asiento antes de que acabe la temporada.*

Lo que pasa por debajo es que la cita se corre sin ti. Los pilotos de la IA la corren, la tabla del campeonato recibe sus puntos, y a ti te apuntan el último sin ninguno, con la marca **DNF**. Esa cita ya no está; no hay manera de volver a ella.

El resto depende de si detrás de ese asiento hay un contrato. Una cita a la que te obliga un contrato además te baja el Rating y cuenta en tu contra en la temporada con el equipo, y cuando acumulas suficientes, el contrato se rompe solo, lo que cuesta puntos de reputación y una indemnización encima. Una cita en la que entraste con tu dinero te cuesta la clasificación y nada más.

Hay una palabra de ese aviso que conviene corregir, porque es la misma confusión que comete la app en su esquina superior derecha. El número que mueve una ausencia carrera a carrera es tu **Rating**, el de cuatro cifras. La esquina de la app muestra ese número de cuatro cifras bajo la etiqueta **REP**, y esa etiqueta está mal: es tu Rating, no tus puntos de reputación. Se corregirá. Tus puntos de reputación son el número pequeño de **Mercado**, bajo **REPUTACIÓN**, y lo único de aquí que los toca es romper un contrato. [Glosario](ES-Glossary) tiene el reparto completo.

## Una carrera al día, y qué quiere decir «día»

Cuando un día tiene más de una tarjeta, la columna del día pone **Una carrera al día**. Significa lo que dice, y tiene dientes: corre una y la otra se convierte en un **DNF**.

Pero una cita no ocupa solo su día de carrera. Ocupa su fin de semana, y cuánto fin de semana ocupa depende de lo alto que esté la serie en la escalera, no de qué coches sean. **Paddock** imprime **NIVEL {{n}}** en cada serie y **Árbol** nombra esos mismos siete escalones, así que ahí es donde compruebas en qué fila cae un campeonato.

| Dónde está la serie | Días que ocupa |
|---|---|
| **Karting y club** | Solo el día de carrera |
| De **Base** a **Internacional** | El día anterior y el de carrera |
| **Profesional** y **Oficial** | El día de carrera y los dos anteriores |
| Cualquier cita de más de 24 horas | Casi toda la semana alrededor, sea cual sea el nivel |

Así que dos carreras en días distintos pueden solaparse igualmente, y ese es el motivo habitual de que aparezca un conflicto donde no esperabas ninguno. La única excepción en el otro sentido: dos citas en el mismo circuito y el mismo día siguen abiertas las dos si sus horas de inicio están lo bastante separadas para que te dé tiempo a las dos. Circuitos distintos el mismo día no funciona nunca, por muy separadas que estén las horas: no puedes estar en dos sitios.

Todo esto lo ves de tres maneras. Las citas que se solapan llevan la chapa ámbar **Solape**, la cabecera las cuenta bajo **TUS COMPROMISOS** como **{{enrolled}} inscritas · {{clashes}} solapes**, y pulsar una cita solapada te para con **Conflicto de calendario**: *Ya tienes {{series}} ese día. Correr esta marcará esa carrera como DNF. ¿Continuar?* Tus opciones son **Correr igualmente** o **Cancelar**. No se pierde nada hasta que eliges.

Después de correr, el resto de las citas de ese día en otros circuitos pasan a **En otro sitio** durante el resto del día. No vuelven: mueve el reloj y sencillamente se quedan atrás. Una segunda cita en el **mismo** circuito sigue admitiendo entrada si su hora de inicio deja hueco después de la que has corrido.

Las citas históricas están fuera de todo esto. Llevan **Tiempo libre · sin reloj**: no mueven la fecha, nunca solapan con nada ni nada solapa con ellas, así que una cita de legado puede caer el mismo fin de semana que una real sin costarte nada. Ver [Recuerdos](ES-Memories).

## Los contratos y tu calendario

Firmar te inscribe en la temporada entera de esa serie, con la inscripción cubierta por el equipo. Todas sus citas aparecen en tu calendario marcadas **Inscrito**, y todas ellas son ya carreras a las que se te espera.

Ahora bien, para qué temporada firmas es la parte que pilla a la gente. **Paddock** lo dice en su cabecera: **Fichas para {{year}}**. Firma durante la ventana de fichajes y ese año es el siguiente, así que el día que firmas no aparece nada en tu calendario: las citas llegan cuando el reloj cruza el 31 de diciembre. Solo un acuerdo para la temporada en la que ya estás te inscribe en el acto.

Una oferta cuya temporada solape con una temporada en la que ya estás lleva la chapa ⚠ **Conflicto de calendario**, y al pasar el ratón las lista: **Solapa con: {{list}}**. Lee la temporada entera y no solo la siguiente cita, así que un choque que no llega hasta agosto ya aparece marcado en febrero. Se dibuja en **Mercado**, no en la ficha de un asiento en **Paddock**, y solo se oculta en ofertas que ya has rechazado: una oferta pretendida o bloqueada por rating la sigue mostrando, apagada junto con el resto de la tarjeta.

La chapa tiene un punto ciego, y es justo el que importa. Pesa la oferta contra las citas que te **quedan este año**. Si firmas en septiembre, la mayor parte de la temporada ya ha pasado; si firmas en la semana de decisión, casi no queda nada con lo que chocar, y además el acuerdo es para el año que viene. Así que una oferta firmada en la ventana puede salir limpia y dejarte una agenda llena de solapes en marzo. Antes de firmar en la ventana, abre cada serie en **Campeonatos** y compara las fechas de las citas que hay bajo **LA TEMPORADA**.

Nada limita cuántos contratos tienes salvo que alguno sea en exclusiva. Cuatro contratos son cuatro calendarios completos superpuestos, y ningún diálogo va a impedirte montarlos uno a uno: cada firma solo comprueba las temporadas que ya tenías. Si después del cuarto la agenda parece imposible, esa agenda la has construido tú; la salida es una temporada de DNF o romper algo.

Y romper algo no despeja la agenda. Romper un contrato te quita el asiento, el sueldo y el equipo, y te cobra la indemnización y el golpe de reputación, pero la inscripción se queda. Esas citas siguen apareciendo como **Inscrito** el resto de la temporada, y saltárselas sigue escribiendo un **DNF** en la clasificación de ese campeonato. Lo que ya no hacen es dañar tu Rating ni costarte un asiento que ya no tienes.

Lo que sí lo despeja es el cambio de año. En el cambio solo vuelven inscritas, con la inscripción cubierta, las series contratadas que aún tengan temporada por delante. Todo lo que corrías con tu dinero empieza el año fuera de tu calendario, y vuelves a entrar entrando en una carrera.

## Pretemporada y las fechas del mercado

La franja de días lleva también las fechas propias del mercado, porque son días en los que quizá necesites estar presente aunque no haya carrera.

El 1 de septiembre tiene una fila propia marcada **Paddock abierto**: la ventana de fichajes está abierta desde ese día. La ventana en sí no se dibuja día a día —tres meses y medio de filas vacías enterrarían el calendario—, así que esa fila es todo lo que tienes de ella.

La semana de decisión sí se dibuja día a día, porque son los días que deciden tu próxima temporada. Empieza el 15 de diciembre, y cada día desde ahí hasta el final del año lleva **Los equipos están decidiendo**. Leerla como una semana es lo que despista: no se para a los siete días, llega hasta el 31 de diciembre.

Tu primera temporada corre su propio ciclo comprimido antes de todo eso. La ventana está abierta desde el primer día, así que el 1 de enero lleva **Paddock abierto**, y una semana de decisión de siete días corre desde el 15 de febrero. Esa sí se cierra a los siete días, y las marcas habituales del 1 de septiembre y del 15 de diciembre siguen estando más adelante en ese mismo año.

**SIGUIENTE DISPONIBLE** trata el primer día de una semana de decisión como un destino por derecho propio, así que si cae antes que la siguiente carrera en la que puedes entrar, ahí es donde para el salto. Sin asiento, esa es la única fecha del año en la que merece la pena estar presente, y esto es lo que impide que el salto la sobrevuele hasta enero.

Las ofertas envejecen mientras el reloj avanza, y un salto las envejece todas de golpe. Una tarjeta de oferta pone **Caduca en {{n}} sem** y su correo dice **{{n}} semanas para responder**; pasado eso queda como **Oferta caducada**, con el motivo detallado: *Se ha acabado el plazo para responder, así que este asiento ya no es tuyo* o *Esta oferta pertenece a una ventana de fichajes que ya se ha cerrado*. Saltar cuatro meses hacia delante para llegar a una carrera es también saltarse todas las ofertas abiertas que tenías en la mesa. Ver [El mercado de pilotos](ES-The-Driver-Market) y [Paddock](ES-Paddock).

Cruzar el 31 de diciembre siempre ejecuta el fin de temporada, en el acto, una vez por cada año cruzado. No hay manera de avanzar más allá y liquidarlo después. Ver [Fin de temporada](ES-Season-Rollover).

## Las pruebas especiales corren con otro reloj

El reloj de tu carrera deportiva es tuyo. Las **Pruebas especiales** corren con el tiempo real de nuestros servidores, y por eso sus tarjetas cuentan en días reales —**EMPIEZA EN {{count}} DÍAS**, **EN CURSO · {{count}} DÍAS**, **TERMINADO**— y por eso avanzar seis meses tu carrera no abre ni cierra ninguna. Como la ventana viene del servidor y no de tu máquina, tener mal el reloj del PC tampoco abre una prueba antes de tiempo ni la cierra tarde, y la cuenta atrás sigue corriendo bien mientras juegas sin conexión. Ver [Eventos especiales](ES-Special-Events).

## Si algo parece raro

- **«He cancelado mi contrato y las carreras siguen en mi calendario»**: así funciona. Romper un contrato quita el asiento, no la inscripción; esas citas siguen **Inscrito** hasta el cambio de año. Saltárselas sigue poniendo un **DNF** en la clasificación, aunque ya no toque tu Rating.
- **«El mercado no me avisó de que mi calendario iba a solapar»**: la chapa ⚠ **Conflicto de calendario** pesa la oferta contra las carreras que te quedan este año, y un acuerdo firmado en la ventana de fichajes es para el año que viene. En septiembre y diciembre apenas queda nada con lo que chocar, así que la chapa se calla y los solapes aparecen en marzo. Compara las fechas de las citas bajo **LA TEMPORADA** en **Campeonatos** antes de firmar.
- **«Me han puesto un DNF en una carrera en la que nunca entré»**: estabas inscrito en ella. Un contrato te inscribe en la temporada entera de esa serie, y la inscripción sobrevive al contrato.
- **«He firmado y no ha aparecido nada en mi calendario»**: mira el **Fichas para {{year}}** de la cabecera de **Paddock**. Un acuerdo de ventana es para la próxima temporada; sus citas llegan cuando el reloj cruza el 31 de diciembre.
- **«Dos carreras el mismo día y una se ha convertido en DNF»**: una carrera al día, y una cita ocupa su fin de semana entero, no solo su fecha. El diálogo de **Conflicto de calendario** nombró la carrera a la que renunciabas antes de que confirmaras.
- **«Estas dos están a días de distancia y la app las llama solape igualmente»**: cuanto más alto está la serie en la escalera, más fin de semana ocupa. Una cita **Profesional** u **Oficial** ocupa el día de carrera y los dos anteriores, y una cita de más de 24 horas ocupa casi toda la semana.
- **«He firmado cuatro acuerdos y ahora todos los fines de semana son un conflicto»**: nada limita cuántos contratos tienes salvo que alguno sea en exclusiva, y cada firma solo comprueba las temporadas que ya tenías. Compara los calendarios tú antes de firmar el siguiente.
- **«La semana de decisión sigue corriendo y ya es casi enero»**: la de diciembre va del 15 de diciembre al final del año, no siete días. Solo la del 15 de febrero de tu primera temporada se cierra a los siete.
- **«Salté a la siguiente carrera y volví sin asiento»**: la lista de **Carreras que te vas a perder** de la primera pantalla del salto es lo que cuesta ese salto. Suficientes citas contratadas perdidas terminan el contrato por sí solas.
- **«He elegido una fecha y no ha pasado nada»**: los selectores no saltan. Lo hace **IR A LA FECHA**, y se queda apagado hasta que la fecha está completa y es futura.
- **«IR A LA FECHA me ha dejado en otro sitio»**: la fecha es un suelo. Si ese día no hay carrera, aterrizas en la primera carrera posterior, y el diálogo nombra ese día antes de que confirmes.
- **«SIGUIENTE INSCRITA dice que no hay ninguna carrera por delante»**: no tienes ninguna inscripción con una cita todavía por correr. Usa **SIGUIENTE DISPONIBLE**, que mira todo aquello en lo que podrías entrar.
- **«Mi campeonato ha desaparecido el 1 de enero»**: solo pasan de año las series contratadas con temporada por delante. Una serie en la que entrabas con tu dinero empieza el año fuera de tu calendario; entra en una de sus carreras y vuelves a estar dentro.
- **«La prueba dice que quedan tres días y mi carrera va por agosto»**: las pruebas especiales corren con tiempo real, no con el de tu carrera deportiva. Tu fecha no afecta a sus ventanas.

## Ver también

- [Carreras](ES-Race)
- [Inicio](ES-Hub)
- [Contratos](ES-Contracts)
- [El mercado de pilotos](ES-The-Driver-Market)
- [Paddock](ES-Paddock)
- [Fin de temporada](ES-Season-Rollover)
- [Campeonatos](ES-Championships)
- [Recuerdos](ES-Memories)
- [Eventos especiales](ES-Special-Events)
- [Glosario](ES-Glossary)

---

[English](The-Clock-And-The-Calendar) · **Español** · [Português](PT-The-Clock-And-The-Calendar) · [Italiano](IT-The-Clock-And-The-Calendar) · [Deutsch](DE-The-Clock-And-The-Calendar) · [Français](FR-The-Clock-And-The-Calendar) · [Русский](RU-The-Clock-And-The-Calendar) · [한국어](KO-The-Clock-And-The-Calendar)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

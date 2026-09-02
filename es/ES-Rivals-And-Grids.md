# Rivales y parrillas

Quién se alinea contigo, cuántos son, a qué ritmo van y cómo corren.

## La parrilla se escribe antes de que arranque el juego

Cada clase que usa la carrera profesional tiene su propio pelotón de pilotos con nombre. La app escribe esos pelotones en `UserData\CustomAIDrivers`, dentro de tu carpeta de Automobilista 2, cada vez que pulsas **Jugar**, un instante antes de que Steam abra el juego.

Automobilista 2 lee esa carpeta una vez, mientras carga, y ya no vuelve a mirarla. Casi todo lo demás de esta página se deduce de ese único hecho. Un fichaje, una retirada, un límite nuevo de coches o un cambio de perfil de carrera llegan a la pista en el siguiente arranque, no en la siguiente carrera.

Cuando la app sabe que las alineaciones en pista se han quedado atrás, lo dice en la barra superior: **Las parrillas en pista están desactualizadas** — *Ha habido cambios de asiento desde que arrancó AMS2. El juego solo lee las parrillas al iniciarse, así que reinícialo para correr contra las alineaciones nuevas* —, con un botón **Reiniciar AMS2 ahora**. Nunca lo ofrece durante una carrera que ya has lanzado.

## Quién anda ahí fuera

En tu parrilla conviven tres tipos de piloto.

**El pelotón real de la serie.** Los que corrieron de verdad ese campeonato, con sus nombres y sus banderas. En las temporadas que vienen con alineación fija —tanto históricas como modernas—, cada piloto conserva además su dorsal y su librea todo el año, así que el coche de al lado no cambia de color de una ronda a otra. Esas alineaciones están ordenadas tal como acabó la temporada real, de modo que cuando hay que recortar una parrilla, los que se quedan fuera son los que peor clasificaron aquel año. Los nombres de equipo son los que usa Automobilista 2 para esos coches, no la marca del mundo real.

**La generación que crece contigo.** Un grupo de pilotos inventados empieza en karting el mismo año que tú y sube hasta donde le da su propio techo. Algunos llegan arriba contigo; otros se atascan en las copas menores y desaparecen. Cuatro de ellos te siguen de serie en serie y te escriben a **Correos**: Lucia Vega, Kenji Mori, Thiago Rocha y Amara Diallo. Lucia solo corre series modernas, así que una temporada de época no te la pondrá delante. Su talento es innato y no crece con los años: lo que crece es lo conocidos que son. Envejecen y se retiran contigo.

**Pilotos que inventa el mundo.** Los asientos que dejan libres las retiradas y los ascensos se rellenan desde abajo con novatos de diecisiete a veintidós años. Sus nombres se recombinan a partir de nombres y apellidos reales de la misma nacionalidad que la gente que ya corre esa serie, así que una serie brasileña produce novatos brasileños y no un nombre sacado de un bombo.

Puedes leer el reparto entero sin lanzar nada. **Paddock** muestra quién conduce dónde y hasta cuándo, y qué asientos están libres. **Tiempos** guarda la parrilla completa y los tiempos por vuelta de cada carrera que has corrido. **Campeonatos** tiene la tabla. **Perfil** muestra a tus rivales más directos con el cara a cara, y el ranking mundial.

## Nombres, banderas y dorsales

Cada piloto entra en el juego con un nombre y un código de país. Automobilista 2 tira sin decir nada cualquier código que no reconozca, y ese piloto acaba corriendo bajo la bandera equivocada. Por eso todos los países se comprueban antes de escribir una parrilla, y las grafías alternativas habituales de un país se traducen al código que el juego sí entiende.

La valoración que aparece junto al nombre de un rival en **Perfil** y en el ranking mundial está en la misma escala que la tuya. Una etiqueta que conviene tener clara mientras lo lees: la esquina superior derecha muestra **REP** seguido de un número de cuatro dígitos, y ese número es tu Rating, no tus puntos de reputación. La etiqueta está mal puesta y se corregirá. Tus puntos de reputación son la cifra pequeña de **Mercado**, bajo **REPUTACIÓN**; consulta [Glosario](ES-Glossary).

Si la app llega a mostrarte un código donde debería haber un nombre, se trata de un piloto que el mundo inventó para tapar un asiento vacío y cuyo nombre no llegó a construirse. Solo existen a partir de tu segunda temporada, cuando empiezan las retiradas, y por eso nadie ve esto en la primera. Merece la pena reportarlo: consulta [Reportar un fallo](ES-Reporting-A-Bug).

## Cuántos coches

Cada clase corre con el tamaño del campeonato que representa, y lo decide un solo número: las plazas que pide la carrera y los pilotos escritos en el fichero de parrilla son siempre la misma cantidad. Eso importa más de lo que parece. Con pocos nombres, el juego rellena el resto de la parrilla con su IA genérica. Con demasiados, el juego elige cuáles de los nuestros conducen, y lo hace distinto en cada ronda, así que el campeonato no lo correría la misma gente toda la temporada.

Hay dos cosas que recortan esa cifra. Una clase no puede sacar más coches que libreas tiene —no puedes alinear un coche que nadie ha pintado— ni más que gente hay disponible para sentarse en ellos, así que una clase con un campeonato enorme puede acabar corriendo con un pelotón más pequeño.

La pantalla previa a la carrera te da la respuesta antes de salir: **Parrilla** y el número, en la misma línea que el nombre del circuito. Cada tarjeta de carrera en **Carreras** lo lleva también.

**Ajustes** → **Rendimiento** → **Máximo de coches en pista** es cosa tuya, y es un ajuste sobre tu PC más que sobre las carreras: **Sin límite**, 32, 24, 20 o 16. *Las parrillas más grandes se recortan a este número. Las más pequeñas se dejan tal cual, y un fin de semana multiclase reparte el límite entre sus clases.* Surte efecto en el siguiente arranque: al cambiarlo, la nota se pone ámbar y lo avisa, y te dice que reinicies el juego si lo tienes abierto.

Un fin de semana multiclase cuenta como una sola reunión, no como varios campeonatos apilados: el total es el de la reunión, repartido a partes iguales entre las clases presentes, y la clase que menos coches puede sacar limita la parte de todas. Con apenas un puñado de plazas por clase en una reunión de cuatro clases, no todos los habituales entran en todas las carreras. Eso es el endurance.

Una plaza de la parrilla es tuya. Cuando firmas por un equipo ocupas uno de sus coches, así que el piloto que lo llevaba deja de correrlo: tu librea se cambia por una libre, lo que mantiene el pelotón completo. Si no hay ninguna libre, se queda como estaba, porque una plaza vacía la ocupa un coche de IA genérica y eso es peor.

## A qué ritmo van

La forma de un pelotón la deciden dos cosas independientes. La clase decide lo ancho que es; los pilotos deciden el orden dentro.

Cada clase tiene su propia horquilla: cuánto más lento rueda el último coche que el primero. Una escuela monomarca de principiantes llega estirada; un pelotón profesional llega pegado. La parrilla se reparte por esa ventana según el puesto: el as arriba del todo, la zona media en el punto medio real de la clase, el farolillo rojo en el suelo de la clase. El estado de tu mundo decide quién ocupa cada sitio, nunca cuánto se ralentiza el pelotón, así que una parrilla de principiantes ofrece la misma pelea en una partida de cinco temporadas que el primer día.

El coche también cuenta, y el coche es del equipo, no del piloto. Los dos coches de un equipo llevan exactamente el mismo material, así que no existe eso de que tu compañero se lleve el bueno, y un piloto del montón con buen material acaba por delante de uno mejor con material flojo. En una monomarca —Carrera Cup, los Caterham, el ARC Camaro— esa diferencia es cero por definición: todos los coches son idénticos y solo los separa el piloto. En una época de constructores libres la horquilla es enorme y en la misma parrilla conviven coches buenos y malos. La fiabilidad va por ese mismo eje, así que la frecuencia con la que ves un abandono depende de lo que lleve el pelotón.

Por encima de todo eso está el número de dificultad, que es el que mueve todo a la vez: súbelo y el pelotón entero es más rápido y va más junto; bájalo y esa misma parrilla se estira. Ese número vive en **Ajustes** → **Dificultad**; consulta [Dificultad e IA adaptativa](ES-Difficulty-And-Adaptive-AI).

## Cómo corren

Los rivales no son un mismo piloto copiado parrilla abajo. Cada uno lleva su propia agresividad, su defensa, su regularidad, su tasa de errores, sus salidas, su ritmo en mojado, su cuidado del neumático, su objetivo de combustible y la vuelta en la que se cambia a lluvia. Esa última pareja es lo que evita que el pelotón entero pare en la misma vuelta y se calce lluvia en la misma vuelta.

**Ajustes** → **Agresividad de la IA** —*Cuánto atacan y defienden los rivales*— ofrece **Auto**, **Baja**, **Media**, **Alta** y **Máxima**, y su propia nota dice *Auto escala con tu fase de carrera profesional (cuanto más subes, más dura es la pelea). Un valor fijo se aplica a todas las carreras; los tests de acceso corren siempre con la IA al máximo.*

Merece la pena entender qué hace ese control, porque pilla a mucha gente. Es la agresividad global del juego, y el juego la usa para reasignar la agresividad que lleva cada piloto, no para desactivar el ataque. Por encima de **Media**, esa reasignación aplana a todo el mundo: en **Máxima** todos los rivales acaban igual de agresivos y el carácter escrito en la parrilla deja de existir. **Media** es el único ajuste que conserva el rango completo, y por eso **Auto** nunca sube de ahí.

Por debajo de eso, a ningún rival se le escribe con agresividad cero, y es a propósito. Un pelotón que nunca ataca es una procesión, y atacar poco combinado con defender a muerte es justo la mezcla que hace imposible adelantar. Así que **Baja** te compra una parrilla más tranquila, no una pasiva, y alguien te va a entrar por dentro igual.

Las entradas desesperadas también salen de los errores, que son un dial aparte y lo pone la app por ti: al máximo en las categorías bajas, un escalón menos en la élite. Es deliberado: un rival que nunca bloquea una rueda no está corriendo. Lo que pongas en los menús de Automobilista 2 no sobrevive, porque la carrera se reconstruye al lanzar. Si prefieres conservar tus propios números, pon la fila **Dificultad IA** de **Ajustes** → **Configuración de carrera** → **Auto o Heredado** en **Heredado**: *Auto: la habilidad, la agresividad y los errores salen de tus ajustes de Dificultad de arriba. Heredado: se aplica la fuerza de IA que hayas puesto en el juego. Los tests de acceso siguen forzando la IA máxima.*

Las banderas azules dependen del coche. Los monoplazas ceden antes que los coches cerrados ante un coche que va a doblarlos. En un fin de semana multiclase, la clase lenta no cede en absoluto: mantiene su trazada. Con la clase rápida llegando sin parar, una clase lenta que se aparta cada vez acaba sola en la grava.

## Combustible, neumáticos y paradas de la IA

La IA vive bajo los mismos multiplicadores de desgaste y consumo que tú. **Ajustes** → **Configuración de carrera** contiene **Multiplicadores automáticos de carrera** —*Escala el desgaste de neumáticos y el consumo según la duración de cada carrera*—. Sube **Desgaste de neumáticos** y **Consumo de combustible** en las carreras cortas para que la estrategia siga significando algo, y devuelve tu ajuste global cuando acaba la carrera.

El repostaje solo está prohibido donde lo prohibía el reglamento real. El motivo es directo: prohibir el repostaje es una regla dura que ata también a la IA, y un rival que se queda sin gasolina simplemente se para en pista. En el resto de casos está permitido, lo que no obliga a nadie a parar: un sprint sin parada obligatoria sigue sin ver a nadie entrar en boxes. Si hay parada obligatoria, cuántos neumáticos hay que cambiar y cuál es el límite de velocidad en el pit lane salen de la serie y del formato de la ronda: una ronda de endurance añade siempre la parada y permite repostar; una de sprint quita la parada obligatoria. La pantalla previa a la carrera enumera lo que se aplica antes de salir; consulta [Clima y formato de carrera](ES-Weather-And-Race-Format).

## Tus propios ficheros de Custom AI

Si ya tenías ficheros en `UserData\CustomAIDrivers`, la app no los destruye. La primera vez que toca una ranura aparta tu fichero y lo guarda; a partir de ahí solo sobrescribe los suyos. Una ranura que estaba vacía queda marcada como nuestra, así que un fichero escrito por nosotros no puede acabar haciéndose pasar por el tuyo original. Si la copia de seguridad no se puede hacer, no se escribe nada para esa clase: mejor una clase sin nuestra parrilla que tú sin tu fichero.

**Restaurar originales** lo deshace. Está en el pie de la pantalla **Jugar**, junto al interruptor **Poca RAM (experimental)**. Pasa el ratón por encima y el aviso dice exactamente qué hace: *El mod de carrera escribe sus propias parrillas de IA en UserData\CustomAIDrivers y hace copia de cualquier fichero que ya tuvieras. Esto restaura tus originales y quita los ficheros del mod. Cierra AMS2 primero; el mod volverá a escribir sus parrillas la próxima vez que juegues.*

Hacen falta dos pulsaciones: el botón y luego **Confirmar restauración**. Automobilista 2 tiene que estar cerrado. Con el juego abierto sale *Cierra Automobilista 2 primero — sus ficheros están en uso mientras el juego corre* y no se toca nada; y si la app no puede saber si el juego está abierto, se niega igual en vez de adivinar. Cuando sale bien, informa de cuántos ficheros tuyos han vuelto y cuántos de los nuestros se han quitado.

Dos cosas al respecto que sorprenden. Restaura hasta el siguiente arranque: pulsar **Jugar** vuelve a escribir las parrillas, porque en eso consiste construir tu carrera. Y solo toca las ranuras que llevan nuestra marca: un fichero de esa carpeta que no hayamos escrito nunca se borra. Para librarte de las parrillas de forma definitiva, desinstala: consulta [Actualizar y desinstalar](ES-Updating-And-Uninstalling).

Un pack de libreas que además traiga pilotos de IA se trata igual. Instálalo desde **Skins** y solo entran las skins: *Este pack también incluye pilotos de IA — solo se instalan las skins; de los pilotos se encarga tu carrera.*

## Cuando el juego tira la parrilla en silencio

Automobilista 2 ata cada piloto a un coche por el nombre de la librea. Si ese nombre no coincide con una librea realmente instalada, el juego descarta la entrada completa de ese coche y mete a uno de sus pilotos, con habilidades por defecto. No hay error ni aviso: la carrera se corre, y lo único que notas es que la IA va rara.

Hay dos causas y necesitan arreglos distintos.

| Qué ha pasado | Qué hacer |
|---|---|
| Un pack de libreas ha renombrado las libreas a las que apunta la parrilla | Quita o desactiva el pack, lanza otra vez desde la app y reinicia Automobilista 2 |
| El circuito usa otro kit aerodinámico, así que la clase tiene otro nombre | La parrilla se escribe para todas las variantes aerodinámicas que conocemos; si sigue pasando, reporta el nombre de la clase para que se añada la variante |

La segunda es el motivo por el que circuitos de poca carga como Monza y Le Mans, y los óvalos, salían antes con un pelotón genérico: el coche cambia de carrocería, el juego busca la parrilla bajo ese otro nombre y, al no encontrar nada, tira de sus propios pilotos.

El mod compara la parrilla real con la que escribió, en pista, en cada carrera. Necesita al menos cuatro coches que pueda juzgar —el tuyo y el coche de seguridad no cuentan— y solo se queja cuando menos de la mitad son nuestros, así que una parrilla corta o un genérico suelto no te van a asustar. Cuando sí se queja, anota cuál de las dos causas es, los nombres de los pilotos intrusos y el arreglo, en el registro de soporte. **Ajustes** → **Soporte** → **Registro de actividad** tiene el botón **Ver registro**, que abre la carpeta de registros.

## Si algo parece raro

- **«El mismo piloto está dos veces en la parrilla»** - en una clase de la carrera profesional cada persona aparece una vez, y en un fin de semana multiclase quien ya corre en una clase más rápida se queda fuera de la lenta. La clasificación puntúa a un piloto una vez por ronda, con su mejor resultado, aunque una parrilla lo liste varias veces. Una clase que la carrera profesional no usa no tiene campeonato detrás: su parrilla repite un reparto corto entre las libreas y añade un número para que los nombres no se repitan, y de ahí sale un duplicado con un número detrás.
- **«Los nombres de la carrera no son los que muestra la app»** - el juego está corriendo la parrilla que leyó al arrancar. Reinicia Automobilista 2 desde la app. Si los nombres en pista son los pilotos propios del juego y no los nuestros, la parrilla se descartó: mira la tabla de arriba.
- **«Un rival aparece como un código en vez de un nombre»** - es un piloto que el mundo inventó para tapar un asiento que dejó libre una retirada, así que aparece a partir de tu segunda temporada. Su nombre no llegó a construirse. Repórtalo con la temporada y la serie.
- **«La app anunció una parrilla y salió otra»** - comprueba, en este orden: si el juego se ha reiniciado desde tu último fichaje, si **Máximo de coches en pista** ha cambiado desde el último arranque, y si la clase es una de esas en las que el juego sustituyó a nuestros pilotos por los suyos.
- **«La agresividad está en Baja y me siguen entrando a lo loco»** - **Baja** reasigna lo duro que ataca el pelotón; no desactiva el ataque, y ningún rival se escribe pasivo. Los errores son un dial aparte, y están al máximo en las categorías bajas a propósito. Para usar tus propios números, pon la fila **Dificultad IA** de **Ajustes** → **Configuración de carrera** → **Auto o Heredado** en **Heredado**.
- **«Todos los rivales atacan igual»** - **Agresividad de la IA** está en **Alta** o **Máxima**. Por encima de **Media** el juego aplana el carácter de cada piloto.
- **«Restaurar originales no funciona»** - Automobilista 2 tiene que estar completamente cerrado, y el botón pregunta dos veces. Si dice que el juego está abierto y tú crees que no, ciérralo desde Steam y vuelve a intentarlo.
- **«Restauré mis ficheros y las parrillas del mod han vuelto»** - pulsar **Jugar** las vuelve a escribir. La restauración está funcionando como debe; lo que las quita de forma permanente es desinstalar.
- **«Hay coches de IA parados en pista sin combustible»** - esto lo provocan dos cosas. Una prohibición de repostar ata también a la IA, y solo debería existir en series donde las reglas reales lo prohibían; en cualquier otra, repórtalo con la serie. Si no, comprueba **Fuel Usage** en las **Options** → **Gameplay** del propio Automobilista 2: un multiplicador alto que quedó de otra sesión vacía todos los depósitos, el tuyo incluido.
- **«El pelotón entero para en la misma vuelta»** - no debería. El objetivo de combustible y el cambio a lluvia son de cada piloto. Reporta la clase.

## Ver también

- [Dificultad e IA adaptativa](ES-Difficulty-And-Adaptive-AI)
- [El mundo vivo](ES-The-Living-World)
- [Paddock](ES-Paddock)
- [Tiempos de carrera](ES-Times)
- [Libreas y packs de skins](ES-Skins-And-Liveries)
- [DLC y contenido que falta](ES-DLC-And-Missing-Content)
- [Clima y formato de carrera](ES-Weather-And-Race-Format)
- [Ajustes](ES-Settings)
- [Actualizar y desinstalar](ES-Updating-And-Uninstalling)
- [Resolución de problemas](ES-Troubleshooting)
- [Glosario](ES-Glossary)

---

[English](Rivals-And-Grids) · **Español** · [Português](PT-Rivals-And-Grids) · [Italiano](IT-Rivals-And-Grids) · [Deutsch](DE-Rivals-And-Grids) · [Français](FR-Rivals-And-Grids) · [Русский](RU-Rivals-And-Grids) · [한국어](KO-Rivals-And-Grids)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

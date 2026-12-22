# Dificultad e IA adaptativa

El nivel de IA con el que sale cada carrera: de dónde sale el número, qué lo mueve por su cuenta y cómo recuperar el mando.

## Un solo número, entre 70 y 120

Toda esta página trata de una sola cifra: la fuerza de la IA que el mod escribe en tu carrera. Va de 70 a 120 —el raíl del deslizador de calibración, y el mismo sobre el que se dibuja cada fila de **Dificultad por categoría**—, y el mod nunca escribe nada fuera de ahí.

En **Ajustes** → **Dificultad** decides cómo se elige esa cifra. Lleva el subtítulo *Define el desafío general* y contiene seis tarjetas: **Fácil**, **Media**, **Difícil**, **Extrema**, **Adaptativa** y **Fija**.

Siempre puedes comprobar con qué número salió una carrera sin fiarte de nada de lo que dice esta página. Mientras el mod está escribiendo tu carrera, el panel que dibuja sobre el juego muestra **DIFICULTAD IA** con la cifra, y detrás el valor de agresividad como `agr`. Y **Ajustes** → **Soporte** → **Registro de actividad** → **Ver log** abre la carpeta donde viven tus registros. Allí queda anotado cada cambio de dificultad, con la categoría, el número de antes y el de después.

## Los seis modos

| Tarjeta | Qué fija el número | Dónde cae |
|---|---|---|
| **Fácil** | El nivel de la serie en la que entras | 70 a 80 |
| **Media** | El nivel de la serie en la que entras | 80 a 90 |
| **Difícil** | El nivel de la serie en la que entras | 90 a 100 |
| **Extrema** | El nivel de la serie en la que entras | 100 a 120 |
| **Adaptativa** | Tu propio ritmo, guardado por categoría | 70 a 120 |
| **Fija** | Tú | 70 a 120 |

Los cuatro preajustes son una rampa dentro de su propia banda. Una serie de nivel 1 recibe el suelo de la banda y una de nivel 7 el techo, con los niveles intermedios repartidos por igual. El nivel que cuenta es el de la serie, no el tuyo: es el **TIER N** que aparece impreso en cada serie en **Paddock**, y los niveles **L1** a **L7** del **Árbol**. El año del calendario no entra en el cálculo, así que un preajuste no se endurece porque haya terminado una temporada. Se endurece cuando corres más arriba en la escalera.

Eso explica también el suelo con el que se topa mucha gente. **Media** empieza en 80 y nunca baja de ahí, porque 80 es el suelo de su banda. **Fácil** es el preajuste que corre por debajo de 80. **Adaptativa** y **Fija** sí llegan a 70.

**Fija** es la que ignora todo lo demás. Al seleccionarla, la tarjeta despliega un deslizador que arranca en 90, y el valor en el que lo dejes es el que corre en todas las carreras: el mismo número en una monomarca de novatos que en un prototipo oficial, pasen lo que pasen tus resultados.

Una cosa que las tarjetas prometen de más. Las descripciones de los preajustes hablan de ayudas, daños y penalizaciones —*IA amable, todas las ayudas, sin daños*, *IA al máximo, sin ayudas, daños completos y penalizaciones estrictas*—. El modo solo escribe el número de la IA. Las ayudas, los daños y las penalizaciones se quedan exactamente donde las hayas dejado en las opciones de AMS2, en todos los modos.

## Dificultad adaptativa

**Adaptativa** es el modo en el que queda un perfil nuevo después de la carrera de calibración, y es el único que aprende.

### No es un número, es uno por categoría

La cifra grande de la tarjeta **Adaptativa** es tu nivel: la media de las categorías en las que has corrido de verdad, un voto por categoría, más tu **Ajuste manual**. La propia tarjeta lo dice: *Tu nivel: la media de tus categorías.*

El número con el que sale una carrera es el de esa categoría, más el mismo ajuste. Por eso las dos cifras casi nunca coinciden, y ese es el motivo habitual de que la app y el juego parezcan contradecirse.

Pasa el ratón por el número grande y se despliega **POR CATEGORÍA**, con una fila por categoría: su número, a qué distancia queda de tu nivel y sobre cuántas carreras se apoya. **Ver más** abre **Dificultad por categoría**, el panel completo, con cada categoría dibujada sobre el mismo raíl de 70 a 120 y una marca en tu nivel, para que veas de un vistazo cuáles quedan altas y cuáles bajas.

Una categoría en la que nunca has corrido no tiene número propio. Toma prestado tu nivel. En el desplegable **POR CATEGORÍA** su fila dice *de la comunidad · aún sin correr* donde iría el número de carreras; en **Dificultad por categoría** aparece marcada como **SEMBRADA** y su cifra lleva un `≈`. En cuanto la corras una vez, empieza a llevar la suya.

Una categoría que corres por primera vez parte de tu número habitual más la mayor parte de lo que otros jugadores necesitaron en sus primeras carreras allí, medido a partir de datos de carreras compartidos. La TSI Cup y el karting empiezan 8 puntos más arriba, la Copa Uno 1 más arriba, y los coches TC60S 3 o 4 más abajo. Tu primera temporada busca que vayas segundo o tercero, lo bastante cerca para ganar algunas carreras, y en tus tres primeras carreras en cada categoría se ajusta más rápido, hasta 16 puntos por carrera en cualquier sentido. A partir de la cuarta, y desde tu segunda temporada, se mueve hasta 8 puntos por carrera, y una carrera fuera de lo normal solo cambia el número si aceptas la oferta.

### Qué le enseña una carrera

Solo el tiempo por vuelta. La referencia es la IA que pelea por el podio en tu misma clase, y la señal es cuánto se separa tu mejor vuelta de la suya. Dónde acabaste, cuántos puntos sumaste y cuánto cobraste no entran en el cálculo.

Una carrera no enseña absolutamente nada cuando ocurre cualquiera de estas cosas:

- No terminaste. Abandonar no dice nada del ritmo.
- No marcaste ninguna vuelta válida.
- Menos de tres rivales de tu propia clase marcaron vuelta. En una carrera multiclase solo cuenta la tuya.
- Era una prueba, un **Test de superlicencia** o la carrera de calibración.

- **Dificultad IA** estaba en **Heredado** en **Ajustes** → **Configuración de carrera**, así que el mod no sabe con qué número corrió la carrera.
- No estás en **Adaptativa**. Los preajustes y **Fija** congelan todas las categorías donde estén.

Una carrera en mojado mueve el número igual que una en seco, y el número baja tan rápido como sube.

El registro anota cuál de ellas fue. Una categoría bloqueada no está en esa lista: la carrera sigue contando y tu vuelta se sigue midiendo, solo que el número no se mueve.

Una carrera suelta tampoco mueve una categoría por sí sola. Cada una decide sobre sus carreras recientes y no sobre el último resultado, así que una mala tarde en un circuito que no conoces queda en minoría. La excepción es una carrera claramente perdida: cuando te han sacado una diferencia grande, la corrección entra de golpe en vez de esperar dos fines de semana más para confirmarse.

### Ajuste manual

**Ajuste manual** vive dentro de la tarjeta **Adaptativa** una vez la seleccionas: botones de menos y más alrededor de un número con signo, de -10 a +10. Se aplica encima de todas las categorías, y es un desplazamiento deliberado, no una corrección: el mod sabe que lo has pedido tú y no intenta desaprenderlo.

Úsalo cuando el modo tenga el número bien y aun así quieras correr por encima o por debajo.

### Bloqueos

**Ver más** → **Dificultad por categoría** tiene un candado en cada fila y un interruptor **Bloquear todas** arriba.

Una categoría bloqueada deja de moverse. Sus carreras siguen contando para todo lo demás —dinero, XP, el campeonato, tu valoración— y el candado no congela tu **Ajuste manual**, que se sigue aplicando encima. El panel lo dice al pie: *El bloqueo congela lo que aprende el modo. Tus carreras siguen contando, el ajuste manual se sigue aplicando y la categoría sigue contando para tu nivel.*

Una categoría sembrada no se puede bloquear por su cuenta, y su candado aparece gris con el motivo: no tiene número propio que congelar, porque todavía va siguiendo tu nivel. **Bloquear todas** sí la cubre, y con **Bloquear todas** activado, una categoría que estrenes arranca en tu nivel y se queda ahí.

## Después de la carrera

**Resultados** tiene dos tarjetas sobre la dificultad, y hacen cosas distintas.

**Qué tal se te ha dado** pregunta *¿Qué tal el ritmo de la IA en esta carrera?* en una escala de cinco pasos, de **Muy fácil** a **Muy difícil**, con motivos opcionales debajo: *Iban muy agrupados*, *Iban dispersos, sin pelea*, *Conducían como robots*, *Todos pararon en la misma vuelta*, *Nunca defienden ni adelantan*, *La salida y la primera vuelta*, *Su ritmo en mojado*, *Fue cosa de mi coche o de mi día, no de ellos*. Marcar la escala ya es la respuesta; el botón **Enviar** solo confirma que está guardada.

Su efecto sobre tu partida es pequeño a propósito. Solo cuentan los dos extremos, solo cuando das el mismo dos veces seguidas en la misma categoría, y entonces mueve esa categoría un único punto. Cualquier respuesta intermedia no cambia nada en local, y una categoría en la que aún no has corrido no tiene número propio que empujar, así que allí la respuesta solo viaja. En un preajuste o en **Fija** no mueve nada, y la tarjeta te dice adónde va: *Tu respuesta sale con esta carrera cuando salgas de esta pantalla*, o *El envío está desactivado, así que esto se queda en tu máquina y solo afina tu partida*.

**Distancia poco habitual** es la objetiva, y solo aparece cuando la diferencia fue demasiado grande para creérsela. Dice *Has rodado un X% más rápido que la IA que peleaba por el podio. Demasiada diferencia como para tomarla al pie de la letra: puede ser el circuito o la clase, no tu nivel*, y ofrece el nivel que pondría si se creyera la carrera: **Ponerla en 96** frente a **Ha sido algo puntual**. Funciona igual al revés: cuando la IA fue la más rápida, la tarjeta abre con *La IA que peleaba por el podio ha rodado un X% más rápido que tú*.

Lee la línea de debajo antes de cerrar la pantalla. Cuando dice *Si no respondes, esta carrera no contará para la dificultad adaptativa*, el mod no ha aplicado nada y está esperándote: rechazar, ignorarla o cerrar el juego dejan la categoría exactamente donde estaba. Es deliberado, porque la causa habitual de una diferencia salvaje es un coche roto o un neumático destrozado, no una dificultad equivocada, y un accidente no debería costarte varios fines de semana limpios de remontada.

La oferta nunca se arma en una categoría bloqueada.

## Agresividad y errores

Son ajustes aparte, y ninguno de los dos es el número de dificultad.

**Agresividad de la IA**, dentro de **Dificultad** en **Ajustes**, tiene cinco botones: **Auto**, **Baja**, **Media**, **Alta** y **Máxima**. **Auto** se queda en **Media** en todos los peldaños de la escalera, y no es un descuido.

Conviene saber por qué antes de tirar de **Alta**. Cada rival de tu parrilla lleva su propia agresividad, sacada de su ficha de piloto: unos defienden a muerte, otros ceden. El deslizador global de agresividad de AMS2 no suma sobre esos valores, los sobrescribe. En **Máxima**, todos los pilotos de la parrilla quedan clavados en agresividad total; en **Alta** se les comprime en una franja estrecha cerca del techo; y solo de **Media** para abajo cada rival conserva el carácter que le tocó. Sube el valor y tendrás un pelotón de atacantes idénticos.

Así que **Baja** no desactiva el contacto. Baja lo duro que ataca y defiende el conjunto; el rival al que se escribió agresivo sigue siendo el coche más agresivo de la pista. Y hay una carrera que ignora el ajuste por completo: un **Test de superlicencia** corre siempre con agresividad máxima, con la IA a 120 y con los errores de la IA del juego desactivados, porque está pensado para que ganarlo cueste.

Los errores tampoco son tuyos mientras **Dificultad IA** esté en **Auto**. El mod escribe el ajuste de errores de la IA de AMS2 en cada carrera: el máximo en series hasta nivel 4, un escalón menos de nivel 5 en adelante. Los eventos especiales son la excepción: cada evento fija el suyo, y el que no lo dice corre con el ajuste **x2** del juego. Los rivales bloquean ruedas, se van largos y regalan posiciones más a menudo en las categorías de abajo que en la élite, y eso es parte de lo que hace que el pie de la escalera se sienta como el pie de la escalera. Si prefieres conservar tu propio valor, pon **Dificultad IA** en **Heredado** dentro de **Ajustes** → **Configuración de carrera**; pero eso entrega el bloque entero, dificultad incluida, y entonces la categoría no aprende nada.

Hay un número por categoría, lluvia incluida. En lluvia corres con el número de tu categoría, y la diferencia entre pilotos sale de la habilidad en mojado de cada uno; con lluvia fuerte, la TSI Cup y el karting tienen en cuenta lo distinta que conduce la IA allí.

## Cuánto vale la dificultad

El nivel al que corres no son puntos gratis. Cada rival vale más valoración cuando la IA está alta, así que la misma victoria paga una subida mayor, y la reputación que da terminar en los puntos también escala con el nivel de la IA. El premio en metálico y la XP no se mueven con él: esos dependen de la serie, del pelotón y de dónde acabes.

Ese rating es el número de la esquina superior derecha de la app, bajo tu nombre, con la etiqueta **RATING**. Los puntos de reputación son una cifra aparte, en la tarjeta **REP** de **Resultados**.

## Carreras que nunca usan tu número

| Carrera | Con qué corre la IA |
|---|---|
| La carrera de calibración | El nivel en el que dejaste el deslizador en la pantalla del mánager |
| Una prueba | El número que tendría una carrera de esa serie, según tu modo de dificultad y el nivel propio de la clase |
| **Test de superlicencia** | 120, agresividad máxima, errores de la IA desactivados |
| Cualquier cosa con **Dificultad IA** en **Heredado** | Lo último que hubieras dejado en tu propia Custom Race |

Ninguno de los cuatro enseña nada a tus categorías. En dificultad adaptativa, las pruebas son algo más difíciles desde la 0.8.3: ganar a cuatro rivales pide más o menos el ritmo de pelear en cabeza con una parrilla llena. Con dificultad fija, tu número se respeta.

## Si algo parece raro

- **«La primera temporada es facilísima, incluso con la IA a 120»** - comprueba con qué salió la carrera de verdad, en el panel de configuración que el mod dibuja sobre el juego: ahí sale **DIFICULTAD IA**. Si escribiste 120 en los menús de AMS2, el mod lo sobrescribió al lanzar, que es para lo que está. En un preajuste la cifra viene del nivel de la serie, así que una serie de nivel 1 recibe el suelo de la banda: 100 en **Extrema**, no 120. **Fija** es el modo que corre exactamente lo que escribes, en todas partes.
- **«¿Sube después de la primera temporada?»** - no. El cambio de año no toca nada de esto. Un preajuste sube según corres series de nivel más alto, y **Adaptativa** sube cuando rodas más rápido que la referencia del podio en una categoría.
- **«Los rivales de mi fichero de Custom AI Drivers están en 0,3, ¿esa es la dificultad?»** - no. La cifra de cada rival es su parte del nivel de la IA, no un nivel propio: la cabeza del pelotón se sitúa cerca del techo del rango y la cola por debajo, y ese reparto es lo que hace que una parrilla de novatos se estire y una profesional llegue pegada. Subir el nivel de la IA desplaza al pelotón entero hacia arriba; no cambia esas cifras.
- **«El número adaptativo de la app no es el que vi en el juego»** - la cifra grande de la tarjeta es tu nivel, la media de tus categorías, más el ajuste. La carrera sale con el número propio de la categoría más ese mismo ajuste. Pasa el ratón, lee **POR CATEGORÍA** y compara la fila de la categoría que corriste.
- **«¿Por qué no baja de 80?»** - si estás en **Media**, 80 es el suelo de su banda por diseño; **Fácil** es el preajuste que corre de 70 a 80. En **Adaptativa** sí llega a 70, pero el número grande es una media, así que una categoría que baja apenas la mueve: lee las filas. Y comprueba que esté aprendiendo: una categoría no aprende nada de una carrera de la que abandonaste, de una con menos de tres rivales de tu clase, mientras está bloqueada, ni mientras **Dificultad IA** está en **Heredado**.
- **«Elegí Fácil al crear el perfil y la IA está igual»** - eso era el **Ritmo de carrera**, no la dificultad. Escala en un cuarto, arriba o abajo, el dinero, la REP y la XP que ganas, y no cambia a la IA en pista. Puedes cambiarlo en **Ajustes**; la IA la fija el bloque **Dificultad**.
- **«La agresividad está en Baja y me siguen entrando por dentro»** - **Baja** baja al pelotón entero, no desarma a los rivales agresivos, que conservan su carácter. Comprueba que la carrera no fuese un **Test de superlicencia**, que corre siempre con agresividad máxima tengas lo que tengas puesto.
- **«Puse los errores de la IA bajos en el juego y me los cambia»** - el mod escribe ese ajuste en cada carrera mientras **Dificultad IA** esté en **Auto**: el máximo hasta nivel 4, un escalón menos por encima. **Heredado** te lo devuelve, junto con la dificultad.
- **«Una categoría muestra un número al que nunca he corrido»** - busca **SEMBRADA** y *de la comunidad · aún sin correr* en la fila. Está siguiendo tu nivel, más una corrección si esa categoría tiene una. Tu primera carrera allí sustituye a las dos cosas.
- **«La dificultad de la categoría no se movió después de una carrera»** - abre **Ajustes** → **Soporte** → **Ver log** y lee los ficheros de la carpeta que se abre. Una carrera descartada anota por qué, y una que sí enseñó algo anota el número de antes y el de después.
- **«Respondí Demasiado fácil y no pasó nada»** - hace falta la misma respuesta extrema dos veces seguidas en la misma categoría. No hace nada fuera de **Adaptativa**, nada en una categoría en la que aún no has corrido y nada en una bloqueada.
- **«Me salió la tarjeta de Diferencia inusual, la ignoré y la dificultad se quedó igual»** - es el resultado previsto. Cuando la tarjeta avisa de que la carrera no contará salvo que respondas, no se ha aplicado nada, y el único botón que cambia algo es **Ponerla en**.
- **«Bloqueé una categoría y mi nivel cambió igualmente»** - el bloqueo congela el número propio de esa categoría. Sigue contando para la media, tu ajuste se sigue aplicando encima y las demás categorías siguen aprendiendo.

## Ver también

- [Ajustes](ES-Settings)
- [La carrera de calibración](ES-The-Calibration-Race)
- [Rivales y parrillas](ES-Rivals-And-Grids)
- [Leer tus resultados](ES-Reading-Your-Results)
- [Superlicencias](ES-Superlicenses)
- [Pruebas](ES-Tryouts)
- [Crear tu piloto](ES-Creating-Your-Driver)
- [Clima y formato de carrera](ES-Weather-And-Race-Format)
- [Glosario](ES-Glossary)
- [Resolución de problemas](ES-Troubleshooting)

---

[English](Difficulty-And-Adaptive-AI) · **Español** · [Português](PT-Difficulty-And-Adaptive-AI) · [Italiano](IT-Difficulty-And-Adaptive-AI) · [Deutsch](DE-Difficulty-And-Adaptive-AI) · [Français](FR-Difficulty-And-Adaptive-AI) · [Русский](RU-Difficulty-And-Adaptive-AI) · [한국어](KO-Difficulty-And-Adaptive-AI)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

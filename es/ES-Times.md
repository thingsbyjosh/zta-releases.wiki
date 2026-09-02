# Tiempos de carrera

El registro de todas las carreras que has corrido y, detrás de cada línea, la parrilla completa con sus tiempos por vuelta.

## El registro

La pestaña **Tiempos** abre en **Tiempos de carrera**, una fila por carrera, la más reciente arriba. La línea bajo el título te dice qué puedes hacer con él: **Tu mejor vuelta y tu tiempo de carrera en cada carrera** cuando las filas son solo un historial, y **Abre una carrera para ver la parrilla completa** en cuanto al menos una se puede abrir.

| Columna | Qué muestra |
|---|---|
| **FECHA** | La fecha de tu carrera profesional en la que corriste: día y mes, y luego el año. |
| **CIRCUITO** | El circuito y su trazado, tal como los nombra Automobilista 2. |
| **CLASE** | La clase que condujiste, con un punto de color de su disciplina. |
| **RESULTADO** | **P{posición} / {pelotón}**, en dorado si es victoria y en cian si es podio, o **DNF**. |
| **MEJOR VUELTA** | Tu vuelta más rápida de esa carrera, a la milésima. |
| **TIEMPO DE CARRERA** | Tu total, que es la suma de tus vueltas. |

El morado de **MEJOR VUELTA** es el color de esa columna, no la afirmación de que esa vuelta fuese la más rápida de la carrera. El morado solo significa «vuelta rápida» dentro de una parrilla abierta.

Una carrera llega aquí cuando la app la puntúa, así que lo que ves en esta lista es el mismo resultado que viste en **Resultados**. Salir de una carrera antes de que termine la tuya no escribe absolutamente nada, así que nunca llega al registro. Retirarse al garaje no es eso: eso sí se puntúa, y aterriza aquí como **DNF**.

El registro cruza temporadas y series: el año de **FECHA** es lo que separa 2026 de 2027, y no hay filtro. Guarda las últimas 80 carreras y descarta la más antigua cuando una nueva la desborda, así que una primera temporada acaba cayéndose por abajo. Vive en tu partida, así que cada perfil de piloto tiene el suyo.

Sin nada registrado todavía, la pantalla dice **Aún no hay carreras. Corre una para registrar tus tiempos.**

## Abrir una carrera

Una fila que se puede abrir lleva un **›** a la derecha, y el puntero se convierte en una mano encima. Púlsala, o colócate sobre ella y pulsa Intro. Las filas sin flecha no tienen parrilla guardada: la carrera se corrió antes de que la app guardara filas por piloto, o la app no pudo leer el pelotón al puntuarla. En cualquiera de los dos casos se quedan como una sola línea para siempre.

El detalle abre con la clase, el circuito, la fecha, tu resultado y tu tiempo de carrera arriba, y **← ATRÁS** a la derecha. Debajo, el pelotón entero.

| Columna | Qué muestra |
|---|---|
| **POS** | El puesto final, o **DNF** para un coche que no se clasificó. |
| **PILOTO** | El nombre del piloto. Tu propia fila es la tintada. |
| **CLASE** | La clase en la que corrió ese coche, con su punto de disciplina. La misma en todas las filas de una carrera monoclase. |
| **VUELTAS** | Vueltas completadas. |
| **MEJOR VUELTA** | La vuelta más rápida de ese piloto. La más rápida de toda la carrera se imprime en morado. |
| **TIEMPO DE CARRERA** | La suma de las vueltas de ese piloto. |
| **DIFERENCIA** | La distancia al ganador. |

Las filas van en el orden en que el juego los clasificó, retiradas incluidas, así que un coche que paró en la vuelta tres se queda donde lo dejó el juego en vez de empujarse al final.

Dos cosas sobre **TIEMPO DE CARRERA** en esta tabla. Es una suma de vueltas, no un cronómetro, y por eso un coche que dio menos vueltas puede mostrar un número menor que el ganador: compara las filas con **DIFERENCIA**, nunca con **TIEMPO DE CARRERA**. Y un guion ahí significa que la app no tiene total de ese coche, porque nunca le contó una vuelta completa. Una retirada en la vuelta inicial tiene este aspecto, y también una carrera antigua registrada antes de que la app guardara totales de la IA.

Tu propia fila lleva el nombre que tiene ahora tu ficha de piloto. Renombra a tu piloto y todas las carreras antiguas del registro se renombran contigo, porque el registro es tu historial y no una transcripción.

## La columna DIFERENCIA, y las filas que dicen —

**DIFERENCIA** se lee de tres formas: un tiempo para un coche en la vuelta del ganador, **+N V** para un coche a N vueltas, y **—** cuando no hay una cifra fiable. La fila del propio ganador es un guion, y también lo es cada retirada. El pie repite la regla: *Tiempo de carrera = suma de vueltas · diferencia al ganador (las vueltas de retraso se muestran como +N V)*.

El guion de las demás filas necesita la historia que hay detrás. Tu carrera se puntúa en el momento en que se cumplen dos cosas a la vez: estás fuera del coche y el ganador ha cruzado la meta. Eso ocurre normalmente cuando cruzas tú, con parte del pelotón todavía rodando su última vuelta. Esos coches quedan registrados una vuelta por debajo de donde van a acabar.

Si en ese instante cuentas vueltas de forma ingenua, todos los que van detrás de ti parecen estar a una vuelta, lo cual es absurdo. Por eso la app registra también si cada fila era un resultado terminado o un coche todavía en marcha, y no va a declarar doblado a un coche apoyándose en una vuelta que aún no había terminado. Un coche todavía en marcha y a una vuelta del ganador sobre el papel recibe un guion, porque en la carrera real iba en la vuelta del ganador. Un coche todavía en marcha y a dos vueltas recibe **+1 V**, que es la cifra honesta. Los coches que ya habían visto la bandera se cuentan directamente.

Así que un guion significa «aquí no hay una diferencia fiable», nunca «doblado». Las carreras registradas antes de que la app empezara a guardar esa distinción se leen con la misma prudencia, así que actualizar arregla también las filas antiguas de tu registro y convierte un **+1 V** equivocado en un guion.

## Carreras multiclase

En una carrera multiclase, el **RESULTADO** de la lista es tu puesto dentro de tu propia clase, sobre el tamaño de tu propia clase. La parrilla que abres es el pelotón entero, todas las clases juntas, clasificadas en la general. Se supone que las dos cifras no coinciden: cuarto de clase puede ser duodécimo en pista.

Cada fila de la parrilla lleva su propia clase con su propio punto de color, así que las clases son fáciles de distinguir. **DIFERENCIA** se mide contra el ganador de la general, no contra el ganador de cada clase, así que el coche líder de una clase lenta muestra un retraso real en vez de un guion.

## Lo que esta pantalla no lleva

Los puntos de campeonato, el dinero, los pagos de sponsor y los cambios de valoración no están aquí. Eso está en **Resultados** para la carrera en cuestión y en **Campeonatos** para la temporada. Esto es solo el historial deportivo: quién acabó dónde, con qué y a qué ritmo.

No hay desglose vuelta a vuelta. **MEJOR VUELTA** es la vuelta más rápida de cada piloto, y hasta ahí llega el registro.

Si una carrera abierta llega a decir **No hay datos por piloto de esta carrera.**, es que esa carrera se registró sin su parrilla y solo sobrevive la línea de resumen.

## El número de la esquina superior derecha

En esta pantalla, como en todas, la esquina superior derecha muestra tu nombre con la etiqueta **REP** y un número de cuatro dígitos debajo. Ese número es tu **Rating**, no tus puntos de reputación. La etiqueta está mal puesta y se corregirá. Hasta entonces, lee esa esquina como tu Rating.

**Tiempos** no muestra ninguno de los dos números. Tu valoración carrera a carrera está dibujada en **Perfil**, bajo **Trayectoria**, a partir del mismo registro que enumera esta pantalla.

## Si algo parece raro

- **«Todos los que van detrás de mí aparecen doblados.»** No deberían, y un guion en **DIFERENCIA** no dice eso: significa que la app no pudo medir la diferencia con seguridad. Los **+1 V** reales en coches que terminaron justo detrás de ti son comportamiento antiguo; actualiza y las filas antiguas de tu registro se leerán bien también.
- **«Esta fila no se abre.»** Sin flecha no hay parrilla guardada para esa carrera, o porque se corrió antes de que la app guardara filas por piloto, o porque el pelotón no se pudo leer al puntuarla. No hay forma de recuperarlas en ese caso.
- **«Dice Aún no hay carreras y sí que he corrido.»** Ese mensaje cubre tanto un registro vacío como una partida que la app no ha conseguido leer. Comprueba que esté cargado el perfil correcto y que **Inicio** muestre tu carrera; si lo hace y **Tiempos** sigue vacío, **Ajustes** → **Soporte** → **Registro de actividad** dice por qué.
- **«Un coche por debajo de mí tiene un TIEMPO DE CARRERA menor que el mío.»** Dio menos vueltas. El tiempo de carrera es la suma de las vueltas de un piloto, así que solo compara entre coches que recorrieron la misma distancia. **DIFERENCIA** es la columna que compara.
- **«Mi mejor vuelta de aquí no es la que recuerdo haber marcado.»** La app no cronometra tus vueltas. Registra la vuelta más rápida que Automobilista 2 le acredita a cada piloto, así que lo que el juego cuente como vuelta válida es lo que aterriza aquí. Solo cuentan las vueltas de carrera: una vuelta más rápida que hayas marcado en libres o en clasificación se queda fuera.
- **«Mis carreras más antiguas han desaparecido.»** El registro guarda las últimas 80. Las viejas se caen según llegan las nuevas.
- **«El nombre del circuito se lee raro.»** El circuito y el trazado vienen directos de Automobilista 2, así que un trazado con un año en el nombre llega con el año pegado.
- **«La MEJOR VUELTA de un piloto dice —.»** El juego nunca acreditó a ese coche una vuelta de carrera válida, que es el aspecto que tiene aquí una retirada temprana.
- **«Mis carreras antiguas muestran mi nombre de piloto nuevo.»** Es deliberado. El registro sigue a tu identidad actual en vez de congelar el nombre que usabas entonces.

## Ver también

- [Leer tus resultados](ES-Reading-Your-Results)
- [Campeonatos](ES-Championships)
- [Inicio](ES-Hub)
- [Perfil](ES-Profile)
- [Glosario](ES-Glossary)
- [Dónde vive tu partida](ES-Where-Your-Save-Lives)
- [Resolución de problemas](ES-Troubleshooting)
- [Limitaciones conocidas](ES-Known-Limitations)

---

[English](Times) · **Español** · [Português](PT-Times) · [Italiano](IT-Times) · [Deutsch](DE-Times) · [Français](FR-Times) · [Русский](RU-Times) · [한국어](KO-Times)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

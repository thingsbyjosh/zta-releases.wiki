# Limitaciones conocidas

Lo que Zero to Apex no puede hacer, y lo que hace de una manera que prefieres saber ahora antes que descubrir a mitad de temporada.

## El juego lo tiene que arrancar la app. No hay forma de esquivarlo.

El mod entra en Automobilista 2 mediante un archivo que la app deja en tu carpeta del juego antes de que este se lance, y Windows lee ese archivo una vez, al arrancar. El archivo solo está ahí mientras la app está abierta, y se retira cuando la cierras.

Así que un AMS2 arrancado desde Steam, desde un acceso directo del escritorio o desde la carpeta del juego es AMS2 a secas. Sin carrera profesional, sin tus parrillas, sin resultado registrado y sin forma de engancharse después. Pasa siempre por **Jugar**.

La VR no cambia nada de esto. **Modo de lanzamiento del juego** con **VR** elegido, y la fila **Runtime VR** de debajo —**SteamVR**, **Oculus VR**, **Elegir en Steam**— solo deciden *cómo* arranca la app el juego. No te dan ninguna manera de arrancarlo tú y quedar vinculado. Si AMS2 ya está abierto cuando pulsas **Jugar**, el botón pasa a **Reiniciar AMS2** y te explica por qué antes de cerrar nada: **AMS2 ya está abierto. Windows solo lee el archivo del mod cuando el juego arranca, así que hay que reiniciarlo. Se perderá cualquier carrera en curso.**

No hay ningún ajuste para desactivar esto, y no lo va a haber.

## AMS2 lee lo que escribimos una vez, al arrancar

El juego carga parrillas, libreas y datos de carrera profesional cuando arranca y no vuelve a mirar. Todo lo que cambie con AMS2 en marcha llega a la pista en el siguiente lanzamiento, no antes. Es el mismo reinicio con cinco disfraces distintos:

| Qué ha cambiado | Dónde lo ves | Qué hace falta |
|---|---|---|
| Los pilotos han cambiado de asiento tras un fichaje o un fin de temporada | Aviso **Las parrillas en pista están desactualizadas** — *Ha habido cambios de asiento desde que AMS2 arrancó. El juego solo lee las parrillas al lanzarse, así que reinícialo para correr contra las nuevas alineaciones.* | **Reiniciar AMS2 ahora**, en el propio aviso |
| Has instalado una librea | **Instalado — reinicia AMS2 para verlo** | Reiniciar |
| Has cambiado el **Máximo de coches en pista** | **Nuevo límite guardado. AMS2 lo lee al arrancar: si el juego está abierto ahora mismo, reinícialo para correr con este límite.** | Reiniciar |
| Has cambiado de perfil de carrera profesional y se han reconstruido las parrillas | **Las parrillas se han regenerado para este perfil. Reinicia AMS2 para aplicarlas.** | Reiniciar |
| Se ha publicado un evento especial nuevo | Aparece en **Eventos especiales** cuando vuelves a abrir la app | Reiniciar el juego; la invitación llega a tus **Correos** en el siguiente arranque |

Los eventos especiales se consultan cada vez que se abre la app, no con un temporizador, así que lo que los trae es reabrir la app. Sin conexión, se conservan los que ya tenías y no se pierde nada.

## Solo ventana sin bordes

AMS2 tiene que correr en modo de ventana sin bordes, cosa que comprueba el asistente de primer arranque, y no hay modo de pantalla completa ni interruptor para saltarse el requisito. Si la pantalla completa le da a tu máquina más frames que la ventana sin bordes, esa diferencia es el precio de poder usar el mod: la app tapa la ventana del juego en modo de gestión y le devuelve el foco cuando pulsas Carrera, y ninguna de las dos cosas funciona contra una ventana que el juego posee en exclusiva.

Lo que sacas a cambio es que la app no dibuja encima de tu carrera. Desde el momento en que una carrera se lanza está minimizada, y solo vuelve al frente cuando estás de vuelta en el menú principal de AMS2. **Ajustes** → **Cambio de foco automático** apaga ese relevo si prefieres mover tú las ventanas. [Ajustes necesarios en AMS2](ES-Required-AMS2-Settings) tiene el razonamiento completo y el paso del asistente.

## Lo que te cuesta el mod mientras conduces

El mod corre dentro de Automobilista 2, en el mismo hilo que dibuja tus frames, así que no sale gratis. Dos cosas de la app cambian lo que cuesta, y merece la pena probar las dos antes que nada:

- **Ajustes** → **Rendimiento** → **Máximo de coches en pista** recorta las parrillas grandes hasta el número que elijas. **Sin límite** las deja como están. Se aplica la próxima vez que lances el juego.
- **Poca RAM (experimental)**, abajo a la izquierda de la pantalla **Jugar**: *Actívalo si AMS2 se congela mucho rato (y su consumo de RAM se dispara) al dar a Carrera. Impide que el mod haga un barrido pesado de toda la memoria mientras carga la carrera.* Ese es para una congelación larga al lanzar, no para un tirón mientras conduces.

Un tirón que se repite no es algo que tengas que adivinar. Cuando un frame tarda mucho más de lo que debería, el mod lo anota en el registro junto con un desglose de qué parte de su propio trabajo se comió el tiempo. **Ajustes** → **Soporte** → **Ver registro** abre la carpeta. Mete eso en tu reporte y la causa viene con él.

En VR hay un caso más. El panel del casco tiene que desplegarse en los menús y retirarse mientras conduces. Si está convencido de que sigues en los menús, se pasa toda la carrera reflejando la ventana, y eso se nota como un tirón constante. La razón habitual es tener Shared Memory desactivada en AMS2, lo que deja al mod sin poder distinguir una carrera de un menú: [Ajustes necesarios en AMS2](ES-Required-AMS2-Settings) tiene el ajuste.

## Las plataformas de movimiento necesitan el selector de arranque de Steam

Las herramientas de compensación para una plataforma de movimiento necesitan AMS2 arrancado en su modo OpenXR, y Steam solo ofrece ese modo a través de su propio selector de arranque. Los lanzamientos de VR directos de la app —**SteamVR** y **Oculus VR**— pasan de largo del selector, así que nunca llegan a él.

El camino es **Elegir en Steam**, descrito en **Modo de lanzamiento del juego** exactamente así: *«Elegir en Steam» abre el propio selector de arranque de Steam: úsalo para elegir el modo OpenXR de AMS2 (el que necesitan las herramientas de compensación de plataformas de movimiento).* La fila **Runtime VR** lo etiqueta como **Abre el selector de arranque de Steam — OpenXR, plataformas de movimiento, OpenComposite**.

Te cuesta dos cosas. El panel flotante de dentro del casco no se arma por esa vía, porque la app no puede saber qué opción elegiste en el selector, así que gestionas tu carrera profesional en el monitor. Y la app no puede contestar el selector por ti: si lo dejas ahí parado, el lanzamiento agota su tiempo y te sale **AMS2 no ha arrancado a tiempo.** mientras Steam espera un clic.

## El teclado del casco no tiene letras acentuadas

El **Teclado en pantalla** con el que escribes nombres de piloto y de equipo dentro del casco lleva el alfabeto latino simple, cifras, guion, punto y apóstrofo, además de **espacio**, **borrar** y **listo**. Ni Ñ ni acentos, deliberadamente: cada fila de más es otra fila de teclas que fallar con la mirada.

Si tu nombre necesita un carácter que no está ahí, escríbelo en el escritorio, antes de ponerte el casco o con el juego cerrado.

## Las penalizaciones no se leen

El mod ve tu carrera a través del canal de memoria compartida de AMS2, y ese canal lleva una lista corta: por dónde vas, vueltas completadas, si has chocado, si se ha invalidado una vuelta, si estás bajo bandera negra y cuánto daño aerodinámico lleva el coche. Con esa lista se construye el veredicto de **Carrera limpia**.

Las penalizaciones no están en ella. Una sanción por exceso de velocidad en el pit lane, un drive-through, un stop-and-go: el mod no ve ninguna. Ninguna te estropea la carrera limpia, y ninguna aparece en **Resultados**.

Te siguen costando, pero solo a través del puesto en el que acabas, y solo si el juego ha terminado de aplicarlas antes de que el mod mire. La clasificación que el mod registra es la que está en vivo en el momento en que la carrera termina. Una penalización de tiempo que el juego añade a tu tiempo de carrera después, cambiando el orden en su propia pantalla de resultados, llega demasiado tarde para verse. La pantalla previa a la carrera insiste en lo mismo respecto a salirse antes: *Para un resultado limpio, espera a que todos crucen la meta.*

## Las tablas se archivan bajo el nombre que reporta el juego

Las clasificaciones de campeonato se acumulan bajo el nombre que Automobilista 2 le da al mod para ti —tu nombre de Steam o de AMS2—, no bajo el de tu ficha de piloto. La ficha decide lo que lees en pantalla; el juego decide bajo qué nombre te archivan las tablas.

Cuando esos dos dejan de coincidir, el mod lo arregla por ti. Cámbiate el nombre en la ficha y las tablas se mueven en el acto; cámbiate el nombre de Steam y se mueven la primera vez que el mod ve el nuevo, antes de que se puntúe nada. En cualquiera de los dos casos fusiona tus filas en todas las tablas de campeonato de esa carrera profesional, así que sigues siendo un piloto en vez de convertirte en dos. El registro lo anota: *piloto renombrado… las tablas de campeonato se han movido contigo.*

Hay dos aristas que conviene conocer. La fusión es una fusión: donde el nombre antiguo y el nuevo tienen los dos un resultado para la misma ronda, sobrevive el mejor y el otro desaparece, y no hay forma de deshacerlo. Y lo que se mueve son las tablas de campeonato: puntos y puestos. No se reescribe nada más para que cuadre.

## Dos carreras a las que no puedes ir a la vez

Una ronda no ocupa solo su día de carrera. Se queda con un bloque de días alrededor, y lo ancho que sea ese bloque depende de la serie: una ronda de club o de karting se queda con el día en que corre y nada más; una regional, de GT o de stock se queda también con la víspera; una ronda de monoplazas de la máxima categoría se queda con el fin de semana entero; y una ronda que corre un día completo o más se queda con casi toda la semana de alrededor. Dos rondas chocan cuando esos bloques se tocan, así que una ronda de sábado en un circuito puede chocar con una de domingo en otro.

El mismo día y el mismo circuito es la excepción. Esas dos solo chocan si sus horarios reales se solapan, que es lo que permite que un doblete de verdad se sostenga. Y una carrera de Recuerdos nunca choca con nada: es tiempo libre.

Te avisan antes de que te cueste nada. **Carreras** pone un **⚠** en un día con choque y la cabecera los cuenta, **{n} inscritas · {n} choques**. Lanzar una levanta **Conflicto de calendario** —*Ya tienes {serie} ese día. Correr esta marcará aquella como DNF. ¿Continuar?*— con **Correr igualmente** como botón que tienes que pulsar tú. **Campeonatos** marca la ronda a la que renunciaste como **Choque**, y cualquier otra carrera de ese día en otro circuito pasa a **En otra parte** en cuanto hayas corrido, porque el día está gastado.

Ese DNF no es una línea en blanco. En una serie con la que tienes contrato, cuenta como una ronda a la que no te presentaste: tu Rating se lleva el golpe por ausencia, la falta queda en el expediente de tu contrato, y suficientes ausencias rompen el contrato antes de que acabe la temporada.

## Los choques se comprueban contra la temporada en la que estás, y nada más

En una oferta del **Mercado**, el distintivo **⚠ Conflicto de calendario** —pasa el ratón para ver **Choca con: …**— compara esa serie con las temporadas en las que *ya estás inscrito*, usando el calendario de este año y solo las rondas que quedan por delante de hoy.

Los acuerdos firmados durante una ventana de fichajes empiezan la temporada siguiente, y un asiento que firmas en esa ventana no queda inscrito hasta que cambia el año. Así que dos ofertas firmadas en la misma ventana pueden chocar entre sí toda la temporada sin que ninguna lleve el distintivo. Ya avanzado el año, con la mayoría de las rondas por detrás, a la comprobación le queda muy poco que comparar y el distintivo se calla por la misma razón.

El distintivo tampoco se dibuja más que en las ofertas que podrías firmar ahora mismo. Una oferta retenida para un nivel de carrera profesional posterior, una que ya rechazaste y una cuyo requisito de rating no cumples no muestran nada.

Hasta que cambie el año, lee las marcas ⚠ de **Carreras** y **Campeonatos** como la respuesta de verdad, y da por no comprobada una segunda firma dentro de la misma ventana.

## Tus propios archivos de Custom AI Drivers

El mod escribe sus parrillas en la carpeta de pilotos de IA del propio juego, y no sobrescribe los tuyos. Por cada clase que escribe, tu archivo se aparta con una copia de seguridad al lado primero, y **Ajustes** → **Archivos del juego** → **Restaurar originales** los devuelve todos y borra los nuestros: *El mod de carrera escribe sus propias parrillas de IA en UserData\CustomAIDrivers, haciendo copia de seguridad de cualquier archivo que ya tuvieras… Cierra AMS2 primero; el mod volverá a escribir sus parrillas la próxima vez que juegues.* Cierra el juego o el botón se niega —**Cierra antes Automobilista 2: sus archivos están en uso mientras el juego corre.**— y cuando se ejecuta informa de lo que hizo: **Hecho: {n} archivos tuyos restaurados, {n} archivos del mod eliminados.**

Las clases que el mod nunca corre no se tocan nunca. En una clase que sí corre, en cambio, tu archivo no es el que está en marcha mientras esté puesta la parrilla del mod: los dos no pueden ser el pelotón a la vez. Restaurar te lo devuelve, y el mod vuelve a escribir el suyo la próxima vez que juegues, así que esto es un intercambio, no una fusión.

Si apartar tu archivo falla —el archivo bloqueado por algo, un problema de permisos, un disco lleno—, el mod no escribe nada para esa clase antes que arriesgar tu archivo. Esa ronda la corres contra los pilotos del propio juego en lugar de contra los nuestros.

Hay un tipo de ronda que corre con pilotos genéricos por otro motivo. Los circuitos de baja carga aerodinámica, como Monza y Le Mans, y los óvalos, ponen los coches en otro kit de carrocería, y AMS2 busca entonces la parrilla bajo otro nombre de clase. Todas las variantes que conocemos están cubiertas; si alguna no lo está, el mod lo dice en pista y nombra la clase en el registro para que se pueda añadir. [Rivales y parrillas](ES-Rivals-And-Grids) tiene esa comprobación al completo.

## Solo un jugador

Todo lo que hace el mod es de un jugador. Escribe tu carrera en el propio Custom Race de Automobilista 2, la vigila y lee el resultado. No hay cooperativo, ni carrera compartida, ni salas en línea, ni nada en el diseño que apunte hacia ahí.

Irse a jugar en línea después de una sesión de carrera profesional es un corte limpio y no un cambio de modo, y el juego lo dice en la pantalla previa a la carrera: *¿Vas a correr en línea ahora? Cierra la app y reinicia el juego antes.* Eso saca el archivo del mod de tu carpeta del juego, que es lo que una sesión en línea debería tener.

## El REP de la esquina es tu Rating

La esquina superior derecha de la app, debajo de tu nombre, muestra **REP** seguido de un número de cuatro cifras. Ese número es tu **Rating**, no tus puntos de reputación. La etiqueta está en el sitio equivocado. Se corregirá.

Hasta entonces, lee esa esquina como tu Rating. Tus puntos de reputación son el número de dos o tres cifras que hay en **Mercado**, bajo **REPUTACIÓN**. Son dos números distintos que se mueven por razones distintas, y [Glosario](ES-Glossary) los separa como es debido.

## Si algo parece mal

- **«Lancé AMS2 yo y la app no se vinculó nunca»** - el juego lee el archivo del mod solo al arrancar, y el archivo solo está en tu carpeta mientras la app está abierta. Pulsa **Jugar** y deja que lo haga la app.
- **«Quiero lanzar en VR sin abrir antes la app»** - no se puede. El enlace se hace antes de que arranque el juego, tanto en plano como en VR.
- **«La ventana sin bordes me cuesta frames y quiero pantalla completa»** - no hay modo de pantalla completa. Prueba con **Ajustes** → **Rendimiento** → **Máximo de coches en pista**.
- **«El juego da tironcitos cada pocos segundos con la app enganchada»** - **Ver registro**, en **Ajustes** → **Soporte**, nombra qué parte del mod está tardando demasiado en esos frames. En VR, comprueba que Shared Memory esté realmente activada: con ella apagada, el panel del casco sigue reflejando toda la carrera en vez de retirarse.
- **«AMS2 se congela un minuto cuando doy a Carrera»** - **Poca RAM (experimental)**, abajo a la izquierda de la pantalla **Jugar**. Se aplica la próxima vez que lances el juego.
- **«Mi compensación de movimiento deja de funcionar cuando el juego lo lanza la app»** - necesita el modo OpenXR de AMS2, que solo ofrece el selector de Steam. Pon el runtime en **Elegir en Steam**, y cuenta con que el panel del casco se quede apagado por esa vía.
- **«Me cayó una sanción en el pit lane y la app hizo como si nada»** - no lee penalizaciones. Tu carrera limpia se juzga por toques, vueltas invalidadas, banderas negras y daños; la sanción le llega al mod solo a través del puesto en el que acabas.
- **«Terminé por delante de alguien y la app nos pone al revés»** - el mod registra la clasificación en vivo al final de la carrera, así que una penalización de tiempo añadida tras la bandera no está en ella.
- **«Me cambié el nombre y la clasificación me cuenta dos veces»** - cambiar el nombre en la ficha las fusiona en el acto; un cambio de nombre en Steam las fusiona la próxima vez que el mod lo vea. Si los dos nombres puntuaron en la misma ronda, solo sobrevive el mejor resultado.
- **«Corrí y otra serie se fue a DNF»** - sus días ocupados se solapaban. El diálogo **Conflicto de calendario** lo dice antes de que lances, y **Correr igualmente** es el botón que lo acepta.
- **«Las dos carreras eran en días distintos y una se fue a DNF igual»** - un fin de semana grande se queda con los días de alrededor, no solo con el suyo. Las marcas ⚠ de **Carreras** enseñan los días que una ronda ocupa de verdad.
- **«La otra carrera de ese día ahora dice En otra parte»** - ya corriste en otro sitio ese día. Una carrera al día, salvo que sea el mismo circuito a una hora que no se solape.
- **«Firmé dos acuerdos y chocan toda la temporada, y nada me avisó»** - el distintivo de choque de una oferta solo mira las temporadas en las que ya estás inscrito. Una segunda firma en la misma ventana queda sin comprobar hasta que cambia el año.
- **«¿La app va a borrar mis archivos de pilotos de IA?»** - no. Se hace copia por clase, y **Ajustes** → **Archivos del juego** → **Restaurar originales** te los devuelve.
- **«Restauré mis archivos y las parrillas del mod han vuelto»** - se vuelven a escribir la próxima vez que juegas. Restaurar no es un interruptor de apagado.
- **«¿Hay cooperativo o multijugador?»** - no, y no está planeado.
- **«En la esquina pone REP pero el número parece mi rating»** - es tu Rating. La etiqueta está mal y se corregirá.

## Ver también

- [Enlazar con AMS2](ES-Linking-With-AMS2)
- [Ajustes necesarios en AMS2](ES-Required-AMS2-Settings)
- [Requisitos y compatibilidad](ES-Requirements-And-Compatibility)
- [Jugar en VR](ES-Playing-In-VR)
- [Problemas en VR](ES-VR-Troubleshooting)
- [Rivales y parrillas](ES-Rivals-And-Grids)
- [El reloj y el calendario](ES-The-Clock-And-The-Calendar)
- [Eventos especiales](ES-Special-Events)
- [Glosario](ES-Glossary)
- [Resolución de problemas](ES-Troubleshooting)
- [Reportar un fallo](ES-Reporting-A-Bug)

---

[English](Known-Limitations) · **Español** · [Português](PT-Known-Limitations) · [Italiano](IT-Known-Limitations) · [Deutsch](DE-Known-Limitations) · [Français](FR-Known-Limitations) · [Русский](RU-Known-Limitations) · [한국어](KO-Known-Limitations)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

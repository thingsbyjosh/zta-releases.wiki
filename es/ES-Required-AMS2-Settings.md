# Ajustes necesarios en AMS2

Hay dos ajustes dentro de Automobilista 2 que tienen que estar bien para que funcione una carrera: Shared Memory y el modo de ventana. El resto de esta página cubre los ajustes de carrera que el mod escribe en el juego por ti, y qué puede pasar por encima de ellos dentro del juego.

## Shared Memory

En AMS2, abre **Opciones** → **Sistema** y pon **Shared Memory** en **Project CARS 2** (no en otro valor). La app también te avisa cuando otro programa ha creado ese canal pero nada lo rellena. Después reinicia el juego: ese canal solo se abre al arrancar, así que el reinicio forma parte del ajuste.

Ese canal es la forma que tiene el mod de mirar tu carrera. Sin él no ve nunca que empieza la sesión ni que cruzas la línea, así que la carrera no se puntúa: sin resultado, sin premio, sin XP, sin puntos de campeonato. La conduces igual. Simplemente no cuenta.

Se te avisa en tres sitios, y los tres dicen lo mismo:

- En la app, una banda ámbar en la parte superior: **Shared Memory desactivada en AMS2**, con la ruta exacta dentro. La app solo lo sabe una vez enlazada con un AMS2 en marcha, así que la banda aparece después de conectar, no antes. **Descartar** la esconde mientras la app siga abierta, y vuelve hasta que el ajuste esté puesto.
- En el juego, antes de que pulses Empezar, la chapa de la parte superior de la pantalla se pone ámbar: **SHARED MEMORY DESACTIVADA** — *Esta carrera NO se puntuará: el mod no puede verla empezar ni terminar.* Esta gana a cualquier otro mensaje que pueda mostrar esa chapa, porque es el único que deja la carrera entera sin sentido.
- En VR, el mismo aviso en ámbar sobre el panel de dentro del casco, con la ruta debajo: *AMS2 > Opciones > Sistema > Shared Memory = «Project CARS 2», y reiniciar el juego*.

Si las carreras siguen sin puntuar después de haberlo puesto, abre **Ver log**, en la pantalla **Jugar** o en **Ajustes** → **Soporte**. La línea que hay que buscar dice que el motor lleva tantos segundos sin poder leer la memoria compartida de Automobilista 2 mientras corría tu carrera, y que por eso esa carrera no se puede puntuar. Termina pidiéndote que envíes el registro, y eso es exactamente lo que hay que hacer con él: el ajuste ya está puesto, y este es un fallo que todavía se está persiguiendo. [Reportar un fallo](ES-Reporting-A-Bug) cubre dónde enviarlo.

## Ventana sin bordes, no pantalla completa

AMS2 tiene que correr en modo de ventana sin bordes. Ni pantalla completa, ni ventana normal.

El asistente de la primera ejecución lo comprueba en el **Paso 3 de 5**, **Requisito de pantalla**: *La app tapa la ventana del juego en modo gestión, así que AMS2 debe correr en ventana sin bordes.* Si ya lo tienes puesto, sale un **La ventana sin bordes está activada.** verde y el paso queda hecho. Si no, sale **AMS2 no está en modo sin bordes.** y dos botones:

- **Corregirlo por mí** escribe el ajuste sin que abras el juego, y antes copia el archivo de configuración de pantalla del juego (`graphicsconfigdx11.xml`, en tu carpeta de documentos de Automobilista 2) a un `.bak` al lado. AMS2 tiene que estar cerrado: con el juego en marcha el botón queda atenuado y una línea ámbar dice **Cierra AMS2 antes para que pueda editar la configuración de pantalla.**
- **Re-comprobar** relee el archivo, para cuando prefieras ponerlo tú en las opciones de pantalla del propio juego.

**Continuar** sigue apagado hasta que ese paso esté en verde. Junto con encontrar tu juego, es lo único del asistente que no puedes saltarte.

El motivo es este. En modo gestión la app tapa la ventana del juego, y cuando pulsas Correr se aparta: se minimiza, pone AMS2 delante y vuelve sola cuando la carrera termina. Eso es el **Cambio de foco automático**, en **Ajustes** → **Preferencias de la app**. Una ventana que el juego posee en exclusiva no se puede tapar, y no se le puede devolver el foco limpiamente. El síntoma habitual de equivocarse en esto no es un cuelgue: el foco va y viene entre las dos ventanas y el puntero se te sale del juego a los pocos segundos de volver a él.

La comprobación se hace una vez, en el asistente. Si dentro de unos meses vuelves a poner AMS2 en pantalla completa, nada en la app te lo dirá: te enterarás por el puntero.

No hay modo de pantalla completa ni forma de desactivar el requisito: tapar la ventana del juego y devolverle el foco dependen los dos de él.

Lo que la app no hace es quedarse encima del juego mientras conduces. Con el **Cambio de foco automático** en **Automático**, que es como viene de fábrica, está minimizada desde el momento en que se lanza una carrera hasta que AMS2 vuelve a su menú. En **Manual** —y en VR con el **Panel overlay en VR** activado— te deja las ventanas a ti, con los controles arriba a la derecha.

## Qué le hace el mod a tu Carrera Personalizada

Cada carrera que lanzas se escribe en la propia Carrera Personalizada de AMS2. La app recorre los menús del juego y rellena esa pantalla.

Lo ves ocurrir. Primero, **Aparta las manos unos segundos**: *Vamos a recorrer los menús de Automobilista 2 y escribir tu carrera en la Carrera Personalizada. Mientras eso pasa, el juego no distingue nuestros clics de los tuyos, así que danos unos segundos.* Y la norma que viene con ello: *No toques el ratón, el teclado ni el volante hasta que veas TODO LISTO en pantalla. Un clic tuyo cae en el mismo menú y deshace lo que acabamos de escribir.*

Después el juego muestra **Configurando tu carrera…** sobre una lista de lo que va entrando: **CARRERA**, **RIVALES**, **DIFICULTAD IA**, **CLIMA**, **HORA DE INICIO**, **Empezar**, **REGLAS DE BOXES** y **LIBRES / CLASIFICACIÓN**. Un campo que tengas en **Heredado** también aparece en la lista, con **Tu configuración** como valor, para que veas que se dejó intacto a propósito. Cuando se levanta esa cortina, la chapa te dice cómo ha ido:

- **TODO LISTO** — *Tu carrera está configurada. Parte de ella no se verá aquí hasta que la carrera cargue, así que no te preocupes si algo parece mal: déjalo y dale a Empezar.* Tómatelo al pie de la letra. Varios valores no aparecen en la pantalla de Carrera Personalizada hasta que carga la carrera, y corregirlos a mano es la forma de que una carrera que estaba bien deje de estarlo.
- **REVISA LA CONFIGURACIÓN** — *No hemos podido aplicarlo todo. Revisa esto antes de darle a Empezar:* seguido de los grupos que no entraron. Se nombran igual que en la cortina, más dos que la cortina no lista nunca porque no son ajustes: **COCHE** y **CIRCUITO**. Cualquiera de esos dos en esa línea significa que la carrera no es la que dice tu calendario.

**Multiplicadores automáticos**, en **Ajustes** → **Configuración de carrera**, tiene una fila para **Desgaste de neumáticos** y otra para **Consumo de combustible**, cada una en **Activado** o **Heredado**. No hay «desactivado»: **Activado** escala el desgaste y el consumo hacia arriba en las carreras cortas para que la estrategia siga contando, la distancia completa se queda como está, y **Heredado** no escribe nada, así que se aplica tu propio valor de la Carrera Personalizada. Las dos filas terminan igual: *De cualquier forma, tu ajuste global se restaura después de cada carrera.*

Una cosa para después: si lo siguiente que vas a hacer es jugar en línea, cierra la app y reinicia el juego antes.

## Los preajustes, y qué hereda de verdad Heredado

Hay dos cosas que pueden decidir los ajustes de carrera en lugar del mod, y las dos parecen que el mod se está portando mal.

**Los preajustes del propio juego.** Un preajuste filtra la lista de circuitos y escribe sus propias reglas en la Carrera Personalizada, la misma pantalla en la que escribimos nosotros. Es fácil de detectar dentro del juego: con uno activo, la lista de recintos de la pantalla de circuitos es corta, y bajo la foto del circuito aparecen dos botones más junto al que selecciona el trazado, uno que aplica los circuitos por defecto del preajuste y otro que desactiva el filtro del preajuste. Desactiva ese filtro antes de lanzar una carrera desde la app. Si sale una carrera con una regla o un circuito que no elegiste, esto es lo primero que hay que mirar.

**Los campos heredados.** En **Ajustes** → **Configuración de carrera**, el bloque **Auto o Heredado** decide campo a campo quién manda: *Por campo: Automático = la carrera profesional lo pone por ti; Heredado = lo dejamos intacto y se aplica tu propia configuración de Carrera Personalizada.* Los campos son **Hora de inicio**, **Progreso del tiempo**, **Tipo de salida**, **Reglas de boxes**, **Dificultad de la IA** y **Práctica y clasificación**. La nota bajo el bloque es la parte que la gente se salta: *Se aplica a las carreras del calendario. La carrera de calibración, las pruebas de contrato y los eventos especiales usan siempre su propia configuración. Heredado significa que el juego conserva lo último que se puso en ese campo en la Carrera Personalizada.* Esa última frase incluye lo que dejara ahí un preajuste la última vez que usaste uno. Junta un preajuste con un par de campos heredados y tus carreras salen con las reglas de otro.

Un campo lleva su propia excepción. **Dificultad de la IA** en **Heredado** devuelve al juego la fuerza de la IA en todas partes salvo en una carrera: *Las pruebas de acceso siguen forzando la IA al máximo*, es decir, la prueba con la chapa **TEST DE SUPERLICENCIA**, que corre al máximo pongas lo que pongas.

El clima no está en ese bloque. Tiene su propio control en la sección **Clima** de la misma pantalla: **De dónde sale el clima**, donde **Heredado** deja lo que tengas puesto en la Carrera Personalizada, **Aleatorio** deja que lo sortee el juego, y **Tu selección** construye un arco con el tiempo que marques.

## El safety car

**Ajustes** → **Configuración de carrera**, dentro del bloque **Multiplicadores automáticos**: **Safety car / Full Course Yellow**, con **Activado**, **Desactivado** y **Heredado**. Por defecto está en **Activado**.

**Activado** fuerza la regla en todas las carreras que lanza la app: se puede desplegar un full course yellow después de un incidente en pista. Armado no es lo mismo que garantizado: el juego sigue decidiendo si un incidente merece uno, así que una tarde limpia simplemente no lo ve nunca. **Desactivado** lo fuerza apagado en todas partes. **Heredado** no escribe la regla en absoluto, así que corre lo que tengas en tu propia Carrera Personalizada, y un preajuste cuenta como tuyo.

Así que, si quieres el safety car disponible en todas las carreras, **Activado** es toda la respuesta, y no necesitas tocar nada dentro del juego. Si no lo ves nunca, lee esa fila primero: en **Heredado** el mod no lo está pidiendo siquiera.

## Agresividad de la IA en AMS2 1.7.0

AMS2 1.7.0 divide la agresividad de la IA en «contra la IA» y «contra el jugador». La app escribe el mismo valor en las dos y comprueba las dos antes de la carrera.

## Los lanzamientos en VR leen otra configuración de pantalla

La ventana sin bordes es un ajuste de pantalla plana. El asistente lee y escribe la configuración de pantalla que el juego usa para su ventana de escritorio, y esa es la única que toca. Cuando lanzas por **SteamVR**, por **Oculus VR** o al modo OpenXR de AMS2 vía **Elegir en Steam**, el juego construye su ventana a partir de sus propios ajustes de pantalla de VR, que la app ni lee ni arregla. Una marca verde en el asistente no es una promesa sobre esa ventana.

Importa por cómo se construye una carrera: el mod conduce los menús del juego en la ventana de escritorio. Si esa ventana está minimizada, escondida detrás de algo o directamente sin dibujar, las escrituras entran a medias, y eso te llega como un **REVISA LA CONFIGURACIÓN** con una lista de grupos, o como una carrera con el coche o el circuito equivocados. Deja el espejo de escritorio de AMS2 a la vista mientras corre la configuración, y espera al **TODO LISTO** antes de tocar nada.

Shared Memory es exactamente el mismo requisito en VR, y su aviso aparece en el panel de dentro del casco.

## Cuando el mod no puede dibujar nada dentro del juego

Si la cortina y la chapa no aparecen nunca —ni **Configurando tu carrera…**, ni **TODO LISTO**— es que hay algo más enganchado al renderizador del juego y la superposición dentro del juego no llega a dibujarse.

El Smooth Motion de NVIDIA es el caso conocido: desactívalo en la NVIDIA App, en **Gráficos** → **Automobilista 2** → **Smooth Motion**, y reinicia el juego. Las superposiciones de captura y streaming que se enganchan a DirectX pueden hacer lo mismo.

No tienes que adivinar qué programa es. **Ajustes** → **Soporte** → **Ver log** lo nombra.

## Qué exige reiniciar AMS2

- Activar Shared Memory.
- El arreglo de la ventana sin bordes, que se escribe con el juego cerrado.
- Desactivar Smooth Motion.
- Cambiar **Máximo de coches en pista**, en **Ajustes** → **Rendimiento**: *Nuevo límite guardado. AMS2 lo lee al arrancar; si el juego está abierto ahora mismo, reinícialo para correr con este límite.*
- **Las parrillas en pista están desactualizadas**, solo si aparece: normalmente la app recarga las parrillas sin reiniciar, y solo te lo pide cuando eso falla. **Reiniciar AMS2 ahora** lo hace por ti.

## Si algo parece raro

- **«He terminado la carrera y no ha contado nunca»**: Shared Memory. Antes de darle a Empezar, la chapa del juego habría dicho **SHARED MEMORY DESACTIVADA**. Actívalo en AMS2 y reinicia el juego.
- **«La chapa dice REVISA LA CONFIGURACIÓN»**: lee la línea de abajo de la chapa, que nombra los grupos que no entraron. Un preajuste activo en la Carrera Personalizada y, en VR, una ventana de escritorio que no está a la vista son los dos motivos habituales.
- **«El ratón se me sale de la ventana del juego a los pocos segundos»**: AMS2 no está en ventana sin bordes.
- **«El asistente no me deja continuar»**: el **Requisito de pantalla** no está en verde. Cierra AMS2 y pulsa **Corregirlo por mí**; el paso se pone en verde al momento. **Re-comprobar** es para cuando lo pones tú dentro del juego.
- **«La carrera arrancó con un circuito o una regla que no elegí»**: un filtro de preajuste que quedó activo en el juego, o ese campo puesto en **Heredado** en **Ajustes** → **Configuración de carrera**.
- **«Nunca me sale un safety car»**: revisa **Safety car / Full Course Yellow**. En **Heredado** decide el valor del propio juego; **Activado** lo arma para todas las carreras, aunque el juego sigue teniendo que juzgar que un incidente lo merece.
- **«Dentro del juego no aparece nada: ni cortina ni chapa»**: hay algo envolviendo el renderizador. **Ajustes** → **Soporte** → **Ver log** lo nombra.
- **«He puesto la ventana sin bordes, pero en VR el juego sigue abriéndose en pantalla completa»**: los lanzamientos en VR leen sus propios ajustes de pantalla, que el asistente no toca.
- **«La ventana sin bordes me cuesta fotogramas frente a la pantalla completa»**: la ventana sin bordes es obligatoria y no hay modo de pantalla completa. En **Automático** la app está minimizada durante toda la carrera, así que no está dibujando sobre el juego mientras conduces. La palanca que sí tienes es **Ajustes** → **Rendimiento** → **Máximo de coches en pista**.

## Ver también

- [Instalación](ES-Installing)
- [Enlazar con AMS2](ES-Linking-With-AMS2)
- [La pantalla de precarrera](ES-Pre-Race)
- [Reportar un fallo](ES-Reporting-A-Bug)
- [Ajustes](ES-Settings)
- [Clima y formato de carrera](ES-Weather-And-Race-Format)
- [Jugar en VR](ES-Playing-In-VR)
- [Problemas en VR](ES-VR-Troubleshooting)
- [Resolución de problemas](ES-Troubleshooting)
- [Limitaciones conocidas](ES-Known-Limitations)

---

[English](Required-AMS2-Settings) · **Español** · [Português](PT-Required-AMS2-Settings) · [Italiano](IT-Required-AMS2-Settings) · [Deutsch](DE-Required-AMS2-Settings) · [Français](FR-Required-AMS2-Settings) · [Русский](RU-Required-AMS2-Settings) · [한국어](KO-Required-AMS2-Settings)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

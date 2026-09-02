# Skins

La pestaña que lista packs de libreas para Automobilista 2, te dice cuáles tiene ya tu juego e instala uno desde un archivo que sueltas sobre la ventana.

## Qué es esta pantalla

**Skins** está entre **Garaje** y **Ajustes** en la columna izquierda. El rótulo sobre el título todavía dice **AJUSTES · CONTENIDO**, herencia de cuando esto vivía dentro de **Ajustes**; ahora es una pestaña propia.

El título es **Libreas recomendadas**, y la línea de debajo —**instalar abre la ficha en overtake.gg — la descarga automática llegará más adelante**— es el resumen honesto de la pantalla. Hace dos cosas: te señala packs que merecen la pena y descomprime en tu juego uno que ya te hayas descargado. La cuadrícula es una selección que mantenemos nosotros, no una búsqueda de todo lo que se ha publicado jamás.

Aquí no cuesta nada créditos. Mientras se lee la lista, en el centro de la pantalla aparece **Cargando…**.

## Leer una carta

Cada carta es un pack.

La imagen es un coche de ese pack, y no siempre el principal. Se elige entre los coches que cubre el pack, prefiriendo uno que tenga foto en tu PC; los coches de seguridad, de ritmo y médicos se saltan mientras sirva cualquier otro, que es por lo que un pack que incluye uno no se anuncia con él. En la esquina superior izquierda está la clase en mayúsculas —**GT3 GEN 2**, **LMDH**, **F-RETRO GEN 1**— con un **+1** añadido cuando el pack cubre una segunda clase.

Bajo la imagen: el título, y después cuántas libreas lleva y quién lo hizo, como **36 libreas · por {autor}**. Un recurso que es una pintura suelta en vez de un pack dice **librea individual** en lugar del recuento.

Debajo, una fila de distintivos. Un pack que cubre más de una clase recibe un distintivo por clase. Después la temporada, normalmente un año y a veces un rango como **1997-1998**; un conjunto que no está atado a una temporada, o que no está atado a la realidad, lleva ahí una palabra en su lugar.

La franja inferior de la carta:

| Lo que ves | Qué significa |
|---|---|
| **INSTALAR ↗** | Tu juego no lo tiene. El botón abre la ficha del pack en overtake.gg, donde te descargas el archivo tú mismo. |
| **ABIERTO ✓** | Ya pulsaste ese botón en esta visita. Es un recordatorio, no un estado: sal de la pestaña y vuelve a ser **INSTALAR ↗**. |
| **28/28** e **INSTALADO** | Tu juego tiene este pack. La cifra verde es cuántas de sus libreas se han encontrado, frente a las que lleva. |
| **SIN IMAGEN** sobre un rombo | No existe foto de ese coche en tu PC. El pack está bien; lo que falta es la imagen. |

## Encontrar un pack

La caja de búsqueda, **Busca libreas, equipos, series…**, busca en el título del pack, en el autor y en la clase. Escribe `gt3` y responden todos los packs de GT3.

Los botones de al lado filtran por clase: **TODAS** y después un botón por cada clase presente en la lista. A la derecha, **{mostrados} de {total}** cuenta lo que hay en pantalla frente a lo que dejaron los filtros. **Sin resultados** sustituye a la cuadrícula cuando no encaja nada, y bajo la cuadrícula aparece un botón **Cargar más** cuando la lista filtrada ocupa más de una página.

Los packs que tu juego ya tiene se ordenan arriba; el resto van por título.

## Conseguir el archivo

La app todavía no descarga nada por ti. **INSTALAR ↗** abre la ficha del pack en overtake.gg en tu navegador, y el archivo lo coges tú a mano de ahí.

## Instalarlo

La banda bajo el título dice **Arrastra aquí un pack de skins (.zip / .rar / .7z) para instalarlo** y, debajo, **Puedes soltar el archivo en cualquier punto de esta ventana**. Esa segunda línea es literal: mientras estés en esta pestaña, vale cualquier punto de la ventana. Arrastra el archivo encima y la banda se ilumina y pasa a **Suelta para instalar**. Suelta un archivo cada vez: si arrastras varios a la vez solo se lee el primero, y mientras haya una instalación en marcha se ignora lo que sueltes.

Un panel ocupa la pantalla, titulado **Instalar pack de skins**:

1. **Analizando el pack…** mientras se descomprime el archivo en una carpeta temporal. Todavía no se ha escrito nada en tu juego.
2. **{n} coches en este pack** y después una fila por coche con **{n} libreas** al lado. Las filas usan los nombres que el propio juego da a los coches, como `bmw_m4_gt3`, que es como compruebas que el pack cubre el coche que querías.
3. Si el archivo lleva además pilotos de IA: **Este pack también incluye pilotos de IA: solo se instalan las skins; de los pilotos se encarga tu carrera.**
4. **Instalar** lo escribe. **Cancelar**, o pulsar fuera del panel, lo descarta, pero no mientras está trabajando.
5. **Instalando {n} coches…** y después **Instalado · reinicia AMS2 para verlo** en verde, en el extremo derecho de la banda de arrastre.

Lo que se copia son las carpetas de coche del árbol `Overrides` del archivo, dentro de la carpeta `Vehicles\Textures\CustomLiveries\Overrides` de tu instalación de AMS2, una carpeta por coche. Todo lo que el archivo guarde fuera de ese árbol se queda en el archivo: léeme, capturas y, sobre todo, los ficheros de pilotos de IA del pack, que pelearían con las parrillas que escribe tu carrera. Cada instalación queda anotada en el registro de actividad, así que aparece en un informe de errores: **Ajustes** → **Soporte** → **Registro de actividad** → **Ver registro**.

**Instalar** solo aparece cuando el archivo tiene pinta de ser un pack de skins. Cuando no la tiene, el panel lo dice y tu única salida es **Cancelar**.

Descomprimir necesita 7-Zip. La app trae una copia y, si no, recurre a la que ya haya en tu PC. Cuando no hay ninguna de las dos verás **Descomprimir el archivo necesita 7-Zip, y no se ha encontrado en este PC. Instálalo y suelta el pack otra vez.**, con un botón **Obtener 7-Zip** que abre la página de descarga en tu navegador. No se ha escrito nada; suelta el pack de nuevo cuando lo tengas.

## Reinicia el juego y vuelve a mirar

Automobilista 2 lee las libreas al arrancar, y el mod también. Instala un pack a mitad de sesión y el juego en el que estás no lo ha visto. Eso es todo lo que quiere decir **Instalado · reinicia AMS2 para verlo**.

Lanza el juego otra vez y llegan tres cosas juntas: los coches llevan la pintura nueva en pista, la carta de aquí pasa a **INSTALADO** con su recuento, y las fotos reales empiezan a sustituir a las de fábrica. Esas fotos se construyen en segundo plano a partir de las propias imágenes de previsualización del pack en cuanto la app vuelve a conectar con el juego, y las pantallas se van cambiando solas: la carta de aquí, **Garaje**, el selector de **LIBREA** de la precarrera y **Recuerdos**. Las ofertas de **Mercado** y las cartas de asiento de **Paddock** siguen dibujando la pintura de fábrica; ahí lo desactualizado es solo la imagen, el coche y el asiento que hay detrás son los correctos.

Una pintura cuyo *override* no declara imagen de previsualización no le da nada a la app que dibujar, así que conserva la foto de fábrica mientras el coche en pista lleva la tuya.

## Qué cambia un pack y qué no

Cambia el aspecto de los coches. Eso es todo.

En pista, la parrilla toma los nombres reales que llevan esas pinturas, y cada piloto acaba en el coche que lleva su nombre; se acabó encontrarse a un piloto con los colores de un equipo rival porque la ranura de fábrica cayó ahí. La excepción son los pilotos que tu carrera ya ha movido: cuando el mercado sienta a alguien en un asiento, se queda con el coche de ese asiento, porque ese traspaso es justo lo que quieres ver.

No renombra equipos, no cambia quién se alinea a tu lado, no añade ni quita coches ni pinturas, y no toca tus créditos, tu Rating ni tus puntos de reputación. Estos dos últimos son el par que la app pone fácil de confundir: el número de cuatro cifras que hay tras la etiqueta **REP** de la esquina superior derecha es tu **Rating**, no tus puntos de reputación. La etiqueta está en el sitio equivocado y se corregirá; [Glosario](ES-Glossary) pone los dos números uno al lado del otro.

Los packs que instalaste a mano, fuera de esta pantalla, cuentan exactamente igual. El mod lee la carpeta de libreas del juego, no este catálogo, así que cualquier cosa que esté ahí sale en las fotos y en los nombres de la parrilla. Lo que no va a hacer es encender una carta de aquí, porque puede que no haya carta para ella. [Libreas y packs de skins](ES-Skins-And-Liveries) cubre tus propias pinturas y qué es una librea dentro de tu carrera profesional.

## Qué comprueba realmente el distintivo INSTALADO

Es estricto a propósito. Un pack cuenta como presente solo cuando las pinturas de tu juego llevan exactamente los nombres que trae ese pack, exactamente en las ranuras en las que los trae. Por eso el recuento puede decir **19/28**: diecinueve de sus libreas están puestas y nueve no, normalmente porque un pack posterior para el mismo coche sobrescribió una parte.

Dos packs del mismo coche suelen compartir unos cuantos nombres: el mismo piloto, el mismo número, dos temporadas de diferencia. Un nombre compartido se le apunta al que coincide con más pinturas de las que hay de verdad en tu juego, que es el que instalaste; el otro se queda sin nada que reclamar y sin distintivo. Es por esto por lo que instalar un pack de 2025 no enciende el de 2024.

Lee el recuento, no el distintivo. **19/28** te dice exactamente hasta dónde llegó el pack.

## Quitar un pack

Aquí no hay botón de desinstalar. Borra la carpeta del coche de `Vehicles\Textures\CustomLiveries\Overrides` en tu instalación de AMS2 y reinicia el juego; el coche vuelve a sus pinturas de fábrica.

**Restaurar originales**, abajo a la izquierda en la pantalla del botón **Play**, es otra cosa. Te devuelve tus propios ficheros de parrilla de IA y quita los que escribe el mod. No toca las libreas instaladas.

## Si algo parece que no cuadra

- **«Instalé un pack y los coches siguen igual»** - Automobilista 2 lee las libreas al arrancar. Cierra el juego y vuelve a arrancarlo con **Play**, en el panel **Sesión** de **Inicio**.
- **«He reiniciado y la carta sigue sin decir INSTALADO»** - las pinturas de tu juego no llevan los nombres que trae ese pack. Comprueba que soltaste el archivo correcto y que no ha entrado encima un segundo pack del mismo coche.
- **«Dice 12/31 en vez de 31/31»** - solo están puestas algunas de las libreas de ese pack. La causa habitual es otro pack del mismo coche instalado después.
- **«Tengo dos packs de un coche y solo uno dice INSTALADO»** - el distintivo va al que coincide con más pinturas tuyas. Ese es el que está usando tu juego.
- **«Dice que el archivo no parece un pack de skins de AMS2»** - no hay ningún árbol `Overrides` dentro. Algunas descargas son un léeme o un manual, y otras envuelven un segundo archivo comprimido; descomprime ese tú y suelta el archivo interior.
- **«Descomprimir el archivo necesita 7-Zip»** - pulsa **Obtener 7-Zip**, instálalo y vuelve a arrastrar el pack. No se escribió nada en tu juego.
- **«No se pudo instalar: la ruta del juego no está configurada»** - la app no sabe dónde vive AMS2. Esa carpeta se elige una vez, en el asistente de primer arranque. Véase [Enlazar con AMS2](ES-Linking-With-AMS2).
- **«Solté el archivo y no pasó nada»** - tiene que ser un **.zip**, un **.rar** o un **.7z**, y tienes que estar en la pestaña **Skins**. Las demás pestañas no lo escuchan.
- **«La carta dice SIN IMAGEN»** - no existe foto de ese coche en tu PC. **Ajustes** → **Recursos del juego** → **Regenerar** construye las que faltan desde tu propia instalación de AMS2. Si el coche es de un DLC que no tienes, no hay nada de lo que construirla: véase [DLC y contenido que falta](ES-DLC-And-Missing-Content).
- **«La carta muestra un coche que no es el del título»** - la foto es uno de los coches del pack, elegido por tener imagen. Abre la ficha del pack para ver el conjunto entero.
- **«El distintivo de año dice varios o ficticio»** - el pack no está atado a una sola temporada: son varios años, o libreas ficticias. El catálogo usa esas dos palabras tal cual.
- **«Toda la cuadrícula dice Sin resultados y no he escrito nada»** - el catálogo no se ha cargado. Pulsa **TODAS** para limpiar el filtro de clase; si sigue vacío, repórtalo con el registro de **Ajustes** → **Soporte**.
- **«El tutorial dice que aquí puedo comprar libreas»** - la burbuja de **Catálogo** está equivocada; en esta pantalla no se compra nada. Elegir qué pintura lleva tu coche es gratis, en la pantalla de precarrera. Lo que cuesta créditos ahí es el coche. Véase [La pantalla de precarrera](ES-Pre-Race).
- **«El rótulo dice AJUSTES · CONTENIDO y no estoy en Ajustes»** - etiqueta obsoleta. Esta pantalla vivía ahí antes.
- **«Mis rivales salieron con nombres genéricos después de instalar un pack»** - el pack renombró ranuras con las que contaba la parrilla, y el juego descartó la entrada de parrilla de ese coche sin decir nada. [Rivales y parrillas](ES-Rivals-And-Grids) explica qué hacer.

## Véase también

- [Libreas y packs de skins](ES-Skins-And-Liveries)
- [Garaje](ES-Garage)
- [La pantalla de precarrera](ES-Pre-Race)
- [Rivales y parrillas](ES-Rivals-And-Grids)
- [Glosario](ES-Glossary)
- [Ajustes](ES-Settings)
- [Enlazar con AMS2](ES-Linking-With-AMS2)
- [DLC y contenido que falta](ES-DLC-And-Missing-Content)

---

[English](Skins) · **Español** · [Português](PT-Skins) · [Italiano](IT-Skins) · [Deutsch](DE-Skins) · [Français](FR-Skins) · [Русский](RU-Skins) · [한국어](KO-Skins)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

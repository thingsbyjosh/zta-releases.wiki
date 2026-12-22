# Versiones y actualizaciones

Qué significa el número de versión de la esquina, cómo llega uno más nuevo a tu PC y qué toca cuando llega.

## Dos números de versión que no tienen relación

**Zero to Apex** tiene el suyo, y se lee así: `0.8.3`. La pantalla **Jugar** lo imprime abajo a la izquierda con una `v` delante, y **Ajustes** → **Actualizaciones** imprime lo mismo como **Versión actual:**. Ese es el número que necesita un reporte de fallo.

**Automobilista 2** tiene el suyo, y es del juego. Cada versión del mod se valida contra versiones concretas del juego, y la app las nombra cuando toca: pulsa **Jugar** con una versión que no esté en esa lista y te sale el aviso ámbar **Versión de AMS2 no compatible**, con la versión que leyó de tu juego y las que esta versión del mod admite. Ese panel no está diciendo que tu instalación del mod esté rota: normalmente el juego se ha parcheado y el mod no ha llegado todavía. [Requisitos y compatibilidad](ES-Requirements-And-Compatibility) cuenta qué hacer al respecto.

## Pasar a la 0.8.3

**Esta versión funciona solo con AMS2 V1.7.0.** En versiones anteriores del juego la app se detiene con **Versión de AMS2 no soportada**. Si sigues en la rama `previousbuild` de Steam, quédate en Zero to Apex 0.8.2.

1. **Haz copia de tus partidas antes de instalar**: `%LocalAppData%\ZeroToApex\saves`.
2. Actualiza Automobilista 2 a la 1.7.0 e instala Zero to Apex 0.8.3. Tus carreras de la 0.8.2 se actualizan solas al abrirlas. **No las vuelvas a abrir con la 0.8.2**: no conoce las clases nuevas de AMS2 1.7.0.
3. Ve a **Ajustes** → **Assets del juego** → **Regenerar**. Sin ello no aparecen las fotos de los coches y circuitos nuevos. Un aviso en Inicio y en **Ajustes** te lo recuerda.
4. Si eres mecenas de Patreon, cierra la sesión en la app y vuelve a conectarte para actualizar tu nivel.

## Cómo te llega una versión nueva

La app pregunta sola, una vez, cada vez que la abres, y hay dos sitios donde ves la respuesta.

La pantalla **Jugar** lo imprime en la línea de abajo a la izquierda, justo detrás de la versión: **Estás al día**, o **Versión 0.8.3 disponible**, o el motivo por el que falló la comprobación.

Si hay algo más nuevo, aparece además un panel titulado **Actualización disponible** por encima de lo que estuvieras mirando, con el número de versión, un resumen de lo que ha cambiado, **Instalar ahora** y **Más tarde**. **Más tarde** lo guarda hasta la próxima vez que abras la app, así que vuelve; no es un no definitivo. El panel no aparece nunca sobre una carrera que ya has lanzado, ni sobre la pantalla de **Versión de AMS2 no compatible**: esa lleva su propio botón **Buscar actualización del mod**, que se convierte en **Instalar ahora** cuando encuentra una.

También puedes preguntar en cualquier momento, desde **Ajustes** → **Actualizaciones** → **Buscar actualizaciones**. En los dos casos la respuesta es una sola línea.

| Línea | Qué está pasando |
|---|---|
| **Comprobando…** | Está preguntando. El botón se desactiva mientras tanto. |
| **Estás al día** | No hay nada más nuevo publicado. |
| **Versión 0.8.3 disponible** | La hay. El botón pasa a ser **Instalar ahora**. |
| **Descargando… 47 %** | Se ha pulsado **Instalar ahora**. El porcentaje es el de la descarga. |
| **Reiniciando para aplicar la actualización…** | La descarga ha terminado y la app se está cerrando sola para volver con la versión nueva. |
| **Error de actualización:** con un motivo | Ha fallado la comprobación o la descarga. |

**Instalar ahora** hace el trabajo entero: descarga, instala y reinicia la app por ti. Las actualizaciones vienen siempre de la página oficial de releases, y la app solo instala una release que lleve la firma del propio mod.

Una comprobación fallida no te cuesta nada y no instala nada: te quedas en la versión que tenías. Al arrancar también es discreta: sin conexión sencillamente no hay panel, y el motivo aparece en la línea de la pantalla **Jugar** y en **Ajustes** → **Actualizaciones**. Vuelve a pulsar **Buscar actualizaciones** más tarde, o descarga la release a mano.

Cierra Automobilista 2 antes de instalar. La actualización no toca el juego y no lo cierra por ti, pero la app se reinicia para terminar, y un juego que ya está en marcha se queda con la versión con la que arrancó. La app lo dice con esas palabras cuando intentas engancharte a un juego ya abierto: *AMS2 ya está abierto. Windows solo lee el archivo del mod cuando el juego arranca, así que hay que reiniciarlo. Se perderá cualquier carrera en curso.*

## Leer qué ha cambiado antes de instalar

Cuando hay una actualización esperando, bajo la línea de versión aparece un bloque **Qué trae**, tanto en el panel de arranque como en **Ajustes** → **Actualizaciones**, con el mismo texto en los dos.

Es un titular por cambio, con la cantidad contada al lado como **N cambios**, agrupados bajo los mismos encabezados que usan las notas de la versión: **Fixed**, **Added** y demás. Esos encabezados se quedan en inglés aunque tengas la app en español, porque se copian directamente de las notas. La lista se desplaza sola cuando es larga.

**Ver el detalle** abre el párrafo que hay detrás de cada titular, y **Solo titulares** los vuelve a plegar. La guía de instalación que la página de la release añade al final no es un cambio y no se cuenta como tal.

Cuando las notas de una versión no están escritas con esa forma, no se dibuja ninguna lista y el panel se queda en el número de versión y los botones. No pasa nada; es que no hay nada que resumir.

## Qué le hace una actualización a tu carrera

Tus carreras viven en `%LOCALAPPDATA%\ZeroToApex\saves`, e instalar una versión no toca esa carpeta. Una carrera escrita por una build anterior se pone al día al cargarse, en la misma ranura. Algunas actualizaciones cambian la partida para siempre: una carrera abierta en la 0.8.3 no debe volver a abrirse con la 0.8.2, así que copia `saves` en otro sitio antes de actualizar. En la 0.8.3 las series de F1 1989, 1990 y 1991 siguen las clases nuevas del juego, y tus coches, el coche elegido, las estadísticas y la dificultad se quedan en la misma serie y librea. [Dónde vive tu partida](ES-Where-Your-Save-Lives) tiene la carpeta en detalle.

Lo que una actualización sí sustituye son los datos propios del mod: calendarios, series, la escalera, la lista de libreas recomendadas. Eso se aplica en el primer arranque de la app después de instalar.

## Cuando lo que se actualiza es el juego, no el mod

Merece la pena hacer dos cosas.

Los coches y circuitos nuevos llegan sin fotos hasta que ejecutas **Ajustes** → **Assets del juego** → **Regenerar**, que explica lo que va a hacer: *Regenera después de una actualización de AMS2 para recoger coches y circuitos nuevos. Las imágenes existentes se conservan; solo se crean las que falten.*

Y si el mod todavía no admite la versión nueva, lo que te encuentras al dar a **Jugar** es el ámbar **Versión de AMS2 no compatible**. **Buscar actualización del mod** es lo primero que hay que probar; **Continuar igualmente (bajo tu responsabilidad)** es lo segundo, y significa exactamente lo que dice.

## Si algo parece raro

- **«El panel de actualización volvió después de darle a Más tarde»** - **Más tarde** solo lo esconde durante esa sesión. Vuelve la próxima vez que abras la app, y sigue volviendo hasta que instales.
- **«Pulsé Instalar ahora y la app desapareció»** - eso es **Reiniciando para aplicar la actualización…** haciendo su trabajo. Dale un momento y vuelve con la versión nueva.
- **«Error de actualización y no se instaló nada»** - no se cambió nada y sigues en la versión que tenías. Prueba otra vez; si sigue fallando, instala la release a mano desde la página oficial.
- **«La app nunca mencionó una actualización y hay una nueva»** - la comprobación de arranque se calla cuando falla, y estar sin conexión se parece exactamente a eso. Abre **Ajustes** → **Actualizaciones** y pulsa **Buscar actualizaciones** para ver el motivo.
- **«Ajustes dice que estoy al día pero veo una release más nueva»** - la app solo ofrece lo que la página oficial de releases marca como la última. Vuelve a mirar más tarde, e instala esa release a mano si sigue igual.
- **«El panel de actualización no muestra ninguna lista de cambios»** - las notas de esa versión no tienen la forma que lee el resumen. El número de versión y los botones son el panel entero, y la instalación funciona con normalidad.
- **«He actualizado y un calendario, una serie o la escalera siguen como antes»** - los datos nuevos aterrizan en el primer arranque de la app después de instalar. Cierra la app del todo, vuelve a abrirla y reinicia AMS2 para que el juego relea las parrillas.
- **«He actualizado y mi carrera profesional ha desaparecido»** - ninguna actualización toca `saves`. Mira qué ranura aparece como **Activa** en la pantalla **Jugar**; puede haber otra seleccionada.
- **«El panel ámbar dice que mi versión de AMS2 no es compatible»** - el juego se ha parcheado por delante del mod. Primero **Buscar actualización del mod**, y solo después **Continuar igualmente (bajo tu responsabilidad)**.
- **«Los coches nuevos de la última actualización de AMS2 no tienen foto»** - **Ajustes** → **Assets del juego** → **Regenerar**. Conserva las imágenes que tienes y solo crea las que faltan.
- **«¿En qué versión estoy?»** - abajo a la izquierda de la pantalla **Jugar**, o en **Ajustes** → **Actualizaciones**. Las dos imprimen el mismo número, y ese es el que hay que citar.

## Ver también

- [Actualizar y desinstalar](ES-Updating-And-Uninstalling)
- [Requisitos y compatibilidad](ES-Requirements-And-Compatibility)
- [Dónde vive tu partida](ES-Where-Your-Save-Lives)
- [Ajustes](ES-Settings)
- [Limitaciones conocidas](ES-Known-Limitations)
- [Reportar un fallo](ES-Reporting-A-Bug)
- [Glosario](ES-Glossary)

---

[English](Versions-And-Updates) · **Español** · [Português](PT-Versions-And-Updates) · [Italiano](IT-Versions-And-Updates) · [Deutsch](DE-Versions-And-Updates) · [Français](FR-Versions-And-Updates) · [Русский](RU-Versions-And-Updates) · [한국어](KO-Versions-And-Updates)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

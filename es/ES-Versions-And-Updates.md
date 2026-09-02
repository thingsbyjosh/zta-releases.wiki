# Versiones y actualizaciones

Qué significa el número de versión de la esquina, cómo llega uno más nuevo a tu PC y qué toca cuando llega.

## Dos números de versión que no tienen relación

**Zero to Apex** tiene el suyo, y se lee así: `0.6.5`. La pantalla **Jugar** lo imprime abajo a la izquierda con una `v` delante, y **Ajustes** → **Actualizaciones** imprime lo mismo como **Versión actual:**. Ese es el número que necesita un reporte de fallo.

**Automobilista 2** tiene el suyo, y es del juego. Cada versión del mod se valida contra versiones concretas del juego, y la app las nombra cuando toca: pulsa **Jugar** con una versión que no esté en esa lista y te sale el aviso ámbar **Versión de AMS2 no compatible**, con la versión que leyó de tu juego y las que esta versión del mod admite. Ese panel no está diciendo que tu instalación del mod esté rota: normalmente el juego se ha parcheado y el mod no ha llegado todavía. [Requisitos y compatibilidad](ES-Requirements-And-Compatibility) cuenta qué hacer al respecto.

## Cómo te llega una versión nueva

La app pregunta sola, una vez, cada vez que la abres, y hay dos sitios donde ves la respuesta.

La pantalla **Jugar** lo imprime en la línea de abajo a la izquierda, justo detrás de la versión: **Estás al día**, o **Versión 0.6.5 disponible**, o el motivo por el que falló la comprobación.

Si hay algo más nuevo, aparece además un panel titulado **Actualización disponible** por encima de lo que estuvieras mirando, con el número de versión, un resumen de lo que ha cambiado, **Instalar ahora** y **Más tarde**. **Más tarde** lo guarda hasta la próxima vez que abras la app, así que vuelve; no es un no definitivo. El panel no aparece nunca sobre una carrera que ya has lanzado, ni sobre la pantalla de **Versión de AMS2 no compatible**: esa lleva su propio botón **Buscar una actualización del mod**, que se convierte en **Instalar ahora** cuando encuentra una.

También puedes preguntar en cualquier momento, desde **Ajustes** → **Actualizaciones** → **Buscar actualizaciones**. En los dos casos la respuesta es una sola línea.

| Línea | Qué está pasando |
|---|---|
| **Comprobando…** | Está preguntando. El botón se desactiva mientras tanto. |
| **Estás al día** | No hay nada más nuevo publicado. |
| **Versión 0.6.5 disponible** | Sí lo hay. El botón pasa a **Instalar ahora**. |
| **Descargando… 47 %** | Se ha pulsado **Instalar ahora**. El porcentaje es el de la descarga. |
| **Reiniciando para aplicar la actualización…** | La descarga ha terminado y la app se está cerrando sola para volver con la versión nueva. |
| **Error de actualización:** con un motivo | Ha fallado la comprobación o la descarga. |

**Instalar ahora** hace el trabajo entero: descarga, instala y reinicia la app por ti. Las actualizaciones vienen siempre de la página oficial de releases, y la app solo instala una release que lleve la firma del propio mod.

Una comprobación fallida no te cuesta nada y no instala nada: te quedas en la versión que tenías. Al arrancar también es discreta: sin conexión sencillamente no hay panel, y el motivo aparece en la línea de la pantalla **Jugar** y en **Ajustes** → **Actualizaciones**. Vuelve a pulsar **Buscar actualizaciones** más tarde, o descarga la release a mano.

Cierra Automobilista 2 antes de instalar. La actualización no toca el juego y no lo cierra por ti, pero la app se reinicia para terminar, y un juego que ya está en marcha se queda con la versión con la que arrancó. La app lo dice con esas palabras cuando intentas engancharte a un juego ya abierto: *AMS2 ya está abierto. Windows solo lee el archivo del mod cuando el juego arranca, así que hay que reiniciarlo. Se perderá cualquier carrera en curso.*

## Leer qué ha cambiado antes de instalar

Cuando hay una actualización esperando, bajo la línea de versión aparece un bloque **Novedades**, tanto en el panel de arranque como en **Ajustes** → **Actualizaciones**, con el mismo texto en los dos.

Es un titular por cambio, con la cantidad contada al lado como **N cambios**, agrupados bajo los mismos encabezados que usan las notas de la versión: **Fixed**, **Added** y demás. Esos encabezados se quedan en inglés aunque tengas la app en español, porque se copian directamente de las notas. La lista se desplaza sola cuando es larga.

**Ver el detalle** abre el párrafo que hay detrás de cada titular, y **Solo titulares** los vuelve a plegar. La guía de instalación que la página de la release añade al final no es un cambio y no se cuenta como tal.

Cuando las notas de una versión no están escritas con esa forma, no se dibuja ninguna lista y el panel se queda en el número de versión y los botones. No pasa nada; es que no hay nada que resumir.

## Qué le hace una actualización a tu carrera profesional

Nada. Tus carreras profesionales viven en `%LOCALAPPDATA%\ZeroToApex\saves`, e instalar una versión no toca esa carpeta. Una carrera escrita por una versión anterior se pone al día según se carga, conservando su dificultad por categoría, su modo de clima, su ajuste de banderas amarillas y sus contratos, y se queda en la misma ranura con el mismo dinero, la misma clasificación y el mismo registro de carreras. Desinstalar es lo único que puede eliminar una carrera, y solo si marcas la casilla que lo dice. [Dónde vive tu partida](ES-Where-Your-Save-Lives) tiene la carpeta al detalle, y copiar `saves\profiles\` a otro sitio es la copia de seguridad si aun así la quieres.

Lo que una actualización sí sustituye son los datos propios del mod: calendarios, series, la escalera y la lista de libreas recomendadas. Eso aterriza en el primer arranque de la app después de instalar, que es el reinicio que el actualizador ya hace por ti, así que para cuando vuelves a mirar la app ya ha pasado. Reinicia también Automobilista 2 antes de tu siguiente carrera, porque el juego lee las parrillas una vez, al arrancar.

## Cuando lo que se actualiza es el juego, no el mod

Merece la pena hacer dos cosas.

Los coches y circuitos nuevos llegan sin fotos hasta que ejecutas **Ajustes** → **Recursos del juego** → **Regenerar**, que explica lo que va a hacer: *Regenera después de una actualización de AMS2 para recoger coches y circuitos nuevos. Las imágenes existentes se conservan; solo se crean las que falten.*

Y si el mod todavía no admite la versión nueva, lo que te encuentras al dar a **Jugar** es el ámbar **Versión de AMS2 no compatible**. **Buscar una actualización del mod** es lo primero que hay que probar; **Continuar de todos modos (bajo tu responsabilidad)** es lo segundo, y significa exactamente lo que dice.

## Etiquetas que esta versión tiene mal

Hay cosas en pantalla que se sabe que están mal y esperan a una versión futura. Están escritas aquí para que no te pases una tarde decidiendo si el error es tuyo.

La etiqueta **REP** de la esquina superior derecha, debajo de tu nombre, muestra un número de cuatro cifras. **Ese número es tu Rating, no tus puntos de reputación.** La etiqueta está en el sitio equivocado y se corregirá. Hasta entonces, lee esa esquina como tu Rating: tu nivel deportivo, con el que se miden los asientos y tu puesto mundial. Tus puntos de reputación son el número de dos o tres cifras que hay en **Mercado**, bajo el epígrafe **REPUTACIÓN**. Después de una carrera, **Resultados** enseña los dos uno al lado del otro, una tarjeta **ELO** y una tarjeta **REP**, que es la forma más rápida de ver que son dos números separados. [Glosario](ES-Glossary) explica qué mueve cada uno.

[Limitaciones conocidas](ES-Known-Limitations) lleva el resto de lo que esta versión todavía no hace.

## Si algo parece mal

- **«El panel de actualización volvió después de darle a Más tarde»** - **Más tarde** solo lo esconde durante esa sesión. Vuelve la próxima vez que abras la app, y sigue volviendo hasta que instales.
- **«Pulsé Instalar ahora y la app desapareció»** - eso es **Reiniciando para aplicar la actualización…** haciendo su trabajo. Dale un momento y vuelve con la versión nueva.
- **«Error de actualización y no se instaló nada»** - no se cambió nada y sigues en la versión que tenías. Prueba otra vez; si sigue fallando, instala la release a mano desde la página oficial.
- **«La app nunca mencionó una actualización y hay una nueva»** - la comprobación de arranque se calla cuando falla, y estar sin conexión se parece exactamente a eso. Abre **Ajustes** → **Actualizaciones** y pulsa **Buscar actualizaciones** para ver el motivo.
- **«Ajustes dice que estoy al día pero veo una release más nueva»** - la app solo ofrece lo que la página oficial de releases marca como la última. Vuelve a mirar más tarde, e instala esa release a mano si sigue igual.
- **«El panel de actualización no muestra ninguna lista de cambios»** - las notas de esa versión no tienen la forma que lee el resumen. El número de versión y los botones son el panel entero, y la instalación funciona con normalidad.
- **«He actualizado y un calendario, una serie o la escalera siguen como antes»** - los datos nuevos aterrizan en el primer arranque de la app después de instalar. Cierra la app del todo, vuelve a abrirla y reinicia AMS2 para que el juego relea las parrillas.
- **«He actualizado y mi carrera profesional ha desaparecido»** - ninguna actualización toca `saves`. Mira qué ranura aparece como **Activa** en la pantalla **Jugar**; puede haber otra seleccionada.
- **«El panel ámbar dice que mi versión de AMS2 no es compatible»** - el juego se ha parcheado por delante del mod. Primero **Buscar una actualización del mod**, y solo después **Continuar de todos modos (bajo tu responsabilidad)**.
- **«Los coches nuevos de la última actualización de AMS2 no tienen foto»** - **Ajustes** → **Recursos del juego** → **Regenerar**. Conserva las imágenes que tienes y solo crea las que faltan.
- **«En la esquina pone REP pero ese número parece mi ELO»** - es tu Rating. La etiqueta está mal y se corregirá. Los puntos de reputación están en **Mercado**, bajo **REPUTACIÓN**.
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

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

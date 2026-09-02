# Reportar un fallo

Un reporte que acaba arreglado tiene cuatro partes: qué esperabas, qué pasó en su lugar, más o menos cuándo pasó, y los dos archivos de registro que el mod guarda justo para esto.

## Las cuatro partes

Tres de ellas solo puedes escribirlas tú. El registro no las dice.

1. **Qué esperabas.** «Esperaba poder firmar la oferta.»
2. **Qué pasó en su lugar.** «El botón no hizo nada.»
3. **Cuándo, y con qué frecuencia.** La hora del reloj hace que tu línea se encuentre en segundos. Que pase siempre o que pasara una sola vez decide cómo se persigue.
4. **Los registros.** Adjuntos como archivos, no como capturas de pantalla de archivos.

Después, el contexto que estrecha el cerco: qué carrera profesional, tu versión de **Ajustes** → **Actualizaciones** → **Versión actual:**, y si AMS2 estaba abierto o estabas en la app a solas. Si va de una carrera, di la serie, la ronda, la clase y el circuito. Si va de un asiento, di el equipo.

Lo más útil que puedes hacer antes de mandar nada es reproducir el fallo una vez, en limpio: reinicia la app, haz la secuencia más corta que lo provoque, para, y copia los registros. Un archivo que cubre un intento vale más que uno que cubre una tarde entera.

## Los dos archivos

**Ajustes** → **Soporte** contiene una tarjeta, **Registro de actividad**: *Un solo archivo con todo lo que ha pasado: carreras, compras, cambios de dificultad, acciones de la app. Si algo va mal, comparte este archivo con tu reporte.* El botón **Ver registro** que hay al lado abre `%LOCALAPPDATA%\ZeroToApex\logs` en el Explorador.

Ahí dentro hay dos archivos, y quieres los dos.

| Archivo | Qué es |
|---|---|
| `zta_support.log` | Tu sesión escrita en frases: qué abriste, qué hizo el mod, qué falló y por qué. Este léelo tú antes de escribir nada. |
| `zta_engine.log` | El detalle de dentro de AMS2. Mucho más largo y mucho más técnico. Adjúntalo igualmente, porque una caída se explica aquí y en ningún otro sitio. |

Los dos son texto plano, y los dos sellan cada línea con la fecha y la hora hasta el milisegundo. Así es como una línea de uno se empareja con una del otro, y con el momento que recuerdas.

Ninguno crece para siempre. Cuando uno se hace muy grande, el mod lo empieza de cero en el siguiente lanzamiento y escribe una línea diciendo que lo ha hecho, así que sácalos poco después del problema y no tres sesiones más tarde.

## Lo que ya está ahí dentro, para que no lo escribas tú

- La versión de la app y el idioma de la interfaz, en la primera línea de la sesión.
- Todas las carpetas que la app fue a buscar al arrancar, cada una marcada como encontrada o ausente.
- Todas las pantallas que abriste, por orden y, para ofertas, negociaciones y eventos, el identificador de la que estabas mirando.
- Todas las órdenes que la app le mandó al juego y lo que volvió, rechazos incluidos, con el motivo escrito. Una orden que no llegó siquiera al juego se anota exactamente así.
- Cada carrera: tu puesto final, el tamaño del pelotón, la serie, la clase y el circuito, y tu mejor vuelta.
- Si cada valor de la configuración de carrera entró en el juego, o cuáles no.
- Cada movimiento de dinero, con su causa.
- Los cambios de dificultad, una línea por categoría, incluido lo que midió la carrera de calibración y cualquier carrera que el mod decidió no contar.
- Las fotos de coche, los mapas de circuito y las imágenes de packs que no se pudieron cargar, con la ruta exacta que falló.
- Las partidas que no se pudieron guardar, y si tu guardado anterior sobrevivió.
- Las caídas de la interfaz. La pantalla **Algo ha ido mal** escribe el fallo en el registro *antes* de aparecer, así que ya está anotado cuando pulsas **Reiniciar la app**.

Esto último tiene un tope. Después de una racha de errores de interfaz en una misma sesión, el registro deja de anotarlos y escribe una línea diciéndolo, y los errores idénticos seguidos se agrupan en uno. Las dos cosas existen para que una pantalla rota no entierre todo lo demás, y las dos son un motivo para reiniciar y reproducir el fallo una vez en lugar de seguir jugando una hora.

## Lee el registro primero, porque algunos fallos nombran su propia solución

Está escrito para que lo leas tú, no solo nosotros.

Cuando AMS2 tira nuestra parrilla y acabas corriendo contra pilotos genéricos, el registro lo dice, lista los pilotos que no reconoció y da la solución: quita o desactiva el pack de libreas, o regenera las parrillas desde **Ajustes** y reinicia AMS2. Cuando un circuito usa una variante de kit aerodinámico de una clase que el mod todavía no cubre, el registro dice que el pack de libreas *no* tiene la culpa y te pide que reportes el nombre de la clase, que imprime. Cuando otro programa está envolviendo el renderizador del juego y el panel de dentro del juego no puede dibujarse, nombra ese programa y el ajuste que hay que apagar. Cuando la configuración de carrera no se pudo aplicar a tiempo, dice qué partes se quedaron como las tenía el juego. Cuando la memoria compartida se queda muda durante una carrera, te dice que esa carrera no se puede puntuar y te manda a **Options** → **System** → **Shared Memory** = **"Project CARS 2"** en AMS2.

Cuando una línea trae solución, puede que no necesites reportar nada. Cuando no la trae, pegar la línea es mejor que describirla.

## Después de que AMS2 se cierre solo

Arranca la app y vuelve a vincular. El registro de soporte abre la sesión nueva con una línea diciendo que la sesión de juego anterior terminó en una caída, y nombra el componente que tumbó el juego. Esa única línea suele ser el reporte entero.

También puede aparecer un archivo llamado `zta_crash_<fecha>_<hora>.dmp` junto a los registros. Es una instantánea del juego en el momento en que murió, y solo se conservan los tres más recientes para que no te llenen el disco. Es un archivo grande, así que mándalo solo si te lo piden. Lo primero que se lee es la línea del registro.

## Cosas que ya se conocen

Reportar estas otra vez te cuesta tiempo y no nos dice nada nuevo.

**El número REP de la esquina superior derecha.** Debajo de tu nombre la app muestra la etiqueta **REP** seguida de un número de cuatro cifras. Ese número es tu Rating, no tus puntos de reputación. Son dos cosas distintas: el Rating es tu nivel deportivo y siempre tiene cuatro cifras, mientras que los puntos de reputación empiezan en cero y se quedan pequeños durante mucho tiempo. La etiqueta está en el sitio equivocado y se corregirá. Hasta entonces, lee esa esquina como tu Rating y lee tus puntos de reputación en **Mercado**, bajo **REPUTACIÓN**. [Glosario](ES-Glossary) deja claro cuál es cuál y dónde se ve cada uno.

**Modo seguro: esta versión de AMS2 no es compatible; las acciones del juego están desactivadas.** y el aviso **Versión de AMS2 no compatible** son el mod negándose a correr contra una versión de AMS2 con la que no se ha comprobado. Eso es una protección, no un fallo. Lo que sí merece la pena contarnos es en qué versión de AMS2 estás.

**Requiere DLC** en una serie, y una ronda atada a un circuito que no tienes, son contenido que no posees y no un fallo. El registro nombra el pack.

[Limitaciones conocidas](ES-Known-Limitations) lleva el resto de la lista.

## Dónde mandarlo

**Únete al Discord** es el botón que hay al pie de la columna derecha de **Inicio**, y en la ventana de Jugar antes de que el juego esté vinculado. Se abre en tu navegador de siempre.

Compartir datos de carrera es otra cosa. **Ajustes** → **Enviar datos de carrera** envía la clase, el circuito, los ajustes de lanzamiento, el resultado y los tiempos por vuelta de cada carrera para poder afinar la dificultad de la IA, y nunca lleva un registro ni un mensaje. Activarlo no reporta nada, y desactivarlo no te impide reportar.

## Si algo parece mal

- **«Ver registro me abrió una carpeta vacía»** - la app crea la carpeta se haya escrito algo dentro o no. Si `zta_support.log` está y `zta_engine.log` no, el mod nunca llegó a cargarse dentro de AMS2. Eso es lo que hay que reportar, y el primer archivo lo explica.
- **«La app no abre en absoluto, así que no hay registro»** - la carpeta sigue conteniendo la última sesión que sí corrió. Sus líneas finales son la mejor prueba que hay. Mándalas, y di que es la ejecución anterior a la que falló.
- **«El registro se corta a mitad de mi sesión»** - deja de anotar errores de interfaz después de una racha de ellos, y escribe una línea diciéndolo. Reinicia, reprodúcelo una vez y manda ese archivo más corto.
- **«Está la tarde entera en el archivo y no sé qué importa»** - guíate por la hora. Todas las líneas llevan una, hasta el milisegundo.
- **«El archivo es demasiado grande para adjuntarlo»** - comprímelo, o recórtalo a los minutos de alrededor del fallo y avisa de que lo has recortado.
- **«No quiero que se publiquen las rutas de mis carpetas»** - las líneas de arranque enumeran las rutas que la app comprobó, y ahí está tu nombre de usuario de Windows. El nombre de tu piloto también. Bórralos antes de publicar. No se registra nada más sobre tu PC.
- **«No encuentro mi número de versión»** - **Ajustes** → **Actualizaciones**, la línea que pone **Versión actual:**.
- **«Me salió Algo ha ido mal y reinicié antes de copiar nada»** - el fallo se escribió antes de que apareciera la pantalla, y reiniciar no borra el archivo. Sigue ahí.
- **«Mi carrera no se puntuó y quiero reportarlo»** - busca primero la línea de la memoria compartida. Si está, la solución está en las opciones del propio AMS2, y esa carrera está perdida de todas formas.

## Ver también

- [Resolución de problemas](ES-Troubleshooting)
- [Limitaciones conocidas](ES-Known-Limitations)
- [Dónde vive tu partida](ES-Where-Your-Save-Lives)
- [Ajustes](ES-Settings)
- [Glosario](ES-Glossary)
- [Versiones y actualizaciones](ES-Versions-And-Updates)
- [Problemas en VR](ES-VR-Troubleshooting)

---

[English](Reporting-A-Bug) · **Español** · [Português](PT-Reporting-A-Bug) · [Italiano](IT-Reporting-A-Bug) · [Deutsch](DE-Reporting-A-Bug) · [Français](FR-Reporting-A-Bug) · [Русский](RU-Reporting-A-Bug) · [한국어](KO-Reporting-A-Bug)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

# Enlazar con AMS2

Zero to Apex funciona dentro de Automobilista 2. Hasta que los dos están unidos, solo tienes la pantalla de **Jugar** y nada más: ni pestañas ni carrera. La app hace ese enlace ella sola, siempre, desde el botón **Jugar**.

## La app tiene que arrancar el juego

Pulsa **Jugar** y el botón va contando cada paso según ocurre: **Lanzando AMS2…**, **Esperando a AMS2…**, **Enlazando con AMS2…**, **Conectando…**. Detrás de esas palabras, la app mete su archivo de superposición en tu carpeta de Automobilista 2, arranca el juego a través de Steam, espera a que el juego aparezca y después se queda hablando con él todo el rato que juegues.

El orden es lo importante, y la propia app lo dice cuando tiene que reiniciarte el juego: **AMS2 ya está abierto. Windows solo lee el archivo de superposición cuando arranca el juego, así que hay que reiniciarlo. Se perderá cualquier carrera en curso.** A un juego que ya está corriendo no se le puede unir después. No hay una segunda vía de entrada.

Bajo el botón, **Modo de lanzamiento del juego** decide cómo se arranca el juego: **Plano** o **VR**. Elegir **VR** despliega debajo la lista de runtimes —**SteamVR**, **Oculus VR**, **Elegir en Steam**— junto con los ajustes del panel del casco.

## Arrancar AMS2 por tu cuenta no enlaza, y no hay ningún ajuste para eso

Ese archivo es `dinput8.dll`, y va junto al ejecutable del juego. La app lo copia ahí cuando pulsas **Jugar** y lo retira cuando cierras la app; si a la app la mataron en lugar de cerrarla, la copia que quedó se limpia la próxima vez que se abre. Sin él, lanzar Automobilista 2 desde Steam, desde un acceso directo del escritorio o desde la carpeta del juego te da AMS2 a secas: sin carrera, sin tus parrillas, sin resultado registrado. Ningún ajuste cambia eso. Pasa siempre por **Jugar**.

Hay dos efectos secundarios de esa limpieza que conviene conocer. Si ya tenías un `dinput8.dll` tuyo de otro mod, el tuyo se aparta antes de meter el nuestro y se devuelve cuando el nuestro sale, así que los dos nunca se sobrescriben. Y Windows no deja que la app borre un archivo que el juego sigue teniendo abierto, así que cerrar la app con AMS2 todavía en marcha hace que la app espere primero a que el juego se cierre. Esa espera se agota al cabo de medio minuto aproximadamente. Si el juego aguanta más, el archivo se queda donde está hasta la próxima vez que abras la app, y en ese hueco arrancar AMS2 por tu cuenta sí carga el mod, sin ninguna app con la que hablar.

Hay un caso en el que la app se une deliberadamente a un juego que no arrancó ella. Cierra la app y deja AMS2 en marcha: el mod sigue cargado dentro del juego, y abrir la app otra vez la vuelve a enlazar directamente. Eso es lo único que quiere decir la línea bajo el botón con **Inicia AMS2 o pulsa Jugar para enlazar.** Desde cero, con la carpeta del juego limpia, arrancar AMS2 por tu cuenta no enlaza nada.

## Qué significa cada estado de la pantalla de Jugar

| Qué dice la pantalla | Qué está pasando | Qué hacer |
|---|---|---|
| **Jugar** | Todavía no hay nada enlazado en esta sesión. | Elige una ranura de carrera y púlsalo. |
| **Lanzando AMS2…** → **Esperando a AMS2…** → **Enlazando con AMS2…** → **Conectando…** | La secuencia normal. | Esperar. En un primer arranque el botón sigue atenuado hasta que termina. |
| **Reconectar** | Estabas enlazado y el enlace se ha caído. | Púlsalo. Si el juego ya no está, se lanza otra vez. |
| **AMS2 se ha cerrado. Pulsa Reconectar para volver a lanzarlo.** | El proceso del juego ya no está ahí. | Pulsa **Reconectar**. |
| **AMS2 está en marcha pero no enlazado con la app.** | El juego está vivo pero todavía no ha contestado. | Lee el párrafo siguiente antes de pulsar nada. |
| **AMS2 no ha arrancado a tiempo.** | El juego no ha aparecido dentro del plazo de espera. | Mira más abajo. No es definitivo. |

El estado **no enlazado** merece cuidado, porque aparece durante lanzamientos perfectamente normales. La app da el juego por no enlazado unos diez segundos después de que aparezca el proceso sin contestar, y Automobilista 2 tarda mucho más que eso en llegar a su menú principal. Verlo mientras el juego sigue en sus pantallas de carga no significa que pase nada. Déjalo estar: en cuanto el juego conteste, la pantalla cambia a la app sola. Tómatelo en serio solo si AMS2 lleva un rato parado en su propio menú principal.

Ese mensaje aún termina con *Pulsa Enlazar para conectar*. Ya no hay botón de Enlazar; el botón que hay debajo dice **Reiniciar AMS2**, y pulsarlo es cosa de dos pasos, a propósito. La primera pulsación solo se explica —**AMS2 ya está abierto. Windows solo lee el archivo de superposición cuando arranca el juego, así que hay que reiniciarlo. Se perderá cualquier carrera en curso.**— y se convierte en **Sí, cerrar y reiniciar**. No se cierra nada hasta que pulsas ese segundo.

## «AMS2 no ha arrancado a tiempo»

La app le da al juego unos dos minutos para aparecer antes de decir esto. Significa que el juego nunca apareció, así que no va de los archivos del propio mod: si el software de seguridad los retiene, la app se detiene antes, en **Lanzando AMS2…**, y al juego no se le llega a pedir que arranque. Las causas habituales están todas del lado de Steam:

- Steam está actualizando el juego, o compilando sombreadores. El primer arranque tras un parche de AMS2 es el lento.
- El modo de lanzamiento está en **Elegir en Steam**, así que Steam ha abierto su propio selector y está esperando a que le contestes. La app no puede contestar por ti.
- El lanzamiento se canceló o se descartó en Steam mientras la app seguía contando.
- El juego está en un disco lento y arrancaba en frío.

El mensaje no es el final del intento. La app sigue escuchando después de que aparezca, así que si AMS2 aún está cargando, no hagas nada: cuando el juego conteste por fin, la app se abre sola.

No pulses **Jugar** otra vez para meterle prisa. Con AMS2 ya en marcha, **Jugar** cierra el juego y lo empieza de cero, y aquí lo hace sin preguntar, porque la confirmación solo existe en el estado **no enlazado**. Estarías tirando a la basura la carga que ya has pagado.

## Cuando el enlace está bloqueado, no lento

Hay dos cosas que paran un lanzamiento antes de que el juego llegue a abrirse, y no se parecen en nada.

La primera no da ningún mensaje. La app tiene que meter `dinput8.dll` en tu carpeta de juego antes de arrancar nada, y si ese paso falla, el botón se queda en **Lanzando AMS2…** y a Steam no se le llama nunca. En pantalla no cambia nada más, así que un botón que lleva un minuto diciendo **Lanzando AMS2…** sin ninguna ventana de Steam es el síntoma. La causa habitual es el software de seguridad poniendo ese archivo en cuarentena: reinicia la app y después mira en Seguridad de Windows, en Protección antivirus y contra amenazas, dentro del Historial de protección, si hay algo nuestro en cuarentena; si lo hay, reinstala desde la publicación oficial y reporta el archivo a tu proveedor de seguridad como falso positivo. La otra causa es AMS2 negándose a cerrarse después de que confirmaras un reinicio, ya que la app no puede sobrescribir un archivo que el juego está reteniendo: espera unos quince segundos a que el juego se vaya y ahí se queda. Cierra el juego desde Windows y vuelve a pulsar **Jugar**. En cualquiera de los dos casos, el fallo queda escrito en el registro de soporte.

La segunda es un panel. **Versión de AMS2 no compatible** es la puerta de compatibilidad, y sustituye por completo a las ranuras de carrera y al botón, deteniendo el lanzamiento antes de tocar el juego: *Correr sobre una versión sin validar puede colgar el juego.* Nombra tu versión y aquellas contra las que se validó esta versión del mod, y ofrece **Buscar una actualización del mod** —normalmente la respuesta correcta, ya que a un parche de AMS2 le suele seguir una actualización del mod— o **Continuar de todas formas (bajo tu responsabilidad)**, que lanza igualmente.

Si corres ese riesgo y el juego resulta ser una versión que el mod no conoce, acabas dentro de la app con todo legible pero nada lanzable. El panel **Sesión** de **Inicio** lo dice entero: **Modo seguro: esta versión de AMS2 no es compatible; las acciones del juego están desactivadas.** Nunca sale en la pantalla de Jugar, porque para entonces ya estás dentro de la app.

## Una vez enlazado

Las pestañas, tu saldo y tu nombre aparecen arriba. El panel **Sesión** de **Inicio** muestra la chapa **Conectado** y la línea **AMS2 está en marcha y enganchado. Cambia a la ventana del juego para conducir.**

Cuando AMS2 llega a su menú principal, la app se pone delante, en el modo de ventana en el que la dejaste. Eso es **Cambio de foco automático**, en **Preferencias de la app** dentro de **Ajustes**, puesto en **Automático**; cámbialo a **Manual** y las ventanas las manejas tú. En VR, con el panel del casco activado, la app deliberadamente no roba el foco, porque quitarle el foco al juego ahí puede atascarle la carga.

Hay una cosa mal etiquetada en esa barra superior. Bajo tu nombre está **REP** seguido de un número de cuatro cifras. Ese número es tu **Rating**, no tus puntos de reputación: es la misma cifra que muestra el panel **Rating** de **Inicio**, y puedes poner las dos una al lado de la otra para comprobarlo. La etiqueta está mal puesta y se corregirá; hasta que lo esté, lee esa esquina como tu Rating. Tus puntos de reputación son el número de dos o tres cifras de **Mercado**, bajo **REPUTACIÓN**.

Una vez enlazado pueden aparecer dos bandas en la parte superior, y las dos van del enlace, no de tu carrera. **Shared Memory desactivada en AMS2** significa que el mod no puede leer tus resultados en absoluto, y lleva la solución exacta. **Las parrillas en pista están desactualizadas** significa que hay pilotos que han cambiado de asiento desde que arrancó el juego; AMS2 solo lee las parrillas al lanzarse, así que la banda ofrece **Reiniciar AMS2 ahora**, que cierra y relanza el juego por ti, y **Descartar** si prefieres correr con las alineaciones viejas.

Cerrar la app con el juego abierto pregunta **¿Cerrar también AMS2?**, con **Cerrar ambos**, **Solo la app** y **Cancelar**.

## Si algo no cuadra

- **«Dice que AMS2 está en marcha pero no enlazado, y el juego sigue en la pantalla de carga»**: eso es que la app todavía no ha tenido noticias del juego. Espera a que AMS2 esté de verdad en su menú principal antes de creértelo, y no pulses **Reiniciar AMS2** mientras tanto.
- **«Me dice que pulse Enlazar y no hay ningún botón de Enlazar»**: el texto está desactualizado. El botón que hay bajo esa línea es **Reiniciar AMS2**, y pide confirmación antes de cerrar nada.
- **«Lancé el juego desde Steam y la app nunca conectó»**: la app tiene que arrancar el juego. `dinput8.dll` entra en tu carpeta de juego cuando pulsas **Jugar**, y Windows solo lo lee mientras el juego arranca, nunca después. Cierra AMS2 y pulsa **Jugar**.
- **«Se agotó el tiempo, y eso que tenía el antivirus apagado y todo»**: **AMS2 no ha arrancado a tiempo.** no va de los archivos del mod: significa que Steam no consiguió poner el juego en marcha en dos minutos. Steam ocupado, un selector de lanzamiento esperando respuesta, o un lanzamiento cancelado. Deja la app abierta y no vuelvas a pulsar **Jugar**: se enlaza sola cuando el juego conteste.
- **«Se queda en Conectando… para siempre»**: ahí no se queda mucho rato. En unos segundos se convierte o en **AMS2 se ha cerrado. Pulsa Reconectar para volver a lanzarlo.** o en **AMS2 está en marcha pero no enlazado con la app.**, y cada uno tiene su fila en la tabla de arriba. Si de verdad se queda ahí, es que el juego contesta despacio, no que no conteste: en VR sobre todo, donde el motor puede tardar unos quince segundos más en responder.
- **«Tenía dos copias del juego abiertas y no enlazó ninguna»**: solo un juego a la vez puede tener el enlace, y la app habla con la copia que lo reclamó primero. La otra corre sin enlace ninguno. Cierra todas las copias de AMS2 y pulsa **Jugar** una vez.
- **«Jugar no hace nada y el botón sigue atenuado»**: si aún dice **Jugar**, es que no hay ninguna carrera seleccionada, y la línea de debajo dice **Elige una carrera, o crea una, para empezar**. Si dice **Lanzando AMS2…** y Steam no se abre nunca, es que `dinput8.dll` no se pudo poner en su sitio: o algo lo puso en cuarentena o AMS2 no se cerraba. Mira la sección de arriba.
- **«Ayer funcionaba y hoy no enlaza»**: si AMS2 se actualizó por la noche, en vez de un enlace tienes **Versión de AMS2 no compatible**. Usa **Buscar una actualización del mod**.
- **«La app no encuentra mi juego»**: la carpeta del juego se elige una vez, en el asistente de la primera ejecución, en **Buscando Automobilista 2** → **Instalación del juego**. La detección lee la propia lista de bibliotecas de Steam, así que el juego puede estar en cualquier unidad, pero solo si Steam se instaló donde Steam lo pone. Si no, sale **No encontrado** y eliges la carpeta con **Elegir carpeta…**.
- **«Necesito enviarle esto a alguien»**: **Ajustes** → **Soporte** → **Ver registro** abre la carpeta con los dos archivos que hay que adjuntar. Ahí queda escrito cada intento de lanzamiento, cada ruta que la app encontró o no encontró, y cada enlace caído.

## Ver también

- [Instalación](ES-Installing)
- [Requisitos y compatibilidad](ES-Requirements-And-Compatibility)
- [Ajustes necesarios en AMS2](ES-Required-AMS2-Settings)
- [Jugar en VR](ES-Playing-In-VR)
- [Problemas en VR](ES-VR-Troubleshooting)
- [Resolución de problemas](ES-Troubleshooting)
- [Reportar un fallo](ES-Reporting-A-Bug)
- [Glosario](ES-Glossary)

---

[English](Linking-With-AMS2) · **Español** · [Português](PT-Linking-With-AMS2) · [Italiano](IT-Linking-With-AMS2) · [Deutsch](DE-Linking-With-AMS2) · [Français](FR-Linking-With-AMS2) · [Русский](RU-Linking-With-AMS2) · [한국어](KO-Linking-With-AMS2)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

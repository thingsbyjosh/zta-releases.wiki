# Actualizar y desinstalar

Cómo se actualiza la app, qué escribe en tu carpeta de Automobilista 2, y cómo recuperar cada uno de esos archivos.

## Actualizar a la 0.8.3

Haz antes copia de `%LocalAppData%\ZeroToApex\saves`. Esta versión funciona solo con AMS2 V1.7.0; si sigues en la rama `previousbuild` de Steam, quédate en la 0.8.2. Después de instalar, ve a **Ajustes** → **Assets del juego** → **Regenerar**, y no vuelvas a abrir con la 0.8.2 una carrera actualizada. [Versiones y actualizaciones](ES-Versions-And-Updates) tiene los pasos.

## Actualizar la app

La app busca una versión nueva cada vez que se abre. Si la hay, aparece un panel titulado **Actualización disponible** con el número de versión, una lista de **Qué trae** y dos botones.

**Qué trae** es un titular por cambio, con el número de cambios contado al lado. **Ver el detalle** abre el párrafo que hay bajo cada titular y **Solo titulares** los vuelve a plegar. Cuando las notas de una publicación no están escritas con esa forma, el bloque simplemente no se dibuja, y el resto del panel funciona como siempre.

**Más tarde** guarda el panel hasta la próxima vez que abras la app. Nunca aparece encima de una carrera que ya has lanzado.

También puedes ir a buscarla tú. **Ajustes** → **Actualizaciones** muestra la **Versión actual** y un botón **Buscar actualizaciones**, y responde con **Estás al día** o con la versión que hay disponible, seguida del mismo bloque de **Qué trae** y un botón **Instalar ahora**. La pantalla del botón **Jugar** imprime la versión instalada en la esquina inferior izquierda, con esa misma línea de estado al lado.

**Instalar ahora** descarga la publicación, mostrando **Descargando…** con un porcentaje, luego dice **Reiniciando para aplicar la actualización…** y reinicia la app por ti. Si algo falla, la línea dice **Error de actualización** con el motivo y no se instala nada. El panel de arranque te deja entonces solo con **Más tarde**; **Ajustes** → **Actualizaciones** devuelve su botón a **Buscar actualizaciones**, que es donde vuelves a intentarlo. La app solo coge actualizaciones de las publicaciones oficiales, que es lo que dice la línea bajo ese encabezado.

Cierra Automobilista 2 antes de instalar una. La actualización no cierra el juego por ti y no toca tus archivos de IA, pero la app se reinicia para terminar, y un juego que ya está en marcha se queda con la versión con la que arrancó. La app lo dice con sus propias palabras cuando intentas engancharte a un juego que ya está abierto: *Windows solo lee el archivo de superposición cuando arranca el juego, así que hay que reiniciarlo.*

## Qué le hace una actualización a tu carrera

Las carreras, los perfiles, los ajustes y los registros viven en `%LOCALAPPDATA%\ZeroToApex`, e instalar una versión no toca esa carpeta. Una carrera abierta en una versión más nueva se actualiza, y volver a una anterior no está soportado. Una partida escrita por una versión anterior se abre después de actualizar con su dificultad por categoría, su modo de clima, su ajuste de bandera amarilla, su elección de telemetría y sus contratos tal como estaban. Si tu carrera venía de una versión que guardaba sus archivos con el nombre de carpeta antiguo, la app la sigue encontrando. Una carrera que quedó suelta fuera de la carpeta de partidas se archiva dentro de ella en el siguiente arranque, con las clasificaciones de temporada y de campeonato incluidas, y nunca sobrescribe una más reciente que hubiera ahí.

Lo que sí cambia una actualización son los datos del propio mod: calendarios, series y la lista de libreas recomendadas. La app comprueba esos datos cada vez que arranca y copia la versión nueva cuando ha cambiado, así que llegan en el primer arranque tras la instalación, que es el reinicio que hace por ti el actualizador.

## Después de una actualización de Automobilista 2

Hay dos cosas que conviene hacer cuando se actualiza el propio juego.

Los coches y circuitos nuevos necesitan sus fotos. **Ajustes** → **Assets del juego** → **Regenerar**, que te dice lo que va a hacer: *Regenera después de una actualización de AMS2 para recoger los coches y circuitos nuevos. Las imágenes existentes se conservan; solo se crean las que faltan.*

Si el mod todavía no se ha puesto al día con el juego, sale la pantalla **Versión de AMS2 no soportada**, que nombra la versión que tienes y las versiones que admite esta versión del mod, y ofrece **Buscar actualización del mod** y **Continuar igualmente (bajo tu responsabilidad)**. Coge la primera antes que la segunda.

## Qué escribe el mod en tu carpeta de juego

Tres cosas, y vuelven de tres formas distintas.

| Qué | Dónde | Quién lo retira |
|---|---|---|
| Parrillas de IA de las clases que corres | `UserData\CustomAIDrivers` | la app al cerrarla, **Restaurar originales** y el desinstalador |
| `dinput8.dll`, el archivo con el que el juego carga el mod | junto al ejecutable del juego | la app al cerrarla, y el desinstalador |
| Packs de libreas que instalaste desde **Skins** | `Vehicles\Textures\CustomLiveries\Overrides` | nadie |

Antes de escribir una parrilla, el mod aparta tu propio archivo de esa clase y lo conserva. Un archivo que nunca sobrescribió no es suyo, y se queda donde está.

`dinput8.dll` se quita al cerrar la app, Alt+F4 incluido, y se limpia en el siguiente arranque si a la app la mataron en vez de cerrarla. Windows no borra un archivo que el juego tiene abierto, así que si Automobilista 2 sigue en marcha la app espera a que se cierre antes de quitarlo; si el juego aguanta más que esa espera, lo hace el siguiente arranque de la app. Si ya tenías un `dinput8.dll` tuyo ahí, se aparta con el mismo nombre y `.ztobak` al final, y vuelve a su sitio cuando se va la copia del mod.

## Recuperar tus archivos de IA originales

El botón está en la pantalla de **Jugar**, en la esquina inferior izquierda, en la misma línea que la versión: **Restaurar originales**. Se convierte en **Confirmar restauración** y **Cancelar**, dos clics, porque sobrescribe archivos. Al pasar el ratón por encima sale la norma completa: *El mod de carrera escribe sus propias parrillas de IA en UserData\CustomAIDrivers, haciendo copia de seguridad de cualquier archivo que ya tuvieras. Esto restaura tus originales y quita los archivos del mod. Cierra AMS2 antes; el mod volverá a escribir sus parrillas la próxima vez que juegues.*

Automobilista 2 tiene que estar cerrado. Con el juego en marcha sale **Cierra Automobilista 2 antes: sus archivos están en uso mientras el juego corre.** y no se toca nada. Si la app no consigue averiguar si el juego está en marcha, se niega igual y muestra el error con el que se topó: cerrado es el único estado en el que actúa. El botón también está atenuado mientras la app está lanzando el juego o todavía conectando, así que deja que esa pantalla se asiente primero.

Cuando funciona responde **Listo: {n} archivos tuyos restaurados, {n} archivos del mod eliminados.** Son dos cuentas distintas. Restaurados son tus propios archivos devueltos a su sitio. Eliminados son las parrillas del mod en las clases donde nunca tuviste un archivo propio. Si el primer número es menor de lo que esperabas, es a propósito: solo devuelve lo que se llevó.

La restauración aguanta hasta el siguiente lanzamiento. Pulsar **Jugar** vuelve a escribir las parrillas del mod antes de arrancar el juego, así que los rivales con nombre vuelven y tus archivos se apartan otra vez. Si quieres que esa carpeta quede en paz para siempre, desinstala, o deja de lanzar el juego desde la app.

Si prefieres mirarlo tú mismo, las copias están en esa misma carpeta, al lado de los archivos de los que salieron: tu original conserva su propio nombre con `.careerbak` al final. Buscar esa palabra en la carpeta saca todos los archivos que apartó el mod. Devolver uno a su sitio a mano es cerrar el juego, borrar la versión del mod y quitarle esa terminación; el botón hace exactamente eso con todos de una vez.

El botón toca esa única carpeta y nada más. `dinput8.dll` no forma parte de esto, y se va cuando cierras la app.

Las dos cuentas quedan anotadas en el registro, en **Ajustes** → **Soporte** → **Ver log**, para que puedas comprobar después que se ejecutó.

**No se ha encontrado configuración: completa antes el asistente de primera ejecución.** significa que la app no sabe dónde está instalado Automobilista 2. Termina el asistente de bienvenida, que es con lo que abre la app cuando no tiene configuración, y vuelve a intentarlo.

## Desinstalar

Desinstala **Zero to Apex** desde Windows igual que desinstalas cualquier otra cosa.

Su página de confirmación lleva una casilla propia, **Borrar los datos de la aplicación**, y empieza sin marcar.

- Sin marcar, `%LOCALAPPDATA%\ZeroToApex` se queda donde está con tus carreras, perfiles, ajustes y registros. Instala la app otra vez más adelante y los recoge directamente.
- Marcada, esa carpeta se borra, carreras incluidas. La app no guarda copia en ningún otro sitio. Si hay la menor duda, copia la carpeta a otro lado antes.

Después limpia la carpeta del juego, y te va hablando mientras lo hace:

1. Si Automobilista 2 está abierto: *Automobilista 2 está en marcha y hay que cerrarlo para restaurar tus archivos de IA y quitar dinput8.dll de la carpeta del juego. Se perderá lo que tengas en pista. Pulsa Aceptar para cerrarlo, o Cancelar para detener la desinstalación.* Cancelar detiene la desinstalación sin cambiar nada.
2. Si cerrarlo no funcionó: *No se ha podido confirmar que Automobilista 2 esté cerrado. Si sigue en marcha, el siguiente paso puede ofrecer un reintento.*
3. Restaura los archivos de IA exactamente igual que el botón, y saca `dinput8.dll` de la carpeta del juego.
4. Si ese archivo sigue bloqueado: *dinput8.dll puede seguir en uso, o el paso de restauración no llegó a ejecutarse. Cierra Automobilista 2 y reintenta, o cancela y quítalo a mano más adelante.* Reintenta cuando el juego se haya ido de verdad.
5. Si ha fallado cualquier otra cosa: *La limpieza ha terminado con avisos (código N). Si Automobilista 2 se comporta de forma rara, busca un dinput8.dll olvidado en la carpeta del juego.* La desinstalación termina igualmente. Ese número conviene citarlo en un informe de fallo.

Tus datos se borran al final, después de esa limpieza. Cancela en cualquiera de los dos primeros avisos y la desinstalación se detiene ahí, sin cambiar nada y con tus carreras intactas. Cancela en el aviso del archivo bloqueado y la desinstalación sigue hasta el final: el archivo se queda en la carpeta del juego para que lo borres a mano, y un **Borrar los datos de la aplicación** marcado se lleva igualmente tus datos.

## Qué deja atrás la desinstalación

Tus libreas. La pestaña **Skins** instala los packs dentro del propio Automobilista 2, una carpeta por coche bajo `Vehicles\Textures\CustomLiveries\Overrides`, y eso es contenido del juego más que contenido del mod: el juego lee esas libreas esté este mod instalado o no, los packs que consiguieras en otro sitio viven en el mismo lugar, y vaciar la carpeta se llevaría por delante el trabajo de otra gente. Así que el desinstalador nunca la abre. Para deshacerte de una librea, cierra el juego, borra la carpeta del coche que ya no quieras y vuelve a arrancar AMS2.

Tu ajuste de pantalla. Si dejaste que el asistente de bienvenida pusiera el juego en ventana sin bordes con **Corregirlo por mí**, esa edición fue a la configuración de pantalla del propio juego, y desinstalar no la deshace. Al lado hay una copia del archivo tal como estaba antes de la edición. Pon el modo de ventana que quieras en los ajustes de vídeo del juego.

Tus propios archivos de IA, que es el sentido del paso de restauración. Después de una desinstalación, esa carpeta contiene lo que tú pusiste y nada más.

## Empezar de cero

A veces, ante un fallo que sobrevive a todo lo demás, la única salida es dejar el mod como estaba el
primer día. El orden importa, y hay una trampa dentro.

1. **Copia tus carreras antes que nada.** La carpeta que las guarda es
   `%LOCALAPPDATA%\ZeroToApex\saves\profiles`. Cópiala a otro sitio; el escritorio vale. Nada de lo
   que viene después pregunta antes de borrar.
2. **Desinstala desde Windows**, no borrando carpetas. El desinstalador es lo que restaura tus
   propios archivos de IA y saca `dinput8.dll` de la carpeta del juego, y borrar a mano se salta las
   dos cosas. Responde a sus avisos; la sección de arriba los repasa uno por uno.
3. **Después borra las dos carpetas que quedan.** Aquí está la trampa: son dos, en el mismo sitio, y
   sus nombres solo se diferencian en los espacios.

   | Carpeta | Qué contiene |
   |---|---|
   | `%LOCALAPPDATA%\Zero to Apex` | La aplicación en sí, donde la puso el instalador |
   | `%LOCALAPPDATA%\ZeroToApex` | Tus carreras, ajustes, registros y datos descargados |

   Borra también, si te la encuentras, una carpeta que lleve ahí desde antes del cambio de nombre:
   `%LOCALAPPDATA%\AMS2Career`. Las carreras salieron de ella automáticamente, así que a estas
   alturas no guarda nada que necesites.
4. **Instala otra vez**, y señálale tu juego al asistente de bienvenida como hiciste la primera vez.
5. **Recupera tus carreras** con **Importar save existente** en el asistente, o devolviendo a su
   sitio la carpeta que copiaste en el paso 1.

Hay dos cosas que una reinstalación limpia no toca, porque ninguna es del mod: las libreas que
instalaste dentro de Automobilista 2, y el ajuste de pantalla sin bordes si dejaste que el asistente
lo cambiara. Las dos están más arriba, en lo que deja atrás la desinstalación.

## Si algo parece raro

- **«He desinstalado y las skins del mod siguen en el juego»**: son libreas que instalaste dentro de Automobilista 2, no archivos del mod, y el desinstalador deja en paz la carpeta de libreas del juego a propósito. Cierra el juego y borra las carpetas de coche que ya no quieras bajo `Vehicles\Textures\CustomLiveries\Overrides`.
- **«Restaurar originales me dice que cierre AMS2 y el juego está cerrado»**: un proceso que se quedó colgado cuenta igual. Busca AMS2AVX.exe en el Administrador de tareas y vuelve a intentarlo. Si el mensaje es un error raro en vez de esa línea, es que falló la propia comprobación y no se tocó nada, y eso es deliberado.
- **«He restaurado mis archivos y los pilotos del mod han vuelto a la parrilla»**: **Jugar** vuelve a escribir las parrillas antes de cada lanzamiento. La restauración dura hasta entonces.
- **«La restauración ha devuelto menos archivos de los que hay en la carpeta»**: solo devuelve los archivos que apartó. Los demás nunca se sobrescribieron.
- **«He desinstalado y el juego se sigue comportando como si el mod estuviera»**: un `dinput8.dll` olvidado en la carpeta del juego, que es justo a lo que apunta el aviso de la limpieza. Bórralo con el juego cerrado. Si tenías uno propio, su copia está al lado con `.ztobak` al final; quítale esa terminación para devolverlo a su sitio.
- **«He actualizado y un calendario o una serie sigue con la pinta de antes»**: los datos nuevos llegan en el primer arranque de la app posterior a la actualización. Cierra la app del todo, ábrela otra vez, y después reinicia AMS2 para que relea las parrillas.
- **«El panel de actualización no para de volver»**: **Más tarde** solo lo esconde durante esa sesión, no para siempre.
- **«Marqué Borrar los datos de la aplicación y quiero mi carrera de vuelta»**: no quedó ninguna copia. Si tienes un `career.sav` de antes, **Importar save existente** del asistente de bienvenida lo trae.

## Ver también

- [Instalación](ES-Installing)
- [Dónde vive tu partida](ES-Where-Your-Save-Lives)
- [Requisitos y compatibilidad](ES-Requirements-And-Compatibility)
- [Libreas y packs de skins](ES-Skins-And-Liveries)
- [Rivales y parrillas](ES-Rivals-And-Grids)
- [Versiones y actualizaciones](ES-Versions-And-Updates)
- [Resolución de problemas](ES-Troubleshooting)

---

[English](Updating-And-Uninstalling) · **Español** · [Português](PT-Updating-And-Uninstalling) · [Italiano](IT-Updating-And-Uninstalling) · [Deutsch](DE-Updating-And-Uninstalling) · [Français](FR-Updating-And-Uninstalling) · [Русский](RU-Updating-And-Uninstalling) · [한국어](KO-Updating-And-Uninstalling)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

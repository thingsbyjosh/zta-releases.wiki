# Dónde vive tu partida

Todo lo que Zero to Apex escribe sobre ti está en una sola carpeta de tu PC, y cada una de tus carreras es una carpeta aparte dentro de ella.

## La carpeta

`%LOCALAPPDATA%\ZeroToApex`. Pega eso en la barra de direcciones de cualquier ventana del Explorador y se abre; escrito entero, es `C:\Users\<tu nombre>\AppData\Local\ZeroToApex`. El atajo desde dentro de la app es **Ajustes** → **Soporte** → **Ver registro**, que abre la subcarpeta `logs` de ese mismo sitio. Sube un nivel y tienes todo el conjunto delante.

| Dentro | Qué contiene |
|---|---|
| `saves\profiles\` | Una carpeta por carrera. Esta es la parte que merece la pena respaldar. |
| `saves\active_profile.txt` | Cuál de esas carreras se carga la próxima vez que juegues. |
| `config.json` | Los ajustes que son de la app y no de una carrera: idioma, dónde está instalado AMS2, el panel del casco, **Máximo de coches en pista**. |
| `account.json` | Tu enlace con Patreon, para que **Ajustes** → **Cuenta** no lo pida en cada arranque. |
| `logs\` | `zta_support.log` y `zta_engine.log`, los dos archivos que hay que adjuntar cuando reportas un fallo. Se rotan cuando se hacen grandes, para que la carpeta no crezca sin fin. Si la propia app se muere al arrancar, deja aquí también un tercer archivo, `app_panic.log`. |
| `data\` | Fotos de coches, mapas de circuitos, calendarios, series y el catálogo de skins. También los eventos especiales descargados de internet, guardados aquí para que sigan funcionando sin conexión. La app refresca sola los calendarios, las series y las libreas recomendadas la primera vez que la abres después de una actualización. |
| `cache\` | Lo que el mod dedujo sobre el contenido instalado en tu copia de AMS2, más tus elecciones pack a pack de **Ajustes** → **Contenido y DLC**. |
| `telemetry_queue.json` | Carreras que no se pudieron enviar al terminar, esperando a que vuelva tu conexión. Pon **Compartir datos de carrera** → **Enviar datos de carrera** en **Desactivado** y lo que estaba esperando se borra en lugar de enviarse. |

Lo único insustituible es `saves\`. Todo lo demás la app lo reconstruye: borra `config.json` y vuelve a correr el asistente de bienvenida, borra `data\` y **Ajustes** → **Recursos del juego** → **Regenerar** devuelve las imágenes. Borrar `cache\` solo te cuesta tus elecciones de packs, que vuelven a **Automático**.

## Tres carreras, tres carpetas

La ventana de Jugar, antes de enlazar con AMS2, muestra **Perfil de piloto** con tres ranuras. Una ranura ocupada es una carrera, la que estás jugando lleva la marca **Activo**, y **Jugar** sigue desactivado hasta que eliges una: *Elige una carrera, o crea una, para empezar*. Una ranura vacía es un botón de **Nueva carrera** con un **+** grande; al pulsarlo la ranura se convierte en una elección de **Ritmo de carrera**, **Fácil**, **Normal** o **Difícil**, y elegir uno crea la carrera y la llama **Partida 1**, **Partida 2** o **Partida 3**. Ese ritmo queda fijado para toda la vida de esa carrera. **Fácil** y **Difícil** siguen visibles después como una chapita en la ranura; **Normal** es el valor por defecto y no muestra nada.

La ✕ de la esquina de una ranura pregunta **¿Borrar este perfil?**. Confirma con **Borrar** y la carpeta de la carrera se va con ella: dinero, contratos, campeonatos, registro de carreras, todo. No hay deshacer ni papelera.

**Ajustes** → **Perfiles** hace las mismas tres cosas mientras el juego está enlazado —**Cambiar**, **Borrar**, que pregunta **¿Borrar para siempre?**, y **Crear**, que te pide escribir un nombre en vez de numerarlo por ti— y añade una que la ventana de Jugar no tiene: una carrera se puede crear en modo **Sandbox**, *todo desbloqueado desde el principio más 10.000.000 CR. Sin carrera de calibración.* De cualquier forma el techo es el mismo: **Máximo 3 perfiles: borra uno para añadir otro.**

Cambiar de carrera reescribe las parrillas de IA, así que **Ajustes** te dice que reinicies AMS2 después. Las parrillas que hay en pista son las que leyó el juego al arrancar.

## Qué pertenece a una carrera y qué no

Una carpeta de carrera guarda tu dinero y tus coches con las libreas con las que los compraste, tu contrato con sus objetivos y sus años restantes, tus correos, las negociaciones en curso, las disputas de asiento y las rivalidades, las clasificaciones de todas las temporadas que has cerrado, y el registro de carreras que hay detrás de **Tiempos**. También guarda tu Rating y tus puntos de reputación, que son dos números distintos.

Conviene saberlo antes de ponerte a buscar cualquiera de los dos ahí dentro: la esquina superior derecha de la app muestra la etiqueta **REP** seguida de un número de cuatro cifras, y **ese número es tu Rating, no tus puntos de reputación**. La etiqueta está mal puesta y se corregirá. Tus puntos de reputación son el número más pequeño de **Mercado**, bajo **REPUTACIÓN**. [Glosario](ES-Glossary) deja claro cuál es cuál.

Algunos ajustes viven también dentro de la carrera, así que pueden ser distintos entre tus tres: la dificultad adaptativa de cada categoría, tu elección de **Fuente del clima** y la regla de **Safety car / Full Course Yellow**. El resto —idioma, las rutas a AMS2, el panel del casco, **Máximo de coches en pista**, tu respuesta a **Enviar datos de carrera**, tu enlace con Patreon— es de la app y lo comparten las tres carreras.

Las descripciones emergentes guiadas son un tercer caso. Las recuerda la propia app y no esta carpeta, y por instalación en vez de por carrera: empezar una carrera nueva no las repite, y copiar tu carpeta a otro PC no se las lleva. **Ajustes** → **Tutorial de la interfaz** → **Mostrar de nuevo** las trae todas de vuelta. Lo mismo vale para un puñado de preferencias de la app que ajustas fuera del asistente, como el **Cambio de foco automático**.

## Cuándo se escribe

No hay botón de guardar. El mod escribe cada vez que algo cambia —una carrera liquidada, un contrato firmado, una carta comprada, una dificultad retocada— y escribe desde dentro de AMS2, así que tu carrera solo se está registrando mientras el juego esté enlazado. Antes de conectar, la app solo crea la carpeta de la carrera y anota qué ranura elegiste.

Cada escritura va a un archivo temporal y después sustituye al anterior en un solo paso, así que una escritura interrumpida deja entera la partida anterior en lugar de dejar media partida nueva. Un `career.sav.tmp` olvidado en una carpeta de carrera es la señal visible de que la sustitución no llegó a hacerse; el **Registro de actividad** lo dice con todas las letras.

## Respaldar una, o llevarla a otro PC

Cierra AMS2 y después copia la carpeta de la carrera fuera de `saves\profiles\`. Esa carpeta es la carrera entera. Para restaurarla, o para llevarla a otra máquina, déjala caer de vuelta en `saves\profiles\` y aparece como una ranura en la ventana de Jugar en el siguiente arranque. La ventana solo dibuja tres ranuras, así que una cuarta carpeta simplemente no se muestra: haz sitio antes.

Copia solo las carpetas de carrera cuando el destino sea otro PC. La carpeta `ZeroToApex` entera lleva `config.json`, y ese archivo contiene la ruta a AMS2 en la máquina de la que la copiaste; después no hay ningún campo de ruta en **Ajustes** para corregirla. Si copiaste todo y la app no enlaza nunca con el juego, borra `config.json` y vuelve a pasar por el asistente de bienvenida: eso no toca tus carreras.

## Traer una carrera de una versión anterior

El último paso del asistente de bienvenida, **Tu carrera**, ofrece **Importar partida existente**: *Trae un career.sav de una versión anterior.* Pide la carpeta que contiene el `career.sav`, no el archivo en sí; elige una carpeta que no lo tenga y muestra un error y se queda en el paso.

Una partida importada se copia a la carpeta `saves\` y aparece en la ventana de Jugar como una carrera llamada **Predeterminada**. La primera vez que eliges esa ranura, se archiva en una carpeta de carrera propia dentro de `saves\profiles\`, como cualquier otra. Las partidas de versiones antiguas se actualizan al cargarse, conservando su dificultad por categoría, su modo de clima, sus banderas amarillas y sus contratos.

## Qué escribe el mod fuera de su propia carpeta

Tu instalación de AMS2 y tu carpeta de usuario de AMS2.

Ahí escribe sus parrillas de IA en `UserData\CustomAIDrivers`, haciendo copia de seguridad de cualquier archivo tuyo que tenga que apartar. **Ajustes** → **Archivos del juego** → **Restaurar originales** te los devuelve y quita los del propio mod; cierra AMS2 antes, y cuenta con que el mod volverá a escribir sus parrillas la próxima vez que juegues. Los packs de skins que sueltas sobre la ventana van a las anulaciones de libreas personalizadas del juego, y nunca a la carpeta de IA, ni siquiera cuando el pack trae una propia.

El mod se carga además mediante un `dinput8.dll` puesto en la carpeta del juego. Se retira al cerrar la app, Alt+F4 incluido, y el desinstalador también lo quita, que es justo por lo que el desinstalador insiste en cerrar AMS2 antes: el juego mantiene ese archivo abierto mientras corre.

El único archivo que toca fuera de la instalación es la configuración de pantalla del juego, y solo si lo pides: el **Arreglarlo por mí** del asistente de bienvenida pone AMS2 en ventana sin bordes por ti y guarda una copia del original al lado.

## Actualizar, desinstalar y el nombre de carpeta antiguo

Instalar una versión nueva no toca `saves\`. Tus carreras sobreviven a las actualizaciones y a las reinstalaciones.

El desinstalador borra tus carreras solo si marcas su opción de borrar los datos de la aplicación. Déjala sin marcar y la carpeta se queda ahí para la próxima instalación. Márcala y se borran para siempre tanto esta carpeta como la antigua `AMS2Career`.

Si llevas por aquí desde antes del cambio de nombre, `AMS2Career` en ese mismo sitio es esa casa antigua. En el primer arranque tras actualizar, la app renombra esa carpeta entera a `ZeroToApex`, y solo lo hace mientras no exista todavía una carpeta `ZeroToApex`: no va a fusionar dos ni a escribir encima de una. Si el cambio de nombre no puede hacerse, el mod sigue leyendo `AMS2Career` donde está, así que tu carrera se carga de una forma u otra. Dos carpetas una al lado de la otra significa que el cambio de nombre nunca llegó a correr: el mod está usando `ZeroToApex`, y lo que quieras rescatar de `AMS2Career` tienes que moverlo tú.

## Si algo no cuadra

- **«He abierto la app y mi carrera ha desaparecido»**: mira qué ranura aparece como **Activo** en la ventana de Jugar; puede haber otra seleccionada. Si no hay ninguna ranura con tu carrera, busca su carpeta en `saves\profiles\`. Una partida que falta no es un error para el mod: simplemente empieza una carrera nueva.
- **«El asistente de bienvenida ha vuelto después de una actualización»**: la app no pudo leer `config.json`, así que vuelve a preguntar. Tus carreras están intactas en `saves\`. Termina el asistente y elige tu ranura.
- **«Hay un career.sav.tmp en mi carpeta de carrera»**: la última partida no pudo sustituir al archivo anterior. El anterior está intacto, y el culpable habitual es un antivirus o una sincronización en la nube manteniendo la carpeta abierta. Excluye `%LOCALAPPDATA%\ZeroToApex` de los dos.
- **«He borrado la ranura equivocada»**: se ha ido. Solo la recupera una copia que hayas hecho tú.
- **«Hay dos carpetas y una tiene el nombre destrozado»**: los nombres de usuario de Windows con tildes producían antes una segunda carpeta con la tilde rota. El mod la vuelve a fusionar en la correcta al arrancar, y la fusión nunca sobrescribe un archivo que ya exista en el lado bueno.
- **«La esquina pone REP pero ese número de cuatro cifras no es mi reputación»**: es tu Rating. La etiqueta está mal y se corregirá. Tus puntos de reputación están en **Mercado**, bajo **REPUTACIÓN**.
- **«Un ajuste que cambié aparece en mi otra carrera»**: el idioma, las rutas, el panel del casco, **Máximo de coches en pista** y tu respuesta a **Enviar datos de carrera** los comparten las tres. Solo la dificultad, el clima y el ajuste de bandera amarilla pertenecen a una carrera.
- **«Sigue habiendo una carpeta AMS2Career junto a ZeroToApex»**: el cambio de nombre desde el nombre antiguo nunca llegó a correr, porque la carpeta nueva ya existía. No se fusionó nada y no se ha perdido nada. El mod está leyendo `ZeroToApex`; mueve a mano lo que aún quieras, con la app cerrada.
- **«La app está abierta pero no se guarda nada»**: la carrera solo se escribe mientras AMS2 esté enlazado. Mira el estado de la conexión en la pantalla de Jugar: **Sin conexión con el juego** significa que no se está registrando nada.

## Ver también

- [Instalación](ES-Installing)
- [Actualizar y desinstalar](ES-Updating-And-Uninstalling)
- [Ajustes](ES-Settings)
- [Crear tu piloto](ES-Creating-Your-Driver)
- [Glosario](ES-Glossary)
- [Reportar un fallo](ES-Reporting-A-Bug)
- [Resolución de problemas](ES-Troubleshooting)

---

[English](Where-Your-Save-Lives) · **Español** · [Português](PT-Where-Your-Save-Lives) · [Italiano](IT-Where-Your-Save-Lives) · [Deutsch](DE-Where-Your-Save-Lives) · [Français](FR-Where-Your-Save-Lives) · [Русский](RU-Where-Your-Save-Lives) · [한국어](KO-Where-Your-Save-Lives)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

# El Árbol

El mapa de las categorías de coches sobre las que corre tu carrera profesional, ordenadas por disciplina y por el nivel que ocupa cada una. Es un mapa, no un menú: no se puede pulsar nada.

## Cómo se lee la cuadrícula

Las filas son disciplinas, siempre en el mismo orden: **Monoplaza**, **Turismos**, **GT**, **Endurance**, **Iniciación**, **Offroad**. Los mismos nombres y los mismos colores que el filtro **Disciplina** de **Carreras**. **Iniciación** —karts, Caterham, las monomarcas con las que empiezas— es la quinta fila, no la primera, así que búscala cerca del final.

Las columnas son los siete niveles de una carrera, de **L1** a **L7**: **Karting y club**, **Base**, **Regional**, **Nacional**, **Internacional**, **Profesional**, **Oficial**. Tu propio nivel va destacado en el color de acento en la cabecera de columna, y todas las columnas posteriores salen atenuadas.

Las celdas pueden estar vacías. **Endurance** empieza en **L3** y no tiene nada antes. **Iniciación** se detiene en **L6** y **Offroad** en **L5**, así que el extremo derecho de esas dos filas queda desnudo.

Cada tarjeta es una categoría. Lleva el nombre de la categoría y una etiqueta morada **DLC** cuando esa categoría es contenido de pago. Algunas tarjetas llevan además un número pequeño a la derecha, el recuento de coches de esa categoría. Ese recuento sale del catálogo del juego que la app construye cuando AMS2 se ejecuta, así que en una instalación recién hecha ninguna tarjeta muestra número. En cualquier caso es puramente informativo.

## Tu nivel, y la barra sobre la cuadrícula

La barra dice **Progreso en la escalera** a la izquierda y, a la derecha, **Desbloqueado hasta L3 · Regional · Siguiente L4**: tu nivel con su nombre, y el que viene después. En **L7** la mitad del **Siguiente** desaparece, porque no hay nada por encima. Debajo, siete segmentos se rellenan hasta donde estás.

Tu nivel sube con XP y no hay nada que lo baje. Correr en tu nivel o por encima paga la XP que lo mueve; explotar una categoría muy por debajo de ti apenas la mueve. El Árbol solo dibuja el resultado: en esta pantalla no hay ningún control que cambie nada.

Las tarjetas atenuadas son todo lo que significa «bloqueado» aquí: su nivel está por encima del tuyo. Una tarjeta no lleva ningún otro requisito, y ninguna te dice qué pide.

## Desbloqueado no es lo mismo que accesible

Una tarjeta encendida y desbloqueada no es la promesa de que puedas ir a correrla. Las barreras de verdad aparecen en **Carreras**. Tres de ellas pueden frenar una categoría que tu nivel ya ha abierto:

- **Por invitación**, en gris y sin poder pulsarse. Al pasar el ratón dice *Parrilla cerrada — los equipos contratan desde el Mercado. Firma un contrato para correr aquí.* Alquilar o comprar el coche por tu cuenta no te mete, y **SIGUIENTE DISPONIBLE** nunca te dejará en una de esas rondas mientras no tengas contrato en ese campeonato.
- **Requiere superlicencia**. El campeonato pide un permiso que no has conseguido. Ese distintivo sí se pulsa y te lleva al **TEST DE SUPERLICENCIA** que lo abre.
- **Requiere DLC**, con el nombre del pack detrás. No tienes el contenido sobre el que se corre la ronda.

Las categorías de patrimonio funcionan al revés. Un campeonato anterior al 2000 ignora tu nivel por completo y te pide tener uno de sus coches; [Recuerdos](ES-Memories) es donde se compra la entrada.

Conviene separar la barrera de DLC de la etiqueta de la tarjeta. La etiqueta **DLC** de una tarjeta del Árbol significa *esta categoría es contenido de pago*. Nunca comprueba si lo tienes, así que se queda en la tarjeta en cualquier caso. Para saber qué tienes de verdad, abre **Ajustes** → **Contenido y DLC** → **Gestionar**: cada pack aparece como **Detectado** o **No detectado**.

## Por qué Carreras y el Árbol no coinciden en las disciplinas

Porque están etiquetando dos cosas distintas.

Una tarjeta del Árbol es una **categoría de coches**: la agrupación de coches propia del juego. Una fila de **Carreras** es un **campeonato**: un nombre, un calendario, un reglamento y una parrilla que el mod construye sobre una de esas categorías. Una categoría puede llevar varios campeonatos, y la disciplina se decide por separado en cada lado: por categoría en el Árbol, por campeonato en **Carreras**.

La mayoría coinciden. Estas son las que no:

| Tarjeta en el Árbol | Su fila aquí | Los campeonatos que corre | Su disciplina en **Carreras** |
|---|---|---|---|
| **Copa Truck** | GT | **Copa Truck Brasil**, **British Truck Championship**, **FIA European Truck (ETRC)** | Turismos |
| **GTE** | GT | **WEC LMGTE Pro** | Endurance |
| **Sprint Race** | Offroad | **Sprint Race Brasil** | Turismos |
| **Garage 56 Le Mans 2023** | Endurance | **Garage 56 Le Mans 2023** | Turismos |
| **Copa Uno** | Iniciación | **Copa Uno**, **Copa Uno LATAM**, **Copa Uno Europa** | Turismos |

La consecuencia práctica está en el filtro **Disciplina** de **Carreras**: marca **GT** y las rondas de camiones no aparecen, porque **Carreras** las archiva en **Turismos**. Cuando los dos discrepan, **Carreras** es el que decide en qué puedes entrar y cómo se filtra. La fila del Árbol es una decisión de archivo sobre el coche, y no cambia nada más.

Los nombres difieren por el mismo motivo. Una tarjeta dice **Stock USA Gen 3**; **Carreras** y **Campeonatos** llaman a esos mismos coches **NASCAR NextGen**. Una tarjeta dice **Formula Hybrid Gen 2**; el campeonato es **F1 2019 (Hybrid Gen2)**. Si un campeonato que corres no aparece por ningún lado en el Árbol, busca el coche en vez del título.

## Los dos distintivos de la esquina

**LEGADO**, con la línea *Revive tu linaje*, es un marcador de posición. No hay nada detrás y no responde a los clics.

A su lado hay un distintivo etiquetado **NIVEL DE RATING**, con un punto de color y uno de seis nombres: **Desconocido**, **Promesa**, **Conocido**, **Consolidado**, **Estrella**, **Leyenda**. Esos seis nombres son los niveles de reputación: los mismos que la chapa ★ de **Inicio** y el nombre de nivel grande de **Mercado**. Así que el distintivo sigue a tus puntos de reputación, diga lo que diga la etiqueta.

La barra superior lleva el mismo error en espejo. Bajo tu nombre la app escribe **REP** y un número de cuatro dígitos, y **ese número es tu Rating, no tus puntos de reputación**. El Rating es tu nivel deportivo y arranca en 1250; la reputación es prestigio público, se cuenta en puntos y arranca en 0. Se mueven por motivos distintos y no son intercambiables. Las dos etiquetas están sobre el número equivocado, y la de **REP** se corregirá. Hasta entonces, lee la esquina como tu Rating y este distintivo como tu nivel de reputación. [Glosario](ES-Glossary) separa los dos números en detalle.

## Si algo parece raro

- **«Carreras dice que esta serie es Turismos y el Árbol la ha archivado en GT»** - es el desajuste entre categorías y campeonatos que se explica arriba. **Carreras** decide en qué entras y cómo se comporta el filtro **Disciplina**; la fila del Árbol no.
- **«Una tarjeta está atenuada y nada me dice por qué»** - está en un nivel por encima del tuyo. Es lo único que atenúa una tarjeta aquí. Mira la barra para ver **Desbloqueado hasta L{n}** y súbelo con XP.
- **«Una tarjeta está encendida pero Carreras no me deja empezarla»** - lee el distintivo de la ronda: **Por invitación** pide un contrato firmado con un equipo, **Requiere superlicencia** pide el permiso, **Requiere DLC** pide el pack.
- **«El globo del tutorial dice que las bloqueadas muestran lo que piden»** - no lo hacen. Una tarjeta atenuada no lleva texto de requisito, y el requisito es siempre el mismo: tu nivel.
- **«El globo del tutorial sobre la barra dice que las superlicencias desbloquean el paso siguiente»** - no lo hacen. Una superlicencia abre un campeonato, no un nivel. La XP es lo único que mueve tu nivel.
- **«No encuentro por ningún lado de la cuadrícula el campeonato que corro»** - las tarjetas llevan el nombre de la categoría de coches, no el del campeonato. Busca el coche.
- **«Las tarjetas no muestran números de coches»** - la app aún no tiene catálogo del juego. Arranca AMS2 una vez con el mod enlazado. Nada de esta pantalla depende de ese número.
- **«Pulsar una tarjeta no hace nada»** - correcto, no es un enlace. A las carreras se entra desde **Carreras**, y el calendario, las reglas y los puntos de un campeonato se leen en **Campeonatos**.
- **«Las últimas columnas quedan cortadas a la derecha»** - la cuadrícula tiene un ancho mínimo. Desplázala en horizontal, o mantén Ctrl y pulsa la tecla menos para reducir la app hasta que quepa L7. Ctrl y 0 devuelve la escala al 100 %.
- **«No hay datos de escalera todavía.»** - la pantalla no tiene ninguna carrera que leer. Carga o crea un perfil de piloto y vuelve.

## Ver también

- [La escalera y el acceso a las series](ES-The-Ladder-And-Series-Access)
- [Carreras](ES-Race)
- [Campeonatos](ES-Championships)
- [Superlicencias](ES-Superlicenses)
- [DLC y contenido que falta](ES-DLC-And-Missing-Content)
- [Recuerdos](ES-Memories)
- [Glosario](ES-Glossary)

---

[English](Tree) · **Español** · [Português](PT-Tree) · [Italiano](IT-Tree) · [Deutsch](DE-Tree) · [Français](FR-Tree) · [Русский](RU-Tree) · [한국어](KO-Tree)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Adaptacion automatica del original en ingles. Si ves algo raro, dilo en Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._

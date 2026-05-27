# Jiffy


**Jiffy** es una herramienta para la creación de ficción interactiva, basado en [Squiffy](https://textadventures.co.uk/squiffy), otra herramienta que a su vez está basada en [Markdown](https://www.markdownguide.org/). **Jiffy** genera código *JavaScript* para el framework [fi.js](http://baltasarq.github.io/fi-js/), de forma que aún en este estado es perfectamente comprensible y editable.


Si en juego clásico nos encontramos con localidades, personajes y objetos, como se espera **fi.js**, **Squiffy** simplemente crea secciones y pasajes, que no tienen por qué asimilarse a estos conceptos. De hecho, **Jiffy** hace esta asimilación porque al generar código para **fi.js**, necesita precisamente poder distinguir entre ellos.


Así, lo que en **Squiffy** se marca como una sección, en **Jiffy** es una [localidad](Locs), mientras que lo que en la primera es un pasaje, en esta herramienta es un [objeto](Objs). Para poder distinguir entre distintos tipos de objetos (escenario, portables...), se utilizan variables, a las que siempre se les antepone la arroba ('@').

Un código de ejemplo simple sería el siguiente, un extracto de lAnchoa:

```Markdown
[[lAnchoa]]
@author = "baltasarq@gmail.com"

¡Cómete una anchoa!

[[Cocina]]
La cocina es tremendamente austera, con solo una puerta entre el [[salon | salón]](n) y ella. Un [frigorífico] se arrincona contra la esquina, mientras el [fregadero] se sitúa al final de una [mesado] entre ellos.

[frigorífico]
@syn = "frigo, nevera"

Pues sí, una nevera blanca y alta, de las de siempre.

[fregadero]
De acero inoxidable.

[mesado]
Una larga plancha de piedra que... **no** es mármol de carrara.

[[salon | Salón]]
@syn = "sala"
El salón es... antiguo. Parece como conservado en el tiempo por algún misterioso mecanismo. El [tresillo] se sitúa frente a un [televisor] y una [radio | vieja radio], con una [mesa] en el medio, mientras tres puertas en los extremos permiten dirigirse a la [[cocina]](s), el [[dormitorio]](e) y a la [[calle]](n).

[mesa]
La típica mesa de centro.

[televisor]
@syn = "tv"

Si no fuera por el tamaño de la parte trasera (es de tubo), no tendría nada de especial.

[tresillo]
@syn = "sofa, sillon"
Un sofá y dos sillones.

[radio]
@syn = receptor
La radio **no** funciona.

[[Dormitorio]]
Solo hay una [cama] y una desvencijada [mesilla]. Puedes volver al [[salon | salón]](o).

[cama]
Empujas el colchón hacia abajo y una nubecilla de polvo se eleva sobre tu mano...

[mesilla | mesilla de noche]
Pues sí, es una mesilla, pero no tiene ni cajones ni nada.

[[Calle]]

Aquí no hay nada que hacer, pero puedes volver al [[salon | salón]](s).

...
```

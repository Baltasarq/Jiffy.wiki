Los enlaces permiten conectar entre [localidades](Locs), o acceder a la descripción de un [objeto](Objs). Se utilizan corchetes dobles o simples ('[' y ']') para marcarlos, dependiendo de si se refieren a una localidad o un objeto.

Tienen que coincidir las palabras que formen el nombre del objeto o localidad, pero no influye si se utilizan mayúsculas o minúsculas. Así, la localidad `El Salón` se codificará como `el_salon`, y aparecerá en pantalla cuando se utilice como **El Salón**, pudiendo referirse a ella como `[el salón]`, `[El Salón]`, `[el Salón]` o cualquier otra combinación. Hay que tener en cuenta que se respetan las mayúsculas o minúsculas en cuanto al texto. Todo esto si no se especifica, claro. Si se desea especificar el identificador, se incluye primero, y separado del texto con una barra vertical ('|'). Si se trata de una localidad, tras el doble cierre de corchetes se incluye la dirección entre paréntesis, que puede ser norte, sur, este, oeste, arriba y abajo, con las abreviaturas habituales.

En el siguiente ejemplo, **Salón** aparecerá como nombre de la localidad cuando se lea el relato, mientras que en la descripción de la cocina aparecerá en minúsculas, tal y como se enlaza, es decir: `(...) con solo una puerta entre el [[salón]] y ella.(...)`.

```Markdown
[[Cocina]]
La cocina es tremendamente austera, con solo una puerta entre el [[salón]] y ella. Un [frigorífico] se arrincona contra la esquina, mientras el [fregadero] se sitúa al final de una [mesado] entre ellos.


[[salon | Salón]]
@syn = sala
El salón es... antiguo. Parece como conservado en el tiempo por algún misterioso mecanismo. El [tresillo] se sitúa frente a un [televisor] y una [radio | vieja radio], con una [mesa] en el medio, mientras mientras tres puertas en los extremos permiten dirigirse a la [[cocina]](s), el [[dormitorio]](e) y a la [[calle]](n).

[mesa]
La típica mesa de centro.

[televisor]
@syn = tv
Si no fuera por el tamaño de la parte trasera (es de tubo), no tendría nada de especial.
```

Si esto no es suficiente, es posible realizar un enlace con un texto especial que no referencie la localidad o el objeto, e indicar después, entre paréntesis, el nombre de la localidad o el objeto real. Si nos fijamos en la descripción del salón anterior, veremos que al texto de enlace con la radio se desea prefijarle el adjetivo *antigua*, por lo que se hace de esta manera especial:

```Markdown
[[Salón]]
(...) El [tresillo] se sitúa frente a un [televisor] y una [radio | vieja radio], (...)
```

O quizás en otro momento del relato se quiera referenciar al televisor de una forma totalmente distinta.

```Markdown
Puedes ver la típica [televisor | caja tonta]. (...)
```

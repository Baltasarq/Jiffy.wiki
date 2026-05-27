Las localidades se marcan con su [[nombre]] entre dobles corchetes ('[' y ']'), para poder distinguirlas de los [objetos](Objs). A continuación, se pueden incluir variables, y lo principal es, por supuesto, la descripción de la misma.

```Markdown
[[salon | Salón]]
El salón es... antiguo. Parece como conservado en el tiempo por algún misterioso mecanismo. El [tresillo] se sitúa frente a un [televisor] y una [vieja radio](radio), con una [mesa] en el medio, mientras mientras tres puertas en los extremos permiten dirigirse a la [[cocina]](s), el [[dormitorio]](e) y a la [[calle]](n).
```

Una [variable](Vars) muy común es `@syn`, que permite incluir una o varias palabras sinónimas separadas por comas.

Los [objetos](Objs) deben aparecer tras la descripción, con su nombre entre corchetes simples y el mismo esquema aproximado.

```Markdown
[[salon | Salón]]
@syn = "sala"
El salón es... antiguo. Parece como conservado en el tiempo por algún misterioso mecanismo. El [tresillo] se sitúa frente a un [televisor] y una [radio | vieja radio], con una [mesa] en el medio, mientras mientras tres puertas en los extremos permiten dirigirse a la [[cocina]](s), el [[dormitorio]](e) y a la [[calle]](n).

[mesa]
La típica mesa de centro.

[televisor]
@syn = "tv"

Si no fuera por el tamaño de la parte trasera (es de tubo), no tendría nada de especial.

[tresillo]
@syn = "sofa, sillon"
Un sofá y dos sillones.

[radio]
@syn = "receptor"
La radio **no** funciona.
```

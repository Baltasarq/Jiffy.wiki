# Nombres

Los nombres identifican a las localidades y objetos. Tenemos la posibilidad de distinguir entre el *id* y el *nombre largo*. Por ejemplo:

```wiki
[[El salón|El viejo salón]]

Los muebles han tenido tiempos mejores, exhibiendo un marcado paso del tiempo.
```

Mientras los *id*'s son siempre convertidos, los *nombres largos* nunca lo son, se mantienen como literales. Por ejemplo:

```wiki
[[El salón|El viejo salón]]

Los [muebles] han tenido tiempos mejores, exhibiendo un marcado paso del tiempo.

[Muebles|Viejos muebles]
@syn = mueble

Mobiliario ajado por el tiempo.
```

Los nombres siempre se enmarcan entre corchetes. En el caso de la [[localidad|Locs]], se tratará de dobles corchetes para localidades, mientras corchetes simples para los [[objetos|Objs]]. El primer texto antes de '|' es el *id*, mientras que el texto tras el '|' es el *nombre largo*.

Los *id*'s siempre son convertidos a minúsculas, independientemente de las mayúsculas o minúsculas escogidas. Los espacios se convierten en subrayados ('_'), las vocales acentuadas son eliminadas por vocales simples, y la 'ñ' sustituida por doble 'n', (es decir, 'nn').

Así, en el ejemplo, "El salón" es convertido en `el_salon`, mientras que el nombre largo, "El viejo salón", se mantendrá tal cual.


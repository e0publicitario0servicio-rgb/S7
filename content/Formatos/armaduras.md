---
title: Formato de armaduras
---

Las entradas de [[Equipo/Armaduras|armaduras]] reúnen las reducciones por tipo de daño y los datos que permiten registrar su peso, calidad y deterioro.

## Plantilla

```markdown
## Nombre de la armadura

Descripción de la armadura.

| Tipo de daño | Reducción |
| --- | --- |
| Perforante | valor |
| Contundente | valor |
| Filo | valor |
| Térmico | valor |
| Luz | valor |
| Cinético | valor |
| Mágico | valor |
| Anímico | valor |
| Mental | valor |
| Elástico | valor |
| Explosivo | valor |
| Balístico | valor |

**Peso:** valor y unidad. **Calidad:** valor.
**Dureza actual:** valor. **Dureza original:** valor. **Umbral:** valor.
```

## Lectura de los campos

Cada reducción se aplica al daño recibido de su tipo, según [[Equipo/Armaduras#Reducción de daño|las reglas de armaduras]].

La **Dureza actual** registra el deterioro. La **Dureza original** conserva el valor anterior a ese deterioro para las reparaciones. El **umbral** se utiliza al comprobar [[Quiebre]] y no disminuye al perder Dureza.

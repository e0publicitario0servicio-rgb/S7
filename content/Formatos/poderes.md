---
title: Formato de poderes
---

Los poderes y habilidades utilizan un encabezado que permite reconocer su nombre, acceso y coste o requisito. La descripción explica sus efectos y las palabras clave resumen sus propiedades. Estas convenciones se aplican a magia, elementalismo, artes marciales y otras familias de habilidades.

## Plantilla

```markdown
**[Nivel] Nombre (Coste o requisito):** Descripción de todo lo que hace. ***Palabras clave, separadas por comas.***
```

El encabezado completo, incluidos los dos puntos, va en **negrita**. La descripción va en texto normal y las palabras clave finales en ***negrita y cursiva***. El lore o sabor es opcional y puede ir en un párrafo aparte; los efectos mecánicos deben quedar en la descripción.

Explica la activación, los objetivos, el alcance, la duración, las tiradas y las condiciones que hagan falta para resolver el poder. Las [[Palabras Clave]] complementan esa explicación.

## Costes y requisitos

| Notación | Lectura |
| --- | --- |
| `(1 Per)` | Gasta 1 punto de [[Capacidad]] de Percepción. Un número seguido de las tres letras del atributo indica un coste de Capacidad. |
| `(2 Agi / 1 Ten)` | Permite pagar 2 de Capacidad de Agilidad o 1 de Capacidad de Tenacidad. Se paga la alternativa elegida. |
| `(2/4 Vol)` | Gasta 2 o 4 de Capacidad de Voluntad según la opción o grado elegido. La descripción debe indicar el efecto de cada variante. |
| `(Destreza 7)` | Exige tener Destreza a nivel 7. El nombre completo del atributo seguido del número indica un requisito. |
| `(Pasiva)` | Identifica una habilidad pasiva. Su descripción explica cuándo se aplica. |
| `(4)` | Coste numérico cuyo recurso depende del sistema: en los ejemplos de magia de esta página son 4 de maná. |
| `(#)` | Coste variable. El poder debe explicar cómo se calcula y qué recurso se paga. |

La diagonal `/` separa alternativas. En `(2/4 Vol)` se elige uno de los dos costes indicados; no se trata de cualquier valor entre 2 y 4.

Una habilidad presentada como `(Pasiva)` se distingue de una [[Palabras Clave#^accion-pasiva|Acción(Pasiva)]], que consume una acción pasiva según las reglas de activación.

## Nivel, rango, grado y número de lista

| Identificador | Qué indica |
| --- | --- |
| **Nivel propio**, como `[N 3]` | El nivel del poder. |
| **Leyes**, como `[🌡2]` o `[🌡🧿3]` | Las leyes utilizadas y el nivel del hechizo. En estos ejemplos, 🌡 representa Plasma y 🧿 representa Envidia. |
| **Rango**, como `Rango Iniciado` | El acceso compartido por las técnicas agrupadas bajo ese encabezado. Una técnica puede heredar ese acceso y omitir un nivel propio. |
| **Grado**, como `Grado 1` y `Grado 2` | Las variantes de un poder. Presenta el efecto común y después lo que cada grado añade o sustituye. |
| **Número de lista** | El orden de una entrada dentro de una lista. |

El nivel del poder, el rango de acceso, el grado elegido y el número de lista cumplen funciones diferentes. Un coste con varias opciones tampoco establece grados por sí solo.

## Ejemplos de lectura

Los siguientes ejemplos son ilustrativos: sus valores, niveles y rangos son propuestas para mostrar el formato. Las propiedades de una ley, elemento o arte marcial dependen de sus propias reglas.

### Magia

En estos dos hechizos, el coste numérico se paga con maná.

**[🌡2] Hilo de plasma (4):** Traza un hilo luminoso de hasta 5 metros entre dos puntos visibles a su alcance. Durante 3 turnos, el hilo ilumina a 1 metro a cada lado. Si una criatura lo cruza, el hilo se apaga y el usuario siente en qué punto se rompió. ***Duración(3).***

**[🌡🧿3] Calco luminoso (#):** Copia el color y la forma de una fuente de luz visible a su alcance en entre 1 y 3 motas de plasma. Cada mota cuesta 2 de maná, ilumina a 1 metro y permanece fija en el punto donde fue creada durante 2 turnos. ***Duración(2).***

Hilo de plasma utiliza una ley y tiene nivel 2. Calco luminoso combina dos leyes y tiene nivel 3; su coste es **2, 4 o 6 de maná**, según se creen una, dos o tres motas.

### Elementalismo

**[N 2] Lengua de bruma (1 Per):** Condensa la humedad del aire en un banco de niebla de 2 metros de ancho, centrado en un punto visible a su alcance. Durante 1 turno, las criaturas que miren a través de la niebla sufren ceguera parcial respecto a lo que está al otro lado. ***Duración(1).***

**[N 3] Vado de piedra (2/4 Vol):** Eleva un paso de piedra desde un lecho rocoso visible a su alcance. El paso mide 1 metro de ancho, sostiene a una criatura a la vez y vuelve a hundirse al terminar el tercer turno. ***Duración(3).***

- **Grado 1 · 2 Vol:** El paso salva hasta 2 metros.
- **Grado 2 · 4 Vol:** El paso salva hasta 4 metros. Esta longitud sustituye a la del grado 1.

Lengua de bruma gasta Capacidad de Percepción. Vado de piedra tiene nivel 3, mientras que el grado elegido determina su coste y la distancia que salva.

### Artes marciales

#### Rango Iniciado

**Paso de junco (2 Agi / 1 Ten):** Al esquivar con éxito un ataque cuerpo a cuerpo, puede desplazarse inmediatamente 1 metro a un espacio libre adyacente. ***Desplazamiento(1).***

#### Rango Discípulo

**Centro firme (Destreza 7):** Adopta una postura estable. Mientras la mantenga, obtiene +2 a sus tiradas para resistir empujes y derribos. La postura termina en cuanto se desplaza voluntariamente. ***Modificador(+2).***

**Pies ligeros (Pasiva):** La primera vez en cada ronda que el terreno difícil reduzca su desplazamiento, reduce esa pérdida en 1 metro. ***Pasiva.***

Estas técnicas toman su acceso del encabezado de rango. Paso de junco permite elegir entre dos costes de Capacidad; Centro firme exige Destreza 7; Pies ligeros se aplica cuando se cumple su condición.

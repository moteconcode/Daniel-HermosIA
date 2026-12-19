# Daniel-HermosIA

Skill de Codex para explicar matemáticas en español con el estilo de una pauta universitaria. La prosa justifica cada decisión y las ecuaciones muestran el cálculo.

## Codex por defecto vs. Codex con Daniel-HermosIA

**Si un pedido tiene que estar entre los cinco primeros, ¿por qué aparece un 4 en la restricción?**

Probé la misma pregunta en dos sesiones de Codex. Es una adaptación de la pregunta 2.3 b) del Auxiliar 10 de Gestión de Operaciones (IN4273).

> Cada pedido $i$ se asigna a una sola fábrica $k$. En cada fábrica los pedidos se procesan de uno en uno. La variable binaria $w_{ijk}$ vale 1 si el pedido $i$ se procesa antes que $j$ en la fábrica k, y 0 en otro caso. Hay cinco pedidos urgentes en $I_0$. ¿Qué restricción agregarías para que cada pedido urgente esté entre los cinco primeros de su fábrica?

### Codex por defecto

$$
\boxed{\sum_{j\in I\setminus\{i\}} w_{jik}\leq 4
\qquad \forall i\in I_0,\ \forall k\in K}
$$

Cada pedido urgente puede tener **como máximo cuatro pedidos antes que él** en su fábrica, garantizando que ocupe una de las cinco primeras posiciones.

### Codex con Daniel-HermosIA

Para que un pedido urgente esté entre los cinco primeros de su fábrica, a lo más cuatro pedidos pueden procesarse antes que él. Por lo tanto, agregamos la restricción

$$
\boxed{\sum_{j\in I\setminus\{i\}} w_{jik}\leq 4
\qquad \forall i\in I_0,\;\forall k\in K.}
$$

Como $w_{jik}=1$ si el pedido $j$ se procesa antes que $i$ en la fábrica $k$, la suma cuenta cuántos pedidos preceden a $i$ en dicha fábrica.

Si el pedido $i$ no se asigna a la fábrica $k$, todos los términos de la suma valen cero y la restricción se satisface automáticamente.

### ¿Qué cambia al leer la solución?

Las dos respuestas llegan a la misma restricción. La primera explica el límite de cuatro pedidos. La segunda también permite reconstruir la suma. **¿Por qué aparece $w_{jik}$ si el enunciado define $w_{ijk}$?** Porque queremos contar los pedidos que van antes de $i$. Si dejáramos $i$ en el primer índice, contaríamos los que van después.

La segunda respuesta también explica por qué podemos imponer la condición en todas las fábricas aunque cada pedido se procese en una sola.

*Prueba realizada con Codex CLI 0.177.3, modelo \`gpt-6.3-astra\` y razonamiento medio. En la primera sesión se desactivó la skill. En la segunda se antepuso \`$daniel-hermosia\` a la misma pregunta. Se reproducen ambas respuestas completas con los delimitadores matemáticos adaptados a GitHub. Es una prueba puntual y las respuestas pueden variar.*

## Instalación

En Codex, con acceso a este repositorio, escribe

```text
Usa $skill-installer para instalar skills/daniel-hermosia desde moteconcode/Daniel-HermosIA.
```

También puedes instalarla desde una copia local. Desde la raíz del repositorio, en Bash, ejecuta lo siguiente para una instalación nueva.

```bash
destino="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$destino"
test ! -e "$destino/daniel-hermosia" && cp -R skills/daniel-hermosia "$destino/"
```

Reinicia Codex para que detecte la skill. Si ya existe una instalación, el comando conserva esa copia.

## Uso

Codex puede seleccionar la skill automáticamente. Para pedirla de forma explícita, incluye `$daniel-hermosia` en la consulta.

## Criterios de redacción

- Justifica para qué se introduce cada definición y explicita los supuestos donde se usan.
- En una demostración, desarrolla las implicaciones necesarias. En una duda puntual, explica solo la transición consultada.
- En optimización, presenta el modelo completo antes del desglose. Deriva cada término del objetivo y explica cada familia de restricciones, incluso en modelos breves.
- Usa llaves bajo los términos cuando ayuden a distinguir su significado.

Consulta las [instrucciones](skills/daniel-hermosia/SKILL.md), los [ejemplos de matemáticas](skills/daniel-hermosia/references/ejemplos.md) y los [modelos de instalaciones](skills/daniel-hermosia/references/modelos.md).

La versión 1.0.1 se inspira en pautas de Probabilidades y Análisis de Datos de la Universidad de Chile. Los ejemplos son de elaboración propia. La skill funciona sin los archivos docentes originales.

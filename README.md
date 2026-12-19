# Daniel-HermosIA

Skill de Codex para explicar matemáticas en español con el estilo de una pauta universitaria. La prosa justifica cada decisión y las ecuaciones muestran el cálculo.

## Codex por defecto vs. Codex con Daniel-HermosIA

### ¿Cómo pueden dos clientes sumar 12 horas de espera hasta la entrega si la fábrica solo trabaja 7?

Dos pedidos demoran 2 y 5 horas. Si el corto va primero, un cliente recibe su pedido tras 2 horas y el otro tras 7. Si el largo va primero, los reciben tras 5 y 7 horas. La fábrica trabaja 7 horas en ambos casos, pero los clientes acumulan **9 o 12 horas** hasta recibir sus pedidos.

Adapté la pregunta 2.2 del Auxiliar 10 de Gestión de Operaciones (IN4273) y se la hice a Codex dos veces.

> Una fábrica procesa un pedido a la vez, sin pausas. Todos están disponibles desde el instante cero. El pedido $i$ demora $p_i$ y $w_{ij}$ vale 1 si $i$ se procesa antes que $j$, y 0 en otro caso. ¿Cómo escribirías la función objetivo para minimizar la suma de los tiempos de término? ¿Por qué no basta con minimizar la suma de los $p_i$?

#### Codex por defecto · Extracto

El tiempo de término del pedido $i$ es su propio tiempo de procesamiento más el de todos los pedidos que lo preceden:

$$
C_i=p_i+\sum_{j\neq i}p_jw_{ji}
$$

Por lo tanto, la **función objetivo** es:

$$
\boxed{\min \sum_{i=1}^{n}\left(p_i+\sum_{j\neq i}p_jw_{ji}\right)}
$$

#### Codex con Daniel-HermosIA · Extracto

La función objetivo es

$$
\boxed{
\min \sum_{j=1}^{n}
\left(
\underbrace{\sum_{i\neq j}p_iw_{ij}}_{\text{Tiempo de espera}}
+
\underbrace{p_j}_{\text{Tiempo de procesamiento}}
\right)
}
$$

Para determinar el tiempo de término del pedido $j$, debemos considerar cuánto espera antes de comenzar su procesamiento y cuánto demora en procesarse.

Como $w_{ij}=1$ si el pedido $i$ se procesa antes que $j$, el producto $p_iw_{ij}$ aporta $p_i$ al tiempo de espera de $j$ únicamente cuando $i$ lo antecede.

#### ¿Qué aporta la skill en este caso?

Ambas respuestas llegan a la misma función objetivo y usan el mismo ejemplo numérico. Codex por defecto muestra además cómo eliminar la constante del objetivo. Daniel-HermosIA hace más explícito **por qué se multiplica el tiempo por una variable binaria**. Si el pedido de 5 horas va primero, esas 5 horas cuentan dos veces. Son tiempo de procesamiento para un cliente y tiempo de espera para el otro.

La diferencia también se ve en las tablas. Codex por defecto ordena los tiempos según la secuencia de entrega. Con la skill, cada pedido conserva su columna. Así se ve que, al adelantar el pedido corto, su cliente gana 5 horas y el otro pierde 2. El ahorro conjunto es de 3 horas.

<details>
<summary>Leer las dos respuestas completas</summary>

#### Codex por defecto

El tiempo de término del pedido $i$ es su propio tiempo de procesamiento más el de todos los pedidos que lo preceden:

$$
C_i=p_i+\sum_{j\neq i}p_jw_{ji}
$$

Por lo tanto, la **función objetivo** es:

$$
\boxed{\min \sum_{i=1}^{n}\left(p_i+\sum_{j\neq i}p_jw_{ji}\right)}
$$

Como $\sum_i p_i$ es constante, equivalentemente podemos escribir:

$$
\boxed{\min \sum_{i=1}^{n}\sum_{j\neq i}p_jw_{ji}}
$$

**¿Por qué no basta con minimizar $\sum_i p_i$?**

Porque los tiempos de procesamiento son parámetros fijos y su suma es independiente del orden de los pedidos.

Por ejemplo, con $p_1=2$ y $p_2=5$:

| Orden | Tiempos de término | Suma |
|---|---|---:|
| $1\to2$ | 2, 7 | 9 |
| $2\to1$ | 5, 7 | 12 |

En ambos casos, $\sum_i p_i=7$, pero la suma de los tiempos de término cambia según el orden.

#### Codex con Daniel-HermosIA

La función objetivo es

$$
\boxed{
\min \sum_{j=1}^{n}
\left(
\underbrace{\sum_{i\neq j}p_iw_{ij}}_{\text{Tiempo de espera}}
+
\underbrace{p_j}_{\text{Tiempo de procesamiento}}
\right)
}
$$

Para determinar el tiempo de término del pedido $j$, debemos considerar cuánto espera antes de comenzar su procesamiento y cuánto demora en procesarse.

Como $w_{ij}=1$ si el pedido $i$ se procesa antes que $j$, el producto $p_iw_{ij}$ aporta $p_i$ al tiempo de espera de $j$ únicamente cuando $i$ lo antecede.

Luego, el tiempo de término del pedido $j$ es

$$
C_j=\sum_{i\neq j}p_iw_{ij}+p_j.
$$

Sumando sobre todos los pedidos se obtiene la función objetivo.

**¿Por qué no basta con minimizar $\sum_i p_i$?**

Porque los $p_i$ son parámetros y, por lo tanto, **su suma es constante e independiente del orden de procesamiento**.

Por ejemplo, sean $p_1=2$ y $p_2=5$.

| Orden | $C_1$ | $C_2$ | $C_1+C_2$ |
|---|---:|---:|---:|
| $1\rightarrow 2$ | 2 | 7 | 9 |
| $2\rightarrow 1$ | 7 | 5 | 12 |

En ambos casos, la fábrica demora 7 unidades de tiempo en procesar todos los pedidos. Sin embargo, la suma de los tiempos de término cambia, pues el orden determina cuánto debe esperar cada pedido.

</details>

<details>
<summary>Segundo ejemplo · ¿Por qué el límite es 4 si se piden los primeros 5 puestos?</summary>

**Si un pedido tiene que estar entre los cinco primeros, ¿por qué aparece un 4 en la restricción?**

Probé la misma pregunta en dos sesiones de Codex. Es una adaptación de la pregunta 2.3 b) del Auxiliar 10 de Gestión de Operaciones (IN4273).

> Cada pedido $i$ se asigna a una sola fábrica $k$. En cada fábrica los pedidos se procesan de uno en uno. La variable binaria $w_{ijk}$ vale 1 si el pedido $i$ se procesa antes que $j$ en la fábrica $k$, y 0 en otro caso. Hay cinco pedidos urgentes en $I_0$. ¿Qué restricción agregarías para que cada pedido urgente esté entre los cinco primeros de su fábrica?

#### Codex por defecto

$$
\boxed{\sum_{j\in I\setminus\{i\}} w_{jik}\leq 4
\qquad \forall i\in I_0,\ \forall k\in K}
$$

Cada pedido urgente puede tener **como máximo cuatro pedidos antes que él** en su fábrica, garantizando que ocupe una de las cinco primeras posiciones.

#### Codex con Daniel-HermosIA

Para que un pedido urgente esté entre los cinco primeros de su fábrica, a lo más cuatro pedidos pueden procesarse antes que él. Por lo tanto, agregamos la restricción

$$
\boxed{\sum_{j\in I\setminus\{i\}} w_{jik}\leq 4
\qquad \forall i\in I_0,\;\forall k\in K.}
$$

Como $w_{jik}=1$ si el pedido $j$ se procesa antes que $i$ en la fábrica $k$, la suma cuenta cuántos pedidos preceden a $i$ en dicha fábrica.

Si el pedido $i$ no se asigna a la fábrica $k$, todos los términos de la suma valen cero y la restricción se satisface automáticamente.

#### ¿Qué cambia al leer la solución?

Las dos respuestas llegan a la misma restricción. La primera explica el límite de cuatro pedidos. La segunda también permite reconstruir la suma. **¿Por qué aparece $w_{jik}$ si el enunciado define $w_{ijk}$?** Porque queremos contar los pedidos que van antes de $i$. Si dejáramos $i$ en el primer índice, contaríamos los que van después.

La segunda respuesta también explica por qué podemos imponer la condición en todas las fábricas aunque cada pedido se procese en una sola.

</details>

*En cada ejemplo se usaron dos sesiones independientes de Codex CLI 0.177.3 con el modelo `gpt-6.3-astra` y razonamiento medio. En la primera se desactivó la skill. En la segunda se antepuso `$daniel-hermosia` a la misma pregunta. Las respuestas completas solo cambian los delimitadores matemáticos para GitHub. Los resultados pueden variar.*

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

- Antes de la transformación clave, explica qué dato del enunciado la sugiere y cómo acerca al resultado.
- Justifica para qué se introduce cada definición y explicita los supuestos donde se usan.
- En una demostración, desarrolla las implicaciones necesarias. En una duda puntual, explica solo la transición consultada.
- En optimización, presenta el modelo completo antes del desglose. Deriva cada término del objetivo y explica cada familia de restricciones, incluso en modelos breves.
- Cuando el ejercicio deja una estrategia reutilizable, termina con **¿Qué deberíamos haber aprendido de este ejercicio?** y explica cómo reconocer cuándo volver a usarla.
- Usa llaves bajo los términos cuando ayuden a distinguir su significado.

Consulta las [instrucciones](skills/daniel-hermosia/SKILL.md), los [ejemplos de matemáticas](skills/daniel-hermosia/references/ejemplos.md) y los [modelos de instalaciones](skills/daniel-hermosia/references/modelos.md).

La versión 1.2.0 se inspira en pautas de Probabilidades y Análisis de Datos de la Universidad de Chile. Los ejemplos son de elaboración propia. La skill funciona sin los archivos docentes originales.

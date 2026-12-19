# INSPIRADO EN EL MEJOR AUXILIAR DE LA UNIVERSIDAD DE CHILE

## 1. Estocásticos

Sean $X_n \le Y_n \le \log n$ y

$$
\mathbb E[X_n]=\frac1n\sum_{p\le n}\left\lfloor\frac np\right\rfloor\log p.
$$

Las sumas son sobre primos. Para $x$ suficientemente grande se sabe que

$$
\log x-\sum_{p\le x}\frac{\log p}{p}\le C_1,
\qquad
\sum_{p\le x}\log p\le C_2 x.
$$

Demuestre que $X_n/Y_n\Rightarrow 1$.

### Codex por defecto · Extracto

Por otro lado, utilizando que $\lfloor x\rfloor\ge x-1$, obtenemos

$$
\begin{aligned}
\mathbb E[X_n]
&=\frac1n\sum_{p\le n}
\left\lfloor\frac np\right\rfloor\log p\\
&\ge \frac1n\sum_{p\le n}
\left(\frac np-1\right)\log p\\
&=\sum_{p\le n}\frac{\log p}{p}
-\frac1n\sum_{p\le n}\log p\\
&\ge \log n-C_1-C_2,
\end{aligned}
$$

donde la última desigualdad se sigue de las hipótesis, para $n$ suficientemente grande.

### Codex con Daniel-HermosIA · Extracto

Por lo tanto, basta demostrar que $\log n-\mathbb E[X_n]$ permanece acotado.

Para ello, notemos que las cotas entregadas en el enunciado involucran sumas sobre los números primos sin parte entera. Como necesitamos acotar inferiormente $\mathbb E[X_n]$, utilizamos que

$$
\lfloor x\rfloor\geq x-1.
$$

[…]

De esta manera, utilizando ambas cotas del enunciado, para $n$ suficientemente grande se obtiene

$$
\begin{aligned}
0\leq\log n-\mathbb E[X_n]
&\leq
\underbrace{\log n-
\sum_{\substack{p\leq n\\p\text{ primo}}}
\frac{\log p}{p}}_{\leq C_1}
+
\underbrace{\frac1n
\sum_{\substack{p\leq n\\p\text{ primo}}}
\log p}_{\leq C_2}\\
&\leq C_1+C_2.
\end{aligned}
$$

[Ambas demostraciones completas](ejemplos/probabilidad.md)

## 2. Programación Lineal

Muestre que si un problema lineal en forma estándar tiene una única solución óptima, entonces el dual tiene una solución óptima no degenerada.

$$
(P)\quad\min\{c^\top x:Ax=b,\ x\ge 0\},
\qquad
(D)\quad\max\{b^\top y:A^\top y\le c\}.
$$

### Codex por defecto · Extracto

Sea $x^*$ la única solución óptima de $(P)$ y definamos

$$
J=\{j:x_j^*>0\}.
$$

**1. Las columnas de $A_J$ son linealmente independientes.**

[…]

Por el **teorema de holgura complementaria estricta** de Goldman-Tucker, existe una solución óptima dual $y^*$ tal que

$$
\begin{cases}
a_j^Ty^*=c_j,&j\in J,\\
a_j^Ty^*<c_j,&j\notin J,
\end{cases}
$$

donde $a_j$ es la columna $j$-ésima de $A$.

Por consiguiente, las únicas restricciones activas del dual en $y^*$ son aquellas cuyos vectores normales son las columnas de $A_J$.

Como demostramos que estos vectores son linealmente independientes, $y^*$ es una solución óptima dual no degenerada. $\square$

### Codex con Daniel-HermosIA · Extracto

Sea $x^*$ la única solución óptima de $(P)$. Queremos demostrar que existe una solución óptima de $(D)$ cuyas restricciones activas sean linealmente independientes.

La idea es utilizar **holgura complementaria estricta**, pues permite relacionar las restricciones activas del dual con las componentes estrictamente positivas de la solución primal.

Por el teorema de holgura complementaria estricta, existe un par de soluciones óptimas $(x^*,y^*)$, donde aprovechamos la unicidad del óptimo primal, tal que

$$
x_j^*>0
\quad\Longleftrightarrow\quad
A_j^\top y^*=c_j,
\qquad j=1,\ldots,n,
$$

donde $A_j$ corresponde a la columna $j$-ésima de $A$.

[…]

**Observación.** Se utiliza la definición de no degeneración como independencia lineal de las normales de las restricciones activas. Si se exige adicionalmente que la solución dual sea básica, el enunciado no es cierto en general.

**¿Qué deberíamos haber aprendido de este ejercicio?**

- Cuando se quiere relacionar la degeneración de un problema con las variables positivas de su dual, conviene utilizar holgura complementaria estricta, pues entrega una equivalencia.
- Cuando se dispone de unicidad del óptimo, una estrategia natural es buscar una dirección $d\neq 0$ que conserve tanto la factibilidad como el valor objetivo. La existencia de dicha dirección permite llegar a una contradicción.

[Ambas demostraciones completas](ejemplos/programacion-lineal.md)

## Daniel-HermosIA

Skill de Codex para explicaciones matemáticas en español. [Ver los ejemplos de optimización](ejemplos/optimizacion.md).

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

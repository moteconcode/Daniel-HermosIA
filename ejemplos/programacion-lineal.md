# Programación Lineal

Muestre que si un problema lineal en forma estándar tiene una única solución óptima, entonces el dual tiene una solución óptima no degenerada.

## Codex por defecto

Consideremos el problema primal en forma estándar y su dual:

```math
(P)\quad \min\{c^Tx:Ax=b,\ x\geq 0\},
```

```math
(D)\quad \max\{b^Ty:A^Ty\leq c\}.
```

Sea $x^{\ast}$ la única solución óptima de $(P)$ y definamos

```math
J=\{j:x_j^{\ast}>0\}.
```

**1. Las columnas de $A_J$ son linealmente independientes.**

Supongamos lo contrario. Entonces existe $d\neq 0$ tal que

```math
Ad=0,\qquad d_j=0\quad\forall j\notin J.
```

Como $x_j^{\ast}>0$ para todo $j\in J$, existe $\varepsilon>0$ suficientemente pequeño tal que

```math
x^{\ast}+\varepsilon d,\quad x^{\ast}-\varepsilon d
```

son ambas factibles. Por optimalidad de $x^{\ast}$,

```math
\varepsilon c^Td\geq 0,\qquad
-\varepsilon c^Td\geq 0.
```

Por tanto, $c^Td=0$, lo que implica que ambas soluciones son óptimas, contradiciendo la unicidad de $x^{\ast}$.

Así, las columnas de $A_J$ son linealmente independientes.

**2. Existe una solución óptima dual no degenerada.**

Por el **teorema de holgura complementaria estricta** de Goldman-Tucker, existe una solución óptima dual $y^{\ast}$ tal que

```math
\begin{aligned}
j\in J &\implies a_j^T y^{\ast}=c_j,\\
j\notin J &\implies a_j^T y^{\ast}\lt c_j.
\end{aligned}
```

donde $a_j$ es la columna $j$-ésima de $A$.

Por consiguiente, las únicas restricciones activas del dual en $y^{\ast}$ son aquellas cuyos vectores normales son las columnas de $A_J$.

Como demostramos que estos vectores son linealmente independientes, $y^{\ast}$ es una solución óptima dual no degenerada. $\square$

---

## Codex con Daniel-HermosIA v1.2.0

Consideremos el problema primal en forma estándar y su dual,

```math
\begin{aligned}
(P)\quad \min\ &c^\top x
&\qquad (D)\quad \max\ &b^\top y\\
\text{s.a.}\quad &Ax=b
&\text{s.a.}\quad &A^\top y\leq c\\
&x\geq 0
&&y\in\mathbb R^m.
\end{aligned}
```

Sea $x^{\ast}$ la única solución óptima de $(P)$. Queremos demostrar que existe una solución óptima de $(D)$ cuyas restricciones activas sean linealmente independientes.

La idea es utilizar **holgura complementaria estricta**, pues permite relacionar las restricciones activas del dual con las componentes estrictamente positivas de la solución primal.

Por el teorema de holgura complementaria estricta, existe un par de soluciones óptimas $(x^{\ast},y^{\ast})$, donde aprovechamos la unicidad del óptimo primal, tal que

```math
x_j^{\ast}>0
\quad\Longleftrightarrow\quad
A_j^\top y^{\ast}=c_j,
\qquad j=1,\ldots,n,
```

donde $A_j$ corresponde a la columna $j$-ésima de $A$.

Definamos el conjunto de restricciones activas en $y^{\ast}$ como

```math
I=\{j:A_j^\top y^{\ast}=c_j\}
=\{j:x_j^{\ast}>0\}.
```

Supongamos, por contradicción, que $y^{\ast}$ es degenerada. Entonces las columnas de $A_I$ son linealmente dependientes, por lo que existe un vector $d\neq 0$ tal que

```math
A_Id_I=0,\qquad d_j=0\quad\forall j\notin I.
```

En particular, $Ad=0$.

Como $d$ solo modifica componentes estrictamente positivas de $x^{\ast}$, podemos escoger $\varepsilon>0$ suficientemente pequeño de modo que

```math
\hat x=x^{\ast}+\varepsilon d\geq 0.
```

Además,

```math
A\hat x=Ax^{\ast}+\varepsilon Ad=b.
```

Por lo tanto, $\hat x$ es factible para $(P)$.

Por otro lado, como todas las restricciones duales indexadas por $I$ están activas, se tiene $c_I=A_I^\top y^{\ast}$. Luego,

```math
\begin{aligned}
c^\top d
&=c_I^\top d_I\\
&=(y^{\ast})^\top A_Id_I\\
&=0.
\end{aligned}
```

Así,

```math
c^\top\hat x
=c^\top x^{\ast}+\varepsilon c^\top d
=c^\top x^{\ast}.
```

Hemos encontrado una solución óptima $\hat x\neq x^{\ast}$, lo que contradice la unicidad del óptimo primal.

Por lo tanto, las restricciones activas en $y^{\ast}$ son linealmente independientes y, en consecuencia, **el dual tiene una solución óptima no degenerada.** $\blacksquare$

**Observación.** Se utiliza la definición de no degeneración como independencia lineal de las normales de las restricciones activas. Si se exige adicionalmente que la solución dual sea básica, el enunciado no es cierto en general.

**¿Qué deberíamos haber aprendido de este ejercicio?**

- Cuando se quiere relacionar la degeneración de un problema con las variables positivas de su dual, conviene utilizar holgura complementaria estricta, pues entrega una equivalencia.
- Cuando se dispone de unicidad del óptimo, una estrategia natural es buscar una dirección $d\neq 0$ que conserve tanto la factibilidad como el valor objetivo. La existencia de dicha dirección permite llegar a una contradicción.

---

Mismo enunciado en dos sesiones independientes con el modelo `gpt-6.3-astra` y razonamiento medio. En la primera se desactivó la skill. En la segunda se invocó `$daniel-hermosia`. Solo se adaptaron los delimitadores matemáticos para GitHub.

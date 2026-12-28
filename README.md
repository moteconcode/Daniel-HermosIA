# INSPIRADO EN EL MEJOR AUXILIAR DE LA UNIVERSIDAD DE CHILE 🚀

usando de referencias las pautas de daniel hermozilean skill calibrada para aprender en vez de pautear

## 1. Estocásticos

Sean $X_n \le Y_n \le \log n$ y

```math
\mathbb E[X_n]=\frac1n\sum_{p\le n}\left\lfloor\frac np\right\rfloor\log p.
```

Las sumas son sobre primos. Para $x$ suficientemente grande se sabe que

```math
\log x-\sum_{p\le x}\frac{\log p}{p}\le C_1,
\qquad
\sum_{p\le x}\log p\le C_2 x.
```

Demuestre que $X_n/Y_n\Rightarrow 1$.

### Codex por defecto

**Demostración.** Como $e^{X_n}\le n$ y $X_n\le Y_n\le \log n$, tenemos que

```math
X_n\le Y_n\le \log n.
```

Por otro lado, utilizando que $\lfloor x\rfloor\ge x-1$, obtenemos

```math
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
```

donde la última desigualdad se sigue de las hipótesis, para $n$ suficientemente grande.

Por lo tanto,

```math
0\le \mathbb E[\log n-X_n]\le C_1+C_2.
```

**Aplicando la desigualdad de Markov**, dado que $\log n-X_n\ge0$, para todo $\varepsilon>0$,

```math
\begin{aligned}
\mathbb P\left(\left|\frac{X_n}{\log n}-1\right| > \varepsilon\right)
&=\mathbb P(\log n-X_n>\varepsilon\log n)\\
&\le \frac{\mathbb E[\log n-X_n]}{\varepsilon\log n}\\
&\le \frac{C_1+C_2}{\varepsilon\log n}
\xrightarrow[n\to\infty]{}0.
\end{aligned}
```

En consecuencia,

```math
\frac{X_n}{\log n}\xrightarrow{\mathbb P}1.
```

Además, como

```math
\frac{X_n}{\log n}\le
\frac{Y_n}{\log n}\le1,
```

por el teorema del sándwich para convergencia en probabilidad,

```math
\frac{Y_n}{\log n}\xrightarrow{\mathbb P}1.
```

Finalmente, **por el teorema de Slutsky**,

```math
\frac{X_n}{Y_n}
=\frac{X_n/\log n}{Y_n/\log n}
\xrightarrow{\mathbb P}\frac11=1.
```

Como la convergencia en probabilidad implica convergencia en distribución, concluimos que

```math
\boxed{\frac{X_n}{Y_n}\xrightarrow{d}1.}
\qquad\blacksquare
```

**Observación.** Si $Y_n=0$ con probabilidad positiva, se puede definir el cociente arbitrariamente en dicho evento, pues $\mathbb P(Y_n=0)\to0$.

---

### Codex con Daniel-HermosIA

**Solución**

Como $X_n\leq Y_n$ y $\exp(Y_n)\leq n$, aplicando logaritmo se tiene que

```math
X_n\leq Y_n\leq \log n.
```

Luego, si logramos demostrar que $X_n$ se aproxima a $\log n$ en términos relativos, necesariamente $Y_n$ también lo hará, pues se encuentra entre ambas cantidades.

Por ello, nos interesa demostrar que

```math
\frac{X_n}{\log n}\xrightarrow{\mathbb P}1.
```

Observemos que, para $n>1$,

```math
\left|\frac{X_n}{\log n}-1\right|
=\frac{\log n-X_n}{\log n}.
```

Como $\log n-X_n$ es una variable aleatoria no negativa y conocemos la esperanza de $X_n$, podemos utilizar la desigualdad de Markov. En efecto, para todo $\varepsilon>0$,

```math
\begin{aligned}
\mathbb P\left(
\left|\frac{X_n}{\log n}-1\right|>\varepsilon
\right)
&=\mathbb P\left(
\log n-X_n>\varepsilon\log n
\right)\\
&\leq
\frac{\mathbb E[\log n-X_n]}{\varepsilon\log n}\\
&=\frac{\log n-\mathbb E[X_n]}{\varepsilon\log n}.
\end{aligned}
```

Por lo tanto, basta demostrar que $\log n-\mathbb E[X_n]$ permanece acotado.

Para ello, notemos que las cotas entregadas en el enunciado involucran sumas sobre los números primos sin parte entera. Como necesitamos acotar inferiormente $\mathbb E[X_n]$, utilizamos que

```math
\lfloor x\rfloor\geq x-1.
```

Así,

```math
\begin{aligned}
\mathbb E[X_n]
&=\sum_{\substack{p\leq n\\p\text{ primo}}}
\frac1n\left\lfloor\frac np\right\rfloor\log p\\
&\geq\sum_{\substack{p\leq n\\p\text{ primo}}}
\frac1n\left(\frac np-1\right)\log p\\
&=\sum_{\substack{p\leq n\\p\text{ primo}}}
\frac{\log p}{p}
-\frac1n\sum_{\substack{p\leq n\\p\text{ primo}}}\log p.
\end{aligned}
```

De esta manera, utilizando ambas cotas del enunciado, para $n$ suficientemente grande se obtiene

```math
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
```

Reemplazando en la desigualdad de Markov,

```math
\mathbb P\left(
\left|\frac{X_n}{\log n}-1\right|>\varepsilon
\right)
\leq\frac{C_1+C_2}{\varepsilon\log n}
\xrightarrow[n\to\infty]{}0.
```

Por lo tanto,

```math
\frac{X_n}{\log n}\xrightarrow{\mathbb P}1.
```

Ahora bien, como

```math
\frac{X_n}{\log n}
\leq\frac{Y_n}{\log n}\leq 1,
```

se tiene que

```math
0\leq
\left|\frac{Y_n}{\log n}-1\right|
\leq
\left|\frac{X_n}{\log n}-1\right|.
```

Luego, por el teorema del sándwich,

```math
\frac{Y_n}{\log n}\xrightarrow{\mathbb P}1.
```

Finalmente, como ambas sucesiones convergen en probabilidad a $1$ y el límite del denominador es distinto de cero, por el teorema de Slutsky,

```math
\frac{X_n}{Y_n}
=\frac{\dfrac{X_n}{\log n}}
{\dfrac{Y_n}{\log n}}
\xrightarrow{\mathbb P}\frac11=1.
```

Como la convergencia en probabilidad implica convergencia en distribución, concluimos que

```math
\boxed{\frac{X_n}{Y_n}\Rightarrow 1.}
```

**Observación.** El enunciado no garantiza que $Y_n\neq 0$ casi seguramente. Podemos definir el cociente arbitrariamente cuando $Y_n=0$, pues la convergencia de $Y_n/\log n$ a $1$ implica que $\mathbb P(Y_n=0)\to 0$.

### ¿Qué deberíamos haber aprendido de este ejercicio?

- Si conocemos una cota superior y la esperanza de una variable aleatoria, conviene estudiar cuánto le falta para alcanzar dicha cota. Esta diferencia es no negativa, lo que permite utilizar la desigualdad de Markov.
- Si queremos demostrar que un cociente converge a $1$, una estrategia es encontrar una normalización común bajo la cual el numerador y el denominador converjan en probabilidad a una misma constante distinta de cero.

## 2. Programación Lineal

Muestre que si un problema lineal en forma estándar tiene una única solución óptima, entonces el dual tiene una solución óptima no degenerada.

### Codex por defecto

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

### Codex con Daniel-HermosIA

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

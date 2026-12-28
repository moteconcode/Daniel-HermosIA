# Una demostración de probabilidad en dos sesiones de Codex

En ambas sesiones se usaron la misma imagen, el modelo `gpt-6.3-astra` y razonamiento medio. La primera se ejecutó con la skill desactivada y la petición «Resuelve la pregunta de la imagen». En la segunda se antepuso `$daniel-hermosia`. Se conservan las respuestas completas con los delimitadores matemáticos adaptados a GitHub. Es una comparación puntual.

## Enunciado resumido

Sean $X_n\le Y_n\le \log n$ y

```math
\mathbb E[X_n]=\frac1n\sum_{p\le n}\left\lfloor\frac np\right\rfloor\log p.
```

Las sumas recorren los primos. Para $x$ suficientemente grande se sabe que $\log x-\sum_{p\le x}(\log p)/p\le C_1$ y $\sum_{p\le x}\log p\le C_2x$, con constantes positivas. Demostrar que $X_n/Y_n\Rightarrow 1$.

## Codex por defecto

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

## Codex con Daniel-HermosIA v1.2.0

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

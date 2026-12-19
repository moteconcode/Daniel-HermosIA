# Ejemplos de redacción

## Cálculo por tramos

Si \(X\sim U(0,6)\) e \(Y=\min\{X,4\}\), determine \(E[Y]\).

**Solución**

Como \(Y=X\) hasta que \(X\) alcanza 4 y luego permanece constante, se tiene

\[
\begin{aligned}
E[Y]&=\int_0^4 x\,\frac{1}{6}\,dx+\int_4^6 4\,\frac{1}{6}\,dx\\
&=\frac{1}{6}\left(\frac{4^2}{2}+4(6-4)\right)
=\frac{8}{3}.
\end{aligned}
\]

## Duda sobre la segunda integral

¿Por qué se integra hasta 6 si \(Y\) nunca supera 4?

La variable de integración es \(X\). Todos los valores de \(X\) entre 4 y 6 producen el mismo valor \(Y=4\). Por eso, el aporte de ese tramo a la esperanza es

\[
4P(X\geq 4)=4\,\frac{6-4}{6}=\frac43.
\]

## Verdadero o falso

Si \(E[XY]=E[X]E[Y]\), entonces \(X\) e \(Y\) son independientes.

**Falso.** Sea \(X\) uniforme sobre \(\{-1,0,1\}\) e \(Y=X^2\). Por simetría, \(E[X]=E[X^3]=0\). Luego,

\[
E[XY]=E[X^3]=0=E[X]E[Y].
\]

Sin embargo, si \(X=0\), necesariamente \(Y=0\). Así, \(P(Y=0\mid X=0)=1\), mientras que \(P(Y=0)=1/3\).

## Cálculo e interpretación por incisos

La asistencia pasó de 70 % a 82 % en los colegios tratados y de 74 % a 79 % en los controles. a) Calcule la diferencia en diferencias. b) Interprete el resultado.

**a)** La asistencia aumentó 12 puntos porcentuales en los colegios tratados y 5 en los controles. Luego,

\[
\widehat{\tau}=(0{,}82-0{,}70)-(0{,}79-0{,}74)=0{,}07.
\]

**b)** Bajo tendencias paralelas y sin anticipación ni efectos sobre los controles, en ausencia del programa la asistencia de los tratados habría aumentado también 5 puntos porcentuales. Se estima, por tanto, que el programa elevó su asistencia en 7 puntos porcentuales.

## Demostración breve

Demuestre que toda matriz real \(A\) tiene el mismo núcleo que \(A^\top A\).

Si \(Ax=0\), entonces \(A^\top Ax=A^\top 0=0\).

Recíprocamente, si \(A^\top Ax=0\), al multiplicar por \(x^\top\) a la izquierda se obtiene

\[
0=x^\top A^\top Ax=(Ax)^\top(Ax)=\|Ax\|_2^2.
\]

Como el único vector de norma cero es el vector nulo, \(Ax=0\). Por lo tanto, \(\ker(A^\top A)=\ker(A)\).

## Cómo se reconoce una transformación

Calcule la suma de los primeros n términos de la sucesión de término general \(1/[k(k+1)]\).

El factor \(k+1\) del denominador vuelve a aparecer en el término siguiente. Si escribimos cada sumando como la diferencia de dos recíprocos consecutivos, los términos interiores se cancelarán. Como \((k+1)-k=1\), se tiene

\[
\frac{1}{k(k+1)}
=\frac{(k+1)-k}{k(k+1)}
=\frac1k-\frac1{k+1}.
\]

Luego,

\[
\sum_{k=1}^n\frac{1}{k(k+1)}
=\left(1-\frac12\right)+\left(\frac12-\frac13\right)
+\cdots+\left(\frac1n-\frac1{n+1}\right)
=\frac{n}{n+1}.
\]

**¿Qué deberíamos haber aprendido de este ejercicio?**

Cuando dos sumandos consecutivos comparten un factor en el denominador, conviene probar una descomposición en fracciones simples. Para reconocer una suma telescópica, verifica que el término que se resta en una posición reaparezca con signo positivo en la siguiente.

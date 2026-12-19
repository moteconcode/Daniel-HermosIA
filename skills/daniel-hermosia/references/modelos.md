# Localización de instalaciones

## Dos fábricas sin restricciones de capacidad

Sean \(I\) los centros de demanda, \(K\) las ubicaciones posibles y \(t_{ik}\) el tiempo de transporte desde \(k\) hasta \(i\).

\[
\begin{aligned}
\min\quad &\sum_{i\in I}\sum_{k\in K}t_{ik}y_{ik}\\
\text{s.a.}\quad &\sum_{k\in K}x_k=2 && &(1)\\
&\sum_{k\in K}y_{ik}=1 &&\forall i\in I &(2)\\
&y_{ik}\le x_k &&\forall i\in I,\ k\in K &(3)\\
&x_k,y_{ik}\in\{0,1\} &&\forall i\in I,\ k\in K &(4)
\end{aligned}
\]

**Variables.** Elegir dos ubicaciones todavía deja abierta la decisión de cuál de ellas atenderá a cada centro. Por ello, definimos \(x_k=1\) si se instala una fábrica en \(k\) e \(y_{ik}=1\) si dicha fábrica atiende a \(i\). Ambas valen cero en caso contrario.

**Función objetivo.** Para un centro \(i\), solo la fábrica asignada aporta su tiempo de transporte, pues las demás tienen \(y_{ik}=0\). Así, \(\sum_{k\in K}t_{ik}y_{ik}\) corresponde al tiempo de traslado hasta \(i\). Sumando sobre \(i\) se obtiene el tiempo total que se desea minimizar.

**(1) Localización.** Cada fábrica instalada aporta una unidad a \(\sum_k x_k\). Como se deben construir exactamente dos, esta suma debe ser igual a 2.

**(2) Asignación.** Para cada centro \(i\), se elige una sola fábrica. Luego, \(\sum_k y_{ik}=1\).

**(3) Vínculo entre localización y asignación.** Si \(x_k=0\), la desigualdad \(y_{ik}\le x_k\) obliga a que \(y_{ik}=0\) para todo \(i\). Si \(x_k=1\), la fábrica queda disponible para recibir asignaciones.

**(4) Dominio.** Tanto la instalación como la asignación son decisiones de sí o no. La condición binaria impide, por ejemplo, repartir un centro entre dos fábricas con \(y_{ik}=1/2\) en cada una.

## Fragmento de explicación posterior a un modelo con crossdocking

**Variables.** La ubicación \(i\) por sí sola no determina el costo ni la capacidad de una fábrica. Por eso \(x_{is}\) indica si se elige el par ubicación y tamaño. Como cada centro tiene un único tamaño, basta \(y_j\) para indicar su apertura. Una fábrica puede despachar distintas cantidades a varios centros, de modo que se requiere un flujo \(q_{isj}\). En cambio, asignar el cliente \(k\) al centro \(j\) determina el volumen completo de esa entrega, \(D_kz_{jk}\), pues el cliente recibe toda su demanda desde un único centro.

**Función objetivo.** Los costos de instalación se pagan una vez por cada alternativa elegida. Así, una fábrica aporta \(CLF_{is}x_{is}\) y un centro aporta \(CLA_jy_j\), aun si después operan bajo su capacidad.

Cada unidad enviada de \(i\) a \(j\) se produce en la fábrica de tamaño \(s\) y recorre \(d^1_{ij}\) kilómetros. Como \(CT\) se cobra por unidad y kilómetro, el costo de producir y despachar ese flujo es

\[
\underbrace{CP_{is}q_{isj}}_{\text{Producción}}
+\underbrace{CT\,d^1_{ij}q_{isj}}_{\text{Transporte al centro}}.
\]

Para la entrega al cliente, la distancia es \(d^2_{jk}\) y el volumen es \(D_kz_{jk}\). El costo de este tramo es, por tanto, \(CT\,d^2_{jk}D_kz_{jk}\). Se suman los costos fijos sobre las alternativas de instalación, los de producción y primer traslado sobre \((i,s,j)\), y las entregas sobre \((j,k)\). Como la empresa asume todos estos costos, se minimiza su suma.

# Daniel-HermosIA

Skill de Codex para explicar matemáticas en español con el estilo de una pauta universitaria. La prosa justifica cada decisión y las ecuaciones muestran el cálculo.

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

> $daniel-hermosia ¿Por qué se resta uno al contar los pedidos anteriores a un trabajo?

El primer pedido tiene cero pedidos anteriores. En general, si un pedido ocupa la posición $r$, lo preceden los pedidos de las posiciones $1,\ldots,r-1$. Por lo tanto, para estar entre los primeros cinco puede tener a lo más cuatro pedidos por delante.

## Criterios de redacción

- Justifica para qué se introduce cada definición y explicita los supuestos donde se usan.
- En una demostración, desarrolla las implicaciones necesarias. En una duda puntual, explica solo la transición consultada.
- En optimización, presenta el modelo completo antes del desglose. Deriva cada término del objetivo y explica cada familia de restricciones, incluso en modelos breves.
- Usa llaves bajo los términos cuando ayuden a distinguir su significado.

Consulta las [instrucciones](skills/daniel-hermosia/SKILL.md), los [ejemplos de matemáticas](skills/daniel-hermosia/references/ejemplos.md) y los [modelos de instalaciones](skills/daniel-hermosia/references/modelos.md).

La versión 1.0.1 se inspira en pautas de Probabilidades y Análisis de Datos de la Universidad de Chile. Los ejemplos son de elaboración propia. La skill funciona sin los archivos docentes originales.

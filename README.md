# Daniel-HermosIA

Skill de Codex para explicar matemáticas en español con el estilo de una pauta universitaria. La prosa justifica cada decisión y las ecuaciones muestran el cálculo.

## Entendí la demostración. ¿Cómo se me habría ocurrido a mí?

Esa es la pregunta que me queda a veces después de leer una solución matemática. Puedo seguir cada igualdad, pero si tapo la pauta y vuelvo al enunciado, me cuesta dar el primer paso.

Por eso creé **Daniel-HermosIA**, una skill para Codex inspirada en 17 pautas de Probabilidades y Análisis de Datos de la Universidad de Chile. Quería que, antes de usar una herramienta, la explicación mostrara qué pista del enunciado sugería usarla.

La probé con un ejercicio de convergencia. Le pasé la misma imagen al mismo modelo en dos sesiones y le pedí «Resuelve la pregunta de la imagen».

El ejercicio pedía demostrar que el cociente de dos variables aleatorias converge en distribución a 1. Las dos respuestas fueron correctas. La diferencia que más me gustó aparece en una sola desigualdad.

**Codex por defecto**

> Por otro lado, utilizando que $\lfloor x\rfloor\ge x-1$, obtenemos…

**Codex con Daniel-HermosIA**

> Por lo tanto, basta demostrar que $\log n-\mathbb E[X_n]$ permanece acotado.
>
> Para ello, notemos que las cotas entregadas en el enunciado involucran sumas sobre los números primos sin parte entera. Como necesitamos acotar inferiormente $\mathbb E[X_n]$, utilizamos que
>
> $\lfloor x\rfloor\ge x-1$.

¿Por qué me importa esa frase? Porque también es cierto que $\lfloor x\rfloor\le x$. Es la forma más simple de eliminar la parte entera y, en este caso, da una cota en la dirección equivocada.

La pista está en el signo menos. Para que $\log n-\mathbb E[X_n]$ no crezca demasiado, necesito asegurarme de que $\mathbb E[X_n]$ no sea demasiado pequeña. Ahora sé cuál de las dos desigualdades elegir.

Cuando corresponde, la skill cierra con **«¿Qué deberíamos haber aprendido de este ejercicio?»**. En este caso, me quedo con una pregunta que puedo usar en la próxima prueba, incluso si no aparece ningún número primo.

**Antes de simplificar una expresión, ¿en qué dirección necesito acotarla?**

[Leer las dos demostraciones completas](ejemplos/probabilidad.md) · [Ver otros dos ejemplos de optimización](ejemplos/optimizacion.md)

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

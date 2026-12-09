# Ejercicios avanzados — U4 Análisis sintáctico

> **Dificultad:** avanzada · gramáticas que fallan en SLR, reescritura.

---

## Ejercicio 3.1

**Tipo:** no SLR (clásico)

S → L = R | R, L → \*R | id, R → L (asignaciones con punteros). Mostrá que no es SLR. ¿Es LR(1)?

<details>
<summary>Solución - Ejercicio 3.1</summary>
<p>(0) S' → S (1) S → L = R (2) S → R (3) L → *R (4) L → id (5) R → L
I0 = {S' → ·S, S → ·L=R, S → ·R, L → ·*R, L → ·id, R → ·L}. <strong>I2 = Ir_A(I0, L) = {S → L·=R, R → L·}.</strong>
SIGUIENTE(R) ⊇ SIGUIENTE(L) ∋ = (por S → L = R y R → L, SIGUIENTE(L) ⊆ SIGUIENTE(R) y viceversa). Resultado: SIGUIENTE(R) = {=, $}.
En I2, SLR pone R5 en &quot;=&quot;, y también hay shift por &quot;=&quot;: <strong>conflicto S/R en [2, =]. No es SLR.</strong>
<strong>Sí es LR(1):</strong> en I0, R → ·L se agrega con lookahead <strong>$</strong> (viene de S → ·R, $), así que en I2 [R → L·, $] reduce solo con $ y &quot;=&quot; queda para el shift. SLR falla porque SIGUIENTE(R) mezcla el contexto &quot;R a la derecha de =&quot; (que puede ir seguido de $) con el de &quot;L = …&quot;.
Costo: 10 estados SLR contra 14 LR(1).</p>
</details>

---

## Ejercicio 3.2

**Tipo:** reescritura

La gramática S → A | B, A → a, B → a no es LR(k) para ningún k. ¿Por qué? Proponé una solución.

<details>
<summary>Solución - Ejercicio 3.2</summary>
<p>Ir_A(I0, a) = {A → a·, B → a·}: conflicto <strong>R/R</strong>, y SIGUIENTE(A) = SIGUIENTE(B) = {$}, así que tampoco lo resuelve el lookahead. La gramática es <strong>ambigua</strong>: &quot;a&quot; tiene dos árboles (S → A → a y S → B → a).
Solución: eliminar la ambigüedad, por ejemplo <strong>S → a</strong>, o quitar una de las dos producciones si el lenguaje lo permite.</p>
</details>

---

## Ejercicio 3.3

**Tipo:** recursividad

Compará la tabla de L → L , id | id con la de L → id , L | id. ¿Las dos son SLR? ¿Qué diferencia hay en la pila al analizar id , id , id?

<details>
<summary>Solución - Ejercicio 3.3</summary>
<p><strong>Recursiva por izquierda</strong> (L → L , id | id): I0 = {L' → ·L, L → ·L,id, L → ·id}, I1 = {L' → L·, L → L·,id}, I2 = {L → id·}, I3 = {L → L,·id}, I4 = {L → L,id·}. Es LR(0) (I1 tiene el ítem de aceptación, que no choca porque Acepta va solo en $).
Traza: se <strong>reduce apenas se completa cada elemento</strong>: la pila nunca pasa de 3 símbolos (L , id).</p>
<p><strong>Recursiva por derecha</strong> (L → id , L | id): I2 = {L → id·,L, L → id·} tiene <strong>S/R en &quot;,&quot;</strong> en LR(0). Con SLR: SIGUIENTE(L) = {$}, así que R va solo en $: <strong>es SLR</strong>.
Traza: se <strong>apilan todos</strong> los &quot;id ,&quot; y recién al final se reduce en cascada. La pila crece con la longitud de la lista.</p>
<p><strong>Moraleja:</strong> para los analizadores LR conviene la recursividad <strong>por izquierda</strong>: usa menos pila y suele evitar conflictos. Es lo contrario de lo que necesita el análisis descendente LL (📘 Jurado §5.4.1).</p>
</details>

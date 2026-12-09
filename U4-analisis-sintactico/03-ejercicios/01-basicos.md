# Ejercicios básicos — U4 Análisis sintáctico

> **Dificultad:** básica · aplicar una operación (clausura, Ir_A, PRIMERO, traza con tabla dada).

---

## Ejercicio 1.1

**Tipo:** clausura

Gramática aumentada: S' → S, S → aSb | ab. Calculá CLAUSURA({S' → ·S}) y CLAUSURA({S → a·Sb, S → a·b}).

<details>
<summary>Solución - Ejercicio 1.1</summary>
<p>CLAUSURA({S' → ·S}) = {S' → ·S, <strong>S → ·aSb, S → ·ab</strong>}: hay un punto antes de S, así que se agregan todas sus producciones con el punto al principio.
CLAUSURA({S → a·Sb, S → a·b}) = {S → a·Sb, S → a·b, <strong>S → ·aSb, S → ·ab</strong>}. El ítem S → a·b tiene el punto antes de b (terminal) y no agrega nada.</p>
</details>

---

## Ejercicio 1.2

**Tipo:** Ir_A

Con I = {S → a·Sb, S → a·b, S → ·aSb, S → ·ab}, calculá Ir_A(I, a), Ir_A(I, b) e Ir_A(I, S).

<details>
<summary>Solución - Ejercicio 1.2</summary>
<ul>
<li>Ir_A(I, a): se avanza el punto en S → ·aSb y S → ·ab, y se clausura: {S → a·Sb, S → a·b, S → ·aSb, S → ·ab} = <strong>I mismo</strong>, un bucle.</li>
<li>Ir_A(I, b) = {S → ab·}: ítem completo, se reduce.</li>
<li>Ir_A(I, S) = {S → aS·b}.</li>
</ul>
</details>

---

## Ejercicio 1.3

**Tipo:** PRIMERO / SIGUIENTE

S → AB, A → aA | λ, B → b. Calculá PRIMERO y SIGUIENTE de cada VN.

<details>
<summary>Solución - Ejercicio 1.3</summary>
<p>PRIMERO(A) = {a, λ}, PRIMERO(B) = {b}, PRIMERO(S) = {a, b} (como A puede ser λ, también se empieza por PRIMERO(B)).
SIGUIENTE(S) = {$}; SIGUIENTE(A) = PRIMERO(B) = {b}; SIGUIENTE(B) = SIGUIENTE(S) = {$} (B está al final de S → AB).</p>
</details>

---

## Ejercicio 1.4

**Tipo:** traza con tabla dada (📘 Jurado Ej. 5.9)

Gramática: (1) S ::= A (2) A ::= a (3) A ::= (a). Tabla (D = desplazar, notación de Jurado):

| | $ | a | ( | ) | A |
|---|---|---|---|---|---|
| q0 | | D2 | D3 | | D1 |
| q1 | R1 | | | | |
| q2 | R2 | | | | |
| q3 | | D4 | | | |
| q4 | | | | D5 | |
| q5 | R3 | | | | |

Hacé la traza de (a) y de a).

<details>
<summary>Solución - Ejercicio 1.4</summary>
<p>(a): q0 | (a)$ | D3 → q0 ( q3 | a)$ | D4 → q0 ( q3 a q4 | )$ | D5 → q0 ( q3 a q4 ) q5 | $ | R3 (A ::= (a)) → q0 A q1 | $ | R1 (S ::= A): <strong>acepta</strong>. En Jurado, la reducción por el axioma termina el proceso porque S no aparece a la derecha.
a): q0 | a)$ | D2 → q0 a q2 | )$ | celda (q2, &quot;)&quot;) vacía: <strong>error</strong>.</p>
</details>

---

## Ejercicio 1.5

**Tipo:** identificar conflictos

Para cada estado, decí si hay conflicto en LR(0) y de qué tipo: a) {A → b·, B → b·c} b) {A → b·, B → b·} c) {A → b·B, B → ·c}

<details>
<summary>Solución - Ejercicio 1.5</summary>
<p>a) <strong>S/R</strong>: un ítem completo y un shift por c.
b) <strong>R/R</strong>: dos ítems completos; no se sabe por cuál reducir.
c) <strong>Ninguno</strong>: no hay ítems completos.</p>
</details>

# Ejercicios intermedios — U4 Análisis sintáctico

> **Dificultad:** intermedia · AFD canónico + tabla completa.

---

## Ejercicio 2.1

**Tipo:** LR(0) completo

S → aSb | ab. AFD canónico, tabla LR(0) y traza de aabb.

<details>
<summary>Solución - Ejercicio 2.1</summary>
<p>(0) S' → S (1) S → aSb (2) S → ab</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>Ítems</th>
<th>Transiciones</th>
</tr>
</thead>
<tbody>
<tr>
<td>I0</td>
<td>S' → ·S · S → ·aSb · S → ·ab</td>
<td>S → I1, a → I2</td>
</tr>
<tr>
<td>I1</td>
<td>S' → S·</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>S → a·Sb · S → a·b · S → ·aSb · S → ·ab</td>
<td>S → I3, b → I4, a → I2</td>
</tr>
<tr>
<td>I3</td>
<td>S → aS·b</td>
<td>b → I5</td>
</tr>
<tr>
<td>I4</td>
<td>S → ab·</td>
<td>—</td>
</tr>
<tr>
<td>I5</td>
<td>S → aSb·</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-02-l16.svg" alt="AFD de ítems"></p>
<table>
<thead>
<tr>
<th></th>
<th>a</th>
<th>b</th>
<th>$</th>
<th>S</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td>S2</td>
<td></td>
<td></td>
<td>1</td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td>Acepta</td>
<td></td>
</tr>
<tr>
<td>2</td>
<td>S2</td>
<td>S4</td>
<td></td>
<td>3</td>
</tr>
<tr>
<td>3</td>
<td></td>
<td>S5</td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td></td>
</tr>
<tr>
<td>5</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>Es LR(0).</strong> Traza de aabb:</p>
<table>
<thead>
<tr>
<th>Pila</th>
<th>Entrada</th>
<th>Acción</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>0</code><br><code>&nbsp;</code></td>
<td>aabb$</td>
<td>S2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;a</code></td>
<td>abb$</td>
<td>S2</td>
</tr>
<tr>
<td><code>022</code><br><code>&nbsp;aa</code></td>
<td>bb$</td>
<td>S4</td>
</tr>
<tr>
<td><code>0224</code><br><code>&nbsp;aab</code></td>
<td>b$</td>
<td>R2, Ir_A[2, S] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aS</code></td>
<td>b$</td>
<td>S5</td>
</tr>
<tr>
<td><code>0235</code><br><code>&nbsp;aSb</code></td>
<td>$</td>
<td>R1, Ir_A[0, S] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;S</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
</details>

---

## Ejercicio 2.2

**Tipo:** producciones λ

S → AB, A → aA | λ, B → b. ¿Es LR(0)? ¿Es SLR? Dá la tabla correspondiente.

<details>
<summary>Solución - Ejercicio 2.2</summary>
<p>(0) S' → S (1) S → AB (2) A → aA (3) A → λ (4) B → b
Ojo: <strong>A → λ da el ítem completo A → ·</strong>, que aparece en la clausura.
I0 = {S' → ·S, S → ·AB, A → ·aA, <strong>A → ·</strong>}; I1 = {S' → S·}; I2 = {S → A·B, B → ·b}; I3 = {A → a·A, A → ·aA, <strong>A → ·</strong>}; I4 = {S → AB·}; I5 = {B → b·}; I6 = {A → aA·}.
<strong>LR(0): no.</strong> I0 e I3 tienen un ítem completo (A → ·) y un shift por a: S3/R3 en a.
<strong>SLR: sí.</strong> SIGUIENTE(A) = {b}, así que R3 va solo en b:</p>
<table>
<thead>
<tr>
<th></th>
<th>a</th>
<th>b</th>
<th>$</th>
<th>S</th>
<th>A</th>
<th>B</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td>S3</td>
<td>R3</td>
<td></td>
<td>1</td>
<td>2</td>
<td></td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td>Acepta</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td></td>
<td>S5</td>
<td></td>
<td></td>
<td></td>
<td>4</td>
</tr>
<tr>
<td>3</td>
<td>S3</td>
<td>R3</td>
<td></td>
<td></td>
<td>6</td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td></td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>5</td>
<td></td>
<td></td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td></td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
</details>

---

## Ejercicio 2.3

**Tipo:** LR(1) (📘 Jurado Ej. 5.11)

S ::= A, A ::= BA | λ, B ::= aB | b (genera (a\*b)\*). Construí los estados LR(1) y la tabla. Hacé la traza de ab.

<details>
<summary>Solución - Ejercicio 2.3</summary>
<p>Como S no aparece a la derecha, Jurado <strong>no aumenta</strong> la gramática. Numeración: (1) S ::= A (2) A ::= BA (3) A ::= λ (4) B ::= aB (5) B ::= b.</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>Ítems LR(1)</th>
</tr>
</thead>
<tbody>
<tr>
<td>q0</td>
<td>[S → ·A, $] [A → ·BA, $] [A → ·, $] [B → ·aB, a/b/$] [B → ·b, a/b/$]</td>
</tr>
<tr>
<td>q1</td>
<td>[S → A·, $]</td>
</tr>
<tr>
<td>q2</td>
<td>[A → B·A, $] [A → ·BA, $] [A → ·, $] [B → ·aB, a/b/$] [B → ·b, a/b/$]</td>
</tr>
<tr>
<td>q3</td>
<td>[B → a·B, a/b/$] [B → ·aB, a/b/$] [B → ·b, a/b/$]</td>
</tr>
<tr>
<td>q4</td>
<td>[B → b·, a/b/$]</td>
</tr>
<tr>
<td>q5</td>
<td>[A → BA·, $]</td>
</tr>
<tr>
<td>q6</td>
<td>[B → aB·, a/b/$]</td>
</tr>
</tbody>
</table>
<p>Lookahead de B en q0: [A → ·BA, $] tiene el punto antes de B, seguido de A$. PRIMERO(A$) = {a, b} ∪ {$} (A es anulable), así que el lookahead es <strong>a/b/$</strong>.</p>
<table>
<thead>
<tr>
<th></th>
<th>$</th>
<th>a</th>
<th>b</th>
<th>A</th>
<th>B</th>
</tr>
</thead>
<tbody>
<tr>
<td>q0</td>
<td>R3</td>
<td>D3</td>
<td>D4</td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td>q1</td>
<td>R1 (fin)</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>q2</td>
<td>R3</td>
<td>D3</td>
<td>D4</td>
<td>5</td>
<td>2</td>
</tr>
<tr>
<td>q3</td>
<td></td>
<td>D3</td>
<td>D4</td>
<td></td>
<td>6</td>
</tr>
<tr>
<td>q4</td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
</tr>
<tr>
<td>q5</td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>q6</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p>Traza de ab: q0 | ab$ | D3 → q0 a q3 | b$ | D4 → q0 a q3 b q4 | $ | R5 → q0 a q3 B q6 | $ | R4 → q0 B q2 | $ | <strong>R3 (A → λ)</strong> → q0 B q2 A q5 | $ | R2 → q0 A q1 | $ | R1: <strong>fin, acepta</strong>.
Fijate en la reducción por <strong>A → λ</strong>: no se desapila nada y se apila A.</p>
</details>

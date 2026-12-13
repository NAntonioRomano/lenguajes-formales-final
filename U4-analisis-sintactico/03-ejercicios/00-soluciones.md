# Soluciones — U4-analisis-sintactico

> Todas las soluciones de `03-ejercicios/` en un solo lugar. Abrí solo después de intentar.

## Básicos ([01-basicos.md](./01-basicos.md))

<details>
<summary>Solución - Ejercicio 1.1</summary>
<p>CLAUSURA({S' → ·S}) = {S' → ·S, <strong>S → ·aSb, S → ·ab</strong>}: hay un punto antes de S, así que se agregan todas sus producciones con el punto al principio.
CLAUSURA({S → a·Sb, S → a·b}) = {S → a·Sb, S → a·b, <strong>S → ·aSb, S → ·ab</strong>}. El ítem S → a·b tiene el punto antes de b (terminal) y no agrega nada.</p>
</details>

<details>
<summary>Solución - Ejercicio 1.2</summary>
<ul>
<li>Ir_A(I, a): se avanza el punto en S → ·aSb y S → ·ab, y se clausura: {S → a·Sb, S → a·b, S → ·aSb, S → ·ab} = <strong>I mismo</strong>, un bucle.</li>
<li>Ir_A(I, b) = {S → ab·}: ítem completo, se reduce.</li>
<li>Ir_A(I, S) = {S → aS·b}.</li>
</ul>
</details>

<details>
<summary>Solución - Ejercicio 1.3</summary>
<p>PRIMERO(A) = {a, λ}, PRIMERO(B) = {b}, PRIMERO(S) = {a, b} (como A puede ser λ, también se empieza por PRIMERO(B)).
SIGUIENTE(S) = {$}; SIGUIENTE(A) = PRIMERO(B) = {b}; SIGUIENTE(B) = SIGUIENTE(S) = {$} (B está al final de S → AB).</p>
</details>

<details>
<summary>Solución - Ejercicio 1.4</summary>
<p>(a): q0 | (a)$ | D3 → q0 ( q3 | a)$ | D4 → q0 ( q3 a q4 | )$ | D5 → q0 ( q3 a q4 ) q5 | $ | R3 (A ::= (a)) → q0 A q1 | $ | R1 (S ::= A): <strong>acepta</strong>. En Jurado, la reducción por el axioma termina el proceso porque S no aparece a la derecha.
a): q0 | a)$ | D2 → q0 a q2 | )$ | celda (q2, &quot;)&quot;) vacía: <strong>error</strong>.</p>
</details>

<details>
<summary>Solución - Ejercicio 1.5</summary>
<p>a) <strong>S/R</strong>: un ítem completo y un shift por c.
b) <strong>R/R</strong>: dos ítems completos; no se sabe por cuál reducir.
c) <strong>Ninguno</strong>: no hay ítems completos.</p>
</details>

## Intermedios ([02-intermedios.md](./02-intermedios.md))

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

## Avanzados ([03-avanzados.md](./03-avanzados.md))

<details>
<summary>Solución - Ejercicio 3.1</summary>
<p>(0) S' → S (1) S → L = R (2) S → R (3) L → *R (4) L → id (5) R → L
I0 = {S' → ·S, S → ·L=R, S → ·R, L → ·*R, L → ·id, R → ·L}. <strong>I2 = Ir_A(I0, L) = {S → L·=R, R → L·}.</strong>
SIGUIENTE(R) ⊇ SIGUIENTE(L) ∋ = (por S → L = R y R → L, SIGUIENTE(L) ⊆ SIGUIENTE(R) y viceversa). Resultado: SIGUIENTE(R) = {=, $}.
En I2, SLR pone R5 en &quot;=&quot;, y también hay shift por &quot;=&quot;: <strong>conflicto S/R en [2, =]. No es SLR.</strong>
<strong>Sí es LR(1):</strong> en I0, R → ·L se agrega con lookahead <strong>$</strong> (viene de S → ·R, $), así que en I2 [R → L·, $] reduce solo con $ y &quot;=&quot; queda para el shift. SLR falla porque SIGUIENTE(R) mezcla el contexto &quot;R a la derecha de =&quot; (que puede ir seguido de $) con el de &quot;L = …&quot;.
Costo: 10 estados SLR contra 14 LR(1).</p>
</details>

<details>
<summary>Solución - Ejercicio 3.2</summary>
<p>Ir_A(I0, a) = {A → a·, B → a·}: conflicto <strong>R/R</strong>, y SIGUIENTE(A) = SIGUIENTE(B) = {$}, así que tampoco lo resuelve el lookahead. La gramática es <strong>ambigua</strong>: &quot;a&quot; tiene dos árboles (S → A → a y S → B → a).
Solución: eliminar la ambigüedad, por ejemplo <strong>S → a</strong>, o quitar una de las dos producciones si el lenguaje lo permite.</p>
</details>

<details>
<summary>Solución - Ejercicio 3.3</summary>
<p><strong>Recursiva por izquierda</strong> (L → L , id | id): I0 = {L' → ·L, L → ·L,id, L → ·id}, I1 = {L' → L·, L → L·,id}, I2 = {L → id·}, I3 = {L → L,·id}, I4 = {L → L,id·}. Es LR(0) (I1 tiene el ítem de aceptación, que no choca porque Acepta va solo en $).
Traza: se <strong>reduce apenas se completa cada elemento</strong>: la pila nunca pasa de 3 símbolos (L , id).</p>
<p><strong>Recursiva por derecha</strong> (L → id , L | id): I2 = {L → id·,L, L → id·} tiene <strong>S/R en &quot;,&quot;</strong> en LR(0). Con SLR: SIGUIENTE(L) = {$}, así que R va solo en $: <strong>es SLR</strong>.
Traza: se <strong>apilan todos</strong> los &quot;id ,&quot; y recién al final se reduce en cascada. La pila crece con la longitud de la lista.</p>
<p><strong>Moraleja:</strong> para los analizadores LR conviene la recursividad <strong>por izquierda</strong>: usa menos pila y suele evitar conflictos. Es lo contrario de lo que necesita el análisis descendente LL (📘 Jurado §5.4.1).</p>
</details>

## Tipo examen ([04-tipo-examen.md](./04-tipo-examen.md))

<details>
<summary>Solución - Ejercicio 4.1</summary>
<p><strong>a)</strong> Gramática aumentada: (0) S' → S · (1) S → A B t · (2) A → A a · (3) A → t · (4) B → b B · (5) B → b.</p>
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
<td>S' → . S · S → . A B t · A → . A a · A → . t</td>
<td>S → I1, A → I2, t → I3</td>
</tr>
<tr>
<td>I1</td>
<td>S' → S .</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>S → A . B t · A → A . a · B → . b B · B → . b</td>
<td>B → I4, a → I5, b → I6</td>
</tr>
<tr>
<td>I3</td>
<td>A → t .</td>
<td>—</td>
</tr>
<tr>
<td>I4</td>
<td>S → A B . t</td>
<td>t → I7</td>
</tr>
<tr>
<td>I5</td>
<td>A → A a .</td>
<td>—</td>
</tr>
<tr>
<td>I6</td>
<td>B → b . B · B → b . · B → . b B · B → . b</td>
<td>B → I8, b → I6</td>
</tr>
<tr>
<td>I7</td>
<td>S → A B t .</td>
<td>—</td>
</tr>
<tr>
<td>I8</td>
<td>B → b B .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-04-l18.svg" alt="AFD de ítems"></p>
<p>Tabla LR(0):</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>t</th>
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
<td></td>
<td></td>
<td></td>
<td>1</td>
<td>2</td>
<td></td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td></td>
<td>S5</td>
<td>S6</td>
<td></td>
<td></td>
<td></td>
<td>4</td>
</tr>
<tr>
<td>3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>5</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td>R5</td>
<td>R5</td>
<td><strong>R5/S6</strong></td>
<td>R5</td>
<td></td>
<td></td>
<td>8</td>
</tr>
<tr>
<td>7</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>8</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>b)</strong> <strong>No es LR(0):</strong> I6 = {B → b·B, <strong>B → b·</strong>, B → ·bB, B → ·b} tiene un ítem completo (R5) y un shift por b, así que hay <strong>conflicto S/R en [6, b]</strong>.</p>
<p><strong>Es SLR.</strong> PRIMERO(A) = {t}, PRIMERO(B) = {b}. SIGUIENTE(S) = {$}, <strong>SIGUIENTE(A) = {a, b}</strong> (por A → A·a y S → A·Bt), <strong>SIGUIENTE(B) = {t}</strong> (por S → AB·t, y B → bB lo hereda de sí mismo). R5 va solo en t y el conflicto desaparece:</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>t</th>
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
<td></td>
<td></td>
<td></td>
<td>1</td>
<td>2</td>
<td></td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td></td>
<td>S5</td>
<td>S6</td>
<td></td>
<td></td>
<td></td>
<td>4</td>
</tr>
<tr>
<td>3</td>
<td></td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>5</td>
<td></td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td>R5</td>
<td></td>
<td>S6</td>
<td></td>
<td></td>
<td></td>
<td>8</td>
</tr>
<tr>
<td>7</td>
<td></td>
<td></td>
<td></td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>8</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>Traza de taaatbbt (SLR):</strong></p>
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
<td>t a a a t b b t $</td>
<td>S3</td>
</tr>
<tr>
<td><code>03</code><br><code>&nbsp;t</code></td>
<td>a a a t b b t $</td>
<td>R3: A → t; Ir_A[0, A] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;A</code></td>
<td>a a a t b b t $</td>
<td>S5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;Aa</code></td>
<td>a a t b b t $</td>
<td>R2: A → A a; Ir_A[0, A] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;A</code></td>
<td>a a t b b t $</td>
<td>S5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;Aa</code></td>
<td>a t b b t $</td>
<td>R2: A → A a; Ir_A[0, A] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;A</code></td>
<td>a t b b t $</td>
<td>S5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;Aa</code></td>
<td>t b b t $</td>
<td><strong>ERROR</strong></td>
</tr>
</tbody>
</table>
<p><strong>La cadena es rechazada</strong>, y es correcto: L(G) = t a* b⁺ t, y en taaa<strong>t</strong>bbt aparece una t donde hacía falta una b. El analizador detecta el error en el estado 5 al leer la segunda t.
Para comparar, la traza de taaabbt (que sí pertenece a L) termina en <strong>Acepta</strong>:</p>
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
<td>t a a a b b t $</td>
<td>S3</td>
</tr>
<tr>
<td><code>03</code><br><code>&nbsp;t</code></td>
<td>a a a b b t $</td>
<td>R3: A → t; Ir_A[0, A] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;A</code></td>
<td>a a a b b t $</td>
<td>S5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;Aa</code></td>
<td>a a b b t $</td>
<td>R2: A → A a; Ir_A[0, A] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;A</code></td>
<td>a a b b t $</td>
<td>S5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;Aa</code></td>
<td>a b b t $</td>
<td>R2: A → A a; Ir_A[0, A] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;A</code></td>
<td>a b b t $</td>
<td>S5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;Aa</code></td>
<td>b b t $</td>
<td>R2: A → A a; Ir_A[0, A] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;A</code></td>
<td>b b t $</td>
<td>S6</td>
</tr>
<tr>
<td><code>026</code><br><code>&nbsp;Ab</code></td>
<td>b t $</td>
<td>S6</td>
</tr>
<tr>
<td><code>0266</code><br><code>&nbsp;Abb</code></td>
<td>t $</td>
<td>R5: B → b; Ir_A[6, B] = 8</td>
</tr>
<tr>
<td><code>0268</code><br><code>&nbsp;AbB</code></td>
<td>t $</td>
<td>R4: B → b B; Ir_A[2, B] = 4</td>
</tr>
<tr>
<td><code>024</code><br><code>&nbsp;AB</code></td>
<td>t $</td>
<td>S7</td>
</tr>
<tr>
<td><code>0247</code><br><code>&nbsp;ABt</code></td>
<td>$</td>
<td>R1: S → A B t; Ir_A[0, S] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;S</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Solución - Ejercicio 4.2</summary>
<p><strong>a)</strong> (0) E' → E · (1) E → T + E · (2) E → T · (3) T → dig.</p>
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
<td>E' → . E · E → . T + E · E → . T · T → . dig</td>
<td>E → I1, T → I2, dig → I3</td>
</tr>
<tr>
<td>I1</td>
<td>E' → E .</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>E → T . + E · E → T .</td>
<td>+ → I4</td>
</tr>
<tr>
<td>I3</td>
<td>T → dig .</td>
<td>—</td>
</tr>
<tr>
<td>I4</td>
<td>E → T + . E · E → . T + E · E → . T · T → . dig</td>
<td>E → I5, T → I2, dig → I3</td>
</tr>
<tr>
<td>I5</td>
<td>E → T + E .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-04-l443.svg" alt="AFD de ítems"></p>
<p>Tabla LR(0):</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>+</th>
<th>dig</th>
<th>$</th>
<th>E</th>
<th>T</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td></td>
<td>S3</td>
<td></td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td><strong>S4/R2</strong></td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
</tr>
<tr>
<td>3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td>S3</td>
<td></td>
<td>5</td>
<td>2</td>
</tr>
<tr>
<td>5</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>b)</strong> <strong>No es LR(0):</strong> I2 = {E → T·+E, E → T·} tiene un <strong>conflicto S/R en [2, +]</strong>.
<strong>Es SLR:</strong> SIGUIENTE(E) = {$} (E solo aparece al final), así que R2 va solo en $:</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>+</th>
<th>dig</th>
<th>$</th>
<th>E</th>
<th>T</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td></td>
<td>S3</td>
<td></td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td>S4</td>
<td></td>
<td>R2</td>
<td></td>
<td></td>
</tr>
<tr>
<td>3</td>
<td>R3</td>
<td></td>
<td>R3</td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td>S3</td>
<td></td>
<td>5</td>
<td>2</td>
</tr>
<tr>
<td>5</td>
<td></td>
<td></td>
<td>R1</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>Traza de 8+4+6 con SLR</strong> (cada dígito es el token dig):</p>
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
<td>dig + dig + dig $</td>
<td>S3</td>
</tr>
<tr>
<td><code>0&nbsp;3</code><br><code>&nbsp;&nbsp;dig</code></td>
<td>+ dig + dig $</td>
<td>R3: T → dig; Ir_A[0, T] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;T</code></td>
<td>+ dig + dig $</td>
<td>S4</td>
</tr>
<tr>
<td><code>024</code><br><code>&nbsp;T+</code></td>
<td>dig + dig $</td>
<td>S3</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;4&nbsp;3</code><br><code>&nbsp;&nbsp;T&nbsp;+&nbsp;dig</code></td>
<td>+ dig $</td>
<td>R3: T → dig; Ir_A[4, T] = 2</td>
</tr>
<tr>
<td><code>0242</code><br><code>&nbsp;T+T</code></td>
<td>+ dig $</td>
<td>S4</td>
</tr>
<tr>
<td><code>02424</code><br><code>&nbsp;T+T+</code></td>
<td>dig $</td>
<td>S3</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;4&nbsp;2&nbsp;4&nbsp;3</code><br><code>&nbsp;&nbsp;T&nbsp;+&nbsp;T&nbsp;+&nbsp;dig</code></td>
<td>$</td>
<td>R3: T → dig; Ir_A[4, T] = 2</td>
</tr>
<tr>
<td><code>024242</code><br><code>&nbsp;T+T+T</code></td>
<td>$</td>
<td>R2: E → T; Ir_A[4, E] = 5</td>
</tr>
<tr>
<td><code>024245</code><br><code>&nbsp;T+T+E</code></td>
<td>$</td>
<td>R1: E → T + E; Ir_A[4, E] = 5</td>
</tr>
<tr>
<td><code>0245</code><br><code>&nbsp;T+E</code></td>
<td>$</td>
<td>R1: E → T + E; Ir_A[0, E] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;E</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p>La recursividad <strong>por derecha</strong> (E → T + E) hace que se apilen todos los T y se reduzca al final, en cascada.</p>
</details>

<details>
<summary>Solución - Ejercicio 4.3</summary>
<p>a) <strong>V.</strong> Es un AFD, así que reconoce un lenguaje regular (el de los prefijos viables), y todo lenguaje regular tiene ER.
b) <strong>V.</strong> SLR ⊂ LALR ⊂ LR(1): si la tabla SLR no tiene conflictos, la LR(1) tampoco, porque sus lookaheads son subconjuntos de SIGUIENTE.
c) <strong>V.</strong> Es la definición: lo que hay en la pila de un analizador shift-reduce es un prefijo de una forma sentencial derecha que no se extiende más allá del pivote. Si deja de serlo, la entrada es inválida.
d) <strong>F.</strong> E → T + E | T, T → dig tiene S/R en LR(0) y es SLR (y por lo tanto LR(1)).
e) <strong>F.</strong> No es una etapa sino una <strong>función</strong> que acceden todas las etapas (la crea el léxico y la completan el sintáctico y el semántico).
f) <strong>F.</strong> Va en las columnas de <strong>SIGUIENTE(A)</strong>, el VN de la <strong>izquierda</strong>.</p>
</details>

## Guía de TP ([05-guia-tp.md](./05-guia-tp.md))

<details>
<summary>Solución - Ejercicio 1</summary>
<p>Se aplica <strong>shift-reduce</strong> reduciendo siempre el <strong>pivote</strong> (rm al revés). Las decisiones las toma la tabla SLR de la gramática (sin conflictos). Acá se muestran las formas sentenciales derechas.</p>
<p><strong>w1 = (a,(a,a))</strong></p>
<table>
<thead>
<tr>
<th>Forma sentencial derecha</th>
<th>Pivote</th>
<th>Reducción</th>
</tr>
</thead>
<tbody>
<tr>
<td>(a,(a,a))</td>
<td>a</td>
<td>S → a</td>
</tr>
<tr>
<td>(S,(a,a))</td>
<td>S</td>
<td>T → S</td>
</tr>
<tr>
<td>(T,(a,a))</td>
<td>a</td>
<td>S → a</td>
</tr>
<tr>
<td>(T,(S,a))</td>
<td>S</td>
<td>T → S</td>
</tr>
<tr>
<td>(T,(T,a))</td>
<td>a</td>
<td>S → a</td>
</tr>
<tr>
<td>(T,(T,S))</td>
<td>T,S</td>
<td>T → T , S</td>
</tr>
<tr>
<td>(T,(T))</td>
<td>(T)</td>
<td>S → ( T )</td>
</tr>
<tr>
<td>(T,S)</td>
<td>T,S</td>
<td>T → T , S</td>
</tr>
<tr>
<td>(T)</td>
<td>(T)</td>
<td>S → ( T )</td>
</tr>
<tr>
<td>S</td>
<td></td>
<td><strong>acepta</strong></td>
</tr>
</tbody>
</table>
<p><strong>w2 = ((a,a),a)</strong></p>
<table>
<thead>
<tr>
<th>Forma sentencial derecha</th>
<th>Pivote</th>
<th>Reducción</th>
</tr>
</thead>
<tbody>
<tr>
<td>((a,a),a)</td>
<td>a</td>
<td>S → a</td>
</tr>
<tr>
<td>((S,a),a)</td>
<td>S</td>
<td>T → S</td>
</tr>
<tr>
<td>((T,a),a)</td>
<td>a</td>
<td>S → a</td>
</tr>
<tr>
<td>((T,S),a)</td>
<td>T,S</td>
<td>T → T , S</td>
</tr>
<tr>
<td>((T),a)</td>
<td>(T)</td>
<td>S → ( T )</td>
</tr>
<tr>
<td>(S,a)</td>
<td>S</td>
<td>T → S</td>
</tr>
<tr>
<td>(T,a)</td>
<td>a</td>
<td>S → a</td>
</tr>
<tr>
<td>(T,S)</td>
<td>T,S</td>
<td>T → T , S</td>
</tr>
<tr>
<td>(T)</td>
<td>(T)</td>
<td>S → ( T )</td>
</tr>
<tr>
<td>S</td>
<td></td>
<td><strong>acepta</strong></td>
</tr>
</tbody>
</table>
<p><strong>w3 = (a,a),(a)</strong></p>
<table>
<thead>
<tr>
<th>Forma sentencial derecha</th>
<th>Pivote</th>
<th>Reducción</th>
</tr>
</thead>
<tbody>
<tr>
<td>(a,a),(a)</td>
<td>a</td>
<td>S → a</td>
</tr>
<tr>
<td>(S,a),(a)</td>
<td>S</td>
<td>T → S</td>
</tr>
<tr>
<td>(T,a),(a)</td>
<td>a</td>
<td>S → a</td>
</tr>
<tr>
<td>(T,S),(a)</td>
<td>T,S</td>
<td>T → T , S</td>
</tr>
<tr>
<td>(T),(a)</td>
<td>(T)</td>
<td>S → ( T )</td>
</tr>
<tr>
<td>S,(a)</td>
<td>—</td>
<td><strong>error</strong>: no hay acción</td>
</tr>
</tbody>
</table>
<p><strong>w3 no pertenece a L(G).</strong> Después de reducir (a,a) a S, queda &quot;S,(a)&quot;: hay una coma <strong>fuera</strong> de los paréntesis, y la única producción con coma es T → T, S, que solo aparece <strong>dentro</strong> de ( ). (a,a),(a) se puede derivar desde <strong>T</strong>, pero no desde S.</p>
</details>

<details>
<summary>Solución - Ejercicio 2</summary>
<p>Producciones: (0) S' → S · (1) S → a A c B e · (2) A → A b · (3) A → b · (4) B → B d · (5) B → d.</p>
<p><strong>w1 = abbbbcdde</strong></p>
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
<td>a b b b b c d d e $</td>
<td>S2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;a</code></td>
<td>b b b b c d d e $</td>
<td>S4</td>
</tr>
<tr>
<td><code>024</code><br><code>&nbsp;ab</code></td>
<td>b b b c d d e $</td>
<td>R3: A → b; Ir_A[2, A] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aA</code></td>
<td>b b b c d d e $</td>
<td>S6</td>
</tr>
<tr>
<td><code>0236</code><br><code>&nbsp;aAb</code></td>
<td>b b c d d e $</td>
<td>R2: A → A b; Ir_A[2, A] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aA</code></td>
<td>b b c d d e $</td>
<td>S6</td>
</tr>
<tr>
<td><code>0236</code><br><code>&nbsp;aAb</code></td>
<td>b c d d e $</td>
<td>R2: A → A b; Ir_A[2, A] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aA</code></td>
<td>b c d d e $</td>
<td>S6</td>
</tr>
<tr>
<td><code>0236</code><br><code>&nbsp;aAb</code></td>
<td>c d d e $</td>
<td>R2: A → A b; Ir_A[2, A] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aA</code></td>
<td>c d d e $</td>
<td>S5</td>
</tr>
<tr>
<td><code>0235</code><br><code>&nbsp;aAc</code></td>
<td>d d e $</td>
<td>S8</td>
</tr>
<tr>
<td><code>02358</code><br><code>&nbsp;aAcd</code></td>
<td>d e $</td>
<td>R5: B → d; Ir_A[5, B] = 7</td>
</tr>
<tr>
<td><code>02357</code><br><code>&nbsp;aAcB</code></td>
<td>d e $</td>
<td>S10</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;3&nbsp;5&nbsp;7&nbsp;10</code><br><code>&nbsp;&nbsp;a&nbsp;A&nbsp;c&nbsp;B&nbsp;d</code></td>
<td>e $</td>
<td>R4: B → B d; Ir_A[5, B] = 7</td>
</tr>
<tr>
<td><code>02357</code><br><code>&nbsp;aAcB</code></td>
<td>e $</td>
<td>S9</td>
</tr>
<tr>
<td><code>023579</code><br><code>&nbsp;aAcBe</code></td>
<td>$</td>
<td>R1: S → a A c B e; Ir_A[0, S] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;S</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p><strong>w2 = abbce</strong></p>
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
<td>a b b c e $</td>
<td>S2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;a</code></td>
<td>b b c e $</td>
<td>S4</td>
</tr>
<tr>
<td><code>024</code><br><code>&nbsp;ab</code></td>
<td>b c e $</td>
<td>R3: A → b; Ir_A[2, A] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aA</code></td>
<td>b c e $</td>
<td>S6</td>
</tr>
<tr>
<td><code>0236</code><br><code>&nbsp;aAb</code></td>
<td>c e $</td>
<td>R2: A → A b; Ir_A[2, A] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aA</code></td>
<td>c e $</td>
<td>S5</td>
</tr>
<tr>
<td><code>0235</code><br><code>&nbsp;aAc</code></td>
<td>e $</td>
<td><strong>ERROR</strong></td>
</tr>
</tbody>
</table>
<p><strong>w2 se rechaza</strong>: después de c hace falta al menos una d (B → d). La tabla usada es la SLR de la gramática:</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>a</th>
<th>c</th>
<th>e</th>
<th>b</th>
<th>d</th>
<th>$</th>
<th>S</th>
<th>A</th>
<th>B</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td>S2</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>1</td>
<td></td>
<td></td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td></td>
<td></td>
<td></td>
<td>S4</td>
<td></td>
<td></td>
<td></td>
<td>3</td>
<td></td>
</tr>
<tr>
<td>3</td>
<td></td>
<td>S5</td>
<td></td>
<td>S6</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td>R3</td>
<td></td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>5</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S8</td>
<td></td>
<td></td>
<td></td>
<td>7</td>
</tr>
<tr>
<td>6</td>
<td></td>
<td>R2</td>
<td></td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>7</td>
<td></td>
<td></td>
<td>S9</td>
<td></td>
<td>S10</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>8</td>
<td></td>
<td></td>
<td>R5</td>
<td></td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>9</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>10</td>
<td></td>
<td></td>
<td>R4</td>
<td></td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Solución - Ejercicio 3</summary>
<p>Producciones: (0) S' → S · (1) S → B A end · (2) A → Begin C · (3) C → Codigo · (4) B → Tipo · (5) B → Id B.</p>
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
<td>Id Tipo Begin Codigo end $</td>
<td>S4</td>
</tr>
<tr>
<td><code>0&nbsp;4</code><br><code>&nbsp;&nbsp;Id</code></td>
<td>Tipo Begin Codigo end $</td>
<td>S3</td>
</tr>
<tr>
<td><code>0&nbsp;4&nbsp;&nbsp;3</code><br><code>&nbsp;&nbsp;Id&nbsp;Tipo</code></td>
<td>Begin Codigo end $</td>
<td>R4: B → Tipo; Ir_A[4, B] = 7</td>
</tr>
<tr>
<td><code>0&nbsp;4&nbsp;&nbsp;7</code><br><code>&nbsp;&nbsp;Id&nbsp;B</code></td>
<td>Begin Codigo end $</td>
<td>R5: B → Id B; Ir_A[0, B] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;B</code></td>
<td>Begin Codigo end $</td>
<td>S6</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;6</code><br><code>&nbsp;&nbsp;B&nbsp;Begin</code></td>
<td>Codigo end $</td>
<td>S10</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10</code><br><code>&nbsp;&nbsp;B&nbsp;Begin&nbsp;Codigo</code></td>
<td>end $</td>
<td>R3: C → Codigo; Ir_A[6, C] = 9</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;9</code><br><code>&nbsp;&nbsp;B&nbsp;Begin&nbsp;C</code></td>
<td>end $</td>
<td>R2: A → Begin C; Ir_A[2, A] = 5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;BA</code></td>
<td>end $</td>
<td>S8</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;5&nbsp;8</code><br><code>&nbsp;&nbsp;B&nbsp;A&nbsp;end</code></td>
<td>$</td>
<td>R1: S → B A end; Ir_A[0, S] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;S</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p>La tabla de la consigna coincide <strong>exactamente</strong> con la tabla LR(0) generada en el Ej. 4. Observá que <strong>Id B</strong> se reduce después de reducir Tipo: B → Id B es recursiva por derecha, así que primero se apilan todos los Id.</p>
</details>

<details>
<summary>Solución - Ejercicio 4</summary>
<p>Gramática aumentada: (0) S' → S · (1) S → B A end · (2) A → Begin C · (3) C → Codigo · (4) B → Tipo · (5) B → Id B.</p>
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
<td>S' → . S · S → . B A end · B → . Tipo · B → . Id B</td>
<td>S → I1, B → I2, Tipo → I3, Id → I4</td>
</tr>
<tr>
<td>I1</td>
<td>S' → S .</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>S → B . A end · A → . Begin C</td>
<td>A → I5, Begin → I6</td>
</tr>
<tr>
<td>I3</td>
<td>B → Tipo .</td>
<td>—</td>
</tr>
<tr>
<td>I4</td>
<td>B → Id . B · B → . Tipo · B → . Id B</td>
<td>B → I7, Tipo → I3, Id → I4</td>
</tr>
<tr>
<td>I5</td>
<td>S → B A . end</td>
<td>end → I8</td>
</tr>
<tr>
<td>I6</td>
<td>A → Begin . C · C → . Codigo</td>
<td>C → I9, Codigo → I10</td>
</tr>
<tr>
<td>I7</td>
<td>B → Id B .</td>
<td>—</td>
</tr>
<tr>
<td>I8</td>
<td>S → B A end .</td>
<td>—</td>
</tr>
<tr>
<td>I9</td>
<td>A → Begin C .</td>
<td>—</td>
</tr>
<tr>
<td>I10</td>
<td>C → Codigo .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-05-l588.svg" alt="AFD de ítems"></p>
<p>La tabla que sale de este AFD (LR(0): reduce en toda la fila) es la del enunciado:</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>end</th>
<th>Begin</th>
<th>Codigo</th>
<th>Tipo</th>
<th>Id</th>
<th>$</th>
<th>S</th>
<th>A</th>
<th>C</th>
<th>B</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td></td>
<td></td>
<td></td>
<td>S3</td>
<td>S4</td>
<td></td>
<td>1</td>
<td></td>
<td></td>
<td>2</td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td></td>
<td>S6</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>5</td>
<td></td>
<td></td>
</tr>
<tr>
<td>3</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td></td>
<td></td>
<td>S3</td>
<td>S4</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>7</td>
</tr>
<tr>
<td>5</td>
<td>S8</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td></td>
<td></td>
<td>S10</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>9</td>
<td></td>
</tr>
<tr>
<td>7</td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>8</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>9</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>10</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>Es LR(0)</strong>: ningún estado mezcla un ítem completo con otro ítem.</p>
</details>

<details>
<summary>Solución - Ejercicio 5</summary>
<h3>a)</h3>
<p>Producciones: (0) A' → A · (1) A → a B · (2) B → b B · (3) B → c.</p>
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
<td>A' → . A · A → . a B</td>
<td>A → I1, a → I2</td>
</tr>
<tr>
<td>I1</td>
<td>A' → A .</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>A → a . B · B → . b B · B → . c</td>
<td>B → I3, b → I4, c → I5</td>
</tr>
<tr>
<td>I3</td>
<td>A → a B .</td>
<td>—</td>
</tr>
<tr>
<td>I4</td>
<td>B → b . B · B → . b B · B → . c</td>
<td>B → I6, b → I4, c → I5</td>
</tr>
<tr>
<td>I5</td>
<td>B → c .</td>
<td>—</td>
</tr>
<tr>
<td>I6</td>
<td>B → b B .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-05-l832.svg" alt="AFD de ítems"></p>
<p>Tabla LR(0) (no hay conflictos, así que <strong>es LR(0)</strong>):</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>a</th>
<th>b</th>
<th>c</th>
<th>$</th>
<th>A</th>
<th>B</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td>S2</td>
<td></td>
<td></td>
<td></td>
<td>1</td>
<td></td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td></td>
<td>S4</td>
<td>S5</td>
<td></td>
<td></td>
<td>3</td>
</tr>
<tr>
<td>3</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td>S4</td>
<td>S5</td>
<td></td>
<td></td>
<td>6</td>
</tr>
<tr>
<td>5</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>ac</strong></p>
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
<td>a c $</td>
<td>S2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;a</code></td>
<td>c $</td>
<td>S5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;ac</code></td>
<td>$</td>
<td>R3: B → c; Ir_A[2, B] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aB</code></td>
<td>$</td>
<td>R1: A → a B; Ir_A[0, A] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;A</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p><strong>abbcc</strong></p>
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
<td>a b b c c $</td>
<td>S2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;a</code></td>
<td>b b c c $</td>
<td>S4</td>
</tr>
<tr>
<td><code>024</code><br><code>&nbsp;ab</code></td>
<td>b c c $</td>
<td>S4</td>
</tr>
<tr>
<td><code>0244</code><br><code>&nbsp;abb</code></td>
<td>c c $</td>
<td>S5</td>
</tr>
<tr>
<td><code>02445</code><br><code>&nbsp;abbc</code></td>
<td>c $</td>
<td>R3: B → c; Ir_A[4, B] = 6</td>
</tr>
<tr>
<td><code>02446</code><br><code>&nbsp;abbB</code></td>
<td>c $</td>
<td>R2: B → b B; Ir_A[4, B] = 6</td>
</tr>
<tr>
<td><code>0246</code><br><code>&nbsp;abB</code></td>
<td>c $</td>
<td>R2: B → b B; Ir_A[2, B] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aB</code></td>
<td>c $</td>
<td>R1: A → a B; Ir_A[0, A] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;A</code></td>
<td>c $</td>
<td><strong>ERROR</strong></td>
</tr>
</tbody>
</table>
<p><strong>abbbc</strong></p>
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
<td>a b b b c $</td>
<td>S2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;a</code></td>
<td>b b b c $</td>
<td>S4</td>
</tr>
<tr>
<td><code>024</code><br><code>&nbsp;ab</code></td>
<td>b b c $</td>
<td>S4</td>
</tr>
<tr>
<td><code>0244</code><br><code>&nbsp;abb</code></td>
<td>b c $</td>
<td>S4</td>
</tr>
<tr>
<td><code>02444</code><br><code>&nbsp;abbb</code></td>
<td>c $</td>
<td>S5</td>
</tr>
<tr>
<td><code>024445</code><br><code>&nbsp;abbbc</code></td>
<td>$</td>
<td>R3: B → c; Ir_A[4, B] = 6</td>
</tr>
<tr>
<td><code>024446</code><br><code>&nbsp;abbbB</code></td>
<td>$</td>
<td>R2: B → b B; Ir_A[4, B] = 6</td>
</tr>
<tr>
<td><code>02446</code><br><code>&nbsp;abbB</code></td>
<td>$</td>
<td>R2: B → b B; Ir_A[4, B] = 6</td>
</tr>
<tr>
<td><code>0246</code><br><code>&nbsp;abB</code></td>
<td>$</td>
<td>R2: B → b B; Ir_A[2, B] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aB</code></td>
<td>$</td>
<td>R1: A → a B; Ir_A[0, A] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;A</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<h3>b)</h3>
<p>Producciones: (0) S' → S · (1) S → C C · (2) C → c C · (3) C → d.</p>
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
<td>S' → . S · S → . C C · C → . c C · C → . d</td>
<td>S → I1, C → I2, c → I3, d → I4</td>
</tr>
<tr>
<td>I1</td>
<td>S' → S .</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>S → C . C · C → . c C · C → . d</td>
<td>C → I5, c → I3, d → I4</td>
</tr>
<tr>
<td>I3</td>
<td>C → c . C · C → . c C · C → . d</td>
<td>C → I6, c → I3, d → I4</td>
</tr>
<tr>
<td>I4</td>
<td>C → d .</td>
<td>—</td>
</tr>
<tr>
<td>I5</td>
<td>S → C C .</td>
<td>—</td>
</tr>
<tr>
<td>I6</td>
<td>C → c C .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-05-l1120.svg" alt="AFD de ítems"></p>
<p>Tabla LR(0) (no hay conflictos, así que <strong>es LR(0)</strong>):</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>c</th>
<th>d</th>
<th>$</th>
<th>S</th>
<th>C</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td>S3</td>
<td>S4</td>
<td></td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td>S3</td>
<td>S4</td>
<td></td>
<td></td>
<td>5</td>
</tr>
<tr>
<td>3</td>
<td>S3</td>
<td>S4</td>
<td></td>
<td></td>
<td>6</td>
</tr>
<tr>
<td>4</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
</tr>
<tr>
<td>5</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>dd</strong></p>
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
<td>d d $</td>
<td>S4</td>
</tr>
<tr>
<td><code>04</code><br><code>&nbsp;d</code></td>
<td>d $</td>
<td>R3: C → d; Ir_A[0, C] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;C</code></td>
<td>d $</td>
<td>S4</td>
</tr>
<tr>
<td><code>024</code><br><code>&nbsp;Cd</code></td>
<td>$</td>
<td>R3: C → d; Ir_A[2, C] = 5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;CC</code></td>
<td>$</td>
<td>R1: S → C C; Ir_A[0, S] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;S</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p><strong>ccdcd</strong></p>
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
<td>c c d c d $</td>
<td>S3</td>
</tr>
<tr>
<td><code>03</code><br><code>&nbsp;c</code></td>
<td>c d c d $</td>
<td>S3</td>
</tr>
<tr>
<td><code>033</code><br><code>&nbsp;cc</code></td>
<td>d c d $</td>
<td>S4</td>
</tr>
<tr>
<td><code>0334</code><br><code>&nbsp;ccd</code></td>
<td>c d $</td>
<td>R3: C → d; Ir_A[3, C] = 6</td>
</tr>
<tr>
<td><code>0336</code><br><code>&nbsp;ccC</code></td>
<td>c d $</td>
<td>R2: C → c C; Ir_A[3, C] = 6</td>
</tr>
<tr>
<td><code>036</code><br><code>&nbsp;cC</code></td>
<td>c d $</td>
<td>R2: C → c C; Ir_A[0, C] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;C</code></td>
<td>c d $</td>
<td>S3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;Cc</code></td>
<td>d $</td>
<td>S4</td>
</tr>
<tr>
<td><code>0234</code><br><code>&nbsp;Ccd</code></td>
<td>$</td>
<td>R3: C → d; Ir_A[3, C] = 6</td>
</tr>
<tr>
<td><code>0236</code><br><code>&nbsp;CcC</code></td>
<td>$</td>
<td>R2: C → c C; Ir_A[2, C] = 5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;CC</code></td>
<td>$</td>
<td>R1: S → C C; Ir_A[0, S] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;S</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p><strong>cdcc</strong></p>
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
<td>c d c c $</td>
<td>S3</td>
</tr>
<tr>
<td><code>03</code><br><code>&nbsp;c</code></td>
<td>d c c $</td>
<td>S4</td>
</tr>
<tr>
<td><code>034</code><br><code>&nbsp;cd</code></td>
<td>c c $</td>
<td>R3: C → d; Ir_A[3, C] = 6</td>
</tr>
<tr>
<td><code>036</code><br><code>&nbsp;cC</code></td>
<td>c c $</td>
<td>R2: C → c C; Ir_A[0, C] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;C</code></td>
<td>c c $</td>
<td>S3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;Cc</code></td>
<td>c $</td>
<td>S3</td>
</tr>
<tr>
<td><code>0233</code><br><code>&nbsp;Ccc</code></td>
<td>$</td>
<td><strong>ERROR</strong></td>
</tr>
</tbody>
</table>
<p><strong>Observación (5a, abbcc):</strong> la cadena se rechaza recién con <strong>0 A 1</strong> y una c en la entrada, después de tres reducciones. LR(0) reduce sin mirar el próximo token y detecta el error <strong>tarde</strong>. Con SLR (R solo en SIGUIENTE = {$}) el error aparece apenas se lee la segunda c en el estado 5.</p>
</details>

<details>
<summary>Solución - Ejercicio 6</summary>
<p><strong>a) No es LR(0)</strong> (ni SLR, ni LR(1)).</p>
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
<td>E' → . E · E → . E + E · E → . E * E · E → . ( E ) · E → . id</td>
<td>E → I1, ( → I2, id → I3</td>
</tr>
<tr>
<td>I1</td>
<td>E' → E . · E → E . + E · E → E . * E</td>
<td>+ → I4, * → I5</td>
</tr>
<tr>
<td>I2</td>
<td>E → ( . E ) · E → . E + E · E → . E * E · E → . ( E ) · E → . id</td>
<td>E → I6, ( → I2, id → I3</td>
</tr>
<tr>
<td>I3</td>
<td>E → id .</td>
<td>—</td>
</tr>
<tr>
<td>I4</td>
<td>E → E + . E · E → . E + E · E → . E * E · E → . ( E ) · E → . id</td>
<td>E → I7, ( → I2, id → I3</td>
</tr>
<tr>
<td>I5</td>
<td>E → E * . E · E → . E + E · E → . E * E · E → . ( E ) · E → . id</td>
<td>E → I8, ( → I2, id → I3</td>
</tr>
<tr>
<td>I6</td>
<td>E → ( E . ) · E → E . + E · E → E . * E</td>
<td>) → I9, + → I4, * → I5</td>
</tr>
<tr>
<td>I7</td>
<td>E → E + E . · E → E . + E · E → E . * E</td>
<td>+ → I4, * → I5</td>
</tr>
<tr>
<td>I8</td>
<td>E → E * E . · E → E . + E · E → E . * E</td>
<td>+ → I4, * → I5</td>
</tr>
<tr>
<td>I9</td>
<td>E → ( E ) .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-05-l1410.svg" alt="AFD de ítems"></p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>+</th>
<th>*</th>
<th>(</th>
<th>)</th>
<th>id</th>
<th>$</th>
<th>E</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td></td>
<td></td>
<td>S2</td>
<td></td>
<td>S3</td>
<td></td>
<td>1</td>
</tr>
<tr>
<td>1</td>
<td>S4</td>
<td>S5</td>
<td></td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
</tr>
<tr>
<td>2</td>
<td></td>
<td></td>
<td>S2</td>
<td></td>
<td>S3</td>
<td></td>
<td>6</td>
</tr>
<tr>
<td>3</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td></td>
<td>S2</td>
<td></td>
<td>S3</td>
<td></td>
<td>7</td>
</tr>
<tr>
<td>5</td>
<td></td>
<td></td>
<td>S2</td>
<td></td>
<td>S3</td>
<td></td>
<td>8</td>
</tr>
<tr>
<td>6</td>
<td>S4</td>
<td>S5</td>
<td></td>
<td>S9</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>7</td>
<td><strong>R1/S4</strong></td>
<td><strong>R1/S5</strong></td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td></td>
</tr>
<tr>
<td>8</td>
<td><strong>R2/S4</strong></td>
<td><strong>R2/S5</strong></td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td></td>
</tr>
<tr>
<td>9</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td></td>
</tr>
</tbody>
</table>
<p>I7 = {E → E + E·, E → E·+E, E → E·*E} tiene un ítem completo y shifts: conflictos S/R en + y * (igual I8). La causa de fondo es que la gramática es <strong>ambigua</strong> (id + id * id tiene dos árboles), y ninguna gramática ambigua es LR(k).</p>
<p><strong>b) No es LR(0), pero sí SLR.</strong></p>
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
<td>S' → . S · S → . A · S → . x B · A → . a A b · A → . B · B → . x</td>
<td>S → I1, A → I2, x → I3, a → I4, B → I5</td>
</tr>
<tr>
<td>I1</td>
<td>S' → S .</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>S → A .</td>
<td>—</td>
</tr>
<tr>
<td>I3</td>
<td>S → x . B · B → x . · B → . x</td>
<td>B → I6, x → I7</td>
</tr>
<tr>
<td>I4</td>
<td>A → a . A b · A → . a A b · A → . B · B → . x</td>
<td>A → I8, a → I4, B → I5, x → I7</td>
</tr>
<tr>
<td>I5</td>
<td>A → B .</td>
<td>—</td>
</tr>
<tr>
<td>I6</td>
<td>S → x B .</td>
<td>—</td>
</tr>
<tr>
<td>I7</td>
<td>B → x .</td>
<td>—</td>
</tr>
<tr>
<td>I8</td>
<td>A → a A . b</td>
<td>b → I9</td>
</tr>
<tr>
<td>I9</td>
<td>A → a A b .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-05-l1589.svg" alt="AFD de ítems"></p>
<p>LR(0):</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>x</th>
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
<td>S4</td>
<td></td>
<td></td>
<td>1</td>
<td>2</td>
<td>5</td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>3</td>
<td><strong>R5/S7</strong></td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td>6</td>
</tr>
<tr>
<td>4</td>
<td>S7</td>
<td>S4</td>
<td></td>
<td></td>
<td></td>
<td>8</td>
<td>5</td>
</tr>
<tr>
<td>5</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>7</td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>8</td>
<td></td>
<td></td>
<td>S9</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>9</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p>I3 = {S → x·B, B → x·, B → ·x}: R5 en toda la fila choca con S7 en x. SLR, con SIGUIENTE(B) = {$, b}, pone R5 solo en $ y b:</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>x</th>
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
<td>S4</td>
<td></td>
<td></td>
<td>1</td>
<td>2</td>
<td>5</td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td></td>
<td></td>
<td></td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>3</td>
<td>S7</td>
<td></td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td>6</td>
</tr>
<tr>
<td>4</td>
<td>S7</td>
<td>S4</td>
<td></td>
<td></td>
<td></td>
<td>8</td>
<td>5</td>
</tr>
<tr>
<td>5</td>
<td></td>
<td></td>
<td>R4</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td></td>
<td></td>
<td></td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>7</td>
<td></td>
<td></td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>8</td>
<td></td>
<td></td>
<td>S9</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>9</td>
<td></td>
<td></td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Solución - Ejercicio 7</summary>
<p>Producciones: (0) B' → B · (1) B → Begin D ; S end · (2) D → D ; d · (3) D → d · (4) S → S ; s · (5) S → s.</p>
<p><strong>a)</strong> Colección LR(1):</p>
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
<td>[B' → . B, $] · [B → . Begin D ; S end, $]</td>
<td>B → I1, Begin → I2</td>
</tr>
<tr>
<td>I1</td>
<td>[B' → B ., $]</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>[B → Begin . D ; S end, $] · [D → . D ; d, ;] · [D → . d, ;]</td>
<td>D → I3, d → I4</td>
</tr>
<tr>
<td>I3</td>
<td>[B → Begin D . ; S end, $] · [D → D . ; d, ;]</td>
<td>; → I5</td>
</tr>
<tr>
<td>I4</td>
<td>[D → d ., ;]</td>
<td>—</td>
</tr>
<tr>
<td>I5</td>
<td>[B → Begin D ; . S end, $] · [D → D ; . d, ;] · [S → . S ; s, ;/end] · [S → . s, ;/end]</td>
<td>S → I6, d → I7, s → I8</td>
</tr>
<tr>
<td>I6</td>
<td>[B → Begin D ; S . end, $] · [S → S . ; s, ;/end]</td>
<td>end → I9, ; → I10</td>
</tr>
<tr>
<td>I7</td>
<td>[D → D ; d ., ;]</td>
<td>—</td>
</tr>
<tr>
<td>I8</td>
<td>[S → s ., ;/end]</td>
<td>—</td>
</tr>
<tr>
<td>I9</td>
<td>[B → Begin D ; S end ., $]</td>
<td>—</td>
</tr>
<tr>
<td>I10</td>
<td>[S → S ; . s, ;/end]</td>
<td>s → I11</td>
</tr>
<tr>
<td>I11</td>
<td>[S → S ; s ., ;/end]</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-05-l1896.svg" alt="AFD de ítems"></p>
<p>Cómo salen los lookaheads de I2: [B → Begin·D ; S end, $] tiene el punto antes de D, seguido de &quot;; S end&quot;. Entonces las producciones de D se agregan con PRIMERO(; S end $) = {;}. Después, [D → ·D ; d, ;] vuelve a agregar las de D con PRIMERO(; d ;) = {;}.
En I5, las de S se agregan con PRIMERO(end) = {end} (desde B → Begin D ;·S end) y con PRIMERO(; s) = {;} (desde S → ·S ; s), así que el lookahead es <strong>; / end</strong>.</p>
<p>Tabla LR(1):</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>Begin</th>
<th>;</th>
<th>end</th>
<th>d</th>
<th>s</th>
<th>$</th>
<th>B</th>
<th>D</th>
<th>S</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td>S2</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>1</td>
<td></td>
<td></td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td></td>
<td></td>
<td></td>
<td>S4</td>
<td></td>
<td></td>
<td></td>
<td>3</td>
<td></td>
</tr>
<tr>
<td>3</td>
<td></td>
<td>S5</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>5</td>
<td></td>
<td></td>
<td></td>
<td>S7</td>
<td>S8</td>
<td></td>
<td></td>
<td></td>
<td>6</td>
</tr>
<tr>
<td>6</td>
<td></td>
<td>S10</td>
<td>S9</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>7</td>
<td></td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>8</td>
<td></td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>9</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>10</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S11</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>11</td>
<td></td>
<td>R4</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>b)</strong></p>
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
<td>Begin d ; d ; s ; s end $</td>
<td>S2</td>
</tr>
<tr>
<td><code>0&nbsp;2</code><br><code>&nbsp;&nbsp;Begin</code></td>
<td>d ; d ; s ; s end $</td>
<td>S4</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4</code><br><code>&nbsp;&nbsp;Begin&nbsp;d</code></td>
<td>; d ; s ; s end $</td>
<td>R3: D → d; Ir_A[2, D] = 3</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3</code><br><code>&nbsp;&nbsp;Begin&nbsp;D</code></td>
<td>; d ; s ; s end $</td>
<td>S5</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;</code></td>
<td>d ; s ; s end $</td>
<td>S7</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5&nbsp;7</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;&nbsp;d</code></td>
<td>; s ; s end $</td>
<td>R2: D → D ; d; Ir_A[2, D] = 3</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3</code><br><code>&nbsp;&nbsp;Begin&nbsp;D</code></td>
<td>; s ; s end $</td>
<td>S5</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;</code></td>
<td>s ; s end $</td>
<td>S8</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5&nbsp;8</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;&nbsp;s</code></td>
<td>; s end $</td>
<td>R5: S → s; Ir_A[5, S] = 6</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5&nbsp;6</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;&nbsp;S</code></td>
<td>; s end $</td>
<td>S10</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5&nbsp;6&nbsp;10</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;&nbsp;S&nbsp;;</code></td>
<td>s end $</td>
<td>S11</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5&nbsp;6&nbsp;10&nbsp;11</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;&nbsp;S&nbsp;;&nbsp;&nbsp;s</code></td>
<td>end $</td>
<td>R4: S → S ; s; Ir_A[5, S] = 6</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5&nbsp;6</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;&nbsp;S</code></td>
<td>end $</td>
<td>S9</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5&nbsp;6&nbsp;9</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;&nbsp;S&nbsp;end</code></td>
<td>$</td>
<td>R1: B → Begin D ; S end; Ir_A[0, B] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;B</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p>No hay conflictos. De hecho, esta gramática ya es LR(0): después de &quot;D ;&quot;, el próximo token (d o s) decide si se sigue la lista de D o empieza la de S.</p>
</details>

<details>
<summary>Solución - Ejercicio 8</summary>
<p>Producciones: (0) E' → E · (1) E → E v C · (2) E → C · (3) C → C ^ L · (4) C → L · (5) L → ¬ L · (6) L → true · (7) L → false · (8) L → ( E ).</p>
<p>SIGUIENTE(E) = {$, v, )} · SIGUIENTE(C) = {$, v, ), ^} · SIGUIENTE(L) = {$, v, ), ^}</p>
<p><strong>a)</strong></p>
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
<td>E' → . E · E → . E v C · E → . C · C → . C ^ L · C → . L · L → . ¬ L · L → . true · L → . false · L → . ( E )</td>
<td>E → I1, C → I2, L → I3, ¬ → I4, true → I5, false → I6, ( → I7</td>
</tr>
<tr>
<td>I1</td>
<td>E' → E . · E → E . v C</td>
<td>v → I8</td>
</tr>
<tr>
<td>I2</td>
<td>E → C . · C → C . ^ L</td>
<td>^ → I9</td>
</tr>
<tr>
<td>I3</td>
<td>C → L .</td>
<td>—</td>
</tr>
<tr>
<td>I4</td>
<td>L → ¬ . L · L → . ¬ L · L → . true · L → . false · L → . ( E )</td>
<td>L → I10, ¬ → I4, true → I5, false → I6, ( → I7</td>
</tr>
<tr>
<td>I5</td>
<td>L → true .</td>
<td>—</td>
</tr>
<tr>
<td>I6</td>
<td>L → false .</td>
<td>—</td>
</tr>
<tr>
<td>I7</td>
<td>L → ( . E ) · E → . E v C · E → . C · C → . C ^ L · C → . L · L → . ¬ L · L → . true · L → . false · L → . ( E )</td>
<td>E → I11, C → I2, L → I3, ¬ → I4, true → I5, false → I6, ( → I7</td>
</tr>
<tr>
<td>I8</td>
<td>E → E v . C · C → . C ^ L · C → . L · L → . ¬ L · L → . true · L → . false · L → . ( E )</td>
<td>C → I12, L → I3, ¬ → I4, true → I5, false → I6, ( → I7</td>
</tr>
<tr>
<td>I9</td>
<td>C → C ^ . L · L → . ¬ L · L → . true · L → . false · L → . ( E )</td>
<td>L → I13, ¬ → I4, true → I5, false → I6, ( → I7</td>
</tr>
<tr>
<td>I10</td>
<td>L → ¬ L .</td>
<td>—</td>
</tr>
<tr>
<td>I11</td>
<td>L → ( E . ) · E → E . v C</td>
<td>) → I14, v → I8</td>
</tr>
<tr>
<td>I12</td>
<td>E → E v C . · C → C . ^ L</td>
<td>^ → I9</td>
</tr>
<tr>
<td>I13</td>
<td>C → C ^ L .</td>
<td>—</td>
</tr>
<tr>
<td>I14</td>
<td>L → ( E ) .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-05-l2233.svg" alt="AFD de ítems"></p>
<p><strong>b)</strong> Tabla SLR (sin conflictos, <strong>es SLR</strong>). No es LR(0): I2 = {E → C·, C → C·^L} y I12 tienen S/R en ^.</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>v</th>
<th>^</th>
<th>¬</th>
<th>true</th>
<th>false</th>
<th>(</th>
<th>)</th>
<th>$</th>
<th>E</th>
<th>C</th>
<th>L</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td></td>
<td></td>
<td>S4</td>
<td>S5</td>
<td>S6</td>
<td>S7</td>
<td></td>
<td></td>
<td>1</td>
<td>2</td>
<td>3</td>
</tr>
<tr>
<td>1</td>
<td>S8</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td>R2</td>
<td>S9</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>3</td>
<td>R4</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R4</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td></td>
<td>S4</td>
<td>S5</td>
<td>S6</td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>10</td>
</tr>
<tr>
<td>5</td>
<td>R6</td>
<td>R6</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R6</td>
<td>R6</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td>R7</td>
<td>R7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R7</td>
<td>R7</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>7</td>
<td></td>
<td></td>
<td>S4</td>
<td>S5</td>
<td>S6</td>
<td>S7</td>
<td></td>
<td></td>
<td>11</td>
<td>2</td>
<td>3</td>
</tr>
<tr>
<td>8</td>
<td></td>
<td></td>
<td>S4</td>
<td>S5</td>
<td>S6</td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td>12</td>
<td>3</td>
</tr>
<tr>
<td>9</td>
<td></td>
<td></td>
<td>S4</td>
<td>S5</td>
<td>S6</td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>13</td>
</tr>
<tr>
<td>10</td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>11</td>
<td>S8</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S14</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>12</td>
<td>R1</td>
<td>S9</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R1</td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>13</td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>14</td>
<td>R8</td>
<td>R8</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R8</td>
<td>R8</td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p>Traza de ejemplo, ¬true v false ^ (true):</p>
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
<td>¬ true v false ^ ( true ) $</td>
<td>S4</td>
</tr>
<tr>
<td><code>04</code><br><code>&nbsp;¬</code></td>
<td>true v false ^ ( true ) $</td>
<td>S5</td>
</tr>
<tr>
<td><code>0&nbsp;4&nbsp;5</code><br><code>&nbsp;&nbsp;¬&nbsp;true</code></td>
<td>v false ^ ( true ) $</td>
<td>R6: L → true; Ir_A[4, L] = 10</td>
</tr>
<tr>
<td><code>0&nbsp;4&nbsp;10</code><br><code>&nbsp;&nbsp;¬&nbsp;L</code></td>
<td>v false ^ ( true ) $</td>
<td>R5: L → ¬ L; Ir_A[0, L] = 3</td>
</tr>
<tr>
<td><code>03</code><br><code>&nbsp;L</code></td>
<td>v false ^ ( true ) $</td>
<td>R4: C → L; Ir_A[0, C] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;C</code></td>
<td>v false ^ ( true ) $</td>
<td>R2: E → C; Ir_A[0, E] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;E</code></td>
<td>v false ^ ( true ) $</td>
<td>S8</td>
</tr>
<tr>
<td><code>018</code><br><code>&nbsp;Ev</code></td>
<td>false ^ ( true ) $</td>
<td>S6</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;6</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;false</code></td>
<td>^ ( true ) $</td>
<td>R7: L → false; Ir_A[8, L] = 3</td>
</tr>
<tr>
<td><code>0183</code><br><code>&nbsp;EvL</code></td>
<td>^ ( true ) $</td>
<td>R4: C → L; Ir_A[8, C] = 12</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C</code></td>
<td>^ ( true ) $</td>
<td>S9</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12&nbsp;9</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C&nbsp;&nbsp;^</code></td>
<td>( true ) $</td>
<td>S7</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12&nbsp;9&nbsp;7</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C&nbsp;&nbsp;^&nbsp;(</code></td>
<td>true ) $</td>
<td>S5</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12&nbsp;9&nbsp;7&nbsp;5</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C&nbsp;&nbsp;^&nbsp;(&nbsp;true</code></td>
<td>) $</td>
<td>R6: L → true; Ir_A[7, L] = 3</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12&nbsp;9&nbsp;7&nbsp;3</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C&nbsp;&nbsp;^&nbsp;(&nbsp;L</code></td>
<td>) $</td>
<td>R4: C → L; Ir_A[7, C] = 2</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12&nbsp;9&nbsp;7&nbsp;2</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C&nbsp;&nbsp;^&nbsp;(&nbsp;C</code></td>
<td>) $</td>
<td>R2: E → C; Ir_A[7, E] = 11</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12&nbsp;9&nbsp;7&nbsp;11</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C&nbsp;&nbsp;^&nbsp;(&nbsp;E</code></td>
<td>) $</td>
<td>S14</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12&nbsp;9&nbsp;7&nbsp;11&nbsp;14</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C&nbsp;&nbsp;^&nbsp;(&nbsp;E&nbsp;&nbsp;)</code></td>
<td>$</td>
<td>R8: L → ( E ); Ir_A[9, L] = 13</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12&nbsp;9&nbsp;13</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C&nbsp;&nbsp;^&nbsp;L</code></td>
<td>$</td>
<td>R3: C → C ^ L; Ir_A[8, C] = 12</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C</code></td>
<td>$</td>
<td>R1: E → E v C; Ir_A[0, E] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;E</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p>La gramática respeta la precedencia ¬ &gt; ^ &gt; v: false ^ (true) se reduce a C <strong>antes</strong> de combinarse con la v.</p>
</details>

<details>
<summary>Solución - Ejercicio 9</summary>
<p>Producciones: (0) Asig' → Asig · (1) Asig → id = Expr ; · (2) Expr → Base · (3) Expr → Expr ∪ Base · (4) Expr → Expr ∩ Base · (5) Base → { Elem } · (6) Base → ( Expr ) · (7) Elem → num · (8) Elem → Elem , num.</p>
<p>SIGUIENTE(Asig) = {$} · SIGUIENTE(Expr) = {;, ∪, ∩, )} · SIGUIENTE(Base) = {;, ∪, ∩, )} · SIGUIENTE(Elem) = {}, ,}</p>
<p><strong>a)</strong></p>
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
<td>Asig' → . Asig · Asig → . id = Expr ;</td>
<td>Asig → I1, id → I2</td>
</tr>
<tr>
<td>I1</td>
<td>Asig' → Asig .</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>Asig → id . = Expr ;</td>
<td>= → I3</td>
</tr>
<tr>
<td>I3</td>
<td>Asig → id = . Expr ; · Expr → . Base · Expr → . Expr ∪ Base · Expr → . Expr ∩ Base · Base → . { Elem } · Base → . ( Expr )</td>
<td>Expr → I4, Base → I5, { → I6, ( → I7</td>
</tr>
<tr>
<td>I4</td>
<td>Asig → id = Expr . ; · Expr → Expr . ∪ Base · Expr → Expr . ∩ Base</td>
<td>; → I8, ∪ → I9, ∩ → I10</td>
</tr>
<tr>
<td>I5</td>
<td>Expr → Base .</td>
<td>—</td>
</tr>
<tr>
<td>I6</td>
<td>Base → { . Elem } · Elem → . num · Elem → . Elem , num</td>
<td>Elem → I11, num → I12</td>
</tr>
<tr>
<td>I7</td>
<td>Base → ( . Expr ) · Expr → . Base · Expr → . Expr ∪ Base · Expr → . Expr ∩ Base · Base → . { Elem } · Base → . ( Expr )</td>
<td>Expr → I13, Base → I5, { → I6, ( → I7</td>
</tr>
<tr>
<td>I8</td>
<td>Asig → id = Expr ; .</td>
<td>—</td>
</tr>
<tr>
<td>I9</td>
<td>Expr → Expr ∪ . Base · Base → . { Elem } · Base → . ( Expr )</td>
<td>Base → I14, { → I6, ( → I7</td>
</tr>
<tr>
<td>I10</td>
<td>Expr → Expr ∩ . Base · Base → . { Elem } · Base → . ( Expr )</td>
<td>Base → I15, { → I6, ( → I7</td>
</tr>
<tr>
<td>I11</td>
<td>Base → { Elem . } · Elem → Elem . , num</td>
<td>} → I16, , → I17</td>
</tr>
<tr>
<td>I12</td>
<td>Elem → num .</td>
<td>—</td>
</tr>
<tr>
<td>I13</td>
<td>Base → ( Expr . ) · Expr → Expr . ∪ Base · Expr → Expr . ∩ Base</td>
<td>) → I18, ∪ → I9, ∩ → I10</td>
</tr>
<tr>
<td>I14</td>
<td>Expr → Expr ∪ Base .</td>
<td>—</td>
</tr>
<tr>
<td>I15</td>
<td>Expr → Expr ∩ Base .</td>
<td>—</td>
</tr>
<tr>
<td>I16</td>
<td>Base → { Elem } .</td>
<td>—</td>
</tr>
<tr>
<td>I17</td>
<td>Elem → Elem , . num</td>
<td>num → I19</td>
</tr>
<tr>
<td>I18</td>
<td>Base → ( Expr ) .</td>
<td>—</td>
</tr>
<tr>
<td>I19</td>
<td>Elem → Elem , num .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-05-l2682.svg" alt="AFD de ítems"></p>
<p><strong>b)</strong> Tabla SLR (sin conflictos):</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>id</th>
<th>=</th>
<th>;</th>
<th>∪</th>
<th>∩</th>
<th>{</th>
<th>}</th>
<th>(</th>
<th>)</th>
<th>num</th>
<th>,</th>
<th>$</th>
<th>Asig</th>
<th>Expr</th>
<th>Base</th>
<th>Elem</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td>S2</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td></td>
<td>S3</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>3</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S6</td>
<td></td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>4</td>
<td>5</td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td></td>
<td>S8</td>
<td>S9</td>
<td>S10</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>5</td>
<td></td>
<td></td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S12</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>11</td>
</tr>
<tr>
<td>7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S6</td>
<td></td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>13</td>
<td>5</td>
<td></td>
</tr>
<tr>
<td>8</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>9</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S6</td>
<td></td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>14</td>
<td></td>
</tr>
<tr>
<td>10</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S6</td>
<td></td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>15</td>
<td></td>
</tr>
<tr>
<td>11</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S16</td>
<td></td>
<td></td>
<td></td>
<td>S17</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>12</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R7</td>
<td></td>
<td></td>
<td></td>
<td>R7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>13</td>
<td></td>
<td></td>
<td></td>
<td>S9</td>
<td>S10</td>
<td></td>
<td></td>
<td></td>
<td>S18</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>14</td>
<td></td>
<td></td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>15</td>
<td></td>
<td></td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>16</td>
<td></td>
<td></td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>17</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S19</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>18</td>
<td></td>
<td></td>
<td>R6</td>
<td>R6</td>
<td>R6</td>
<td></td>
<td></td>
<td></td>
<td>R6</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>19</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R8</td>
<td></td>
<td></td>
<td></td>
<td>R8</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p>La cadena del ejemplo, A = {1,2} ∪ ({3,4,5} ∩ {3,5}); (con id, num como tokens), es <strong>aceptada</strong>: se verificó con la tabla.</p>
</details>

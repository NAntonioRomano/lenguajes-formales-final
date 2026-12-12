# Práctica 6 — Máquinas de Turing (resuelta)

> **Unidad:** U6 · **Fuente:** `docs/Unidad 6 - Maquina de Turing/Practica 6 Máquinas de Turing.pdf`
> **Aclaración de la guía:** si no se dice otra cosa, la máquina inicia en el extremo izquierdo y la sarta **no debe destruirse**.
> **Notación:** cada celda es "estado siguiente, símbolo escrito, movimiento" (R/L/H, donde H termina). □ = blanco. Celda vacía = no hay transición (si no se está en qf, la máquina rechaza).
> En las MT **reconocedoras**, la sarta se restaura **cuando se acepta** (como pide el 2P 2023). Si se rechaza, puede quedar con marcas.
> ✅ Todas las MT se verificaron por simulación sobre todas las cadenas cortas de su alfabeto (hasta 6–16 símbolos según el ejercicio).

---

## Ejercicio 1

> Construir MT que reconozcan los lenguajes del Ej. 11 de la Práctica 2.

<details>
<summary>Solución - Ejercicio 1</summary>
<p><strong>Regla general:</strong> un AFD M = &lt;Q, A, δ, q0, F&gt; se convierte en una MT que <strong>solo avanza</strong> sin modificar nada:</p>
<ul>
<li>δ_MT(q, a) = (δ(q, a), a, R) para cada transición del AFD (el sumidero se puede omitir: sin transición, la MT rechaza);</li>
<li>δ_MT(q, □) = (qf, □, H) para cada <strong>q ∈ F</strong>.</li>
</ul>
<p>La sarta no se modifica. Los AFD están en <a href="../../U2-regulares/03-ejercicios/05-guia-tp.md#ejercicio-11">U2, P2 Ej. 11</a>.</p>
<p><strong>a) Sin aaa</strong> sobre {a, b}:</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q1, a, R</td>
<td>q0, b, R</td>
<td>qf, □, H</td>
</tr>
<tr>
<td>q1</td>
<td>q2, a, R</td>
<td>q0, b, R</td>
<td>qf, □, H</td>
</tr>
<tr>
<td>q2</td>
<td></td>
<td>q0, b, R</td>
<td>qf, □, H</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l24.svg" alt="Grafo"></p>
<p>F = {qf} · 4 estados (con qf) · □ = blanco</p>
<p><strong>b) Múltiplos de 5 en unario:</strong></p>
<table>
<thead>
<tr>
<th>δ</th>
<th>1</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q1, 1, R</td>
<td>qf, □, H</td>
</tr>
<tr>
<td>q1</td>
<td>q2, 1, R</td>
<td></td>
</tr>
<tr>
<td>q2</td>
<td>q3, 1, R</td>
<td></td>
</tr>
<tr>
<td>q3</td>
<td>q4, 1, R</td>
<td></td>
</tr>
<tr>
<td>q4</td>
<td>q0, 1, R</td>
<td></td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l56.svg" alt="Grafo"></p>
<p>F = {qf} · 6 estados (con qf) · □ = blanco</p>
<p><strong>c) a f):</strong> misma regla sobre los AFD de U2 (P2 Ej. 11 c–f): cada fila del AFD es una fila de la MT con &quot;mismo símbolo, R&quot;, y se agrega la columna □ → (qf, □, H) en los estados finales.</p>
</details>

---

## Ejercicio 2

> MT que calcule la paridad de un binario: si la cantidad de 1 es par se agrega un 0 al final; si es impar, un 1.

<details>
<summary>Solución - Ejercicio 2</summary>
<p>📘 Es el Ejemplo 7.2 de Jurado. q0 = par, q1 = impar.</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>0</th>
<th>1</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q0, 0, R</td>
<td>q1, 1, R</td>
<td>qf, 0, L</td>
</tr>
<tr>
<td>q1</td>
<td>q1, 0, R</td>
<td>q0, 1, R</td>
<td>qf, 1, L</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l105.svg" alt="Grafo"></p>
<p>F = {qf} · 3 estados (con qf) · □ = blanco</p>
<pre><code>(λ, q0, 1101)
⊢ (1, q1, 101)
⊢ (11, q0, 01)
⊢ (110, q0, 1)
⊢ (1101, q1, □)
⊢ (110, qf, 11)
</code></pre>
<p>5 movimientos · estado final: qf (acepta)</p>
</details>

---

## Ejercicio 3

> MT que reconozcan: a) aⁿbⁿcⁿ, n ≥ 1 b) aⁿbᵐcᵏ con k = n + m c) w#wᴿ, w ∈ (a|b)\*

<details>
<summary>Solución - Ejercicio 3</summary>
<p><strong>a)</strong> Explicada en <a href="../01-resumen/01-maquinas-de-turing.md">U6.1</a>: verificar a⁺b⁺c⁺ (q0–q3), volver (q4), marcar a/b/c de a tres (q5–q8), verificar que no sobren b/c (q9) y restaurar (q10).</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
<th>c</th>
<th>A</th>
<th>B</th>
<th>C</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q1, a, R</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>q1</td>
<td>q1, a, R</td>
<td>q2, b, R</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>q2</td>
<td></td>
<td>q2, b, R</td>
<td>q3, c, R</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>q3</td>
<td></td>
<td></td>
<td>q3, c, R</td>
<td></td>
<td></td>
<td></td>
<td>q4, □, L</td>
</tr>
<tr>
<td>q4</td>
<td>q4, a, L</td>
<td>q4, b, L</td>
<td>q4, c, L</td>
<td></td>
<td></td>
<td></td>
<td>q5, □, R</td>
</tr>
<tr>
<td>q5</td>
<td>q6, A, R</td>
<td></td>
<td></td>
<td>q5, A, R</td>
<td>q9, B, R</td>
<td></td>
<td></td>
</tr>
<tr>
<td>q6</td>
<td>q6, a, R</td>
<td>q7, B, R</td>
<td></td>
<td></td>
<td>q6, B, R</td>
<td></td>
<td></td>
</tr>
<tr>
<td>q7</td>
<td></td>
<td>q7, b, R</td>
<td>q8, C, L</td>
<td></td>
<td></td>
<td>q7, C, R</td>
<td></td>
</tr>
<tr>
<td>q8</td>
<td>q8, a, L</td>
<td>q8, b, L</td>
<td>q8, c, L</td>
<td>q8, A, L</td>
<td>q8, B, L</td>
<td>q8, C, L</td>
<td>q5, □, R</td>
</tr>
<tr>
<td>q9</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>q9, B, R</td>
<td>q9, C, R</td>
<td>q10, □, L</td>
</tr>
<tr>
<td>q10</td>
<td></td>
<td></td>
<td></td>
<td>q10, a, L</td>
<td>q10, b, L</td>
<td>q10, c, L</td>
<td>qf, □, R</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l149.svg" alt="Grafo"></p>
<p>F = {qf} · 12 estados (con qf) · □ = blanco</p>
<p><strong>b)</strong> Igual estructura: (1) q0–q2 verifican <strong>a*b*c*</strong>; (2) q3 vuelve; (3) q4 toma la <strong>primera a o b sin marcar</strong> (a → A, b → B) y q5 busca una <strong>c</strong> para marcarla (c → C); (4) si q4 encuentra C o □, ya no quedan a/b: q7 verifica que <strong>no sobre ninguna c</strong>; (5) q8 restaura.</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
<th>c</th>
<th>A</th>
<th>B</th>
<th>C</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q0, a, R</td>
<td>q1, b, R</td>
<td>q2, c, R</td>
<td></td>
<td></td>
<td></td>
<td>q3, □, L</td>
</tr>
<tr>
<td>q1</td>
<td></td>
<td>q1, b, R</td>
<td>q2, c, R</td>
<td></td>
<td></td>
<td></td>
<td>q3, □, L</td>
</tr>
<tr>
<td>q2</td>
<td></td>
<td></td>
<td>q2, c, R</td>
<td></td>
<td></td>
<td></td>
<td>q3, □, L</td>
</tr>
<tr>
<td>q3</td>
<td>q3, a, L</td>
<td>q3, b, L</td>
<td>q3, c, L</td>
<td></td>
<td></td>
<td></td>
<td>q4, □, R</td>
</tr>
<tr>
<td>q4</td>
<td>q5, A, R</td>
<td>q5, B, R</td>
<td></td>
<td>q4, A, R</td>
<td>q4, B, R</td>
<td>q7, C, R</td>
<td>q8, □, L</td>
</tr>
<tr>
<td>q5</td>
<td>q5, a, R</td>
<td>q5, b, R</td>
<td>q6, C, L</td>
<td></td>
<td></td>
<td>q5, C, R</td>
<td></td>
</tr>
<tr>
<td>q6</td>
<td>q6, a, L</td>
<td>q6, b, L</td>
<td>q6, c, L</td>
<td>q6, A, L</td>
<td>q6, B, L</td>
<td>q6, C, L</td>
<td>q4, □, R</td>
</tr>
<tr>
<td>q7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>q7, C, R</td>
<td>q8, □, L</td>
</tr>
<tr>
<td>q8</td>
<td></td>
<td></td>
<td></td>
<td>q8, a, L</td>
<td>q8, b, L</td>
<td>q8, c, L</td>
<td>qf, □, R</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l277.svg" alt="Grafo"></p>
<p>F = {qf} · 10 estados (con qf) · □ = blanco</p>
<p>Ejemplo: abccc → se rechaza porque sobra una c (q7 lee c y se traba). λ se acepta (n = m = k = 0).</p>
<p><strong>c)</strong> Se comparan el <strong>primero sin marcar de la izquierda</strong> con el <strong>último sin marcar de la derecha</strong>:</p>
<ul>
<li>q0 toma a → A (q1 &quot;llevo a&quot;) o b → B (q2 &quot;llevo b&quot;);</li>
<li>q1/q2 van hasta el □ y q3/q4 retroceden salteando marcas hasta el último sin marcar, que tiene que ser <strong>igual</strong>;</li>
<li>q6 vuelve;</li>
<li>cuando q0 encuentra <strong>#</strong>, la mitad izquierda se terminó: q5 verifica que a la derecha no quede nada sin marcar y q7 restaura.</li>
</ul>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
<th>#</th>
<th>A</th>
<th>B</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q1, A, R</td>
<td>q2, B, R</td>
<td>q5, #, R</td>
<td>q0, A, R</td>
<td>q0, B, R</td>
<td></td>
</tr>
<tr>
<td>q1</td>
<td>q1, a, R</td>
<td>q1, b, R</td>
<td>q1, #, R</td>
<td>q1, A, R</td>
<td>q1, B, R</td>
<td>q3, □, L</td>
</tr>
<tr>
<td>q2</td>
<td>q2, a, R</td>
<td>q2, b, R</td>
<td>q2, #, R</td>
<td>q2, A, R</td>
<td>q2, B, R</td>
<td>q4, □, L</td>
</tr>
<tr>
<td>q3</td>
<td>q6, A, L</td>
<td></td>
<td></td>
<td>q3, A, L</td>
<td>q3, B, L</td>
<td></td>
</tr>
<tr>
<td>q4</td>
<td></td>
<td>q6, B, L</td>
<td></td>
<td>q4, A, L</td>
<td>q4, B, L</td>
<td></td>
</tr>
<tr>
<td>q5</td>
<td></td>
<td></td>
<td></td>
<td>q5, A, R</td>
<td>q5, B, R</td>
<td>q7, □, L</td>
</tr>
<tr>
<td>q6</td>
<td>q6, a, L</td>
<td>q6, b, L</td>
<td>q6, #, L</td>
<td>q6, A, L</td>
<td>q6, B, L</td>
<td>q0, □, R</td>
</tr>
<tr>
<td>q7</td>
<td></td>
<td></td>
<td>q7, #, L</td>
<td>q7, a, L</td>
<td>q7, b, L</td>
<td>qf, □, R</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l392.svg" alt="Grafo"></p>
<p>F = {qf} · 9 estados (con qf) · □ = blanco</p>
<p>Casos: ab#ba ✓; ab#ab ✗ (q4 espera b y lee a); a#ba ✗ (sobra la b); # ✓ (w = λ); aa ✗ (no hay #: se marcan las dos a y q0 llega al □ sin haber encontrado el #).</p>
</details>

---

## Ejercicio 4

> MT que haga una copia de una cadena de símbolos. Ej.: sobre {0, 1, 2}, para 210222 generar 210222\*210222.

<details>
<summary>Solución - Ejercicio 4</summary>
<ul>
<li>q0 va al final y escribe *; q1 vuelve.</li>
<li>q2 toma el primer símbolo sin marcar (0 → A, 1 → B, 2 → C) y pasa a <strong>q3/q4/q5, que &quot;llevan&quot; el símbolo</strong> hasta el □ final, donde lo escriben.</li>
<li>q6 vuelve hasta la <strong>última marca</strong> (A/B/C) y sigue a la derecha.</li>
<li>Cuando q2 lee *, q7 restaura A/B/C → 0/1/2.</li>
</ul>
<table>
<thead>
<tr>
<th>δ</th>
<th>0</th>
<th>1</th>
<th>2</th>
<th>A</th>
<th>B</th>
<th>C</th>
<th>*</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q0, 0, R</td>
<td>q0, 1, R</td>
<td>q0, 2, R</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>q1, *, L</td>
</tr>
<tr>
<td>q1</td>
<td>q1, 0, L</td>
<td>q1, 1, L</td>
<td>q1, 2, L</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>q2, □, R</td>
</tr>
<tr>
<td>q2</td>
<td>q3, A, R</td>
<td>q4, B, R</td>
<td>q5, C, R</td>
<td>q2, A, R</td>
<td>q2, B, R</td>
<td>q2, C, R</td>
<td>q7, *, L</td>
<td></td>
</tr>
<tr>
<td>q3</td>
<td>q3, 0, R</td>
<td>q3, 1, R</td>
<td>q3, 2, R</td>
<td></td>
<td></td>
<td></td>
<td>q3, *, R</td>
<td>q6, 0, L</td>
</tr>
<tr>
<td>q4</td>
<td>q4, 0, R</td>
<td>q4, 1, R</td>
<td>q4, 2, R</td>
<td></td>
<td></td>
<td></td>
<td>q4, *, R</td>
<td>q6, 1, L</td>
</tr>
<tr>
<td>q5</td>
<td>q5, 0, R</td>
<td>q5, 1, R</td>
<td>q5, 2, R</td>
<td></td>
<td></td>
<td></td>
<td>q5, *, R</td>
<td>q6, 2, L</td>
</tr>
<tr>
<td>q6</td>
<td>q6, 0, L</td>
<td>q6, 1, L</td>
<td>q6, 2, L</td>
<td>q2, A, R</td>
<td>q2, B, R</td>
<td>q2, C, R</td>
<td>q6, *, L</td>
<td></td>
</tr>
<tr>
<td>q7</td>
<td></td>
<td></td>
<td></td>
<td>q7, 0, L</td>
<td>q7, 1, L</td>
<td>q7, 2, L</td>
<td></td>
<td>qf, □, R</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l497.svg" alt="Grafo"></p>
<p>F = {qf} · 9 estados (con qf) · □ = blanco</p>
<p>Traza de 21 → 21*21:</p>
<pre><code>(λ, q0, 21)
⊢ (2, q0, 1)
⊢ (21, q0, □)
⊢ (2, q1, 1*)
⊢ (λ, q1, 21*)
⊢ (λ, q1, □21*)
⊢ (λ, q2, 21*)
⊢ (C, q5, 1*)
⊢ (C1, q5, *)
⊢ (C1*, q5, □)
⊢ (C1, q6, *2)
⊢ (C, q6, 1*2)
⊢ (λ, q6, C1*2)
⊢ (C, q2, 1*2)
⊢ (CB, q4, *2)
⊢ (CB*, q4, 2)
⊢ (CB*2, q4, □)
⊢ (CB*, q6, 21)
⊢ (CB, q6, *21)
⊢ (C, q6, B*21)
⊢ (CB, q2, *21)
⊢ (C, q7, B*21)
⊢ (λ, q7, C1*21)
⊢ (λ, q7, □21*21)
⊢ (λ, qf, 21*21)
</code></pre>
<p>24 movimientos · estado final: qf (acepta)</p>
</details>

---

## Ejercicio 5

> Dos palabras sobre {A, B, C} separadas por #: si son iguales agregar 1 al final; si no, la cadena queda intacta. Ej.: CBAC#CBAC → CBAC#CBAC1.

<details>
<summary>Solución - Ejercicio 5</summary>
<p>Se marca con <strong>minúsculas</strong> (A → a…):</p>
<ul>
<li>q0 toma la primera mayúscula de la izquierda; q1/q2/q3 la &quot;llevan&quot; hasta el #; q4/q5/q6 saltean las marcas de la derecha y esperan <strong>el mismo</strong> símbolo; q7 vuelve.</li>
<li><strong>q8:</strong> la izquierda se terminó; si a la derecha no queda nada sin marcar (□) → <strong>iguales</strong>: escribe 1.</li>
<li><strong>q9:</strong> distintas → va al final sin escribir nada.</li>
<li><strong>q10:</strong> restaura (minúsculas → mayúsculas) yendo a la izquierda y termina en qf <strong>en los dos casos</strong> (es una MT calculadora: siempre termina).</li>
</ul>
<table>
<thead>
<tr>
<th>δ</th>
<th>A</th>
<th>B</th>
<th>C</th>
<th>a</th>
<th>b</th>
<th>c</th>
<th>#</th>
<th>1</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q1, a, R</td>
<td>q2, b, R</td>
<td>q3, c, R</td>
<td>q0, a, R</td>
<td>q0, b, R</td>
<td>q0, c, R</td>
<td>q8, #, R</td>
<td></td>
<td></td>
</tr>
<tr>
<td>q1</td>
<td>q1, A, R</td>
<td>q1, B, R</td>
<td>q1, C, R</td>
<td></td>
<td></td>
<td></td>
<td>q4, #, R</td>
<td></td>
<td></td>
</tr>
<tr>
<td>q2</td>
<td>q2, A, R</td>
<td>q2, B, R</td>
<td>q2, C, R</td>
<td></td>
<td></td>
<td></td>
<td>q5, #, R</td>
<td></td>
<td></td>
</tr>
<tr>
<td>q3</td>
<td>q3, A, R</td>
<td>q3, B, R</td>
<td>q3, C, R</td>
<td></td>
<td></td>
<td></td>
<td>q6, #, R</td>
<td></td>
<td></td>
</tr>
<tr>
<td>q4</td>
<td>q7, a, L</td>
<td>q9, B, R</td>
<td>q9, C, R</td>
<td>q4, a, R</td>
<td>q4, b, R</td>
<td>q4, c, R</td>
<td></td>
<td></td>
<td>q10, □, L</td>
</tr>
<tr>
<td>q5</td>
<td>q9, A, R</td>
<td>q7, b, L</td>
<td>q9, C, R</td>
<td>q5, a, R</td>
<td>q5, b, R</td>
<td>q5, c, R</td>
<td></td>
<td></td>
<td>q10, □, L</td>
</tr>
<tr>
<td>q6</td>
<td>q9, A, R</td>
<td>q9, B, R</td>
<td>q7, c, L</td>
<td>q6, a, R</td>
<td>q6, b, R</td>
<td>q6, c, R</td>
<td></td>
<td></td>
<td>q10, □, L</td>
</tr>
<tr>
<td>q7</td>
<td>q7, A, L</td>
<td>q7, B, L</td>
<td>q7, C, L</td>
<td>q7, a, L</td>
<td>q7, b, L</td>
<td>q7, c, L</td>
<td>q7, #, L</td>
<td></td>
<td>q0, □, R</td>
</tr>
<tr>
<td>q8</td>
<td>q9, A, R</td>
<td>q9, B, R</td>
<td>q9, C, R</td>
<td>q8, a, R</td>
<td>q8, b, R</td>
<td>q8, c, R</td>
<td></td>
<td></td>
<td>q10, 1, L</td>
</tr>
<tr>
<td>q9</td>
<td>q9, A, R</td>
<td>q9, B, R</td>
<td>q9, C, R</td>
<td>q9, a, R</td>
<td>q9, b, R</td>
<td>q9, c, R</td>
<td>q9, #, R</td>
<td>q9, 1, R</td>
<td>q10, □, L</td>
</tr>
<tr>
<td>q10</td>
<td>q10, A, L</td>
<td>q10, B, L</td>
<td>q10, C, L</td>
<td>q10, A, L</td>
<td>q10, B, L</td>
<td>q10, C, L</td>
<td>q10, #, L</td>
<td>q10, 1, L</td>
<td>qf, □, R</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l648.svg" alt="Grafo"></p>
<p>F = {qf} · 12 estados (con qf) · □ = blanco</p>
<p>Si en q4/q5/q6 se lee el □, la palabra derecha es más corta: se va directo a q10.</p>
</details>

---

## Ejercicio 6

> MT de **a lo sumo 6 estados** que reemplace un número entero por su triple. La máquina arranca en el **extremo derecho**. Ej.: 59 → 177.

<details>
<summary>Solución - Ejercicio 6</summary>
<p>Se multiplica <strong>de derecha a izquierda</strong> como a mano, guardando el <strong>acarreo en el estado</strong>: q0, q1, q2 = acarreo 0, 1, 2 (el máximo es 3·9 + 2 = 29 → acarreo 2).
Con el dígito d y el acarreo c: se escribe (3d + c) mod 10 y se pasa al estado q⌊(3d + c)/10⌋.
Al llegar al □: con acarreo 0 termina; con acarreo c &gt; 0 escribe c y termina. Para el signo −: q3 reubica el signo si hay acarreo.</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>0</th>
<th>1</th>
<th>2</th>
<th>3</th>
<th>4</th>
<th>5</th>
<th>6</th>
<th>7</th>
<th>8</th>
<th>9</th>
<th>-</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q0, 0, L</td>
<td>q0, 3, L</td>
<td>q0, 6, L</td>
<td>q0, 9, L</td>
<td>q1, 2, L</td>
<td>q1, 5, L</td>
<td>q1, 8, L</td>
<td>q2, 1, L</td>
<td>q2, 4, L</td>
<td>q2, 7, L</td>
<td>qf, -, H</td>
<td>qf, □, H</td>
</tr>
<tr>
<td>q1</td>
<td>q0, 1, L</td>
<td>q0, 4, L</td>
<td>q0, 7, L</td>
<td>q1, 0, L</td>
<td>q1, 3, L</td>
<td>q1, 6, L</td>
<td>q1, 9, L</td>
<td>q2, 2, L</td>
<td>q2, 5, L</td>
<td>q2, 8, L</td>
<td>q3, 1, L</td>
<td>qf, 1, H</td>
</tr>
<tr>
<td>q2</td>
<td>q0, 2, L</td>
<td>q0, 5, L</td>
<td>q0, 8, L</td>
<td>q1, 1, L</td>
<td>q1, 4, L</td>
<td>q1, 7, L</td>
<td>q2, 0, L</td>
<td>q2, 3, L</td>
<td>q2, 6, L</td>
<td>q2, 9, L</td>
<td>q3, 2, L</td>
<td>qf, 2, H</td>
</tr>
<tr>
<td>q3</td>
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
<td>qf, -, H</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l813.svg" alt="Grafo"></p>
<p>F = {qf} · 5 estados (con qf) · □ = blanco</p>
<p><strong>5 estados ≤ 6</strong> ✓ (q0, q1, q2, q3, qf).</p>
<pre><code>(5, q0, 9)
⊢ (λ, q2, 57)
⊢ (λ, q1, □77)
⊢ (λ, qf, 177)
</code></pre>
<p>3 movimientos · estado final: qf (acepta)</p>
<p>-59 → -177 ✓ (q2 lee −, escribe 1, L; q3 escribe −).</p>
</details>

---

## Ejercicio 7

> Resultado a la derecha de la(s) sarta(s) original(es), separado con \*, salvo que se indique otra cosa.

<details>
<summary>Solución - Ejercicio 7</summary>
<p><strong>a) Suma unaria, puede destruir</strong> (x#y): se reemplaza el # por 1 y se borra el último 1. Resultado en el lugar: 11#111 → 11111.</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>1</th>
<th>#</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q0, 1, R</td>
<td>q1, 1, R</td>
<td></td>
</tr>
<tr>
<td>q1</td>
<td>q1, 1, R</td>
<td></td>
<td>q2, □, L</td>
</tr>
<tr>
<td>q2</td>
<td>qf, □, H</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l914.svg" alt="Grafo"></p>
<p>F = {qf} · 4 estados (con qf) · □ = blanco</p>
<p><strong>b) Suma unaria sin destruir</strong> (x#y → x#y*1^(x+y)): es la máquina de copia para un solo símbolo, que saltea el #. Cada 1 se marca X y se copia al final.</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>1</th>
<th>X</th>
<th>#</th>
<th>*</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q0, 1, R</td>
<td></td>
<td>q0, #, R</td>
<td></td>
<td>q1, *, L</td>
</tr>
<tr>
<td>q1</td>
<td>q1, 1, L</td>
<td></td>
<td>q1, #, L</td>
<td></td>
<td>q2, □, R</td>
</tr>
<tr>
<td>q2</td>
<td>q3, X, R</td>
<td>q2, X, R</td>
<td>q2, #, R</td>
<td>q5, *, L</td>
<td></td>
</tr>
<tr>
<td>q3</td>
<td>q3, 1, R</td>
<td></td>
<td>q3, #, R</td>
<td>q3, *, R</td>
<td>q4, 1, L</td>
</tr>
<tr>
<td>q4</td>
<td>q4, 1, L</td>
<td>q2, X, R</td>
<td>q4, #, L</td>
<td>q4, *, L</td>
<td></td>
</tr>
<tr>
<td>q5</td>
<td></td>
<td>q5, 1, L</td>
<td>q5, #, L</td>
<td></td>
<td>qf, □, R</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l946.svg" alt="Grafo"></p>
<p>F = {qf} · 7 estados (con qf) · □ = blanco</p>
<p><strong>c) Comparación</strong> f(x, y) = 0 si x = y, 1 si x &gt; y, 2 si x &lt; y. Se marca un 1 de x (q0 → X) y uno de y (q2 → X), alternando:</p>
<ul>
<li>q2 llega al □ sin encontrar un 1 en y → <strong>x &gt; y</strong>: escribe * y 1 (q9).</li>
<li>q0 llega al # (x se terminó) y q4 encuentra un 1 sin marcar en y → <strong>x &lt; y</strong> (q7 va al final, q10 escribe 2); si q4 llega al □ → <strong>x = y</strong> (q8 escribe 0).</li>
<li>q11 restaura.</li>
</ul>
<table>
<thead>
<tr>
<th>δ</th>
<th>1</th>
<th>X</th>
<th>#</th>
<th>*</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q1, X, R</td>
<td>q0, X, R</td>
<td>q4, #, R</td>
<td></td>
<td></td>
</tr>
<tr>
<td>q1</td>
<td>q1, 1, R</td>
<td></td>
<td>q2, #, R</td>
<td></td>
<td></td>
</tr>
<tr>
<td>q2</td>
<td>q3, X, L</td>
<td>q2, X, R</td>
<td></td>
<td></td>
<td>q9, *, R</td>
</tr>
<tr>
<td>q3</td>
<td>q3, 1, L</td>
<td>q3, X, L</td>
<td>q3, #, L</td>
<td></td>
<td>q0, □, R</td>
</tr>
<tr>
<td>q4</td>
<td>q7, 1, R</td>
<td>q4, X, R</td>
<td></td>
<td></td>
<td>q8, *, R</td>
</tr>
<tr>
<td>q7</td>
<td>q7, 1, R</td>
<td></td>
<td></td>
<td></td>
<td>q10, *, R</td>
</tr>
<tr>
<td>q8</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>q11, 0, L</td>
</tr>
<tr>
<td>q9</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>q11, 1, L</td>
</tr>
<tr>
<td>q10</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>q11, 2, L</td>
</tr>
<tr>
<td>q11</td>
<td>q11, 1, L</td>
<td>q11, 1, L</td>
<td>q11, #, L</td>
<td>q11, *, L</td>
<td>qf, □, R</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l1015.svg" alt="Grafo"></p>
<p>F = {qf} · 11 estados (con qf) · □ = blanco</p>
<p><strong>d) Cuadrado unario, puede destruir</strong> (1ⁿ → *1^(n²)), en dos fases:</p>
<ol>
<li><strong>Copiar:</strong> 1ⁿ → 1ⁿ#1ⁿ (q0–q5, como en el Ej. 4).</li>
<li><strong>Multiplicar</strong> (📘 la idea de MULTIPLICAR de Jurado Ej. 7.7): por cada 1 del primer bloque (q8 lo <strong>borra</strong>), se copia el segundo bloque al final, después del * (q10–q12 marcan con Y; q13 restaura). Cuando el primer bloque se terminó, q14 borra #1ⁿ y deja *1^(n²).</li>
</ol>
<table>
<thead>
<tr>
<th>δ</th>
<th>1</th>
<th>X</th>
<th>Y</th>
<th>#</th>
<th>*</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q0, 1, R</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>q1, #, L</td>
</tr>
<tr>
<td>q1</td>
<td>q1, 1, L</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>q2, □, R</td>
</tr>
<tr>
<td>q2</td>
<td>q3, X, R</td>
<td>q2, X, R</td>
<td></td>
<td>q5, #, L</td>
<td></td>
<td></td>
</tr>
<tr>
<td>q3</td>
<td>q3, 1, R</td>
<td></td>
<td></td>
<td>q3, #, R</td>
<td></td>
<td>q4, 1, L</td>
</tr>
<tr>
<td>q4</td>
<td>q4, 1, L</td>
<td>q2, X, R</td>
<td></td>
<td>q4, #, L</td>
<td></td>
<td></td>
</tr>
<tr>
<td>q5</td>
<td></td>
<td>q5, 1, L</td>
<td></td>
<td></td>
<td></td>
<td>q6, □, R</td>
</tr>
<tr>
<td>q6</td>
<td>q6, 1, R</td>
<td></td>
<td></td>
<td>q6, #, R</td>
<td></td>
<td>q7, *, L</td>
</tr>
<tr>
<td>q7</td>
<td>q7, 1, L</td>
<td></td>
<td></td>
<td>q7, #, L</td>
<td></td>
<td>q8, □, R</td>
</tr>
<tr>
<td>q8</td>
<td>q9, □, R</td>
<td></td>
<td></td>
<td>q14, □, R</td>
<td></td>
<td></td>
</tr>
<tr>
<td>q9</td>
<td>q9, 1, R</td>
<td></td>
<td></td>
<td>q10, #, R</td>
<td></td>
<td></td>
</tr>
<tr>
<td>q10</td>
<td>q11, Y, R</td>
<td></td>
<td>q10, Y, R</td>
<td></td>
<td>q13, *, L</td>
<td></td>
</tr>
<tr>
<td>q11</td>
<td>q11, 1, R</td>
<td></td>
<td></td>
<td></td>
<td>q11, *, R</td>
<td>q12, 1, L</td>
</tr>
<tr>
<td>q12</td>
<td>q12, 1, L</td>
<td></td>
<td>q10, Y, R</td>
<td></td>
<td>q12, *, L</td>
<td></td>
</tr>
<tr>
<td>q13</td>
<td></td>
<td></td>
<td>q13, 1, L</td>
<td>q7, #, L</td>
<td></td>
<td></td>
</tr>
<tr>
<td>q14</td>
<td>q14, □, R</td>
<td></td>
<td></td>
<td></td>
<td>qf, *, H</td>
<td></td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l1115.svg" alt="Grafo"></p>
<p>F = {qf} · 16 estados (con qf) · □ = blanco</p>
<p><strong>e) Sucesor binario, puede destruir:</strong> ir al final y sumar 1 con acarreo: 1 → 0 y sigo a la izquierda; 0 o □ → 1 y termino. 1011 → 1100, 11 → 100.</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>0</th>
<th>1</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q0, 0, R</td>
<td>q0, 1, R</td>
<td>q1, □, L</td>
</tr>
<tr>
<td>q1</td>
<td>qf, 1, H</td>
<td>q1, 0, L</td>
<td>qf, 1, H</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l1267.svg" alt="Grafo"></p>
<p>F = {qf} · 3 estados (con qf) · □ = blanco</p>
<p><strong>f) Resto de dividir por 3 (unario):</strong> el resto se guarda en el estado (q0/q1/q2) y al final se escribe *1^(n mod 3).</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>1</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q1, 1, R</td>
<td>qf, *, H</td>
</tr>
<tr>
<td>q1</td>
<td>q2, 1, R</td>
<td>q3, *, R</td>
</tr>
<tr>
<td>q2</td>
<td>q0, 1, R</td>
<td>q4, *, R</td>
</tr>
<tr>
<td>q3</td>
<td></td>
<td>qf, 1, H</td>
</tr>
<tr>
<td>q4</td>
<td></td>
<td>q3, 1, R</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l1293.svg" alt="Grafo"></p>
<p>F = {qf} · 6 estados (con qf) · □ = blanco</p>
<p><strong>g) Antecesor (binario, puede destruir):</strong> ir al final y restar 1 con préstamo: 0 → 1 y sigo a la izquierda; 1 → 0 y termino. Si se llega al □ el número era 0: q2 deshace los cambios (0 no tiene antecesor en ℕ) y deja la cadena como estaba. 1100 → 1011.</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>0</th>
<th>1</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q0, 0, R</td>
<td>q0, 1, R</td>
<td>q1, □, L</td>
</tr>
<tr>
<td>q1</td>
<td>q1, 1, L</td>
<td>qf, 0, H</td>
<td>q2, □, R</td>
</tr>
<tr>
<td>q2</td>
<td></td>
<td>q2, 0, R</td>
<td>qf, □, H</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l1331.svg" alt="Grafo"></p>
<p>F = {qf} · 4 estados (con qf) · □ = blanco</p>
<p>Para decimal: igual, con 0 → 9 (préstamo) y d → d − 1.</p>
</details>

# Soluciones — U6-maquina-de-turing

> Todas las soluciones de `03-ejercicios/` en un solo lugar. Abrí solo después de intentar.

## Básicos ([01-basicos.md](./01-basicos.md))

<details>
<summary>Solución - Ejercicio 1.1</summary>
<pre><code>(λ, q0, 011)
⊢ (0, q0, 11)
⊢ (01, q0, 1)
⊢ (011, q0, □)
⊢ (01, q1, 1)
⊢ (0, q1, 10)
⊢ (λ, q1, 000)
⊢ (λ, qf, 100)
</code></pre>
<p>7 movimientos · estado final: qf (acepta)</p>
<p>Resultado <strong>100</strong> (3 + 1 = 4).</p>
</details>

<details>
<summary>Solución - Ejercicio 1.2</summary>
<p>δ : Q × Γ → Q × Γ × {R, L, H}. <strong>A ⊂ Γ</strong>; el blanco □ ∈ Γ pero □ ∉ A (no puede ser parte de la entrada).</p>
</details>

<details>
<summary>Solución - Ejercicio 1.3</summary>
<p>a) <strong>V</strong> en el sentido de la cinta: el AP no tiene cinta de escritura (su memoria es la pila, con acceso solo al tope); la MT lee y escribe en cualquier celda.
b) <strong>F</strong>: puede entrar en un loop infinito (problema de la parada).
c) <strong>V</strong>: δ_MT(q, a) = (δ(q, a), a, R), y □ → qf en los estados finales.</p>
</details>

<details>
<summary>Solución - Ejercicio 1.4</summary>
<p>Va al final y agrega un 1: calcula el <strong>sucesor en unario</strong> (n → n + 1). Termina con H en q1 (que tiene que estar en F).</p>
</details>

## Intermedios ([02-intermedios.md](./02-intermedios.md))

<details>
<summary>Solución - Ejercicio 2.1</summary>
<ul>
<li>p0: a → R; b → p1 (R); □ → vuelve (p2). p1: b → R; a → rechaza; □ → p2. (Formato a*b*.)</li>
<li>p2: L hasta □, R → m0.</li>
<li>m0: A → R; a → A, R → m1; B o □ → v.</li>
<li>m1: a, B → R; b → B, L → m2. m2: L hasta □, R → m0.</li>
<li>v: B → R; b → rechaza; □ → L → r. r: A → a, B → b, L; □ → (qf, □, R).</li>
</ul>
<p>Es la máquina de 3a sin la parte de las c. aabb: AaBb → AABB → m0 lee B → v → □ → restaura ✓. aab: m1 no encuentra b para la 2.ª a → se traba ✗.</p>
</details>

<details>
<summary>Solución - Ejercicio 2.2</summary>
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
<p align="center"><img src="../img/ej-02-l40.svg" alt="Grafo"></p>
<p>F = {qf} · 7 estados (con qf) · □ = blanco</p>
<p>11#1 → 11#1*111:</p>
<pre><code>(λ, q0, 11#1)
⊢ (1, q0, 1#1)
⊢ (11, q0, #1)
⊢ (11#, q0, 1)
⊢ (11#1, q0, □)
⊢ (11#, q1, 1*)
⊢ (11, q1, #1*)
⊢ (1, q1, 1#1*)
⊢ (λ, q1, 11#1*)
⊢ (λ, q1, □11#1*)
⊢ (λ, q2, 11#1*)
⊢ (X, q3, 1#1*)
⊢ (X1, q3, #1*)
⊢ (X1#, q3, 1*)
⊢ (X1#1, q3, *)
⊢ (X1#1*, q3, □)
⊢ (X1#1, q4, *1)
⊢ (X1#, q4, 1*1)
⊢ (X1, q4, #1*1)
⊢ (X, q4, 1#1*1)
⊢ (λ, q4, X1#1*1)
⊢ (X, q2, 1#1*1)
⊢ (XX, q3, #1*1)
⊢ (XX#, q3, 1*1)
⊢ (XX#1, q3, *1)
⊢ (XX#1*, q3, 1)
⊢ (XX#1*1, q3, □)
⊢ (XX#1*, q4, 11)
⊢ (XX#1, q4, *11)
⊢ (XX#, q4, 1*11)
⊢ (XX, q4, #1*11)
⊢ (X, q4, X#1*11)
⊢ (XX, q2, #1*11)
⊢ (XX#, q2, 1*11)
⊢ (XX#X, q3, *11)
⊢ (XX#X*, q3, 11)
⊢ (XX#X*1, q3, 1)
⊢ (XX#X*11, q3, □)
⊢ (XX#X*1, q4, 11)
⊢ (XX#X*, q4, 111)
⊢ (XX#X, q4, *111)
⊢ (XX#, q4, X*111)
⊢ (XX#X, q2, *111)
⊢ (XX#, q5, X*111)
⊢ (XX, q5, #1*111)
⊢ (X, q5, X#1*111)
⊢ (λ, q5, X1#1*111)
⊢ (λ, q5, □11#1*111)
⊢ (λ, qf, 11#1*111)
</code></pre>
<p>48 movimientos · estado final: qf (acepta)</p>
</details>

## Avanzados ([03-avanzados.md](./03-avanzados.md))

<details>
<summary>Solución - Ejercicio 3.1</summary>
<p>Porque el <strong>acarreo</strong> de multiplicar por 3 es como máximo 2 (3·9 + 2 = 29): los estados q0, q1 y q2 guardan el acarreo. Tabla completa en la <a href="05-guia-tp.md#ejercicio-6">guía resuelta, Ej. 6</a>. En general, para multiplicar por k el acarreo máximo es k − 1, así que hacen falta k estados de acarreo.</p>
</details>

<details>
<summary>Solución - Ejercicio 3.2</summary>
<p>M1 calcula x² (como P6 Ej. 7d), M2 calcula 2x (duplicar, 📘 Ej. 7.3). Se <strong>encadenan</strong>: el estado final de M1 pasa al inicial de M2 sin cambiar nada: δ(qf₁, s) = (q0₂, s, …) para todo s ∈ Γ (Jurado usa el movimiento P, &quot;parado&quot;). Si M2 solo tiene que correr cuando M1 termina sobre cierto símbolo, se agrega la transición solo para ese símbolo (simulación de un <strong>if</strong>).</p>
</details>

<details>
<summary>Solución - Ejercicio 3.3</summary>
<p>Es el 2P 2023 con &quot;1 a por 1 b&quot; en lugar de &quot;1 por 2&quot;:</p>
<ul>
<li>q0 busca una a → X (L) / q1 vuelve / q2 busca una b → Y (L) / q3 vuelve → q0.</li>
<li>q0 llega a □ → q4 verifica hacia la izquierda que no quede ninguna b sin marcar → q5 restaura → qf.</li>
</ul>
<p>7 estados. Es la tabla del <a href="04-tipo-examen.md#ejercicio-41">Ej. 4.1</a> sin q3/q4 (el segundo 1).</p>
</details>

## Tipo examen ([04-tipo-examen.md](./04-tipo-examen.md))

<details>
<summary>Solución - Ejercicio 4.1</summary>
<p><strong>Estados:</strong></p>
<ul>
<li>q0 busca un 0 → X</li>
<li>q1 vuelve</li>
<li>q2 busca el 1.er 1 → Y</li>
<li>q3 vuelve</li>
<li>q4 busca el 2.º 1 → Y</li>
<li>q6 vuelve y empieza otra vuelta</li>
<li>q5: no quedan 0 (q0 llegó al □), recorre hacia la izquierda verificando que solo haya X/Y (un 1 sin marcar → se traba → rechaza)</li>
<li>q7 restaura X → 0, Y → 1</li>
</ul>
<table>
<thead>
<tr>
<th>δ</th>
<th>0</th>
<th>1</th>
<th>X</th>
<th>Y</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q1, X, L</td>
<td>q0, 1, R</td>
<td>q0, X, R</td>
<td>q0, Y, R</td>
<td>q5, □, L</td>
</tr>
<tr>
<td>q1</td>
<td>q1, 0, L</td>
<td>q1, 1, L</td>
<td>q1, X, L</td>
<td>q1, Y, L</td>
<td>q2, □, R</td>
</tr>
<tr>
<td>q2</td>
<td>q2, 0, R</td>
<td>q3, Y, L</td>
<td>q2, X, R</td>
<td>q2, Y, R</td>
<td></td>
</tr>
<tr>
<td>q3</td>
<td>q3, 0, L</td>
<td>q3, 1, L</td>
<td>q3, X, L</td>
<td>q3, Y, L</td>
<td>q4, □, R</td>
</tr>
<tr>
<td>q4</td>
<td>q4, 0, R</td>
<td>q6, Y, L</td>
<td>q4, X, R</td>
<td>q4, Y, R</td>
<td></td>
</tr>
<tr>
<td>q5</td>
<td></td>
<td></td>
<td>q5, X, L</td>
<td>q5, Y, L</td>
<td>q7, □, R</td>
</tr>
<tr>
<td>q6</td>
<td>q6, 0, L</td>
<td>q6, 1, L</td>
<td>q6, X, L</td>
<td>q6, Y, L</td>
<td>q0, □, R</td>
</tr>
<tr>
<td>q7</td>
<td></td>
<td></td>
<td>q7, 0, R</td>
<td>q7, 1, R</td>
<td>qf, □, L</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-04-l32.svg" alt="Grafo"></p>
<p>F = {qf} · 9 estados (con qf) · □ = blanco</p>
<p><strong>9 estados ≤ 13</strong> ✓. Si en q2 o q4 se llega al □, falta un 1 para el 0 marcado → rechaza (no hay transición).</p>
<p>Traza de 110 (aceptada):</p>
<pre><code>(λ, q0, 110)
⊢ (1, q0, 10)
⊢ (11, q0, 0)
⊢ (1, q1, 1X)
⊢ (λ, q1, 11X)
⊢ (λ, q1, □11X)
⊢ (λ, q2, 11X)
⊢ (λ, q3, □Y1X)
⊢ (λ, q4, Y1X)
⊢ (Y, q4, 1X)
⊢ (λ, q6, YYX)
⊢ (λ, q6, □YYX)
⊢ (λ, q0, YYX)
⊢ (Y, q0, YX)
⊢ (YY, q0, X)
⊢ (YYX, q0, □)
⊢ (YY, q5, X)
⊢ (Y, q5, YX)
⊢ (λ, q5, YYX)
⊢ (λ, q5, □YYX)
⊢ (λ, q7, YYX)
⊢ (1, q7, YX)
⊢ (11, q7, X)
⊢ (110, q7, □)
⊢ (11, qf, 0)
</code></pre>
<p>24 movimientos · estado final: qf (acepta)</p>
<p>Con 10 (rechazada): q0 marca X, q2 encuentra el 1 → Y, q4 busca otro 1 y llega a □ → <strong>se traba en q4</strong>.</p>
</details>

<details>
<summary>Solución - Ejercicio 4.2</summary>
<p><strong>Estados:</strong></p>
<ul>
<li>q0 va al final y escribe @</li>
<li>q1 vuelve</li>
<li>q2 busca un 0 (si llega a @, no hay)</li>
<li>q3 agrega un 1 al final</li>
<li>q4 vuelve</li>
<li>q5 busca un 1</li>
<li>q6 agrega</li>
<li>q7 vuelve</li>
<li>q8 busca un 2</li>
<li>q9 agrega y termina</li>
</ul>
<p>Las búsquedas se detienen en @, así que los 1 del resultado <strong>no se confunden</strong> con los 1 de la entrada.</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>0</th>
<th>1</th>
<th>2</th>
<th>@</th>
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
<td>q1, @, L</td>
</tr>
<tr>
<td>q1</td>
<td>q1, 0, L</td>
<td>q1, 1, L</td>
<td>q1, 2, L</td>
<td></td>
<td>q2, □, R</td>
</tr>
<tr>
<td>q2</td>
<td>q3, 0, R</td>
<td>q2, 1, R</td>
<td>q2, 2, R</td>
<td>q4, @, L</td>
<td></td>
</tr>
<tr>
<td>q3</td>
<td>q3, 0, R</td>
<td>q3, 1, R</td>
<td>q3, 2, R</td>
<td>q3, @, R</td>
<td>q4, 1, L</td>
</tr>
<tr>
<td>q4</td>
<td>q4, 0, L</td>
<td>q4, 1, L</td>
<td>q4, 2, L</td>
<td>q4, @, L</td>
<td>q5, □, R</td>
</tr>
<tr>
<td>q5</td>
<td>q5, 0, R</td>
<td>q6, 1, R</td>
<td>q5, 2, R</td>
<td>q7, @, L</td>
<td></td>
</tr>
<tr>
<td>q6</td>
<td>q6, 0, R</td>
<td>q6, 1, R</td>
<td>q6, 2, R</td>
<td>q6, @, R</td>
<td>q7, 1, L</td>
</tr>
<tr>
<td>q7</td>
<td>q7, 0, L</td>
<td>q7, 1, L</td>
<td>q7, 2, L</td>
<td>q7, @, L</td>
<td>q8, □, R</td>
</tr>
<tr>
<td>q8</td>
<td>q8, 0, R</td>
<td>q8, 1, R</td>
<td>q9, 2, R</td>
<td>qf, @, H</td>
<td></td>
</tr>
<tr>
<td>q9</td>
<td>q9, 0, R</td>
<td>q9, 1, R</td>
<td>q9, 2, R</td>
<td>q9, @, R</td>
<td>qf, 1, H</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-04-l173.svg" alt="Grafo"></p>
<p>F = {qf} · 11 estados (con qf) · □ = blanco</p>
<p><strong>11 estados ≤ 14</strong> ✓. La entrada nunca se modifica.</p>
<p>Traza de 02020 (resultado 02020@11):</p>
<pre><code>(λ, q0, 02020)
⊢ (0, q0, 2020)
⊢ (02, q0, 020)
⊢ (020, q0, 20)
⊢ (0202, q0, 0)
⊢ (02020, q0, □)
⊢ (0202, q1, 0@)
⊢ (020, q1, 20@)
⊢ (02, q1, 020@)
⊢ (0, q1, 2020@)
⊢ (λ, q1, 02020@)
⊢ (λ, q1, □02020@)
⊢ (λ, q2, 02020@)
⊢ (0, q3, 2020@)
⊢ (02, q3, 020@)
⊢ (020, q3, 20@)
⊢ (0202, q3, 0@)
⊢ (02020, q3, @)
⊢ (02020@, q3, □)
⊢ (02020, q4, @1)
⊢ (0202, q4, 0@1)
⊢ (020, q4, 20@1)
⊢ (02, q4, 020@1)
⊢ (0, q4, 2020@1)
⊢ (λ, q4, 02020@1)
⊢ (λ, q4, □02020@1)
⊢ (λ, q5, 02020@1)
⊢ (0, q5, 2020@1)
⊢ (02, q5, 020@1)
⊢ (020, q5, 20@1)
⊢ (0202, q5, 0@1)
⊢ (02020, q5, @1)
⊢ (0202, q7, 0@1)
⊢ (020, q7, 20@1)
⊢ (02, q7, 020@1)
⊢ (0, q7, 2020@1)
⊢ (λ, q7, 02020@1)
⊢ (λ, q7, □02020@1)
⊢ (λ, q8, 02020@1)
⊢ (0, q8, 2020@1)
⊢ (02, q9, 020@1)
⊢ (020, q9, 20@1)
⊢ (0202, q9, 0@1)
⊢ (02020, q9, @1)
⊢ (02020@, q9, 1)
⊢ (02020@1, q9, □)
⊢ (02020@1, qf, 1)
</code></pre>
<p>46 movimientos · estado final: qf (acepta)</p>
</details>

<details>
<summary>Solución - Ejercicio 4.3</summary>
<p>El resto se guarda <strong>en el estado</strong> (q0, q1, q2 = resto 0, 1, 2) mientras se avanza. Al llegar al □ se escribe * y la cantidad de 1 que corresponde.</p>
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
<p align="center"><img src="../img/ej-04-l332.svg" alt="Grafo"></p>
<p>F = {qf} · 6 estados (con qf) · □ = blanco</p>
<p>6 estados ✓. 1111 → 1111*1:</p>
<pre><code>(λ, q0, 1111)
⊢ (1, q1, 111)
⊢ (11, q2, 11)
⊢ (111, q0, 1)
⊢ (1111, q1, □)
⊢ (1111*, q3, □)
⊢ (1111*, qf, 1)
</code></pre>
<p>6 movimientos · estado final: qf (acepta)</p>
</details>

## Guía de TP ([05-guia-tp.md](./05-guia-tp.md))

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

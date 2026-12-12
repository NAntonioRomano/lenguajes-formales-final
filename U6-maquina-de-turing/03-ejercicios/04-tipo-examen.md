# Ejercicios tipo examen — U6 Máquinas de Turing

> Consignas reales de los 2.º parciales (ejercicio 3, MT con cota de estados). Las dos MT se verificaron por simulación sobre todas las cadenas de hasta 9 (2023) y 7 (2022) símbolos.

---

## Ejercicio 4.1

**Tipo:** MT reconocedora con cota *(2P 15/6/2023, ej. 3)*

Construir una MT de **13 estados como máximo** que, sobre cadenas del alfabeto {0, 1}, acepte las w tales que **|w|₁ = 2·|w|₀**.
Notas: la cabeza de L/E está en el extremo izquierdo de la sarta. Si la sarta es aceptada, no debe quedar modificada.

<details>
<summary>Pista</summary>
<p>Por vuelta: marcá <strong>un 0</strong> (X) y <strong>dos 1</strong> (Y), volviendo al principio después de cada marca. Cuando no quedan 0, verificá que no quede ningún 1 sin marcar, y restaurá.</p>
</details>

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

---

## Ejercicio 4.2

**Tipo:** MT calculadora con cota *(2P 16/6/2022, ej. 3)*

Construir una MT (de **14 estados como máximo**) que, sobre cadenas no nulas del alfabeto {0, 1, 2}, informe al final de la sarta la **cantidad (en unario) de símbolos diferentes** que aparecen. La cadena original no debe quedar modificada, y entre la cadena y el resultado debe aparecer el símbolo @. Ej.: para 02020 el resultado debe ser **02020@11**.
Nota: la cabeza de L/E está en el extremo izquierdo.

<details>
<summary>Pista</summary>
<p>No hace falta marcar nada: <strong>una búsqueda por símbolo</strong>. &quot;¿Aparece algún 0?&quot; → si sí, agregar un 1 al final. Después lo mismo con 1 y con 2. El estado recuerda qué símbolo se busca.</p>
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

---

## Ejercicio 4.3

**Tipo:** variante para practicar (estilo parcial)

Construir una MT de a lo sumo 6 estados que, dado un número en unario, escriba a la derecha, separado por \*, el **resto de dividirlo por 3** (en unario). No destruir la entrada. *(P6 Ej. 7f)*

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

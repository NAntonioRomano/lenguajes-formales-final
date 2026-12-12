# Ejercicios intermedios — U6 Máquinas de Turing

> **Dificultad:** intermedia · diseñar MT con marcas e ida y vuelta.

---

## Ejercicio 2.1

**Tipo:** reconocedora

MT para L = {aⁿbⁿ / n ≥ 0} (📘 Jurado problema 7.4, L1 con 0/1), restaurando la sarta si se acepta.

<details>
<summary>Pista</summary>
<p>Igual que aⁿbⁿcⁿ pero con dos letras: verificar a*b*, marcar a ↔ b de a pares, verificar que no sobren b, restaurar.</p>
</details>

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

---

## Ejercicio 2.2

**Tipo:** calculadora

Suma unaria sin destruir: x#y → x#y\*1^(x+y) *(P6 Ej. 7b)*.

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

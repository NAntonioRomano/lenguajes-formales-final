# Ejercicios avanzados — U3 Lenguajes independientes del contexto

> **Dificultad:** avanzada · cotas, contadores con signo, bombeo.
> **Pila:** arranca **vacía**; todo AP empieza con ini –λ, λ/z0→ (carga del fondo). Está en los grafos y cuadros; en las listas de δ(...) del texto se omite.

---

## Ejercicio 3.1

**Tipo:** cotas

L = {aⁿbᵐ / n ≤ m ≤ 2n}. Dá una CFG y un AP.

<details>
<summary>Solución - Ejercicio 3.1</summary>
<p>CFG: cada a aporta una o dos b: <strong>S ::= aSb | aSbb | λ</strong>.
AP (no determinista): apilar A por cada a; por cada A, consumir <strong>una o dos</strong> b.
δ(q0,a,λ) = (q0,A); δ(q0,b,A) = (q1,λ) y δ(q0,b,A) = (q2,λ); δ(q1,b,A) = (q1,λ) y δ(q1,b,A) = (q2,λ); δ(q2,b,λ) = (q1,λ) (segunda b del par, sin desapilar); δ(q0,λ,z0) = δ(q1,λ,z0) = (f,z0).</p>
<p align="center"><img src="../img/ej3-a31.svg" alt="Grafo ej3-a31"></p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>Lee</th>
<th>Tope</th>
<th>Apila</th>
<th>Va a</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ ini</td>
<td>λ</td>
<td>λ</td>
<td>z0</td>
<td>q0</td>
</tr>
<tr>
<td>q0</td>
<td>a</td>
<td>λ</td>
<td>A</td>
<td>q0</td>
</tr>
<tr>
<td>q0</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>q1</td>
</tr>
<tr>
<td>q0</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>q2</td>
</tr>
<tr>
<td>q1</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>b</td>
<td>λ</td>
<td>λ</td>
<td>q1</td>
</tr>
<tr>
<td>q0</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f *</td>
</tr>
<tr>
<td>q1</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f *</td>
</tr>
</tbody>
</table>
<p><em>F = {f} · modo T</em></p>
</details>

---

## Ejercicio 3.2

**Tipo:** contador con signo

L = {w ∈ {a,b}\* / |w|ₐ = 2|w|_b}. Dá un AP y una CFG.

<details>
<summary>Pista</summary>
<p>Cada a suma 1 y cada b resta 2. Si el tope es A (sobran a's), la b tiene que sacar <strong>dos</strong> A, y si solo hay una, el resto queda en deuda (B).</p>
</details>

<details>
<summary>Solución - Ejercicio 3.2</summary>
<p>AP en <strong>modo T</strong> (el contador: A = +1, B = −1 de &quot;deuda&quot;):
δ(q,a,z0) = (q,Az0) · δ(q,a,A) = (q,AA) · δ(q,a,B) = (q,λ)
δ(q,b,z0) = (q,BBz0) · δ(q,b,B) = (q,BBB) · δ(q,b,A) = (r,λ) · δ(r,λ,A) = (q,λ) · δ(r,λ,z0) = (q,Bz0)
δ(q,λ,z0) = (f,z0), F = {f}.</p>
<p align="center"><img src="../img/ej3-a32.svg" alt="Grafo ej3-a32"></p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>Lee</th>
<th>Tope</th>
<th>Apila</th>
<th>Va a</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ ini</td>
<td>λ</td>
<td>λ</td>
<td>z0</td>
<td>q</td>
</tr>
<tr>
<td>q</td>
<td>a</td>
<td>z0</td>
<td>Az0</td>
<td>q</td>
</tr>
<tr>
<td>q</td>
<td>a</td>
<td>A</td>
<td>AA</td>
<td>q</td>
</tr>
<tr>
<td>q</td>
<td>a</td>
<td>B</td>
<td>λ</td>
<td>q</td>
</tr>
<tr>
<td>q</td>
<td>b</td>
<td>z0</td>
<td>BBz0</td>
<td>q</td>
</tr>
<tr>
<td>q</td>
<td>b</td>
<td>B</td>
<td>BBB</td>
<td>q</td>
</tr>
<tr>
<td>q</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>r</td>
</tr>
<tr>
<td>r</td>
<td>λ</td>
<td>A</td>
<td>λ</td>
<td>q</td>
</tr>
<tr>
<td>r</td>
<td>λ</td>
<td>z0</td>
<td>Bz0</td>
<td>q</td>
</tr>
<tr>
<td>q</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f *</td>
</tr>
</tbody>
</table>
<p><em>F = {f} · modo T</em></p>
<p><strong>¿Por qué no modo N?</strong> En el estado intermedio r la pila puede quedar con z0 (por ejemplo, &quot;ab&quot; después de sacar una A), y en modo N de la cátedra <strong>cualquier estado</strong> con la pila en z0 acepta: aceptaría &quot;ab&quot;, que no está en L. Por eso, si hay estados intermedios, conviene el modo T.</p>
<p>CFG: <strong>S ::= aSaSbS | aSbSaS | bSaSaS | λ</strong> (las tres posiciones relativas de la b respecto de sus dos a; verificada por fuerza bruta hasta longitud 9).</p>
</details>

---

## Ejercicio 3.3

**Tipo:** bombeo CFL

Probá que L = {aⁱbʲcᵏ / i < j < k} no es CF.

<details>
<summary>Solución - Ejercicio 3.3</summary>
<p>Supongamos L CF con constante n. z = aⁿbⁿ⁺¹cⁿ⁺² ∈ L. |vwx| ≤ n, así que vwx no toca a la vez a's y c's. Si v o x mezclan símbolos, con i = 2 se rompe el orden. Si no:</p>
<ul>
<li>Si vx <strong>no contiene c</strong>, contiene a o b. Con i = 2 crecen las a o las b: si crecen las b, j ≥ n + 2 = k, y falla j &lt; k. Si solo crecen las a, i ≥ n + 1 = j, y falla i &lt; j.</li>
<li>Si vx <strong>contiene c</strong>, no contiene a. Con i = 0: si alguna b se va, j ≤ n = i, y falla i &lt; j. Si solo bajan las c, k ≤ n + 1 = j, y falla j &lt; k.</li>
</ul>
<p>En todos los casos sale de L. <strong>No es CF.</strong></p>
</details>

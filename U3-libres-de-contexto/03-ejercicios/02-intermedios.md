# Ejercicios intermedios — U3 Lenguajes independientes del contexto

> **Dificultad:** intermedia · diseño completo de CFG + AP.
> **Pila:** arranca **vacía**; todo AP empieza con ini –λ, λ/z0→ (carga del fondo). Está en los grafos y cuadros; en las listas de δ(...) del texto se omite.

---

## Ejercicio 2.1

**Tipo:** CFG + AP

L = {aⁱbʲcᵏ / i = j + k}. Dá una CFG y un AP.

<details>
<summary>Solución - Ejercicio 2.1</summary>
<p>Las a de afuera se emparejan con las c, y las de adentro con las b: <strong>S ::= aSc | B, B ::= aBb | λ</strong>.
AP (modo T): apilar A por cada a y desapilar con cada b y cada c, respetando el orden.
δ(q0,a,λ) = (q0,A) · δ(q0,b,A) = (q1,λ) · δ(q1,b,A) = (q1,λ) · δ(q0,c,A) = (q2,λ) · δ(q1,c,A) = (q2,λ) · δ(q2,c,A) = (q2,λ) · δ(qᵢ,λ,z0) = (f,z0) para i = 0, 1, 2. F = {f}.</p>
<p align="center"><img src="../img/ej3-i21.svg" alt="Grafo ej3-i21"></p>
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
<td>q1</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>q1</td>
</tr>
<tr>
<td>q0</td>
<td>c</td>
<td>A</td>
<td>λ</td>
<td>q2</td>
</tr>
<tr>
<td>q1</td>
<td>c</td>
<td>A</td>
<td>λ</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>c</td>
<td>A</td>
<td>λ</td>
<td>q2</td>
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
<tr>
<td>q2</td>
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

## Ejercicio 2.2

**Tipo:** AP no determinista

AP para los palíndromos sobre {a, b} (de longitud par e impar).

<details>
<summary>Solución - Ejercicio 2.2</summary>
<p>En q0 se apila lo que se lee, y en algún momento se &quot;adivina&quot; el centro:</p>
<ul>
<li>centro par: δ(q0, λ, λ) = (q1, λ)</li>
<li>centro impar: δ(q0, a, λ) = (q1, λ) y δ(q0, b, λ) = (q1, λ), saltando el símbolo central</li>
</ul>
<p>δ(q0,a,λ) = (q0,A), δ(q0,b,λ) = (q0,B); δ(q1,a,A) = (q1,λ), δ(q1,b,B) = (q1,λ); δ(q1,λ,z0) = (f,z0).
CFG: S ::=
<p align="center"><img src="../img/ej3-i22.svg" alt="Grafo ej3-i22"></p>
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
<td>λ</td>
<td>λ</td>
<td>λ</td>
<td>q1</td>
</tr>
<tr>
<td>q0</td>
<td>a</td>
<td>λ</td>
<td>λ</td>
<td>q1</td>
</tr>
<tr>
<td>q0</td>
<td>b</td>
<td>λ</td>
<td>λ</td>
<td>q1</td>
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
<td>λ</td>
<td>B</td>
<td>q0</td>
</tr>
<tr>
<td>q1</td>
<td>a</td>
<td>A</td>
<td>λ</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>b</td>
<td>B</td>
<td>λ</td>
<td>q1</td>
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
<p><em>F = {f} · modo T</em></p> aSa | bSb | a | b | λ.</p>
</details>

---

## Ejercicio 2.3

**Tipo:** paréntesis

CFG y AP para las cadenas de paréntesis balanceados.

<details>
<summary>Solución - Ejercicio 2.3</summary>
<p>CFG: <strong>S ::= (S)S | λ</strong>.
AP de un solo estado en <strong>modo N</strong>: δ(q, (, λ) = (q, X); δ(q, ), X) = (q, λ). Acepta si al final la pila tiene solo z0. Una &quot;)&quot; con z0 en el tope no tiene transición, así que rechaza &quot;)(&quot;.</p>
</details>

---

## Ejercicio 2.4

**Tipo:** CFG → AP

Aplicá la construcción de la cátedra a E ::= E + T | T, T ::= a y hacé la traza de a+a.

<details>
<summary>Solución - Ejercicio 2.4</summary>
<p>q0 –λ,λ/E→ q1; q1: λ,E/E+T · λ,E/T · λ,T/a · a,a/λ · +,+/λ; q1 –λ,z0/λ→ q2.
(ini,a+a,λ) ⊢ (q0,a+a,z0) ⊢ (q1,a+a,Ez0) ⊢ (q1,a+a,E+Tz0) ⊢ (q1,a+a,T+Tz0) ⊢ (q1,a+a,a+Tz0) ⊢ (q1,+a,+Tz0) ⊢ (q1,a,Tz0) ⊢ (q1,a,az0) ⊢ (q1,λ,z0) ⊢ (q2,λ,λ) ✓
Ojo: con la recursión por izquierda (E ::= E + T), el AP podría expandir E → E+T <strong>infinitas veces</strong>. Como es no determinista, &quot;elige bien&quot;, pero una implementación real se colgaría. Ese es el motivo de eliminar la recursión por izquierda en el análisis descendente (📘 Jurado §5.4.1).</p>
</details>

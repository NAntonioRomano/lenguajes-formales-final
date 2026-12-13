# Práctica 3 — Lenguajes independientes del contexto (resuelta)

> **Unidad:** U3 · **Fuente:** `docs/Unidad 3 - CFL/Practica 3 Lenguajes Libres de Contexto.pdf`
> **Notación:** δ(q, a, z) = (q', ω), con ω apilado y el primer símbolo en el tope; λ en z = "sin mirar ni sacar el tope". z0 = fondo. Salvo que se diga otra cosa, aceptación en **modo T**.
> **Pila:** arranca **vacía**; todo AP empieza con ini –λ, λ/z0→ (carga del fondo). Está en los grafos y cuadros; en las listas de δ(...) del texto se omite.
> **Verificación:** todos los AP y CFG de esta guía se probaron por fuerza bruta contra el lenguaje (todas las cadenas hasta longitud 7–13 según el alfabeto). Al lado de cada AP se indica si es determinista.

## Mapa de la guía

| Ej. | Tema | Teoría |
|---|---|---|
| 1, 6 | Diseño de CFG | [U3.1](../01-resumen/01-gramaticas-cf.md) |
| 2, 3, 4, 5 | Diseño y traza de AP | [U3.2](../01-resumen/02-automatas-de-pila.md) |

---

## Ejercicio 1

> CFG para: a) aⁿbᵐ, n, m ≥ 1 b) aⁿbᵐcⁿ⁺ᵐ c) aⁿbⁿ⁺ᵐcᵐ, m > 0 d) aⁿbⁿcᵐdᵐ, m > 0 e) a²ⁿbⁿ f) {a²ⁿb⁴ⁿ / n > 0} ∪ {a²ⁿ⁺¹bⁿ / n > 0}

<details>
<summary>Solución - Ejercicio 1</summary>
<p>a) S ::= aS | aB, B ::= bB | b. <strong>Es regular</strong> (a⁺b⁺).
b) S ::= aSc | B, B ::= bBc | λ. Las a con las c de afuera, las b con las de adentro.
c) S ::= AB, A ::= aAb | λ, B ::= bBc | bc. Como bⁿ⁺ᵐ = bⁿbᵐ, hay dos bloques concatenados.
d) S ::= AB, A ::= aAb | λ, B ::= cBd | cd
e) S ::= aaSb | λ
f) S ::= A | B, A ::= aaAbbbb | aabbbb, B ::= aaBb | aaab
En B: a²⁽ⁿ⁺¹⁾⁺¹bⁿ⁺¹ = aa·(a²ⁿ⁺¹bⁿ)·b, con caso base n = 1: aaab.</p>
</details>

---

## Ejercicio 2

> AP para: a) aⁿbᵐaᵐbⁿ, n, m > 0 b) aⁿbᵐ, 1 < m ≤ 2n c) |w|ₐ = |w|_b sobre {a,b,c} d) aⁿbᵐ, n ≠ m e) ab(ab)ⁿb(ba)ⁿ f) aᵐbⁿcᵖdᵠ, m + n ≥ p + q g) |w|₁ > |w|₀ > 0 h) aⁿbᵐ, m = n ∨ m = 2n i) wwᵗ j) {aⁿbˣ⁺ⁿcˣdᵏa²ᵏ / n ≥ 0, k ≥ 1, x ≥ 1} ∪ {c^(p div 3)dᵖ / p ≥ 1}

<details>
<summary>Solución - Ejercicio 2</summary>
<p><strong>a) aⁿbᵐaᵐbⁿ</strong> (determinista). A por cada a, B por cada b; el segundo bloque de a saca B y el de b saca A.
δ(q0,a,z0) = (q1,Az0) · δ(q1,a,A) = (q1,AA) · δ(q1,b,A) = (q2,BA) · δ(q2,b,B) = (q2,BB) · δ(q2,a,B) = (q3,λ) · δ(q3,a,B) = (q3,λ) · δ(q3,b,A) = (q4,λ) · δ(q4,b,A) = (q4,λ) · δ(q4,λ,z0) = (f,z0). F = {f}.</p>
<p align="center"><img src="../img/ej3-g2a.svg" alt="Grafo ej3-g2a"></p>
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
<td>z0</td>
<td>Az0</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>a</td>
<td>A</td>
<td>AA</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>b</td>
<td>A</td>
<td>BA</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>b</td>
<td>B</td>
<td>BB</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>a</td>
<td>B</td>
<td>λ</td>
<td>q3</td>
</tr>
<tr>
<td>q3</td>
<td>a</td>
<td>B</td>
<td>λ</td>
<td>q3</td>
</tr>
<tr>
<td>q3</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>q4</td>
</tr>
<tr>
<td>q4</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>q4</td>
</tr>
<tr>
<td>q4</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f *</td>
</tr>
</tbody>
</table>
<p><em>F = {f} · modo T · determinista</em></p>
<p><strong>b) aⁿbᵐ, 1 &lt; m ≤ 2n</strong> (determinista). <strong>Dos</strong> A por cada a; una b saca una A. q2 asegura m ≥ 2, y que no se pueda sacar más de lo apilado asegura m ≤ 2n.
δ(q0,a,z0) = (q0,AAz0) · δ(q0,a,A) = (q0,AAA) · δ(q0,b,A) = (q1,λ) · δ(q1,b,A) = (q2,λ) · δ(q2,b,A) = (q2,λ). F = {q2} (la pila puede tener A de sobra).</p>
<p align="center"><img src="../img/ej3-g2b.svg" alt="Grafo ej3-g2b"></p>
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
<td>z0</td>
<td>AAz0</td>
<td>q0</td>
</tr>
<tr>
<td>q0</td>
<td>a</td>
<td>A</td>
<td>AAA</td>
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
<td>q2 *</td>
</tr>
<tr>
<td>q2</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>q2 *</td>
</tr>
</tbody>
</table>
<p><em>F = {q2} · modo T · determinista</em></p>
<p><strong>c) |w|ₐ = |w|_b</strong> (determinista, <strong>modo N</strong>, un estado). Contador con signo:
δ(q,a,z0) = (q,Az0) · δ(q,a,A) = (q,AA) · δ(q,a,B) = (q,λ) · δ(q,b,z0) = (q,Bz0) · δ(q,b,B) = (q,BB) · δ(q,b,A) = (q,λ) · δ(q,c,λ) = (q,λ). Acepta con la pila en z0.</p>
<p align="center"><img src="../img/ej3-g2c.svg" alt="Grafo ej3-g2c"></p>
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
<td>Bz0</td>
<td>q</td>
</tr>
<tr>
<td>q</td>
<td>b</td>
<td>B</td>
<td>BB</td>
<td>q</td>
</tr>
<tr>
<td>q</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>q</td>
</tr>
<tr>
<td>q</td>
<td>c</td>
<td>λ</td>
<td>λ</td>
<td>q</td>
</tr>
</tbody>
</table>
<p><em>F = {∅} · modo N</em></p>
<p><strong>d) aⁿbᵐ, n ≠ m</strong> (determinista, con <strong>marca de fondo</strong>). La 1.ª a apila X y las demás A. Así, al sacar X se sabe que n = m &quot;hasta ahora&quot;.
δ(q0,a,z0) = (qa,Xz0) · δ(qa,a,X) = (qa,AX) · δ(qa,a,A) = (qa,AA) · δ(qa,b,A) = (r1,λ) · δ(qa,b,X) = (r0,λ) · δ(r1,b,A) = (r1,λ) · δ(r1,b,X) = (r0,λ) · δ(r0,b,z0) = (r2,z0) · δ(q0,b,z0) = (r2,z0) · δ(r2,b,z0) = (r2,z0).
F = {qa, r1, r2}: qa (solo a's, n &gt; 0 = m), r1 (quedan A: n &gt; m), r2 (sobran b: m &gt; n). r0 (n = m) no es final.</p>
<p align="center"><img src="../img/ej3-g2d.svg" alt="Grafo ej3-g2d"></p>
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
<td>z0</td>
<td>Xz0</td>
<td>qa *</td>
</tr>
<tr>
<td>qa</td>
<td>a</td>
<td>X</td>
<td>AX</td>
<td>qa *</td>
</tr>
<tr>
<td>qa</td>
<td>a</td>
<td>A</td>
<td>AA</td>
<td>qa *</td>
</tr>
<tr>
<td>qa</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>r1 *</td>
</tr>
<tr>
<td>qa</td>
<td>b</td>
<td>X</td>
<td>λ</td>
<td>r0</td>
</tr>
<tr>
<td>r1</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>r1 *</td>
</tr>
<tr>
<td>r1</td>
<td>b</td>
<td>X</td>
<td>λ</td>
<td>r0</td>
</tr>
<tr>
<td>r0</td>
<td>b</td>
<td>z0</td>
<td>z0</td>
<td>r2 *</td>
</tr>
<tr>
<td>q0</td>
<td>b</td>
<td>z0</td>
<td>z0</td>
<td>r2 *</td>
</tr>
<tr>
<td>r2</td>
<td>b</td>
<td>z0</td>
<td>z0</td>
<td>r2 *</td>
</tr>
</tbody>
</table>
<p><em>F = {qa, r1, r2} · modo T · determinista</em></p>
<p><strong>e) ab(ab)ⁿb(ba)ⁿ</strong> (determinista). Se apila una X por cada &quot;ab&quot; y se saca una por cada &quot;ba&quot;.
δ(q0,a,z0) = (q1,z0) · δ(q1,b,z0) = (q2,z0) · δ(q2,a,z0) = (q3,Xz0) · δ(q2,a,X) = (q3,XX) · δ(q3,b,X) = (q2,X) · δ(q2,b,z0) = (q4,z0) · δ(q2,b,X) = (q4,X) · δ(q4,b,X) = (q5,λ) · δ(q5,a,λ) = (q4,λ) · δ(q4,λ,z0) = (f,z0). F = {f}.</p>
<p align="center"><img src="../img/ej3-g2e.svg" alt="Grafo ej3-g2e"></p>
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
<td>z0</td>
<td>z0</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>b</td>
<td>z0</td>
<td>z0</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>a</td>
<td>z0</td>
<td>Xz0</td>
<td>q3</td>
</tr>
<tr>
<td>q2</td>
<td>a</td>
<td>X</td>
<td>XX</td>
<td>q3</td>
</tr>
<tr>
<td>q3</td>
<td>b</td>
<td>X</td>
<td>X</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>b</td>
<td>z0</td>
<td>z0</td>
<td>q4</td>
</tr>
<tr>
<td>q2</td>
<td>b</td>
<td>X</td>
<td>X</td>
<td>q4</td>
</tr>
<tr>
<td>q4</td>
<td>b</td>
<td>X</td>
<td>λ</td>
<td>q5</td>
</tr>
<tr>
<td>q5</td>
<td>a</td>
<td>λ</td>
<td>λ</td>
<td>q4</td>
</tr>
<tr>
<td>q4</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f *</td>
</tr>
</tbody>
</table>
<p><em>F = {f} · modo T · determinista</em></p>
<p><strong>f) aᵐbⁿcᵖdᵠ, m + n ≥ p + q</strong> (determinista). X por cada a o b; cada c o d saca una X; F = todos los estados (no hace falta vaciar la pila).
δ(q0,a,λ) = (q0,X) · δ(q0,b,λ) = (q1,X) · δ(q1,b,λ) = (q1,X) · δ(q0|q1|q2, c, X) = (q2,λ) · δ(q0|q1|q2|q3, d, X) = (q3,λ). F = {q0,q1,q2,q3}.
(Con ℕ incluyendo el 0. Si una c o d llega con z0 en el tope, p + q &gt; m + n, y como no hay transición, rechaza.)</p>
<p align="center"><img src="../img/ej3-g2f.svg" alt="Grafo ej3-g2f"></p>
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
<td>q0 *</td>
</tr>
<tr>
<td>q0</td>
<td>a</td>
<td>λ</td>
<td>X</td>
<td>q0 *</td>
</tr>
<tr>
<td>q0</td>
<td>b</td>
<td>λ</td>
<td>X</td>
<td>q1 *</td>
</tr>
<tr>
<td>q1</td>
<td>b</td>
<td>λ</td>
<td>X</td>
<td>q1 *</td>
</tr>
<tr>
<td>q0</td>
<td>c</td>
<td>X</td>
<td>λ</td>
<td>q2 *</td>
</tr>
<tr>
<td>q1</td>
<td>c</td>
<td>X</td>
<td>λ</td>
<td>q2 *</td>
</tr>
<tr>
<td>q2</td>
<td>c</td>
<td>X</td>
<td>λ</td>
<td>q2 *</td>
</tr>
<tr>
<td>q0</td>
<td>d</td>
<td>X</td>
<td>λ</td>
<td>q3 *</td>
</tr>
<tr>
<td>q1</td>
<td>d</td>
<td>X</td>
<td>λ</td>
<td>q3 *</td>
</tr>
<tr>
<td>q2</td>
<td>d</td>
<td>X</td>
<td>λ</td>
<td>q3 *</td>
</tr>
<tr>
<td>q3</td>
<td>d</td>
<td>X</td>
<td>λ</td>
<td>q3 *</td>
</tr>
</tbody>
</table>
<p><em>F = {q0, q1, q2, q3} · modo T · determinista</em></p>
<p><strong>g) |w|₁ &gt; |w|₀ &gt; 0</strong> (determinista). Contador con signo + saber si ya hubo un 0 + marcas de fondo X (positivo) e Y (negativo) para saber cuándo el contador vuelve a 0:</p>
<ul>
<li>s0 (sin 0, contador 0): 1 → δ(s0,1,z0) = (sp,Xz0); 0 → δ(s0,0,z0) = (tn,Yz0)</li>
<li>sp (sin 0, positivo): δ(sp,1,X) = (sp,UX), δ(sp,1,U) = (sp,UU), δ(sp,0,U) = (tp,λ), δ(sp,0,X) = (t0,λ)</li>
<li>t0 (con 0, contador 0): δ(t0,1,z0) = (tp,Xz0), δ(t0,0,z0) = (tn,Yz0)</li>
<li>tp (con 0, positivo): δ(tp,1,X) = (tp,UX), δ(tp,1,U) = (tp,UU), δ(tp,0,U) = (tp,λ), δ(tp,0,X) = (t0,λ)</li>
<li>tn (con 0, negativo): δ(tn,0,Y) = (tn,DY), δ(tn,0,D) = (tn,DD), δ(tn,1,D) = (tn,λ), δ(tn,1,Y) = (t0,λ)</li>
<li>F = {tp}</li>
</ul>
<p align="center"><img src="../img/ej3-g2g.svg" alt="Grafo ej3-g2g"></p>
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
<td>s0</td>
</tr>
<tr>
<td>s0</td>
<td>1</td>
<td>z0</td>
<td>Xz0</td>
<td>sp</td>
</tr>
<tr>
<td>s0</td>
<td>0</td>
<td>z0</td>
<td>Yz0</td>
<td>tn</td>
</tr>
<tr>
<td>sp</td>
<td>1</td>
<td>X</td>
<td>UX</td>
<td>sp</td>
</tr>
<tr>
<td>sp</td>
<td>1</td>
<td>U</td>
<td>UU</td>
<td>sp</td>
</tr>
<tr>
<td>sp</td>
<td>0</td>
<td>U</td>
<td>λ</td>
<td>tp *</td>
</tr>
<tr>
<td>sp</td>
<td>0</td>
<td>X</td>
<td>λ</td>
<td>t0</td>
</tr>
<tr>
<td>t0</td>
<td>1</td>
<td>z0</td>
<td>Xz0</td>
<td>tp *</td>
</tr>
<tr>
<td>t0</td>
<td>0</td>
<td>z0</td>
<td>Yz0</td>
<td>tn</td>
</tr>
<tr>
<td>tp</td>
<td>1</td>
<td>X</td>
<td>UX</td>
<td>tp *</td>
</tr>
<tr>
<td>tp</td>
<td>1</td>
<td>U</td>
<td>UU</td>
<td>tp *</td>
</tr>
<tr>
<td>tp</td>
<td>0</td>
<td>U</td>
<td>λ</td>
<td>tp *</td>
</tr>
<tr>
<td>tp</td>
<td>0</td>
<td>X</td>
<td>λ</td>
<td>t0</td>
</tr>
<tr>
<td>tn</td>
<td>0</td>
<td>Y</td>
<td>DY</td>
<td>tn</td>
</tr>
<tr>
<td>tn</td>
<td>0</td>
<td>D</td>
<td>DD</td>
<td>tn</td>
</tr>
<tr>
<td>tn</td>
<td>1</td>
<td>D</td>
<td>λ</td>
<td>tn</td>
</tr>
<tr>
<td>tn</td>
<td>1</td>
<td>Y</td>
<td>λ</td>
<td>t0</td>
</tr>
</tbody>
</table>
<p><em>F = {tp} · modo T · determinista</em></p>
<p><strong>h) aⁿbᵐ, m = n ∨ m = 2n</strong> (<strong>no determinista</strong>: hay que adivinar la rama).
δ(q0,λ,z0) = (p1,z0) y δ(q0,λ,z0) = (p2,z0)
Rama m = n: δ(p1,a,λ) = (p1,A) · δ(p1,b,A) = (r1,λ) · δ(r1,b,A) = (r1,λ) · δ(r1,λ,z0) = (f,z0) · δ(p1,λ,z0) = (f,z0)
Rama m = 2n: δ(p2,a,λ) = (p2,AA) · δ(p2,b,A) = (r2,λ) · δ(r2,b,A) = (r2,λ) · δ(r2,λ,z0) = (f,z0). F = {f}.</p>
<p align="center"><img src="../img/ej3-g2h.svg" alt="Grafo ej3-g2h"></p>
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
<td>z0</td>
<td>z0</td>
<td>p1</td>
</tr>
<tr>
<td>q0</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>p2</td>
</tr>
<tr>
<td>p1</td>
<td>a</td>
<td>λ</td>
<td>A</td>
<td>p1</td>
</tr>
<tr>
<td>p1</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>r1</td>
</tr>
<tr>
<td>r1</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>r1</td>
</tr>
<tr>
<td>r1</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f *</td>
</tr>
<tr>
<td>p1</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f *</td>
</tr>
<tr>
<td>p2</td>
<td>a</td>
<td>λ</td>
<td>AA</td>
<td>p2</td>
</tr>
<tr>
<td>p2</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>r2</td>
</tr>
<tr>
<td>r2</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>r2</td>
</tr>
<tr>
<td>r2</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f *</td>
</tr>
</tbody>
</table>
<p><em>F = {f} · modo T</em></p>
<p><strong>i) wwᵗ</strong> (no determinista, Jurado Ej. 5.3). Se apila y se adivina la mitad.
δ(q0,a,λ) = (q0,A) · δ(q0,b,λ) = (q0,B) · δ(q0,λ,λ) = (q1,λ) · δ(q1,a,A) = (q1,λ) · δ(q1,b,B) = (q1,λ) · δ(q1,λ,z0) = (f,z0). F = {f}.</p>
<p align="center"><img src="../img/ej3-g2i.svg" alt="Grafo ej3-g2i"></p>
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
<td>λ</td>
<td>B</td>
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
<p><em>F = {f} · modo T</em></p>
<p><strong>j)</strong> (no determinista solo por la aceptación de la 2.ª parte). Por la primera letra se sabe a qué parte pertenece la cadena: a o b, parte 1; c o d, parte 2.
<em>Parte 1 (aⁿ bⁿ bˣ cˣ dᵏ a²ᵏ):</em>
δ(q0,a,z0) = (pa,Az0) · δ(pa,a,A) = (pa,AA) · δ(pa,b,A) = (pb,λ) · δ(pb,b,A) = (pb,λ) · δ(pb,b,z0) = (px,Bz0) · δ(q0,b,z0) = (px,Bz0) · δ(px,b,B) = (px,BB) · δ(px,c,B) = (pc,λ) · δ(pc,c,B) = (pc,λ) · δ(pc,d,z0) = (pd,DDz0) · δ(pd,d,D) = (pd,DDD) · δ(pd,a,D) = (pe,λ) · δ(pe,a,D) = (pe,λ) · δ(pe,λ,z0) = (fin,z0)
<em>Parte 2 (c^(p div 3) dᵖ: cada c apila <strong>tres</strong> D; las d sacan D y pueden sobrar hasta 2):</em>
δ(q0,c,z0) = (s1,DDDz0) · δ(s1,c,D) = (s1,DDDD) · δ(s1,d,D) = (s2,λ) · δ(s2,d,D) = (s2,λ) · δ(s2,λ,z0) = (fin,z0) · δ(s2,d,z0) = (s3,z0) · δ(q0,d,z0) = (s3,z0) · δ(s3,d,z0) = (s4,z0)
F = {fin, s3, s4}: s3 y s4 = &quot;sobraron 1 o 2 d&quot; (p = 3c + 1, 3c + 2).</p>
<p align="center"><img src="../img/ej3-g2j.svg" alt="Grafo ej3-g2j"></p>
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
<td>z0</td>
<td>Az0</td>
<td>pa</td>
</tr>
<tr>
<td>pa</td>
<td>a</td>
<td>A</td>
<td>AA</td>
<td>pa</td>
</tr>
<tr>
<td>pa</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>pb</td>
</tr>
<tr>
<td>pb</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>pb</td>
</tr>
<tr>
<td>pb</td>
<td>b</td>
<td>z0</td>
<td>Bz0</td>
<td>px</td>
</tr>
<tr>
<td>q0</td>
<td>b</td>
<td>z0</td>
<td>Bz0</td>
<td>px</td>
</tr>
<tr>
<td>px</td>
<td>b</td>
<td>B</td>
<td>BB</td>
<td>px</td>
</tr>
<tr>
<td>px</td>
<td>c</td>
<td>B</td>
<td>λ</td>
<td>pc</td>
</tr>
<tr>
<td>pc</td>
<td>c</td>
<td>B</td>
<td>λ</td>
<td>pc</td>
</tr>
<tr>
<td>pc</td>
<td>d</td>
<td>z0</td>
<td>DDz0</td>
<td>pd</td>
</tr>
<tr>
<td>pd</td>
<td>d</td>
<td>D</td>
<td>DDD</td>
<td>pd</td>
</tr>
<tr>
<td>pd</td>
<td>a</td>
<td>D</td>
<td>λ</td>
<td>pe</td>
</tr>
<tr>
<td>pe</td>
<td>a</td>
<td>D</td>
<td>λ</td>
<td>pe</td>
</tr>
<tr>
<td>pe</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>fin *</td>
</tr>
<tr>
<td>q0</td>
<td>c</td>
<td>z0</td>
<td>DDDz0</td>
<td>s1</td>
</tr>
<tr>
<td>s1</td>
<td>c</td>
<td>D</td>
<td>DDDD</td>
<td>s1</td>
</tr>
<tr>
<td>s1</td>
<td>d</td>
<td>D</td>
<td>λ</td>
<td>s2</td>
</tr>
<tr>
<td>s2</td>
<td>d</td>
<td>D</td>
<td>λ</td>
<td>s2</td>
</tr>
<tr>
<td>s2</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>fin *</td>
</tr>
<tr>
<td>s2</td>
<td>d</td>
<td>z0</td>
<td>z0</td>
<td>s3 *</td>
</tr>
<tr>
<td>q0</td>
<td>d</td>
<td>z0</td>
<td>z0</td>
<td>s3 *</td>
</tr>
<tr>
<td>s3</td>
<td>d</td>
<td>z0</td>
<td>z0</td>
<td>s4 *</td>
</tr>
</tbody>
</table>
<p><em>F = {fin, s3, s4} · modo T</em></p>
</details>

---

## Ejercicio 3

> AP: 1 –λ,λ/#→ 2; 2 –0,λ/a→ 2; 2 –1,a/λ→ 3; 3 –1,λ/λ→ 4; 4 –1,a/λ→ 3; 4 –λ,#/λ→ 5 (final). ¿Qué lenguaje reconoce? Reconocer 001111, 00011, 011, 110, λ.

<details>
<summary>Solución - Ejercicio 3</summary>
<p><strong>L = {0ⁿ1²ⁿ / n ≥ 1}</strong>. Desarrollo y trazas en <a href="../01-resumen/02-automatas-de-pila.md#e3">U3.2, E3</a>.
Resultados: 001111 ✓, 00011 ✗, 011 ✓, 110 ✗, λ ✗.</p>
</details>

---

## Ejercicio 4

> Definir completamente un AP para L = {w@wʳ / w ∈ {a,b}⁺}, indicando el modo de aceptación.

<details>
<summary>Solución - Ejercicio 4</summary>
<p><strong>AP = &lt; AE = {a, b, @}, AP = {A, B, z0}, z0, Q = {q0, q1, q2, q3}, q0, F = {q3}, δ &gt;</strong>, aceptación por <strong>estado final (modo T)</strong>:</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>Comentario</th>
</tr>
</thead>
<tbody>
<tr>
<td>δ(q0, a, z0) = (q1, Az0) ; δ(q0, b, z0) = (q1, Bz0)</td>
<td>Primer símbolo: obliga w ≠ λ</td>
</tr>
<tr>
<td>δ(q1, a, λ) = (q1, A) ; δ(q1, b, λ) = (q1, B)</td>
<td>Apilar el resto de w</td>
</tr>
<tr>
<td>δ(q1, @, λ) = (q2, λ)</td>
<td>Mitad: cambiar a comparar</td>
</tr>
<tr>
<td>δ(q2, a, A) = (q2, λ) ; δ(q2, b, B) = (q2, λ)</td>
<td>Comparar con wʳ</td>
</tr>
<tr>
<td>δ(q2, λ, z0) = (q3, z0)</td>
<td>Todo coincidió</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l97.svg" alt="Grafo"></p>
<p>Es <strong>determinista</strong>: el @ marca la mitad, y esa es la diferencia con wwʳ del Ej. 2i.
Traza de ab@ba: (ini,ab@ba,λ) ⊢ (q0,ab@ba,z0) ⊢ (q1,b@ba,Az0) ⊢ (q1,@ba,BAz0) ⊢ (q2,ba,BAz0) ⊢ (q2,a,Az0) ⊢ (q2,λ,z0) ⊢ (q3,λ,z0) ✓</p>
</details>

---

## Ejercicio 5

> AP **deterministas** para los lenguajes del Ej. 1 (se aceptan no determinaciones por aceptación de la cadena vacía).

<details>
<summary>Solución - Ejercicio 5</summary>
<p>Todos verificados como deterministas. Cuando λ ∈ L se usa un estado inicial <strong>s final</strong> del que se sale al leer, así nunca hace falta una λ ambigua.</p>
<p><strong>a) a⁺b⁺</strong>: no usa la pila (es regular). δ(q0,a,z0) = (q1,z0), δ(q1,a,z0) = (q1,z0), δ(q1,b,z0) = (q2,z0), δ(q2,b,z0) = (q2,z0); F = {q2}.</p>
<p align="center"><img src="../img/ej3-g5a.svg" alt="Grafo ej3-g5a"></p>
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
<td>z0</td>
<td>z0</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>a</td>
<td>z0</td>
<td>z0</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>b</td>
<td>z0</td>
<td>z0</td>
<td>q2 *</td>
</tr>
<tr>
<td>q2</td>
<td>b</td>
<td>z0</td>
<td>z0</td>
<td>q2 *</td>
</tr>
</tbody>
</table>
<p><em>F = {q2} · modo T · determinista</em></p>
<p><strong>b) aⁿbᵐcⁿ⁺ᵐ</strong>: X por cada a o b, se saca con c.
δ(s,a,z0) = (q0,Xz0) · δ(q0,a,X) = (q0,XX) · δ(s,b,z0) = (q1,Xz0) · δ(q0,b,X) = (q1,XX) · δ(q1,b,X) = (q1,XX) · δ(q0|q1|q2, c, X) = (q2,λ) · δ(q2,λ,z0) = (f,z0). F = {s, f}.</p>
<p align="center"><img src="../img/ej3-g5b.svg" alt="Grafo ej3-g5b"></p>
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
<td>s *</td>
</tr>
<tr>
<td>s</td>
<td>a</td>
<td>z0</td>
<td>Xz0</td>
<td>q0</td>
</tr>
<tr>
<td>q0</td>
<td>a</td>
<td>X</td>
<td>XX</td>
<td>q0</td>
</tr>
<tr>
<td>s</td>
<td>b</td>
<td>z0</td>
<td>Xz0</td>
<td>q1</td>
</tr>
<tr>
<td>q0</td>
<td>b</td>
<td>X</td>
<td>XX</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>b</td>
<td>X</td>
<td>XX</td>
<td>q1</td>
</tr>
<tr>
<td>q0</td>
<td>c</td>
<td>X</td>
<td>λ</td>
<td>q2</td>
</tr>
<tr>
<td>q1</td>
<td>c</td>
<td>X</td>
<td>λ</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>c</td>
<td>X</td>
<td>λ</td>
<td>q2</td>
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
<p><em>F = {s, f} · modo T · determinista</em></p>
<p><strong>c) aⁿbⁿ⁺ᵐcᵐ, m &gt; 0</strong>: A por a; las b sacan A y, cuando aparece z0, empiezan a apilar B; las c sacan B.
δ(q0,a,z0) = (qa,Az0) · δ(qa,a,A) = (qa,AA) · δ(qa,b,A) = (q1,λ) · δ(q1,b,A) = (q1,λ) · δ(q1,b,z0) = (q2,Bz0) · δ(q0,b,z0) = (q2,Bz0) · δ(q2,b,B) = (q2,BB) · δ(q2,c,B) = (q3,λ) · δ(q3,c,B) = (q3,λ) · δ(q3,λ,z0) = (f,z0). F = {f}.</p>
<p align="center"><img src="../img/ej3-g5c.svg" alt="Grafo ej3-g5c"></p>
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
<td>z0</td>
<td>Az0</td>
<td>qa</td>
</tr>
<tr>
<td>qa</td>
<td>a</td>
<td>A</td>
<td>AA</td>
<td>qa</td>
</tr>
<tr>
<td>qa</td>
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
<td>q1</td>
<td>b</td>
<td>z0</td>
<td>Bz0</td>
<td>q2</td>
</tr>
<tr>
<td>q0</td>
<td>b</td>
<td>z0</td>
<td>Bz0</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>b</td>
<td>B</td>
<td>BB</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>c</td>
<td>B</td>
<td>λ</td>
<td>q3</td>
</tr>
<tr>
<td>q3</td>
<td>c</td>
<td>B</td>
<td>λ</td>
<td>q3</td>
</tr>
<tr>
<td>q3</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f *</td>
</tr>
</tbody>
</table>
<p><em>F = {f} · modo T · determinista</em></p>
<p><strong>d) aⁿbⁿcᵐdᵐ, m &gt; 0</strong>:
δ(q0,a,z0) = (qa,Az0) · δ(qa,a,A) = (qa,AA) · δ(qa,b,A) = (q1,λ) · δ(q1,b,A) = (q1,λ) · δ(q1,c,z0) = (q2,Cz0) · δ(q0,c,z0) = (q2,Cz0) · δ(q2,c,C) = (q2,CC) · δ(q2,d,C) = (q3,λ) · δ(q3,d,C) = (q3,λ) · δ(q3,λ,z0) = (f,z0). F = {f}.</p>
<p align="center"><img src="../img/ej3-g5d.svg" alt="Grafo ej3-g5d"></p>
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
<td>z0</td>
<td>Az0</td>
<td>qa</td>
</tr>
<tr>
<td>qa</td>
<td>a</td>
<td>A</td>
<td>AA</td>
<td>qa</td>
</tr>
<tr>
<td>qa</td>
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
<td>q1</td>
<td>c</td>
<td>z0</td>
<td>Cz0</td>
<td>q2</td>
</tr>
<tr>
<td>q0</td>
<td>c</td>
<td>z0</td>
<td>Cz0</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>c</td>
<td>C</td>
<td>CC</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>d</td>
<td>C</td>
<td>λ</td>
<td>q3</td>
</tr>
<tr>
<td>q3</td>
<td>d</td>
<td>C</td>
<td>λ</td>
<td>q3</td>
</tr>
<tr>
<td>q3</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f *</td>
</tr>
</tbody>
</table>
<p><em>F = {f} · modo T · determinista</em></p>
<p><strong>e) a²ⁿbⁿ</strong>: cada b saca <strong>dos</strong> A (una al leer y otra con λ).
δ(s,a,z0) = (q0,Az0) · δ(q0,a,A) = (q0,AA) · δ(q0,b,A) = (q1,λ) · δ(q1,λ,A) = (q2,λ) · δ(q2,b,A) = (q1,λ) · δ(q2,λ,z0) = (f,z0). F = {s, f}.
(Es determinista: q1 solo tiene la transición λ, y en q2, b se aplica con A y λ con z0.)</p>
<p align="center"><img src="../img/ej3-g5e.svg" alt="Grafo ej3-g5e"></p>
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
<td>s *</td>
</tr>
<tr>
<td>s</td>
<td>a</td>
<td>z0</td>
<td>Az0</td>
<td>q0</td>
</tr>
<tr>
<td>q0</td>
<td>a</td>
<td>A</td>
<td>AA</td>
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
<td>λ</td>
<td>A</td>
<td>λ</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>q1</td>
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
<p><em>F = {s, f} · modo T · determinista</em></p>
<p><strong>f) a²ⁿb⁴ⁿ ∪ a²ⁿ⁺¹bⁿ</strong>: la paridad de las a se conoce <strong>recién al llegar la primera b</strong>, y por eso no se puede decidir antes qué apilar. Solución: apilar <strong>un símbolo por a</strong> (el primero, X, como marca de fondo) y que las b desapilen a distinto ritmo según la paridad.</p>
<ul>
<li>a's: δ(q0,a,z0) = (o,Xz0) · δ(o,a,X) = (e,AX) · δ(o,a,A) = (e,AA) · δ(e,a,A) = (o,AA) (o = cantidad impar, e = par)</li>
<li><strong>Par</strong> (2n símbolos, 4n b): se saca uno <strong>cada dos</strong> b. δ(e,b,A) = (E1,A) · δ(E1,b,A) = (E0,λ) · δ(E1,b,X) = (Ef,λ) · δ(E0,b,A) = (E1,A) · δ(E0,b,X) = (E1,X)</li>
<li><strong>Impar</strong> (2n + 1 símbolos, n b): cada b saca <strong>dos</strong> A y al final queda X. δ(o,b,A) = (O1,λ) · δ(O1,λ,A) = (O2,λ) · δ(O2,b,A) = (O1,λ) · δ(O2,λ,X) = (Of,X)</li>
<li>F = {Ef, Of}</li>
</ul>
<p align="center"><img src="../img/ej3-g5f.svg" alt="Grafo ej3-g5f"></p>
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
<td>z0</td>
<td>Xz0</td>
<td>o</td>
</tr>
<tr>
<td>o</td>
<td>a</td>
<td>X</td>
<td>AX</td>
<td>e</td>
</tr>
<tr>
<td>o</td>
<td>a</td>
<td>A</td>
<td>AA</td>
<td>e</td>
</tr>
<tr>
<td>e</td>
<td>a</td>
<td>A</td>
<td>AA</td>
<td>o</td>
</tr>
<tr>
<td>e</td>
<td>b</td>
<td>A</td>
<td>A</td>
<td>E1</td>
</tr>
<tr>
<td>E1</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>E0</td>
</tr>
<tr>
<td>E1</td>
<td>b</td>
<td>X</td>
<td>λ</td>
<td>Ef *</td>
</tr>
<tr>
<td>E0</td>
<td>b</td>
<td>A</td>
<td>A</td>
<td>E1</td>
</tr>
<tr>
<td>E0</td>
<td>b</td>
<td>X</td>
<td>X</td>
<td>E1</td>
</tr>
<tr>
<td>o</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>O1</td>
</tr>
<tr>
<td>O1</td>
<td>λ</td>
<td>A</td>
<td>λ</td>
<td>O2</td>
</tr>
<tr>
<td>O2</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>O1</td>
</tr>
<tr>
<td>O2</td>
<td>λ</td>
<td>X</td>
<td>X</td>
<td>Of *</td>
</tr>
</tbody>
</table>
<p><em>F = {Ef, Of} · modo T · determinista</em></p>
</details>

---

## Ejercicio 6

> CFG para los lenguajes del Ej. 2 (excepto g).

<details>
<summary>Solución - Ejercicio 6</summary>
<p>a) S ::= aSb | aTb, T ::= bTa | ba
b) Cada a aporta 0, 1 o 2 b, y hay que garantizar m ≥ 2. Se usa un VN por &quot;cuántas b faltan como mínimo&quot;:
S ::= aS | aRb | aXbb (faltan 2) · R ::= aR | aXb | aXbb (falta 1) · X ::= aX | aXb | aXbb | λ (libre)
c) S ::= aSbS | bSaS | cS | λ
d) S ::= aSb | A | B, A ::= aA | a, B ::= bB | b
e) S ::= abT, T ::= abTba | b
f) S ::= aSd | aS | X | Y
X ::= aXc | aX | V (las d ya están; las a se emparejan con c)
Y ::= bYd | bY | V (las a ya están; las b se emparejan con d)
V ::= bVc | bV | λ (las b con las c)
Las a y b <strong>sobrantes</strong> se generan libremente (aS, aX, bY, bV), porque m + n ≥ p + q.
h) S ::= A | B, A ::= aAb | λ, B ::= aBbb | λ
i) S ::= aSa | bSb | λ
j) S ::= P | Q
P ::= XY, X ::= aXb | Z, Z ::= bZc | bc, Y ::= dYaa | daa
Q ::= cRddd | d | dd, R ::= cRddd | λ | d | dd (p = 3·(c's) + 0, 1 o 2, con p ≥ 1)</p>
</details>

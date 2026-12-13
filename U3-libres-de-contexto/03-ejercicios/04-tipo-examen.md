# Ejercicios tipo examen — U3 Lenguajes independientes del contexto

> Consignas reales de finales y coloquios (4/8/25, 14/7/25, Coloquio 2025) y variantes en el mismo formato.
> **Pila:** arranca **vacía**; todo AP empieza con ini –λ, λ/z0→ (carga del fondo). Está en los grafos y cuadros; en las listas de δ(...) del texto se omite.

---

## Ejercicio 4.1

**Tipo:** operaciones con gramáticas *(Final 4/8/25, ej. 1)*

Se tienen las gramáticas CF G1 = <S1, VT1, VN1, P1> que genera L1 y G2 = <S2, VT2, VN2, P2> que genera L2, con VN1 ∩ VN2 = ∅. Obtener la gramática para generar (L1 ∪ L2)\*.

<details>
<summary>Solución - Ejercicio 4.1</summary>
<p>Con S ∉ VN1 ∪ VN2 nuevo:</p>
<p>G = &lt; S, VT1 ∪ VT2, VN1 ∪ VN2 ∪ {S}, P1 ∪ P2 ∪ { S ::= S1S | S2S | λ } &gt;</p>
<p>Justificación: S ⇒* X1X2…Xk, con cada Xi ∈ {S1, S2} y k ≥ 0, y cada Xi genera una palabra de L1 o de L2. Esto es exactamente (L1 ∪ L2)ᵏ, y la unión sobre k da la clausura.</p>
<ul>
<li>VN1 ∩ VN2 = ∅ garantiza que las derivaciones de S1 y de S2 no se mezclan.</li>
<li>S es <strong>nuevo</strong> para no agregar producciones a S1 o S2, que podrían aparecer en el medio de otras producciones.</li>
<li>Forma equivalente en dos pasos: U ::= S1 | S2 (unión) y S ::= US | λ (clausura).</li>
</ul>
</details>

---

## Ejercicio 4.2

**Tipo:** teoría *(Final 4/8/25, ej. 2)*

¿Qué característica/s distintiva/s tiene un AP que reconoce un lenguaje tipo 3?

<details>
<summary>Solución - Ejercicio 4.2</summary>
<p>Un lenguaje tipo 3 tiene un AF, y cualquier AF se transforma en un AP que <strong>no usa la pila</strong>: cada transición p –a→ q pasa a ser δ(p, a, z0) = (q, z0). Entonces:</p>
<ul>
<li><strong>No necesita la pila</strong>: siempre se puede construir uno que deje z0 fija. Toda la información está en los estados, que son finitos: memoria <strong>acotada</strong>.</li>
<li>Puede ser <strong>determinista</strong> (todo regular tiene AFD), y acepta por <strong>estado final</strong> (modo T).</li>
<li>Si un AP necesita la pila de verdad, es decir, crece sin cota con la entrada, el lenguaje no es regular.</li>
</ul>
<p>Ejemplo: para a*b, δ(q0,a,z0) = (q0,z0), δ(q0,b,z0) = (q1,z0), F = {q1}.
Matiz: un AP que reconoce un tipo 3 <strong>puede</strong> usar la pila, pero siempre existe uno equivalente que no la usa.</p>
<p align="center"><img src="../img/ej3-x42.svg" alt="Grafo ej3-x42"></p>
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
<td>q0</td>
</tr>
<tr>
<td>q0</td>
<td>b</td>
<td>z0</td>
<td>z0</td>
<td>q1 *</td>
</tr>
</tbody>
</table>
<p><em>F = {q1} · modo T</em></p>
</details>

---

## Ejercicio 4.3

**Tipo:** lenguaje → autómata + gramática *(Final 4/8/25, ej. 5)*

Dar un autómata y una gramática acordes para:
L = {ω ∈ {a,b,c,d}\* / ω = aʳbᑫcᶻdʰ, r = q + z + h **ó** r = 2z + 1; r ≥ 1, q ≥ 1, z > 0, h > 0}

<details>
<summary>Pista</summary>
<p>&quot;Acorde&quot; quiere decir del tipo del lenguaje. Las dos condiciones exigen contar sin cota, así que no es regular: es CF. Cada rama es CF y la unión de CF es CF.</p>
</details>

<details>
<summary>Solución - Ejercicio 4.3</summary>
<p><strong>Tipo:</strong> L es <strong>tipo 2</strong> (CF, no regular): en la rama 1 hay que comparar r con q + z + h sin cota.</p>
<p><strong>Gramática</strong> (unión de las dos ramas):</p>
<pre><code>S ::= A | B
— rama 1: r = q + z + h  (las a de afuera hacia adentro con d, c y b)
A ::= aAd | aCd
C ::= aCc | aDc
D ::= aDb | ab
— rama 2: r = 2z + 1  (una a suelta, y cada c con dos a; las b y d libres)
B ::= a X F
X ::= aaXc | aaPc
P ::= bP | b
F ::= dF | d
</code></pre>
<p>Rama 2: B ⇒ a·(aa)ᶻ bᑫ cᶻ·dʰ, con z, q, h ≥ 1. Son 2z + 1 a's ✓.</p>
<p><strong>AP</strong> (no determinista: elige la rama con λ al principio; acepta en modo T, F = {f, td}):</p>
<table>
<thead>
<tr>
<th>Transición</th>
<th>Comentario</th>
</tr>
</thead>
<tbody>
<tr>
<td>δ(ini, λ, λ) = (i, z0)</td>
<td>Carga z0: la pila arranca vacía</td>
</tr>
<tr>
<td>δ(i, λ, z0) = (p, z0) ; δ(i, λ, z0) = (r, z0)</td>
<td>Adivinar la rama</td>
</tr>
<tr>
<td>δ(p, a, λ) = (p, A)</td>
<td>Rama 1: apilar una A por a</td>
</tr>
<tr>
<td>δ(p, b, A) = (qb, λ) ; δ(qb, b, A) = (qb, λ)</td>
<td>Cada b desapila</td>
</tr>
<tr>
<td>δ(qb, c, A) = (qc, λ) ; δ(qc, c, A) = (qc, λ)</td>
<td>Cada c desapila</td>
</tr>
<tr>
<td>δ(qc, d, A) = (qd, λ) ; δ(qd, d, A) = (qd, λ)</td>
<td>Cada d desapila</td>
</tr>
<tr>
<td>δ(qd, λ, z0) = (f, z0)</td>
<td>Pila vacía: r = q + z + h</td>
</tr>
<tr>
<td>δ(r, a, λ) = (s1, λ)</td>
<td>Rama 2: la a &quot;suelta&quot;</td>
</tr>
<tr>
<td>δ(s1, a, λ) = (s2, λ) ; δ(s2, a, λ) = (s1, A)</td>
<td>Una A cada dos a</td>
</tr>
<tr>
<td>δ(s1, b, A) = (tb, A) ; δ(tb, b, λ) = (tb, λ)</td>
<td>b libres (exige z ≥ 1)</td>
</tr>
<tr>
<td>δ(tb, c, A) = (tc, λ) ; δ(tc, c, A) = (tc, λ)</td>
<td>Cada c desapila una A</td>
</tr>
<tr>
<td>δ(tc, d, z0) = (td, z0) ; δ(td, d, λ) = (td, λ)</td>
<td>Con la pila vacía, d libres</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej3-x43.svg" alt="Grafo ej3-x43"></p>
<p>Verificado por fuerza bruta (AP y gramática) contra el lenguaje hasta longitud 11.
Ejemplos: aaabcd (r = 3 = 1 + 1 + 1) ✓ por la rama 1. aaabbcd (r = 3 = 2·1 + 1) ✓ por la rama 2. aabcd ✗.</p>
</details>

---

## Ejercicio 4.4

**Tipo:** operaciones + V/F *(Final 14/7/25, ej. 2.b)*

Se tienen las CFG G1, G2, G3 con VN disjuntos.
i) Obtener la gramática para generar L1·L2·L3.
ii) ¿Es posible afirmar que el complemento de L1 es del mismo tipo que L1? Justificar.

<details>
<summary>Solución - Ejercicio 4.4</summary>
<p>i) G = &lt; S4, VT1 ∪ VT2 ∪ VT3, VN1 ∪ VN2 ∪ VN3 ∪ {S4}, P1 ∪ P2 ∪ P3 ∪ {S4 ::= S1S2S3} &gt;. Los VN tienen que ser <strong>disjuntos de a pares</strong>.</p>
<p>ii) <strong>No.</strong> L1 lo genera una CFG, pero eso no dice si L1 es regular o CF no regular.</p>
<ul>
<li>Si L1 es regular, el complemento <strong>sí</strong> es regular: se completa su AFD y se intercambian los finales (hacé el dibujo).</li>
<li>Si L1 es CF no regular, <strong>no está garantizado</strong>. Los CFL no son cerrados bajo ∩ (aⁿbⁿcᵐ ∩ aᵐbⁿcⁿ = aⁿbⁿcⁿ), y como L1 ∩ L2 = ¬(¬L1 ∪ ¬L2) y la unión sí es cerrada, si el complemento fuera cerrado también lo sería la intersección. Absurdo.</li>
<li>Por lo tanto no se puede <strong>afirmar</strong>. Puede pasar o no: el complemento de aⁿbⁿ es CF, el de otros CFL no.</li>
</ul>
</details>

---

## Ejercicio 4.5

**Tipo:** V/F *(Coloquio 2025, 1.b)*

"Las CFG pueden o no generar CFL."

<details>
<summary>Solución - Ejercicio 4.5</summary>
<p><strong>Verdadero.</strong> Una CFG también puede generar un <strong>lenguaje regular</strong>. Ejemplo: S ::= AB, A ::= aA | a, B ::= bB | b es CF (S ::= AB tiene dos VN) y genera a⁺b⁺, que es regular (tiene ER). Por la jerarquía, todo regular es CF, pero se clasifica en el tipo más restrictivo.</p>
</details>

---

## Ejercicio 4.6

**Tipo:** lenguaje → AP determinista + CFG + Chomsky *(estilo 1.er parcial)*

L = {aⁿbᵐ / n ≥ 1, m = n div 2}. Ejemplos: a, aab, aaab, aaaabb ∈ L; ab, aabb ∉ L.

<details>
<summary>Solución - Ejercicio 4.6</summary>
<p><strong>Clasificación:</strong> tipo 2. La cantidad de b depende de n sin cota (bombeo con a²ᵏbᵏ).
<strong>CFG:</strong> n = 2m o n = 2m + 1: <strong>S ::= aaRb | a, R ::= aaRb | a | λ</strong>.
<strong>APD</strong> (modo T, F = {o1, f}): apilar una X cada <strong>dos</strong> a; desapilar una X por b.
δ(q0,a,z0) = (o1,z0) (o1 = leí exactamente una a; es final porque a ∈ L) · δ(o1,a,z0) = (e,Xz0) · δ(e,a,X) = (o,X) · δ(o,a,X) = (e,XX) · δ(o,b,X) = (p,λ) · δ(e,b,X) = (p,λ) · δ(p,b,X) = (p,λ) · δ(p,λ,z0) = (f,z0).
Es <strong>determinista</strong>: en p, λ solo se aplica con z0 en el tope y b solo con X. Separar o1 (n = 1) de o (n impar ≥ 3) evita tener que preguntar por z0 con λ en o.</p>
<p align="center"><img src="../img/ej3-x46.svg" alt="Grafo ej3-x46"></p>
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
<td>o1 *</td>
</tr>
<tr>
<td>o1</td>
<td>a</td>
<td>z0</td>
<td>Xz0</td>
<td>e</td>
</tr>
<tr>
<td>e</td>
<td>a</td>
<td>X</td>
<td>X</td>
<td>o</td>
</tr>
<tr>
<td>o</td>
<td>a</td>
<td>X</td>
<td>XX</td>
<td>e</td>
</tr>
<tr>
<td>o</td>
<td>b</td>
<td>X</td>
<td>λ</td>
<td>p</td>
</tr>
<tr>
<td>e</td>
<td>b</td>
<td>X</td>
<td>λ</td>
<td>p</td>
</tr>
<tr>
<td>p</td>
<td>b</td>
<td>X</td>
<td>λ</td>
<td>p</td>
</tr>
<tr>
<td>p</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f *</td>
</tr>
</tbody>
</table>
<p><em>F = {o1, f} · modo T · determinista</em></p>
</details>

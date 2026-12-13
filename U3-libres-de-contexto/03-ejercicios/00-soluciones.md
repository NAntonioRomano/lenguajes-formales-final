# Soluciones — U3-libres-de-contexto

> Todas las soluciones de `03-ejercicios/` en un solo lugar. Abrí solo después de intentar.

## Básicos ([01-basicos.md](./01-basicos.md))

<details>
<summary>Solución - Ejercicio 1.1</summary>
<p>lm: S ⇒ AB ⇒ aAB ⇒ aaB ⇒ aabB ⇒ aabb
rm: S ⇒ AB ⇒ AbB ⇒ Abb ⇒ aAbb ⇒ aabb</p>
<pre><code>        S
      /   \
     A     B
    / \   / \
   a   A b   B
       |     |
       a     b
</code></pre>
<p>Genera <strong>a⁺b⁺, que es regular (tipo 3)</strong>, aunque la gramática sea CF (Coloquio 2025, 1b).</p>
</details>

<details>
<summary>Solución - Ejercicio 1.2</summary>
<p>aaabbb: (ini,aaabbb,λ) ⊢ (q0,aaabbb,z0) ⊢ (q1,aabbb,Az0) ⊢ (q1,abbb,AAz0) ⊢ (q1,bbb,AAAz0) ⊢ (q2,bb,AAz0) ⊢ (q2,b,Az0) ⊢ (q2,λ,z0) ⊢ (q3,λ,z0). <strong>Acepta.</strong>
aabbb: … ⊢ (q2,b,z0) ⊢ (q3,b,z0). Queda una b sin leer y no hay transición: <strong>rechaza.</strong></p>
</details>

<details>
<summary>Solución - Ejercicio 1.3</summary>
<p>a) S ::= aSbbb | λ
b) S ::= aSb | acb
c) S ::= aSb | Sb | λ. Se puede escribir sin ambigüedad: S ::= aSb | B, B ::= bB | λ.</p>
</details>

<details>
<summary>Solución - Ejercicio 1.4</summary>
<p><strong>No.</strong> En el estado q con A en el tope están definidas δ(q, λ, A) <strong>y</strong> δ(q, a, A) (y δ(q, b, A)): el AP puede elegir entre moverse sin leer o leer.</p>
<p align="center"><img src="../img/ej3-b14.svg" alt="Grafo ej3-b14"></p>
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
<td>b</td>
<td>A</td>
<td>λ</td>
<td>p</td>
</tr>
<tr>
<td>q</td>
<td>λ</td>
<td>A</td>
<td>A</td>
<td>r</td>
</tr>
</tbody>
</table>
<p><em>F = {∅} · modo T</em></p>
</details>

<details>
<summary>Solución - Ejercicio 1.5</summary>
<p>G = &lt; {a, b, c, d}, {S, S1, T}, S, {S ::= S1T, S1 ::= aS1 | b, T ::= cTd | λ} &gt;. L = a*b·cⁿdⁿ.</p>
</details>

## Intermedios ([02-intermedios.md](./02-intermedios.md))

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

<details>
<summary>Solución - Ejercicio 2.3</summary>
<p>CFG: <strong>S ::= (S)S | λ</strong>.
AP de un solo estado en <strong>modo N</strong>: δ(q, (, λ) = (q, X); δ(q, ), X) = (q, λ). Acepta si al final la pila tiene solo z0. Una &quot;)&quot; con z0 en el tope no tiene transición, así que rechaza &quot;)(&quot;.</p>
</details>

<details>
<summary>Solución - Ejercicio 2.4</summary>
<p>q0 –λ,λ/E→ q1; q1: λ,E/E+T · λ,E/T · λ,T/a · a,a/λ · +,+/λ; q1 –λ,z0/λ→ q2.
(ini,a+a,λ) ⊢ (q0,a+a,z0) ⊢ (q1,a+a,Ez0) ⊢ (q1,a+a,E+Tz0) ⊢ (q1,a+a,T+Tz0) ⊢ (q1,a+a,a+Tz0) ⊢ (q1,+a,+Tz0) ⊢ (q1,a,Tz0) ⊢ (q1,a,az0) ⊢ (q1,λ,z0) ⊢ (q2,λ,λ) ✓
Ojo: con la recursión por izquierda (E ::= E + T), el AP podría expandir E → E+T <strong>infinitas veces</strong>. Como es no determinista, &quot;elige bien&quot;, pero una implementación real se colgaría. Ese es el motivo de eliminar la recursión por izquierda en el análisis descendente (📘 Jurado §5.4.1).</p>
</details>

## Avanzados ([03-avanzados.md](./03-avanzados.md))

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

<details>
<summary>Solución - Ejercicio 3.3</summary>
<p>Supongamos L CF con constante n. z = aⁿbⁿ⁺¹cⁿ⁺² ∈ L. |vwx| ≤ n, así que vwx no toca a la vez a's y c's. Si v o x mezclan símbolos, con i = 2 se rompe el orden. Si no:</p>
<ul>
<li>Si vx <strong>no contiene c</strong>, contiene a o b. Con i = 2 crecen las a o las b: si crecen las b, j ≥ n + 2 = k, y falla j &lt; k. Si solo crecen las a, i ≥ n + 1 = j, y falla i &lt; j.</li>
<li>Si vx <strong>contiene c</strong>, no contiene a. Con i = 0: si alguna b se va, j ≤ n = i, y falla i &lt; j. Si solo bajan las c, k ≤ n + 1 = j, y falla j &lt; k.</li>
</ul>
<p>En todos los casos sale de L. <strong>No es CF.</strong></p>
</details>

## Tipo examen ([04-tipo-examen.md](./04-tipo-examen.md))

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

<details>
<summary>Solución - Ejercicio 4.5</summary>
<p><strong>Verdadero.</strong> Una CFG también puede generar un <strong>lenguaje regular</strong>. Ejemplo: S ::= AB, A ::= aA | a, B ::= bB | b es CF (S ::= AB tiene dos VN) y genera a⁺b⁺, que es regular (tiene ER). Por la jerarquía, todo regular es CF, pero se clasifica en el tipo más restrictivo.</p>
</details>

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

## Guía de TP ([05-guia-tp.md](./05-guia-tp.md))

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

<details>
<summary>Solución - Ejercicio 3</summary>
<p><strong>L = {0ⁿ1²ⁿ / n ≥ 1}</strong>. Desarrollo y trazas en <a href="../01-resumen/02-automatas-de-pila.md#e3">U3.2, E3</a>.
Resultados: 001111 ✓, 00011 ✗, 011 ✓, 110 ✗, λ ✗.</p>
</details>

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

## Práctica adicional ([06-practica-adicional.md](./06-practica-adicional.md))

<details>
<summary>Solución - Ej 1</summary>
<p>Es un <strong>AFND</strong>: 3 con b va a {2, 3} y 4 con b va a {1, 2}.</p>
<p align="center"><img src="../img/ej3-ad1.svg" alt="Grafo ej3-ad1"></p>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ 1</td>
<td>{2}</td>
<td>{3}</td>
</tr>
<tr>
<td>2</td>
<td>{4}</td>
<td></td>
</tr>
<tr>
<td>3</td>
<td></td>
<td>{3, 2}</td>
</tr>
<tr>
<td>* 4</td>
<td></td>
<td>{2, 1}</td>
</tr>
</tbody>
</table>
<p><strong>a)</strong> Se agrega un sumidero T: δ(2, b) = T, δ(3, a) = T, δ(4, a) = T, δ(T, a) = δ(T, b) = T. Sigue siendo AFND, pero ahora tiene transiciones para todo (estado, símbolo).</p>
<p align="center"><img src="../img/ej3-ad1a.svg" alt="Grafo ej3-ad1a"></p>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ 1</td>
<td>{2}</td>
<td>{3}</td>
</tr>
<tr>
<td>2</td>
<td>{4}</td>
<td>{T}</td>
</tr>
<tr>
<td>3</td>
<td>{T}</td>
<td>{3, 2}</td>
</tr>
<tr>
<td>* 4</td>
<td>{T}</td>
<td>{2, 1}</td>
</tr>
<tr>
<td>T</td>
<td>{T}</td>
<td>{T}</td>
</tr>
</tbody>
</table>
<p><strong>b)</strong> Subconjuntos:</p>
<table>
<thead>
<tr>
<th>AFD</th>
<th>conjunto</th>
<th>a</th>
<th>b</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ D0</td>
<td>{1}</td>
<td>D1</td>
<td>D2</td>
</tr>
<tr>
<td>D1</td>
<td>{2}</td>
<td>D3</td>
<td>∅</td>
</tr>
<tr>
<td>D2</td>
<td>{3}</td>
<td>∅</td>
<td>D4</td>
</tr>
<tr>
<td>* D3</td>
<td>{4}</td>
<td>∅</td>
<td>D5</td>
</tr>
<tr>
<td>D4</td>
<td>{2,3}</td>
<td>D3</td>
<td>D4</td>
</tr>
<tr>
<td>D5</td>
<td>{1,2}</td>
<td>D6</td>
<td>D2</td>
</tr>
<tr>
<td>* D6</td>
<td>{2,4}</td>
<td>D3</td>
<td>D5</td>
</tr>
</tbody>
</table>
<p>Minimización: Π₀ = {{D3, D6}, {D0, D1, D2, D4, D5, ∅}}.</p>
<ul>
<li>{D3, D6}: con a, D3 → ∅ y D6 → D3 (final). Se separan.</li>
<li>En los no finales, con a: D1, D4, D5 van a finales y D0, D2, ∅ no. Π₁ = {D3}, {D6}, {D0, D2, ∅}, {D1, D4, D5}.</li>
<li>Siguiendo, todos se separan (por ejemplo, D1 –b→ ∅ y D4 –b→ D4). <strong>El AFD ya es mínimo</strong>: 7 estados + sumidero.</li>
</ul>
<p><strong>c)</strong> GR (S = 1, A = 2, B = 3, C = 4): <strong>S ::= aA | bB, A ::= aC, B ::= bB | bA, C ::= bA | bS | λ</strong>.
ER: desde 1 se llega a 2 con a o con bb⁺; de 2 a 4 con a; desde 4 se vuelve a 4 con ba (por 2) o con b(a | bb⁺)a (por 1):
<strong>(a | bb⁺) a (ba | b(a | bb⁺)a)*</strong></p>
</details>

<details>
<summary>Solución - Ej 2</summary>
<p>a) <strong>(xx | λ) y* (zzz)⁺</strong>. i ∈ {0, 1}: cero o exactamente dos x.
b) <strong>S ::= xX | yY | zP, X ::= xY, Y ::= yY | zP, P ::= zW, W ::= zV, V ::= zP | λ</strong>
c) Los estados son los VN más el sumidero T:</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>x</th>
<th>y</th>
<th>z</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ S</td>
<td>X</td>
<td>Y</td>
<td>P</td>
</tr>
<tr>
<td>X</td>
<td>Y</td>
<td>T</td>
<td>T</td>
</tr>
<tr>
<td>Y</td>
<td>T</td>
<td>Y</td>
<td>P</td>
</tr>
<tr>
<td>P</td>
<td>T</td>
<td>T</td>
<td>W</td>
</tr>
<tr>
<td>W</td>
<td>T</td>
<td>T</td>
<td>V</td>
</tr>
<tr>
<td>* V</td>
<td>T</td>
<td>T</td>
<td>P</td>
</tr>
<tr>
<td>T</td>
<td>T</td>
<td>T</td>
<td>T</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-06-l93.svg" alt="Grafo"></p>
<p>S y Y no se pueden fusionar: S acepta x y Y no.</p>
</details>

<details>
<summary>Solución - Ej 3</summary>
<p>Análisis bloque por bloque:</p>
<ul>
<li><strong>a:</strong> múltiplo de 2 y de 3, así que <strong>múltiplo de 6</strong>.</li>
<li><strong>b y c:</strong> en L1 van b antes que c; en L2, c antes que b. Para estar en los dos, <strong>no pueden aparecer ambos</strong>: o solo b (múltiplo de 3) o solo c (cualquier cantidad).</li>
<li><strong>d:</strong> cualquiera en L1 y par en L2: <strong>par</strong>.</li>
</ul>
<p><strong>ER: (a⁶)* ((bbb)* | c*) (dd)*</strong>
<strong>GR:</strong>
S ::= aA | bB | cC | dD | λ · A ::= aE · E ::= aF · F ::= aH · H ::= aI · I ::= aS (ciclo de 6 a's)
B ::= bJ · J ::= bK · K ::= bB | dD | λ (b de a tres)
C ::= cC | dD | λ
D ::= dM · M ::= dD | λ (d de a pares)</p>
<p>Se resuelve por bloques: no hace falta el producto de autómatas, aunque también funciona.</p>
</details>

<details>
<summary>Solución - Ej 4</summary>
<p>Con d = cualquier dígito 0–9 (asumiendo listas <strong>no vacías</strong> y que se aceptan ceros a la izquierda):
ER: <strong>( d⁺ ( ; d⁺ )* )</strong>
AFD: q0 –(→ q1; q1 –d→ q2; q2 –d→ q2; q2 –;→ q1; q2 –)→ q3 (final); todo lo demás va al sumidero.
GR: <strong>S ::= ( A, A ::= dB, B ::= dB | ;A | )</strong>
Es <strong>tipo 3</strong>: los paréntesis <strong>no se anidan</strong> (hay un solo par), así que no hace falta pila.
Variante sin ceros a la izquierda: q1 –0→ q4 (el número &quot;0&quot;, que solo puede seguir con ; o )); q1 –1..9→ q2.</p>
<p align="center"><img src="../img/ej3-ad4.svg" alt="Grafo ej3-ad4"></p>
<table>
<thead>
<tr>
<th>δ</th>
<th>(</th>
<th>d</th>
<th>;</th>
<th>)</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>q1</td>
<td></td>
<td>q2</td>
<td></td>
<td></td>
</tr>
<tr>
<td>q2</td>
<td></td>
<td>q2</td>
<td>q1</td>
<td>q3</td>
</tr>
<tr>
<td>* q3</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Solución - Ej 5</summary>
<p><strong>a)</strong> El segundo no tiene q, así que c = 0. Las m son 3a + 1 con a ≥ 1: 4, 7, 10, … Las p son impares ≥ 3 (2b + 1, b ≥ 1) y además ≥ 2: impares ≥ 3.
L = <strong>m(mmm)⁺ p(pp)⁺</strong>, <strong>tipo 3</strong>.
GR: S ::= mA, A ::= mB, B ::= mC, C ::= mH, H ::= mB | pD, D ::= pE, E ::= pF, F ::= pE | λ
AFD: los mismos estados (S, A, B, C, H, D, E, F, con F final) más un sumidero.</p>
<p align="center"><img src="../img/ej3-ad5a.svg" alt="Grafo ej3-ad5a"></p>
<table>
<thead>
<tr>
<th>δ</th>
<th>m</th>
<th>p</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ S</td>
<td>A</td>
<td></td>
</tr>
<tr>
<td>A</td>
<td>B</td>
<td></td>
</tr>
<tr>
<td>B</td>
<td>C</td>
<td></td>
</tr>
<tr>
<td>C</td>
<td>H</td>
<td></td>
</tr>
<tr>
<td>H</td>
<td>B</td>
<td>D</td>
</tr>
<tr>
<td>D</td>
<td></td>
<td>E</td>
</tr>
<tr>
<td>E</td>
<td></td>
<td>F</td>
</tr>
<tr>
<td>* F</td>
<td></td>
<td>E</td>
</tr>
</tbody>
</table>
<p><strong>b)</strong> Las a &quot;de afuera&quot; van con las c (2 por c) y las &quot;de adentro&quot; con las b (1 por cada 3 b). <strong>Tipo 2.</strong>
CFG: <strong>S ::= aaSc | aaTc, T ::= aTbbb | abbb</strong>
APD (modo T): A por cada a; cada <strong>tres</strong> b sacan una A; cada c saca <strong>dos</strong> A.
δ(q0,a,z0) = (q0,Az0) · δ(q0,a,A) = (q0,AA) · δ(q0,b,A) = (b1,λ) · δ(b1,b,A) = (b2,A) · δ(b2,b,A) = (b3,A) · δ(b3,b,A) = (b1,λ) · δ(b3,c,A) = (c1,λ) · δ(c1,λ,A) = (c2,λ) · δ(c2,c,A) = (c1,λ) · δ(c2,λ,z0) = (f,z0). F = {f}.
(La primera b de cada tríada saca la A; b2 y b3 solo cuentan.)</p>
<p align="center"><img src="../img/ej3-ad5b.svg" alt="Grafo ej3-ad5b"></p>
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
<td>b1</td>
</tr>
<tr>
<td>b1</td>
<td>b</td>
<td>A</td>
<td>A</td>
<td>b2</td>
</tr>
<tr>
<td>b2</td>
<td>b</td>
<td>A</td>
<td>A</td>
<td>b3</td>
</tr>
<tr>
<td>b3</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>b1</td>
</tr>
<tr>
<td>b3</td>
<td>c</td>
<td>A</td>
<td>λ</td>
<td>c1</td>
</tr>
<tr>
<td>c1</td>
<td>λ</td>
<td>A</td>
<td>λ</td>
<td>c2</td>
</tr>
<tr>
<td>c2</td>
<td>c</td>
<td>A</td>
<td>λ</td>
<td>c1</td>
</tr>
<tr>
<td>c2</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f *</td>
</tr>
</tbody>
</table>
<p><em>F = {f} · modo T · determinista</em></p>
<p><strong>c)</strong> Solo importa la suma <strong>mod 3</strong>: 1 suma 1, 2 suma 2, 3 suma 0. <strong>Tipo 3.</strong>
AFD: R0 (→, final), R1, R2; δ(Rᵢ, d) = R₍ᵢ₊d₎ mod 3.
GR: R0 ::= 1R1 | 2R2 | 3R0 | λ, R1 ::= 1R2 | 2R0 | 3R1, R2 ::= 1R0 | 2R1 | 3R2.</p>
<p align="center"><img src="../img/ej3-ad5c.svg" alt="Grafo ej3-ad5c"></p>
<table>
<thead>
<tr>
<th>δ</th>
<th>1</th>
<th>2</th>
<th>3</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ * R0</td>
<td>R1</td>
<td>R2</td>
<td>R0</td>
</tr>
<tr>
<td>R1</td>
<td>R2</td>
<td>R0</td>
<td>R1</td>
</tr>
<tr>
<td>R2</td>
<td>R0</td>
<td>R1</td>
<td>R2</td>
</tr>
</tbody>
</table>
<p><strong>d)</strong> p = 3z + q con q ∈ {0, 1, 2}: la cadena es 1³ᶻ⁺ᑫ 2ᑫ 3ᶻ. q está <strong>acotado</strong>, pero z no: hay que emparejar cada <strong>tríada de 1</strong> con un 3. <strong>Tipo 2.</strong>
Chequeo: 111123 → p = 4, q = 1, z = 1 ✓. 11111133 → p = 6, q = 0, z = 2 ✓. 11113 → p = 4 pide un 2: ✗ ✓.
CFG: <strong>S ::= 111R3 | 12 | 1122, R ::= 111R3 | 12 | 1122 | λ</strong> (S excluye p = 0)
AP (modo T): los estados r1, r2, r0 cuentan p mod 3; se apila una X cada tres 1; después se leen exactamente q doses según el resto, y cada 3 saca una X.
δ(q0,1,z0) = (r1,z0) · δ(r1,1,λ) = (r2,λ) · δ(r2,1,λ) = (r0,X) · δ(r0,1,λ) = (r1,λ)
δ(r1,2,λ) = (t1,λ) · δ(r2,2,λ) = (u1,λ) · δ(u1,2,λ) = (t1,λ)
δ(r0,3,X) = (s,λ) · δ(t1,3,X) = (s,λ) · δ(s,3,X) = (s,λ)
δ(r0,λ,z0) = δ(t1,λ,z0) = δ(s,λ,z0) = (f,z0). F = {f}.
No es estrictamente determinista: en r0 con z0 en el tope conviven λ y &quot;leer 1&quot;. Se arregla agregando estados finales que distingan &quot;z0 en el tope&quot;, como en U3 tipo examen 4.6.</p>
<p align="center"><img src="../img/ej3-ad5d.svg" alt="Grafo ej3-ad5d"></p>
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
<td>1</td>
<td>z0</td>
<td>z0</td>
<td>r1</td>
</tr>
<tr>
<td>r1</td>
<td>1</td>
<td>λ</td>
<td>λ</td>
<td>r2</td>
</tr>
<tr>
<td>r2</td>
<td>1</td>
<td>λ</td>
<td>X</td>
<td>r0</td>
</tr>
<tr>
<td>r0</td>
<td>1</td>
<td>λ</td>
<td>λ</td>
<td>r1</td>
</tr>
<tr>
<td>r1</td>
<td>2</td>
<td>λ</td>
<td>λ</td>
<td>t1</td>
</tr>
<tr>
<td>r2</td>
<td>2</td>
<td>λ</td>
<td>λ</td>
<td>u1</td>
</tr>
<tr>
<td>u1</td>
<td>2</td>
<td>λ</td>
<td>λ</td>
<td>t1</td>
</tr>
<tr>
<td>r0</td>
<td>3</td>
<td>X</td>
<td>λ</td>
<td>s</td>
</tr>
<tr>
<td>t1</td>
<td>3</td>
<td>X</td>
<td>λ</td>
<td>s</td>
</tr>
<tr>
<td>s</td>
<td>3</td>
<td>X</td>
<td>λ</td>
<td>s</td>
</tr>
<tr>
<td>r0</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f *</td>
</tr>
<tr>
<td>t1</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f *</td>
</tr>
<tr>
<td>s</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f *</td>
</tr>
</tbody>
</table>
<p><em>F = {f} · modo T</em></p>
</details>

<details>
<summary>Solución - Ej 6</summary>
<p>Procedimiento: tomar el AFD <strong>completamente especificado</strong> y cambiar F por Q − F.</p>
<p><strong>11e</strong> (|w|ₐ = 3n, n ≥ 1, sin aba). Se usa el AFD mínimo de la <a href="../../U2-regulares/03-ejercicios/05-guia-tp.md#ejercicio-11">Práctica 2</a>, que ya incluye el sumidero.
F = {m4, m8, m10} pasa a <strong>F' = {m0, m1, m2, m3, m5, m7, m9, ∅}</strong>. El sumidero (∅ en la tabla de la P2) queda <strong>final</strong>: toda cadena que contiene aba está en el complemento.
L' = cadenas que contienen aba <strong>o</strong> cuya cantidad de a's no es un múltiplo positivo de 3.</p>
<p><strong>11f</strong> (los símbolos en posiciones múltiplo de 3 son 1). AFD completo: p0, p1, p2 (finales) y X (sumidero).
<strong>F' = {X}</strong>: L' = cadenas con <strong>algún 0 en una posición múltiplo de 3</strong>.
ER del complemento: ((0|1)(0|1)1)*(0|1)(0|1)0(0|1)*.</p>
</details>

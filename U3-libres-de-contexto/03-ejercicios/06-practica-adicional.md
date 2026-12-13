# Práctica Adicional — Regulares y libres de contexto (resuelta)

> **Unidades:** U2 + U3 · **Fuente:** `docs/Unidad 3 - CFL/Practica Adicional 1 - Regulares y Libres de Contexto.pdf`
> Es la práctica que **más se parece a los 1.os parciales**: para cada lenguaje, autómata + gramática **del tipo correcto** ("el de menor potencia"). Todo verificado por fuerza bruta.
> **Pila:** arranca **vacía**; todo AP empieza con ini –λ, λ/z0→ (carga del fondo). Está en los grafos y cuadros; en las listas de δ(...) del texto se omite.

---

## Ej 1

> AF: 1 –a→ 2, 1 –b→ 3, 3 –b→ 3, 3 –b→ 2, 2 –a→ 4, 4 –b→ 2, 4 –b→ 1; inicial 1, final 4. a) Completamente especificado b) AFD equivalente minimizado c) Gramática y ER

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

---

## Ej 2

> L = {w ∈ {x,z,y}\* / w = x²ⁱyʲz³ᵏ, j ≥ 0, k ≥ 1, 0 ≤ i ≤ 1}: a) ER b) GR c) AFD completamente especificado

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

---

## Ej 3

> L1 = {a²ⁱb³ʲcᵏdⁿ}, L2 = {a³ʳcˢbᵗd²ˣ} (todos ≥ 0). ER y GR de L = L1 ∩ L2.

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

---

## Ej 4

> Listas de números naturales separados por ";" y entre paréntesis, por ejemplo (13;5;678;90;4567). Autómata y gramática.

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

---

## Ej 5

> Gramática y autómata determinista **de menor potencia** para:
> a) {mᵃp²ᵇ⁺¹q³ᶜ / a ≥ 0, b > 0, 0 ≤ c ≤ 1} ∩ {m³ᵃ⁺¹pᵇ⁺¹ / a, b > 0}
> b) {aʲ⁺²ᵏb³ʲcᵏ / j, k ≥ 1}
> c) L1 = {w ∈ {1,2,3}\* / la suma de los símbolos es divisible por 3}
> d) L2 = {1ᵖ2ᑫ3ᶻ / p ≥ 1, q = p mod 3, z = p div 3}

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

---

## Ej 6

> Complemento de los lenguajes de la Práctica 2, Ej. 11 e) y f), construyendo el AFD.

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

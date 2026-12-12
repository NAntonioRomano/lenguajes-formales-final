# Ejercicios tipo examen — U2 Lenguajes regulares

> Formato de 1.er parcial y de los incisos de "Autómata" del final (4/8/25). Resolvé cada uno completo, como en la hoja del examen.

---

## Ejercicio 4.1

**Tipo:** lenguaje → AFD mínimo + GR + Chomsky *(1P 2025, inciso a)*

L = {w ∈ {a,b}\* / w contiene la subcadena **aa al menos una vez** y la subcadena **bb exactamente una vez**}.
a) Construí un AFD mínimo completamente especificado. b) Dá una GR. c) Clasificá L según Chomsky.

<details>
<summary>Pista</summary>
<p>Hay que recordar tres cosas: si ya vi aa (sí/no), cuántas bb vi (0/1, con un sumidero si aparece una 2.ª), y el último símbolo. Ojo: <strong>bbb contiene bb dos veces</strong> (solapadas).</p>
</details>

<details>
<summary>Solución - Ejercicio 4.1</summary>
<p><strong>a)</strong> Estados = (¿vi aa?, cantidad de bb, último símbolo). Nombres: N = no vi aa, S = sí; 0/1 = cantidad de bb; a/b = último símbolo.</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
<th>significado</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ N0</td>
<td>N0a</td>
<td>N0b</td>
<td>inicio</td>
</tr>
<tr>
<td>N0a</td>
<td>S0a</td>
<td>N0b</td>
<td></td>
</tr>
<tr>
<td>N0b</td>
<td>N0a</td>
<td>N1b</td>
<td></td>
</tr>
<tr>
<td>S0a</td>
<td>S0a</td>
<td>S0b</td>
<td>ya vi aa</td>
</tr>
<tr>
<td>S0b</td>
<td>S0a</td>
<td>S1b</td>
<td></td>
</tr>
<tr>
<td>N1b</td>
<td>N1a</td>
<td>X</td>
<td>ya vi la bb; otra b = 2.ª bb</td>
</tr>
<tr>
<td>N1a</td>
<td>S1a</td>
<td>N1b</td>
<td></td>
</tr>
<tr>
<td>* S1b</td>
<td>S1a</td>
<td>X</td>
<td></td>
</tr>
<tr>
<td>* S1a</td>
<td>S1a</td>
<td>S1b</td>
<td></td>
</tr>
<tr>
<td>X</td>
<td>X</td>
<td>X</td>
<td>sumidero</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-04-l22.svg" alt="Grafo"></p>
<p>Es <strong>mínimo</strong>: 10 estados, verificado con particiones (cada estado tiene un &quot;futuro&quot; distinto). Ejemplos: aabb ✓ (S1b); bbaa ✓; aabbb ✗ (X, porque bbb tiene dos bb); abba ✗ (no hay aa).</p>
<p><strong>b)</strong> GR, un VN por estado; los finales agregan λ:
N0 ::= aN0a | bN0b · N0a ::= aS0a | bN0b · N0b ::= aN0a | bN1b · S0a ::= aS0a | bS0b · S0b ::= aS0a | bS1b · N1b ::= aN1a · N1a ::= aS1a | bN1b · S1b ::= aS1a | λ · S1a ::= aS1a | bS1b | λ
(El sumidero X no hace falta en la gramática.)</p>
<p><strong>c)</strong> <strong>Tipo 3 (regular)</strong>: lo reconoce un AFD, y la gramática dada es regular. Por la jerarquía, también es 2, 1 y 0, pero se clasifica en el tipo <strong>más restrictivo</strong>.</p>
</details>

---

## Ejercicio 4.2

**Tipo:** AFND-λ → AFD mínimo + ER

M = <{q0,q1,q2,q3}, {a,b}, δ, q0, {q3}> con q0 –a→ q1, q0 –λ→ q2, q1 –b→ q0, q2 –a→ q2, q2 –b→ q3, q3 –λ→ q0.
a) AFD equivalente (mostrando clausuras). b) AFD mínimo completamente especificado. c) ER.

<p align="center"><img src="../img/ej2-x42q.svg" alt="Grafo ej2-x42q"></p>

| δ | a | b | λ |
|---|---|---|---|
| → q0 | {q1} |  | {q2} |
| q1 |  | {q0} |  |
| q2 | {q2} | {q3} |  |
| \* q3 |  |  | {q0} |


<details>
<summary>Solución - Ejercicio 4.2</summary>
<p><strong>a)</strong> Clau(q0) = {q0, q2}, Clau(q1) = {q1}, Clau(q2) = {q2}, Clau(q3) = {q3, q0, q2}.</p>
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
<td>{q0,q2}</td>
<td>D1 = Clau({q1,q2}) = {q1,q2}</td>
<td>D2 = Clau({q3}) = {q0,q2,q3}</td>
</tr>
<tr>
<td>D1</td>
<td>{q1,q2}</td>
<td>D3 = {q2}</td>
<td>Clau({q0,q3}) = D2</td>
</tr>
<tr>
<td>* D2</td>
<td>{q0,q2,q3}</td>
<td>D1</td>
<td>D2</td>
</tr>
<tr>
<td>D3</td>
<td>{q2}</td>
<td>D3</td>
<td>D2</td>
</tr>
</tbody>
</table>
<p>Ya está completo (no aparece ∅).</p>
<p><strong>b)</strong> Π₀ = {{D2}, {D0, D1, D3}}. En el bloque no final, con a todos van a {D1, D3} (no finales) y con b todos van a D2. <strong>No se parte.</strong>
AFD mínimo: <strong>A = [D0D1D3]</strong> (inicial), <strong>B = [D2]</strong> (final). A –a→ A, A –b→ B, B –a→ A, B –b→ B.</p>
<p align="center"><img src="../img/ej2-x42.svg" alt="Grafo ej2-x42"></p>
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
<td>→ A = [D0D1D3]</td>
<td>A = [D0D1D3]</td>
<td>B = [D2]</td>
</tr>
<tr>
<td>* B = [D2]</td>
<td>A = [D0D1D3]</td>
<td>B = [D2]</td>
</tr>
</tbody>
</table>
<p><strong>c)</strong> <strong>(a|b)*b</strong>: las cadenas que terminan en b. El AFND &quot;parecía&quot; complicado, pero la minimización muestra que solo importa el último símbolo.</p>
<p><strong>Moraleja:</strong> si el AFD mínimo es mucho más chico, conviene ver qué recuerda cada bloque para encontrar la ER sin ecuaciones.</p>
</details>

---

## Ejercicio 4.3

**Tipo:** V/F justificado *(estilo Final 4/8/25, inciso Teoría)*

a) Todo AFND tiene un AFD equivalente con, a lo sumo, 2ⁿ estados.
b) Si dos estados son 0-equivalentes, son equivalentes.
c) Un AFD mínimo es único salvo el nombre de los estados.
d) La gramática S ::= aS | Sb | λ es regular.
e) Si L es regular, L ∩ {aⁿbⁿ / n ≥ 0} es regular.
f) Para complementar un lenguaje regular basta con intercambiar estados finales y no finales de cualquier AF que lo reconozca.

<details>
<summary>Solución - Ejercicio 4.3</summary>
<p>a) <strong>V.</strong> Construcción de subconjuntos: los estados del AFD son subconjuntos de Q (2ⁿ posibles, incluido ∅).
b) <strong>F.</strong> 0-equivalencia solo dice &quot;los dos son finales o los dos no finales&quot;. Ej.: en el AFD de (ab)*, q1 y el sumidero son 0-equivalentes y no equivalentes (q1 acepta b).
c) <strong>V</strong> (teorema de Myhill-Nerode / Jurado §4.6): el autómata cociente es único salvo isomorfismo.
d) <strong>F.</strong> Mezcla lineal por derecha (aS) y por izquierda (Sb), así que no es GR. Genera a*b*, que <strong>es</strong> un lenguaje regular: el lenguaje es tipo 3 aunque esta gramática no lo sea.
e) <strong>F.</strong> Con L = a*b*, la intersección es aⁿbⁿ, que no es regular. El cierre bajo ∩ exige que <strong>los dos</strong> operandos sean regulares, y aⁿbⁿ no lo es.
f) <strong>F.</strong> Solo funciona con un <strong>AFD completamente especificado</strong> (U2.7).</p>
</details>

---

## Ejercicio 4.4

**Tipo:** diseño + equivalencia *(estilo Final 4/8/25, inciso 3–4)*

a) Construí un AFD mínimo para L = {w ∈ {0,1}\* / w representa en binario un número múltiplo de 4} (se admiten ceros a la izquierda; λ ∉ L).
b) ¿Es equivalente al AFD de (0|1)\*00?

<details>
<summary>Solución - Ejercicio 4.4</summary>
<p>a) Un binario es múltiplo de 4 si y solo si <strong>termina en 00</strong>, o es exactamente &quot;0&quot;. Hay que recordar el sufijo: s = vacío, x = termina en 1 o no hay sufijo útil, c1 = termina en un 0, c2 = termina en 00.</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>0</th>
<th>1</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ s</td>
<td>z</td>
<td>x</td>
</tr>
<tr>
<td>x</td>
<td>c1</td>
<td>x</td>
</tr>
<tr>
<td>* z</td>
<td>c2</td>
<td>x</td>
</tr>
<tr>
<td>c1</td>
<td>c2</td>
<td>x</td>
</tr>
<tr>
<td>* c2</td>
<td>c2</td>
<td>x</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-04-l191.svg" alt="Grafo"></p>
<p>z = leí exactamente &quot;0&quot; (es el número 0, que es múltiplo de 4).
Minimización: Π₀ = {{z, c2}, {s, x, c1}}. z y c2 tienen las mismas transiciones (0 → c2, 1 → x), así que <strong>z ≡ c2</strong>. En el bloque no final: con 0, s → z y c1 → c2 (finales) pero x → c1 (no final), así que x se separa. s y c1 tienen las mismas transiciones a bloques, así que <strong>s ≡ c1</strong>. Es estable.</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>0</th>
<th>1</th>
<th>significado</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ A = [s, c1]</td>
<td>Z</td>
<td>X</td>
<td>vacío o termina en exactamente un 0</td>
</tr>
<tr>
<td>X = [x]</td>
<td>A</td>
<td>X</td>
<td>termina en 1</td>
</tr>
<tr>
<td>* Z = [z, c2]</td>
<td>Z</td>
<td>X</td>
<td>&quot;0&quot; o termina en 00</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-04-l229.svg" alt="Grafo"></p>
<p><strong>3 estados</strong> (verificado). Es contraintuitivo que &quot;vacío&quot; ≡ &quot;termina en un 0&quot;, pero desde los dos falta exactamente un 0 para aceptar. L = 0 | (0|1)*00.</p>
<p>b) <strong>No.</strong> &quot;0&quot; ∈ L pero 0 ∉ (0|1)*00. Con el método de la unión: en el AFD de (0|1)*00 el inicial con 0 va a un estado no final, y en el nuestro a Z (final). Se distinguen por la cadena 0.</p>
</details>

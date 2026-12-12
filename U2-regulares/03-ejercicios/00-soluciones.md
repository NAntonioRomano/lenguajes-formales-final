# Soluciones — U2-regulares

> Todas las soluciones de `03-ejercicios/` en un solo lugar. Abrí solo después de intentar.

## Básicos ([01-basicos.md](./01-basicos.md))

<details>
<summary>Solución - Ejercicio 1.1</summary>
<p>1101: q0 –1→ q1 –1→ q0 –0→ q0 –1→ q1. Termina en q1 ∉ F: rechaza (1101 = 13, y 13 mod 3 = 1).
110: q0 –1→ q1 –1→ q0 –0→ q0 ∈ F: acepta (110 = 6).
Reconoce los <strong>binarios múltiplos de 3</strong> (con λ y ceros a la izquierda).</p>
</details>

<details>
<summary>Solución - Ejercicio 1.2</summary>
<p>Se agrega el sumidero s: p –b→ s, q –a→ s, s –a,b→ s. <strong>No cambia el lenguaje</strong>: (ab)*.</p>
<p align="center"><img src="../img/ej2-b12.svg" alt="Grafo ej2-b12"></p>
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
<td>→ * p</td>
<td>q</td>
<td>s</td>
</tr>
<tr>
<td>q</td>
<td>s</td>
<td>p</td>
</tr>
<tr>
<td>s</td>
<td>s</td>
<td>s</td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Solución - Ejercicio 1.3</summary>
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
<td>→ S</td>
<td>{S}</td>
<td>{A}</td>
</tr>
<tr>
<td>A</td>
<td>{Z}</td>
<td>{A}</td>
</tr>
<tr>
<td>* Z</td>
<td>∅</td>
<td>∅</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-01-l48.svg" alt="Grafo"></p>
<p><strong>Es determinista</strong> (a lo sumo un destino por símbolo); le falta el sumidero para ser completo. L = a*b⁺a.</p>
</details>

<details>
<summary>Solución - Ejercicio 1.4</summary>
<p>Clau(1) = {1, 2, 3}. Clau(4) = {4, 2, 3, 1}. Clau({1,4}) = {1, 2, 3, 4}.</p>
</details>

<details>
<summary>Solución - Ejercicio 1.5</summary>
<p>a) <strong>V</strong> (regla 9 de Jurado).
b) <strong>F</strong>: aab ∈ a*b* y aab ∉ (ab)*.
c) <strong>V</strong>: (a*)⁺ = a*(a*)* = a*a* = a* (incluye λ porque a* la incluye).</p>
</details>

## Intermedios ([02-intermedios.md](./02-intermedios.md))

<details>
<summary>Solución - Ejercicio 2.1</summary>
<p>Clau(0) = {0, 1, 3} (final). Clau del resto: unitarias.</p>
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
<td>→ * D0</td>
<td>{0,1,3}</td>
<td>D1 = {2}</td>
<td>D2 = {4}</td>
</tr>
<tr>
<td>D1</td>
<td>{2}</td>
<td>∅</td>
<td>D3 = {1}</td>
</tr>
<tr>
<td>D2</td>
<td>{4}</td>
<td>D4 = {3}</td>
<td>∅</td>
</tr>
<tr>
<td>* D3</td>
<td>{1}</td>
<td>D1</td>
<td>∅</td>
</tr>
<tr>
<td>* D4</td>
<td>{3}</td>
<td>∅</td>
<td>D2</td>
</tr>
<tr>
<td>∅</td>
<td></td>
<td>∅</td>
<td>∅</td>
</tr>
</tbody>
</table>
<p>Particiones: Π₀ = {{D0,D3,D4}, {D1,D2,∅}}. Con a: D0 → D1, D3 → D1, D4 → ∅ (bloques: D1 y ∅ están en el mismo bloque). Con b: D0 → D2, D3 → ∅, D4 → D2. Por ahora no se separan. En el bloque no final: con a, D1 → ∅ y D2 → D4 (final), así que D2 se separa; con b, D1 → D3 (final) y ∅ → ∅, así que D1 se separa. Π₁ = {{D0,D3,D4}, {D1}, {D2}, {∅}}. Ahora con a: D0 → D1, D3 → D1, D4 → ∅, así que D4 se separa; con b: D0 → D2, D3 → ∅, así que D3 se separa. Π₂: todos distintos. <strong>Ya era mínimo</strong> (6 estados).
ER: <strong>(ab)* | (ba)*</strong>. Las dos ramas son (ab)* y (ba)*, y λ está en ambas.</p>
</details>

<details>
<summary>Solución - Ejercicio 2.2</summary>
<p>Ecuaciones (Xᵢ = cadenas de qᵢ a un final):
X0 = bX0 | aX1
X1 = aX1 | bX2
X2 = aX1 | bX0 | λ
Arden en X1: X1 = a*bX2. Sustituyo: X2 = aa*bX2 | bX0 | λ = a⁺bX2 | bX0 | λ, y por Arden X2 = (a⁺b)*(bX0 | λ).
X0 = bX0 | aa*b(a⁺b)*(bX0 | λ) = (b | a⁺b(a⁺b)*b)X0 | a⁺b(a⁺b)*.
Por Arden: <strong>X0 = (b | (a⁺b)⁺b)*(a⁺b)⁺</strong>.
Es el lenguaje de las cadenas que <strong>terminan en ab</strong> (el AFD recuerda el sufijo). Una ER más simple y equivalente: <strong>(a|b)*ab</strong>.</p>
</details>

<details>
<summary>Solución - Ejercicio 2.3</summary>
<p>Estados (paridad, ¿vi b?): (P,n), (I,n), (P,s), (I,s). Inicial (P,n). Final (P,s).</p>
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
<td>→ (P,n)</td>
<td>(I,n)</td>
<td>(I,s)</td>
</tr>
<tr>
<td>(I,n)</td>
<td>(P,n)</td>
<td>(P,s)</td>
</tr>
<tr>
<td>* (P,s)</td>
<td>(I,s)</td>
<td>(I,s)</td>
</tr>
<tr>
<td>(I,s)</td>
<td>(P,s)</td>
<td>(P,s)</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-02-l99.svg" alt="Grafo"></p>
<p>Chequeo: ab ✓, ba ✓, aa ✗, b ✗.</p>
</details>

<details>
<summary>Solución - Ejercicio 2.4</summary>
<p>Π₀ = {{C,D,E}, {A,B,F}}.</p>
<ul>
<li>{C,D,E}: con 0, C → E, D → E, E → E (todos finales); con 1 todos → F. No se parte.</li>
<li>{A,B,F}: con 1, A → C (F), B → D (F), F → F (no F). <strong>F se separa.</strong> Con 0, A → B y B → A.
Π₁ = {{C,D,E}, {A,B}, {F}}. {A,B}: con 0 se mandan entre sí, con 1 van a {C,D,E}. Estable.
<strong>Mínimo:</strong> [AB] –0→ [AB], [AB] –1→ [CDE], [CDE] –0→ [CDE], [CDE] –1→ [F], [F] –0,1→ [F]. Final [CDE].
L = 0*10*: exactamente un 1.</li>
</ul>
<p align="center"><img src="../img/ej2-i24.svg" alt="Grafo ej2-i24"></p>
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
<td>→ [AB]</td>
<td>[AB]</td>
<td>[CDE]</td>
</tr>
<tr>
<td>* [CDE]</td>
<td>[CDE]</td>
<td>[F]</td>
</tr>
<tr>
<td>[F]</td>
<td>[F]</td>
<td>[F]</td>
</tr>
</tbody>
</table>
</details>

## Avanzados ([03-avanzados.md](./03-avanzados.md))

<details>
<summary>Solución - Ejercicio 3.1</summary>
<p>Diseño: A = empezando (o leyendo) un número de posición impar que todavía no termina en 0; B = número impar-posición que termina en 0 (correcto); D = número de posición par que no termina en 1; H = número de posición par que termina en 1 (correcto). Al leer % solo se puede pasar de B a D o de H a A.</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>0</th>
<th>1</th>
<th>%</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ A</td>
<td>B</td>
<td>A</td>
<td>∅</td>
</tr>
<tr>
<td>* B</td>
<td>B</td>
<td>A</td>
<td>D</td>
</tr>
<tr>
<td>D</td>
<td>D</td>
<td>H</td>
<td>∅</td>
</tr>
<tr>
<td>* H</td>
<td>D</td>
<td>H</td>
<td>A</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-03-l21.svg" alt="Grafo"></p>
<p>Es <strong>mínimo</strong> (5 estados con el sumidero). Observá que &quot;recién empecé el número&quot; y &quot;el número termina en 1&quot; se fusionan en A, porque desde ahí se comportan igual. Lo mismo pasa con D.
GR: A ::= 0B | 1A, B ::= 0B | 1A | %D | λ, D ::= 0D | 1H, H ::= 0D | 1H | %A | λ.
Chequeo: 0110%11 → A,A,A,B –%→ D,H,H ✓. 0110%100: termina en D ✗ ✓. % solo: A –%→ ∅ ✗ ✓.
<strong>Tipo 3 (regular)</strong>: lo reconoce un AFD.</p>
</details>

<details>
<summary>Solución - Ejercicio 3.2</summary>
<p>Supongamos L regular con constante n. Sea z = aⁿbaⁿb ∈ L (w = aⁿb), con |z| ≥ n. Como |uv| ≤ n, v = aʲ (j ≥ 1) está dentro del primer bloque de a's.
Con i = 2: z' = aⁿ⁺ʲbaⁿb, de longitud 2n + j + 2.</p>
<ul>
<li>Si j es impar, |z'| es impar, y ninguna cadena ww tiene longitud impar. Entonces z' ∉ L.</li>
<li>Si j es par (j ≥ 2), cada mitad mide n + j/2 + 1 ≤ n + j. La primera mitad cae entera dentro de aⁿ⁺ʲ: <strong>no tiene b</strong>. Pero z' tiene dos b's, y ambas quedan en la segunda mitad. Las mitades son distintas, así que z' ∉ L.</li>
</ul>
<p>En los dos casos hay contradicción: <strong>L no es regular</strong>.</p>
</details>

<details>
<summary>Solución - Ejercicio 3.3</summary>
<ol>
<li><strong>Sí.</strong> a(a|b) = aa | ab por distributividad, así que son la misma ER reescrita. Las dos describen &quot;el penúltimo símbolo es a&quot;.</li>
<li><strong>Sí.</strong> (a*b)*a* contiene a y b sueltas y es cerrada por concatenación: toda w ∈ {a,b}* se escribe cortando después de cada b: w = (a*b)(a*b)…(a*b)a*. Es la identidad (α*β)*α* = (α|β)*.</li>
</ol>
</details>

## Tipo examen ([04-tipo-examen.md](./04-tipo-examen.md))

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

<details>
<summary>Solución - Ejercicio 4.3</summary>
<p>a) <strong>V.</strong> Construcción de subconjuntos: los estados del AFD son subconjuntos de Q (2ⁿ posibles, incluido ∅).
b) <strong>F.</strong> 0-equivalencia solo dice &quot;los dos son finales o los dos no finales&quot;. Ej.: en el AFD de (ab)*, q1 y el sumidero son 0-equivalentes y no equivalentes (q1 acepta b).
c) <strong>V</strong> (teorema de Myhill-Nerode / Jurado §4.6): el autómata cociente es único salvo isomorfismo.
d) <strong>F.</strong> Mezcla lineal por derecha (aS) y por izquierda (Sb), así que no es GR. Genera a*b*, que <strong>es</strong> un lenguaje regular: el lenguaje es tipo 3 aunque esta gramática no lo sea.
e) <strong>F.</strong> Con L = a*b*, la intersección es aⁿbⁿ, que no es regular. El cierre bajo ∩ exige que <strong>los dos</strong> operandos sean regulares, y aⁿbⁿ no lo es.
f) <strong>F.</strong> Solo funciona con un <strong>AFD completamente especificado</strong> (U2.7).</p>
</details>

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

## Guía de TP ([05-guia-tp.md](./05-guia-tp.md))

<details>
<summary>Solución - Ejercicio 1</summary>
<p>L = (a|b)⁺(c|d)*(a|e)⁺: al menos un símbolo de {a,b}, después c/d opcionales, y al final al menos un símbolo de {a,e}.</p>
<table>
<thead>
<tr>
<th>Cadena</th>
<th>¿∈ L?</th>
<th>Descomposición x·y·z / motivo</th>
</tr>
</thead>
<tbody>
<tr>
<td>aa</td>
<td>✅</td>
<td>a · λ · a</td>
</tr>
<tr>
<td>ce</td>
<td>❌</td>
<td>x no puede ser vacío y c ∉ {a,b}</td>
</tr>
<tr>
<td>bbcd</td>
<td>❌</td>
<td>falta z (termina en d)</td>
</tr>
<tr>
<td>bba</td>
<td>✅</td>
<td>bb · λ · a</td>
</tr>
<tr>
<td>bace</td>
<td>✅</td>
<td>ba · c · e</td>
</tr>
<tr>
<td>bcdcec</td>
<td>❌</td>
<td>termina en c: después de la e no puede venir c</td>
</tr>
<tr>
<td>ababbca</td>
<td>✅</td>
<td>ababb · c · a</td>
</tr>
</tbody>
</table>
<p><strong>Concepto clave:</strong> para probar pertenencia se da la descomposición; para negar, una propiedad que toda palabra de L cumple (empieza en {a,b}, termina en {a,e}).</p>
</details>

<details>
<summary>Solución - Ejercicio 2</summary>
<p>a) (b|c)*(a(b|c)*a(b|c)*)*
b) ((a|b|c)(a|b|c)(a|b|c))*
c) (a|b|c)*abc(a|b|c)*</p>
<p><strong>Ver:</strong> <a href="../01-resumen/01-expresiones-regulares.md#e1">U2.1, E1</a>.</p>
</details>

<details>
<summary>Solución - Ejercicio 3</summary>
<p><strong>(a|b)*</strong>. (a*b*)* = (a|b)*, porque a*b* contiene a y b; igual (b*a*)* = (a|b)*. Después (a|b)*(a|b)* = (a|b)* y ((a|b)*)* = (a|b)*.</p>
<p><strong>Concepto clave:</strong> α*α* = α* y (α*)* = α*, y la regla (9) de Jurado.</p>
</details>

<details>
<summary>Solución - Ejercicio 4</summary>
<p>a) <strong>No.</strong> ba está en la primera (con (ab|b)* = λ) y no en la segunda, que empieza siempre con a. Al revés, ab está en la segunda y no en la primera, que empieza con b.
b) <strong>No.</strong> ba ∈ primera: el corchete opcional vacío, b, y (a|b) = a. Pero toda palabra no vacía de ((a*b)ba*)* contiene &quot;bb&quot;, así que ba ∉ segunda.</p>
<p><strong>Concepto clave:</strong> para negar una equivalencia alcanza con una palabra.</p>
</details>

<details>
<summary>Solución - Ejercicio 5</summary>
<p>a) L = {abbba}: S ::= aA, A ::= bB, B ::= bC, C ::= bD, D ::= a
b) S ::= bS | aA | λ, A ::= bA | aB | λ, B ::= bB | λ (S, A y B = &quot;llevo 0, 1, 2 a's&quot;).</p>
<p><strong>Ver:</strong> <a href="../01-resumen/02-gramaticas-regulares.md#dise%C3%B1o-de-gram%C3%A1ticas-regulares">U2.2</a>.</p>
</details>

<details>
<summary>Solución - Ejercicio 6</summary>
<ul>
<li>00101: S → A1B → 0A1B → 00A1B → 001B → 0010B → 00101B → 00101</li>
<li>1001: S → A1B → 1B → 10B → 100B → 1001B → 1001</li>
<li>00011: S → A1B → 0A1B → 00A1B → 000A1B → 0001B → 00011B → 00011</li>
</ul>
<p>GR: <strong>S ::= 0S | 1B, B ::= 0B | 1B | λ</strong>. La original no es GR: S ::= A1B tiene dos no terminales.</p>
</details>

<details>
<summary>Solución - Ejercicio 7</summary>
<p>a) S ::= a | bB, B ::= c
b) S ::= aA | a, A ::= aA | b
c) a*b es A ::= aA | b, y b*[a] es B ::= bB | a | λ. Para la unión se copian las alternativas en S:
S ::= aA | b | bB | a | λ, A ::= aA | b, B ::= bB | a | λ
d) S ::= 0A | 1B, A ::= 1A | 0, B ::= 1B | λ
e) S ::= aA | bB | λ, A ::= aA | bS, B ::= bB | aS (S = &quot;terminé un bloque&quot;; A = &quot;leyendo a⁺, espero la b&quot;; B = simétrico)
f) <strong>Conviene simplificar primero:</strong> (b | ab*[a])* contiene b y a (con b* = λ y [a] = λ), así que es (a|b)*. La ER es <strong>(a|b)*ab*</strong>: las cadenas con al menos una a.
S ::= aS | bS | aD, D ::= bD | λ</p>
<p><strong>Concepto clave:</strong> simplificar la ER antes de convertir ahorra muchos no terminales.</p>
</details>

<details>
<summary>Solución - Ejercicio 8</summary>
<table>
<thead>
<tr>
<th>Estado</th>
<th>Cantidad de 0's</th>
<th>Cantidad de 1's</th>
</tr>
</thead>
<tbody>
<tr>
<td>q0 (→, *)</td>
<td>par</td>
<td>par</td>
</tr>
<tr>
<td>q1</td>
<td>par</td>
<td>impar</td>
</tr>
<tr>
<td>q2</td>
<td>impar</td>
<td>par</td>
</tr>
<tr>
<td>q3</td>
<td>impar</td>
<td>impar</td>
</tr>
</tbody>
</table>
<p>Acepta las cadenas con <strong>cantidad par de 0's y par de 1's</strong> (incluida λ).</p>
</details>

<details>
<summary>Solución - Ejercicio 9</summary>
<p><strong>a)</strong> Cada VN es un estado, y Z es un final nuevo para S ::= b:</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
<th>c</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ S</td>
<td>{S}</td>
<td>{B, Z}</td>
<td>∅</td>
</tr>
<tr>
<td>B</td>
<td>∅</td>
<td>∅</td>
<td>{C}</td>
</tr>
<tr>
<td>C</td>
<td>{S}</td>
<td>∅</td>
<td>∅</td>
</tr>
<tr>
<td>* Z</td>
<td>∅</td>
<td>∅</td>
<td>∅</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l217.svg" alt="Grafo"></p>
<p>L = (a | bca)*b. Es un AFND: S con b tiene dos opciones.</p>
<p><strong>b)</strong> Primero se pasa a forma estricta. abA se parte en S ::= aX, X ::= bA; baB se parte en S ::= bY, Y ::= aB; la redenominación S ::= B se reemplaza por S ::= aS (porque B ::= aS).</p>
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
<td>→ * S</td>
<td>{X, S}</td>
<td>{Y}</td>
</tr>
<tr>
<td>X</td>
<td>∅</td>
<td>{A}</td>
</tr>
<tr>
<td>A</td>
<td>∅</td>
<td>{S, Z}</td>
</tr>
<tr>
<td>Y</td>
<td>{B}</td>
<td>∅</td>
</tr>
<tr>
<td>B</td>
<td>{S}</td>
<td>∅</td>
</tr>
<tr>
<td>* Z</td>
<td>∅</td>
<td>∅</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l255.svg" alt="Grafo"></p>
<p>S es final porque S ::= λ. L = <strong>(a | abb | baa)*</strong>.</p>
</details>

<details>
<summary>Solución - Ejercicio 10</summary>
<p>Se dan directamente los <strong>AFD mínimos</strong> (esto resuelve también el Ej. 13 para el 10). Para llegar a mano: AFND por la ER (U2.6), subconjuntos y minimización.</p>
<p><strong>a) a*ba*ab*.</strong> AFND: q0 –a→ q0, q0 –b→ q1, q1 –a→ {q1, q2}, q2 –b→ q2, F = {q2}. AFD mínimo:</p>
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
<td>→ m0</td>
<td>m0</td>
<td>m1</td>
<td>leyendo a* inicial</td>
</tr>
<tr>
<td>m1</td>
<td>m2</td>
<td>∅</td>
<td>leí la b, falta al menos una a</td>
</tr>
<tr>
<td>* m2</td>
<td>m2</td>
<td>m4</td>
<td>a's después de la b (la última puede ser &quot;la&quot; a)</td>
</tr>
<tr>
<td>* m4</td>
<td>∅</td>
<td>m4</td>
<td>leyendo b* final</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l309.svg" alt="Grafo"></p>
<p><strong>b) b((aab*|a⁴)b)*a.</strong> AFD mínimo (∅ = sumidero):</p>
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
<td>→ m0</td>
<td>∅</td>
<td>m2</td>
</tr>
<tr>
<td>m2</td>
<td>m3</td>
<td>∅</td>
</tr>
<tr>
<td>* m3</td>
<td>m4</td>
<td>∅</td>
</tr>
<tr>
<td>m4</td>
<td>m5</td>
<td>m6</td>
</tr>
<tr>
<td>m5</td>
<td>m0</td>
<td>∅</td>
</tr>
<tr>
<td>m6</td>
<td>m3</td>
<td>m6</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l346.svg" alt="Grafo"></p>
<p>m2 = &quot;dentro del bucle&quot;; m3 = leí una a (puede ser la a final); m4 = aa; m6 = aab⁺ (la última b puede cerrar el bloque); m4 –a→ m5 = aaa, y la 4.ª a lleva a un estado que necesita la b de cierre (se comporta como m0: con b vuelve a m2).</p>
<p><strong>c) ab(((ab)*|b³)*|a)*b.</strong> Simplificando: ((ab)*|bbb)* = (ab|bbb)*, así que la ER es ab(a | ab | bbb)*b. AFD mínimo:</p>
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
<td>→ m0</td>
<td>m1</td>
<td>∅</td>
</tr>
<tr>
<td>m1</td>
<td>∅</td>
<td>m3</td>
</tr>
<tr>
<td>m3</td>
<td>m4</td>
<td>m5</td>
</tr>
<tr>
<td>m4</td>
<td>m4</td>
<td>m6</td>
</tr>
<tr>
<td>* m5</td>
<td>∅</td>
<td>m1</td>
</tr>
<tr>
<td>* m6</td>
<td>m4</td>
<td>m7</td>
</tr>
<tr>
<td>* m7</td>
<td>∅</td>
<td>m4</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l389.svg" alt="Grafo"></p>
<p><strong>d) (00|(1|01)(11|0)*10)*.</strong> El AFD mínimo tiene <strong>3 estados</strong> (todos útiles, sin sumidero):</p>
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
<td>→ * m0</td>
<td>m1</td>
<td>m2</td>
</tr>
<tr>
<td>m1</td>
<td>m0</td>
<td>m2</td>
</tr>
<tr>
<td>m2</td>
<td>m2</td>
<td>m1</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l436.svg" alt="Grafo"></p>
<p>m0 = terminé un bloque completo; m1 = leí un 0 &quot;suelto&quot; (falta el segundo 0 de 00, o el 1 de 01); m2 = estoy dentro de (1|01)(11|0)*, esperando el 10 de cierre. Chequeo: 110 ✓ (m0 →1 m2 →1 m1 →0 m0); 0 ✗ (m1); 11 ✗ (m1).</p>
</details>

<details>
<summary>Solución - Ejercicio 11</summary>
<p><strong>a)</strong> q0 = sin a's al final, q1 = una a, q2 = aa, q3 = sumidero (apareció aaa).</p>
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
<td>→ * q0</td>
<td>q1</td>
<td>q0</td>
</tr>
<tr>
<td>* q1</td>
<td>q2</td>
<td>q0</td>
</tr>
<tr>
<td>* q2</td>
<td>q3</td>
<td>q0</td>
</tr>
<tr>
<td>q3</td>
<td>q3</td>
<td>q3</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l474.svg" alt="Grafo"></p>
<p><strong>b)</strong> Alfabeto {1}. Estados r0…r4 = longitud mod 5; r0 inicial y final; rᵢ –1→ r₍ᵢ₊₁₎ mod 5. Acepta λ (el 0 en unario). Si se quiere excluir el 0, se agrega un inicial no final.</p>
<p><strong>c)</strong> Ver <a href="../01-resumen/03-afd.md#e3">U2.3, E3</a>: estados (longitud, a's hasta 2), final (5, 2), sumidero para longitud &gt; 5.</p>
<p><strong>d)</strong> Para cada letra hay 3 situaciones: <strong>0</strong> (ninguna), <strong>I</strong> (impar), <strong>P</strong> (par ≥ 2). Con la letra: 0 → I → P → I. El AFD es el producto de los dos contadores (9 estados, todos necesarios), con inicial (0,0) y final (P,P).</p>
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
<td>→ (0,0)</td>
<td>(I,0)</td>
<td>(0,I)</td>
</tr>
<tr>
<td>(0,I)</td>
<td>(I,I)</td>
<td>(0,P)</td>
</tr>
<tr>
<td>(0,P)</td>
<td>(I,P)</td>
<td>(0,I)</td>
</tr>
<tr>
<td>(I,0)</td>
<td>(P,0)</td>
<td>(I,I)</td>
</tr>
<tr>
<td>(I,I)</td>
<td>(P,I)</td>
<td>(I,P)</td>
</tr>
<tr>
<td>(I,P)</td>
<td>(P,P)</td>
<td>(I,I)</td>
</tr>
<tr>
<td>(P,0)</td>
<td>(I,0)</td>
<td>(P,I)</td>
</tr>
<tr>
<td>(P,I)</td>
<td>(I,I)</td>
<td>(P,P)</td>
</tr>
<tr>
<td>* (P,P)</td>
<td>(I,P)</td>
<td>(P,I)</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l508.svg" alt="Grafo"></p>
<p><strong>e)</strong> Interpretando ℕ = {1, 2, …} como en el inciso d): cantidad de a's múltiplo de 3 y <strong>al menos 3</strong>, sin &quot;aba&quot;. Hay que recordar el contador (0, 1, 2 y &quot;≥3 con resto 0, 1, 2&quot;) y el sufijo relevante para aba (&quot;termina en a&quot;, &quot;termina en ab&quot;, &quot;otro&quot;). El AFD mínimo tiene <strong>11 estados</strong>:</p>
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
<td>→ m0</td>
<td>m1</td>
<td>m0</td>
<td>0 a's</td>
</tr>
<tr>
<td>m1</td>
<td>m2</td>
<td>m3</td>
<td>a's ≡ 1, termina en a</td>
</tr>
<tr>
<td>m2</td>
<td>m4</td>
<td>m5</td>
<td>a's ≡ 2, termina en a</td>
</tr>
<tr>
<td>m3</td>
<td>∅</td>
<td>m7</td>
<td>a's ≡ 1, termina en ab (una a acá forma aba)</td>
</tr>
<tr>
<td>* m4</td>
<td>m1</td>
<td>m8</td>
<td>a's ≡ 0 (≥ 3), termina en a</td>
</tr>
<tr>
<td>m5</td>
<td>∅</td>
<td>m9</td>
<td>a's ≡ 2, termina en ab</td>
</tr>
<tr>
<td>m7</td>
<td>m2</td>
<td>m7</td>
<td>a's ≡ 1, termina en bb</td>
</tr>
<tr>
<td>* m8</td>
<td>∅</td>
<td>m10</td>
<td>a's ≡ 0 (≥ 3), termina en ab</td>
</tr>
<tr>
<td>m9</td>
<td>m4</td>
<td>m9</td>
<td>a's ≡ 2, termina en bb</td>
</tr>
<tr>
<td>* m10</td>
<td>m1</td>
<td>m10</td>
<td>a's ≡ 0 (≥ 3), termina en bb</td>
</tr>
<tr>
<td>∅</td>
<td>∅</td>
<td>∅</td>
<td>sumidero (apareció aba)</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l565.svg" alt="Grafo"></p>
<p><strong>f)</strong> Posiciones contadas desde 1. p0, p1, p2 = posición actual mod 3 (la próxima a leer es p0 → 1.ª, p1 → 2.ª, p2 → 3.ª). Todos finales salvo el sumidero:</p>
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
<td>→ * p0</td>
<td>p1</td>
<td>p1</td>
</tr>
<tr>
<td>* p1</td>
<td>p2</td>
<td>p2</td>
</tr>
<tr>
<td>* p2</td>
<td>X</td>
<td>p0</td>
</tr>
<tr>
<td>X</td>
<td>X</td>
<td>X</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l644.svg" alt="Grafo"></p>
</details>

<details>
<summary>Solución - Ejercicio 12</summary>
<p>a) <strong>(b | ab | aab)*(λ | a | aa)</strong>. Cada a o par de a's tiene que estar seguido de una b, salvo al final.
b) <strong>(11111)*</strong>
e) Entre dos a's consecutivas solo puede haber &quot;nada&quot; o <strong>al menos dos</strong> b's (una sola b formaría aba). Con S = (bbb*)?, el separador:
<strong>b*·a S a S a·(S a S a S a)*·b*</strong>. Las a's van de a tres, y al menos un grupo.
f) <strong>((0|1)(0|1)1)*(λ | (0|1) | (0|1)(0|1))</strong></p>
<p>Se pueden obtener por el sistema de ecuaciones (U2.6). Las de arriba se verificaron por fuerza bruta.</p>
</details>

<details>
<summary>Solución - Ejercicio 13</summary>
<ul>
<li><strong>Ej. 10:</strong> las cuatro ER producen naturalmente AFND (Thompson, o los &quot;adivinos&quot; en a*b<strong>a*a</strong>b* y en las uniones). Los AFD mínimos están en la solución del Ej. 10: 4, 6, 7 y 3 estados útiles respectivamente (más el sumidero cuando aparece ∅).</li>
<li><strong>Ej. 11:</strong> los diseños propuestos ya son <strong>AFD</strong> y son <strong>mínimos</strong> (verificado con el algoritmo de particiones: a) 4 con sumidero, b) 5, d) 9, e) 11 con sumidero, f) 4 con sumidero). En 11c el diseño &quot;por pares (longitud, a's)&quot; tiene estados equivalentes al sumidero, como (4,0) y (3,0), que hay que fundir.</li>
</ul>
<p>Procedimiento completo para el 10a, como se espera en el examen:</p>
<ol>
<li>AFND: q0 –a→ q0, q0 –b→ q1, q1 –a→ {q1, q2}, q2 –b→ q2, F = {q2}.</li>
<li>Subconjuntos: {q0} (a → {q0}, b → {q1}); {q1} (a → {q1,q2}, b → ∅); {q1,q2}* (a → {q1,q2}, b → {q2}); {q2}* (a → ∅, b → {q2}); ∅.</li>
<li>Π₀ = { {{q1,q2}, {q2}}, {{q0}, {q1}, ∅} }.
Con a: {q1,q2} → {q1,q2} (final) y {q2} → ∅ (no final), así que se separan. {q1} con a va a un final y {q0} y ∅ no, así que {q1} se separa.
Π₁ = { {q1,q2} }, { {q2} }, { {q1} }, { {q0}, ∅ }.
Con b: {q0} → {q1} y ∅ → ∅, que están en bloques distintos. Se separan.</li>
<li>Todos los bloques son unitarios: el AFD de subconjuntos ya era mínimo (4 estados + sumidero), y coincide con la tabla del Ej. 10a.</li>
</ol>
<p align="center"><img src="../img/ej2-g13.svg" alt="Grafo ej2-g13"></p>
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
<td>→ q0</td>
<td>{q0}</td>
<td>{q1}</td>
</tr>
<tr>
<td>q1</td>
<td>{q1, q2}</td>
<td></td>
</tr>
<tr>
<td>* q2</td>
<td></td>
<td>{q2}</td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Solución - Ejercicio 14</summary>
<p><strong>1. Subconjuntos:</strong></p>
<table>
<thead>
<tr>
<th>AFD</th>
<th>conjunto</th>
<th>c</th>
<th>f</th>
<th>d</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ D0</td>
<td>{Q0}</td>
<td>D1</td>
<td>D2</td>
<td>∅</td>
</tr>
<tr>
<td>D1</td>
<td>{Q1,Q4}</td>
<td>D1</td>
<td>D3</td>
<td>D4</td>
</tr>
<tr>
<td>* D2</td>
<td>{Q2,Q6}</td>
<td>D0</td>
<td>∅</td>
<td>∅</td>
</tr>
<tr>
<td>D3</td>
<td>{Q3,Q5}</td>
<td>D3</td>
<td>D3</td>
<td>∅</td>
</tr>
<tr>
<td>D4</td>
<td>{Q4,Q5}</td>
<td>D4</td>
<td>D5</td>
<td>D5</td>
</tr>
<tr>
<td>D5</td>
<td>{Q5}</td>
<td>D5</td>
<td>D5</td>
<td>∅</td>
</tr>
</tbody>
</table>
<p><strong>2. Minimización</strong> (con el sumidero ∅):</p>
<ul>
<li>Π₀ = { {D2}, {D0, D1, D3, D4, D5, ∅} }</li>
<li>Con f: D0 → D2 (final) y los demás → no finales. <strong>D0 se separa.</strong></li>
<li>Π₁ = { {D2}, {D0}, {D1, D3, D4, D5, ∅} }. El bloque grande no se parte más: desde ninguno de ellos se llega nunca a Q6.</li>
</ul>
<p><strong>Observación clave:</strong> Q1, Q3, Q4 y Q5 son estados <strong>muertos</strong> del AFND: no hay camino de ellos a Q6. Todo lo que entra por c &quot;se pierde&quot;.</p>
<p><strong>AFD mínimo</strong> (3 estados):</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>c</th>
<th>f</th>
<th>d</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ D0</td>
<td>∅</td>
<td>D2</td>
<td>∅</td>
</tr>
<tr>
<td>* D2</td>
<td>D0</td>
<td>∅</td>
<td>∅</td>
</tr>
<tr>
<td>∅</td>
<td>∅</td>
<td>∅</td>
<td>∅</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l789.svg" alt="Grafo"></p>
<p>L = <strong>(fc)*f</strong>.</p>
</details>

<details>
<summary>Solución - Ejercicio 15</summary>
<p><strong>Clausuras:</strong> Clau(p) = {p, q, r} (p→q→r, y r→p cierra el ciclo); Clau(q) = Clau(r) = {p, q, r}; Clau(s) = {s}.</p>
<table>
<thead>
<tr>
<th>AFD</th>
<th>conjunto</th>
<th>a</th>
<th>b</th>
<th>c</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ D0</td>
<td>{p,q,r}</td>
<td>D0</td>
<td>D0</td>
<td>D1</td>
</tr>
<tr>
<td>* D1</td>
<td>{s}</td>
<td>D1</td>
<td>∅</td>
<td>∅</td>
</tr>
</tbody>
</table>
<p>Cálculos: δ'(D0, a) = Clau({p, q}) = {p,q,r}; δ'(D0, b) = Clau({p}) = {p,q,r}; δ'(D0, c) = Clau({s}) = {s}; δ'(D1, a) = {s}.
Ya es mínimo. <strong>L = (a|b)*ca*</strong>.</p>
</details>

<details>
<summary>Solución - Ejercicio 16</summary>
<p><strong>a)</strong> Clau(A) = {A,B}; Clau(F) = {F,A,B}.</p>
<p align="center"><img src="../img/ej2-g16a.svg" alt="Grafo ej2-g16a"></p>
<table>
<thead>
<tr>
<th>δ</th>
<th>0</th>
<th>1</th>
<th>λ</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ A</td>
<td></td>
<td>{B}</td>
<td>{B}</td>
</tr>
<tr>
<td>B</td>
<td>{A, C}</td>
<td></td>
<td></td>
</tr>
<tr>
<td>C</td>
<td>{F}</td>
<td>{B}</td>
<td></td>
</tr>
<tr>
<td>* F</td>
<td></td>
<td>{B}</td>
<td>{A}</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr>
<th>AFD</th>
<th>conjunto</th>
<th>0</th>
<th>1</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ D0</td>
<td>{A,B}</td>
<td>D1</td>
<td>D2</td>
</tr>
<tr>
<td>D1</td>
<td>{A,B,C}</td>
<td>D3</td>
<td>D2</td>
</tr>
<tr>
<td>D2</td>
<td>{B}</td>
<td>D1</td>
<td>∅</td>
</tr>
<tr>
<td>* D3</td>
<td>{A,B,C,F}</td>
<td>D3</td>
<td>D2</td>
</tr>
</tbody>
</table>
<p>Minimización: Π₀ = {{D3}, {D0,D1,D2,∅}} → D1 se separa (con 0 va a D3) → ∅ se separa → D0 y D2 se separan (con 1, D0 → D2 y D2 → ∅). <strong>Es mínimo</strong> (5 estados con sumidero).
L = cadenas <strong>sin &quot;11&quot; que terminan en &quot;00&quot;</strong>.</p>
<p><strong>b)</strong> Ver <a href="../01-resumen/04-afnd-y-determinizacion.md#e4">U2.4, E4</a>. L = 01⁺ ∪ 0⁺1.</p>
<p><strong>c)</strong> Clau(Q0) = {Q0,Q1,Q2,Q4}, Clau(Q3) = {Q3,Q12}, Clau(Q5) = {Q5,Q6}, Clau(Q7) = Clau(Q8) = {·, Q9, Q10}, Clau(Q11) = {Q11,Q12}.</p>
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
<td>{Q0,Q1,Q2,Q4}</td>
<td>D1</td>
<td>∅</td>
</tr>
<tr>
<td>* D1</td>
<td>{Q3,Q5,Q6,Q12}</td>
<td>D2</td>
<td>D3</td>
</tr>
<tr>
<td>D2</td>
<td>{Q7,Q9,Q10}</td>
<td>∅</td>
<td>D4</td>
</tr>
<tr>
<td>D3</td>
<td>{Q8,Q9,Q10}</td>
<td>∅</td>
<td>D4</td>
</tr>
<tr>
<td>* D4</td>
<td>{Q11,Q12}</td>
<td>∅</td>
<td>∅</td>
</tr>
</tbody>
</table>
<p>Minimización: D2 ≡ D3 (no finales, a → ∅, b → D4); D1 y D4 se separan (D1 –a→ D2 no muerto, D4 –a→ ∅). Mínimo: D0, D1, [D2D3], D4 y ∅.
L = {a, aab, abb}: la rama Q1 da &quot;a&quot;, y la rama Q4 da a(a|b)b. Q7 –b→ Q12 agrega &quot;aab&quot;, que ya estaba.</p>
</details>

<details>
<summary>Solución - Ejercicio 17</summary>
<p>En todos: <strong>GR → AFND</strong> (VN = estado, Z = final nuevo para A ::= a) → <strong>subconjuntos</strong> → <strong>particiones</strong>.</p>
<p><strong>a)</strong> El AFND ya es determinista: con cada símbolo hay a lo sumo un destino.</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
<th>c</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ S</td>
<td>A</td>
<td>B</td>
<td>Z</td>
</tr>
<tr>
<td>A</td>
<td>B</td>
<td>Z</td>
<td>A</td>
</tr>
<tr>
<td>B</td>
<td>Z</td>
<td>A</td>
<td>Z</td>
</tr>
<tr>
<td>* Z</td>
<td>∅</td>
<td>∅</td>
<td>∅</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-05-l971.svg" alt="Grafo"></p>
<p>Particiones: Π₀ = {{Z}, {S,A,B,∅}}; S, A, B y ∅ se separan entre sí por sus destinos. Es <strong>mínimo</strong> (5 con sumidero).</p>
<p><strong>b)</strong> Subconjuntos:</p>
<table>
<thead>
<tr>
<th>AFD</th>
<th>conjunto</th>
<th>a</th>
<th>b</th>
<th>c</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ D0</td>
<td>{S}</td>
<td>D1</td>
<td>∅</td>
<td>D2</td>
</tr>
<tr>
<td>* D1</td>
<td>{S,B,Z}</td>
<td>D1</td>
<td>D3</td>
<td>D2</td>
</tr>
<tr>
<td>D2</td>
<td>{C}</td>
<td>∅</td>
<td>∅</td>
<td>D4</td>
</tr>
<tr>
<td>* D3</td>
<td>{E,Z}</td>
<td>∅</td>
<td>D5</td>
<td>∅</td>
</tr>
<tr>
<td>* D4</td>
<td>{Z}</td>
<td>∅</td>
<td>∅</td>
<td>∅</td>
</tr>
<tr>
<td>* D5</td>
<td>{B,Z}</td>
<td>∅</td>
<td>D3</td>
<td>∅</td>
</tr>
</tbody>
</table>
<p>Particiones: Π₀ = {{D1,D3,D4,D5}, {D0,D2,∅}} → … → <strong>D3 ≡ D5</strong> (los dos: b → al otro, a y c → ∅). Mínimo: D0, D1, D2, D4, [D3D5], ∅.
L = a*(ab* | cc): B = bE | b y E = bB | b dan B = b⁺.</p>
<p><strong>c)</strong> Subconjuntos (8 estados + ∅):</p>
<table>
<thead>
<tr>
<th>AFD</th>
<th>conjunto</th>
<th>a</th>
<th>b</th>
<th>c</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ D0</td>
<td>{S}</td>
<td>D1</td>
<td>∅</td>
<td>∅</td>
</tr>
<tr>
<td>D1</td>
<td>{A}</td>
<td>D2</td>
<td>D3</td>
<td>∅</td>
</tr>
<tr>
<td>* D2</td>
<td>{A,Z}</td>
<td>D2</td>
<td>D3</td>
<td>∅</td>
</tr>
<tr>
<td>D3</td>
<td>{B}</td>
<td>∅</td>
<td>D4</td>
<td>∅</td>
</tr>
<tr>
<td>* D4</td>
<td>{B,C,Z}</td>
<td>∅</td>
<td>D4</td>
<td>D5</td>
</tr>
<tr>
<td>* D5</td>
<td>{D}</td>
<td>∅</td>
<td>D6</td>
<td>D7</td>
</tr>
<tr>
<td>D6</td>
<td>{B,C}</td>
<td>∅</td>
<td>D4</td>
<td>D5</td>
</tr>
<tr>
<td>D7</td>
<td>{C}</td>
<td>∅</td>
<td>D6</td>
<td>D5</td>
</tr>
</tbody>
</table>
<p>Las particiones separan todo: <strong>es mínimo</strong> (9 estados contando ∅).</p>
<p><strong>d)</strong> Subconjuntos (9 estados + ∅): D0 = {A}, D1 = {B,E}, D2 = {C,Z}*, D3 = {D,F}, D4 = {E,F}, D5 = {D,F,Z}*, D6 = {E,F,Z}*, D7 = {F,Z}*, D8 = {F}.
Particiones finales: {D6}, <strong>{D5, D7}</strong>, {D2}, {∅}, {D1}, {D0}, <strong>{D3, D8}</strong>, {D4}. Se funden D5 ≡ D7 y D3 ≡ D8: <strong>8 estados</strong> (con sumidero).</p>
</details>

<details>
<summary>Solución - Ejercicio 18</summary>
<p>a) <strong>ab* | ba*</strong> (ver <a href="../01-resumen/06-equivalencias-er-af-gr.md#e3">U2.6, E3</a>).
b) S = aS | bB | b, B = cC, C = aS. Entonces B = caS y S = aS | bcaS | b = (a | bca)S | b. Por Arden: <strong>S = (a | bca)*b</strong>.
c) E = bB | b y B = bE | b, así que B = bbB | bb | b y B = (bb)*(b | bb) = b⁺. C = c. S = aS | a | aB | cC = aS | a | ab⁺ | cc. Por Arden: <strong>S = a*(a | ab⁺ | cc) = a*(ab* | cc)</strong>.</p>
</details>

<details>
<summary>Solución - Ejercicio 19</summary>
<p>Ver <a href="../01-resumen/07-propiedades-lr.md#e1">U2.7, E1</a> para los AF. Como L2 ⊆ L1: L1 ∩ L2 = L2 y L1 ∪ L2 = L1.</p>
<p><strong>Con gramáticas:</strong> G1: S1 ::= 0S1 | 1U | λ, U ::= 1U | λ. G2: S2 ::= 0S2 | 1V, V ::= 1W, W ::= 1V | λ (VN disjuntos).</p>
<ul>
<li>Unión: S ::= S1 | S2 funciona, pero no es GR estricta (redenominación). Se copian las alternativas: S ::= 0S1 | 1U | λ | 0S2 | 1V.</li>
<li>Concatenación L2·L1: S ::= S2S1 <strong>no es GR</strong>. Se engancha S1 donde termina G2: W ::= 1V | S1, y expandiendo, W ::= 1V | 0S1 | 1U | λ.</li>
<li>L2⁺: donde termina G2 (W ::= λ) se agrega la opción de volver a empezar, copiando en W las alternativas de S2: W ::= 1V | 0S2 | λ (1V ya estaba). Genera (0*(11)⁺)⁺ ✓.</li>
<li><strong>Intersección: no hay construcción directa con gramáticas.</strong> Hay que pasar a AF y usar el producto.</li>
</ul>
</details>

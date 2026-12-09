# Soluciones — U1-introduccion

> Todas las soluciones de `03-ejercicios/` en un solo lugar. Abrí solo después de intentar.

## Básicos ([01-basicos.md](./01-basicos.md))

<details>
<summary>Solución - Ejercicio 1.1</summary>
<p>a) Aⁿ = {aⁿ}, así que AⁿB = {aⁿb}: <strong>1 palabra</strong>.
b) AⁿB = {aⁿb, aⁿ}: <strong>2 palabras</strong>.
c) Aⁿ = {λ, a, a², …, aⁿ} (n+1 palabras, porque cada factor aporta a o λ). Al concatenar con {b, λ} quedan {aᵏb, aᵏ / 0 ≤ k ≤ n}: <strong>2(n+1) palabras</strong>, todas distintas.
d) {aᵏb / 0 ≤ k ≤ n}: <strong>n+1 palabras</strong>.</p>
<p><strong>Concepto clave:</strong> si λ ∈ A, entonces Aⁱ ⊆ Aⁿ para i ≤ n.</p>
</details>

<details>
<summary>Solución - Ejercicio 1.2</summary>
<p>a) <strong>V.</strong> ∅* = ∅⁰ ∪ ∅¹ ∪ … = {λ} ∪ ∅ ∪ … = {λ}.
b) <strong>V.</strong> ∅⁺ = ∅¹ ∪ ∅² ∪ … y cada ∅ⁱ (i ≥ 1) es ∅, porque ∅ es absorbente.
c) <strong>V.</strong> {λ}ⁱ = {λ} para todo i ≥ 1.
d) <strong>F.</strong> Contraejemplo: L = a* es infinito y L* = (a*)* = a* = L.</p>
<p><strong>Concepto clave:</strong> ∅* = {λ} es un clásico de V/F: la clausura <strong>siempre</strong> contiene λ.</p>
</details>

<details>
<summary>Solución - Ejercicio 1.3</summary>
<p>S → 1; S → 1B → 10S → 101; S → 1B → 10S → 101B → 10101; …
Palabras más cortas: 1, 101, 10101, 1010101. <strong>L(G) = {1(01)ⁿ / n ≥ 0} = 1(01)*</strong>.
G es <strong>tipo 3</strong>, lineal por derecha. Es la G2 del apunte <code>ER GR.pdf</code>.</p>
</details>

<details>
<summary>Solución - Ejercicio 1.4</summary>
<p><strong>F.</strong> La única derivación es S → aSb → aaSbb → aabb, pero aunque hubiera varias <em>derivaciones</em> eso no alcanza: la ambigüedad requiere <strong>dos árboles distintos</strong>. Acá cada palabra aⁿbⁿ tiene un único árbol (la regla aplicada en cada nivel queda determinada por la cantidad de a's), así que la gramática <strong>no es ambigua</strong>.</p>
</details>

## Intermedios ([02-intermedios.md](./02-intermedios.md))

<details>
<summary>Solución - Ejercicio 2.1</summary>
<p>a) S ::= aSb | aS | λ. aSb agrega un par y aS agrega una a sobrante, así que siempre hay m ≥ n. Es tipo 2. (Es ambigua: aab sale como aS→a(aSb) o como aSb→a(aS)b. Una no ambigua: S ::= aSb | A, A ::= aA | λ.)
b) S ::= aSa | B, B ::= bBa | λ. Primero las k a's emparejadas con k a's finales, después las m b's emparejadas con m a's. Tipo 2. Ej.: abaa = a(b(λ)a)a con k = 1, m = 1, n = 2 ✓.
c) S ::= 0S0 | 1S1 | a. Tipo 2 (palíndromos con marca central).
Los tres lenguajes son <strong>CFL no regulares</strong>: exigen recordar una cantidad no acotada (ver U2.7, lema del bombeo).</p>
</details>

<details>
<summary>Solución - Ejercicio 2.2</summary>
<p><strong>L*·L* = L*.</strong> (⊇) w ∈ L* ⇒ w = w·λ con λ ∈ L*. (⊆) w = xy con x concatenación de i palabras de L e y de j palabras de L ⇒ w es concatenación de i + j palabras de L ⇒ w ∈ L*.
<strong>(L*)* = L*.</strong> (⊇) L* = (L*)¹ ⊆ (L*)*. (⊆) Una palabra de (L*)* es una concatenación de k palabras de L*. Por lo anterior aplicado k veces, está en L*. (k = 0 da λ ∈ L*.)</p>
</details>

<details>
<summary>Solución - Ejercicio 2.3</summary>
<p>a) La gramática es <strong>tipo 2</strong> (mezcla aS con Sb). Genera a*b*, que es <strong>tipo 3</strong>.
b) Las producciones dependen del contexto y ninguna es compresora (CB ::= BC va de longitud 2 a 2), así que la gramática es <strong>tipo 1</strong>. Estrictamente, CB ::= BC no tiene la forma xAy ::= xvy de Jurado, pero las gramáticas no compresoras tienen el mismo poder generativo que las de tipo 1 y por eso se clasifica igual. Genera {aⁿbⁿcⁿ / n ≥ 1}, que es <strong>tipo 1</strong> (no es CFL, ver U3.3).
c) <strong>Tipo 3</strong>, lineal por derecha. Genera (ab)⁺, <strong>tipo 3</strong>.</p>
</details>

<details>
<summary>Solución - Ejercicio 2.4</summary>
<ol>
<li><strong>Generativos:</strong> S (S ::= c), B (B ::= b), D (D ::= d), A (A ::= D), E (E ::= eS). <strong>C es no generativo</strong> (C ::= cC no termina nunca). Se borran C y las reglas que lo usan: B ::= b.</li>
<li><strong>Accesibles desde S:</strong> A, B, y después D (por A ::= D). <strong>E es inaccesible</strong>.</li>
<li>Gramática limpia: S ::= aA | bB | c, A ::= aA | D, B ::= b, D ::= d.</li>
<li>Para que además esté bien formada, se elimina la redenominación A ::= D: A ::= aA | d, y D queda inaccesible, así que se borra.
Resultado: S ::= aA | bB | c, A ::= aA | d, B ::= b. L = a⁺d ∪ {bb, c}.</li>
</ol>
</details>

## Avanzados ([03-avanzados.md](./03-avanzados.md))

<details>
<summary>Solución - Ejercicio 3.1</summary>
<p>L₁ ∪ L₂ contiene a y b, así que (L₁ ∪ L₂)* = {a,b}*.
<strong>(L₁L₂)* = {a,b}*: sí.</strong> (⊆) es obvio. (⊇) Toda palabra de {a,b}* es una concatenación de símbolos sueltos, y cada a = a·λ ∈ L₁L₂ y cada b = λ·b ∈ L₁L₂. Entonces cada símbolo es una palabra de L₁L₂ y la concatenación está en (L₁L₂)*.
<strong>L₁*L₂* = a*b* ≠ {a,b}*:</strong> ba ∈ {a,b}* pero ba ∉ a*b*.</p>
</details>

<details>
<summary>Solución - Ejercicio 3.2</summary>
<p>G: S ::= aSbS | bSaS | λ.
<strong>L(G) ⊆ L:</strong> cada regla agrega igual cantidad de a's y b's (0 o 1 de cada), así que por inducción en la derivación toda cadena generada está balanceada.
<strong>L ⊆ L(G):</strong> por inducción en |w|. λ se genera. Si w ∈ L, w ≠ λ y w empieza con a, sea d(prefijo) = #a − #b. d arranca en 1 después de la primera a y termina en 0. Sea u·b el prefijo más corto (después de la primera a) donde d vuelve a 0: w = a·u·b·v, con u balanceada (está entre la a y su b) y v balanceada (el total es 0). Por hipótesis inductiva, S →* u y S →* v, así que S → aSbS →* aubv = w. El caso de una b inicial es simétrico.
Chequeo: abba = a(λ)b(ba) con S → bSaS → ba ✓.</p>
</details>

<details>
<summary>Solución - Ejercicio 3.3</summary>
<p><strong>Falso.</strong> Jurado (Teo. 2.1) asegura que la gramática es <em>recursiva</em> (A →⁺ xAy), pero la recursión puede ser indirecta. Contraejemplo: S ::= aT | λ, T ::= bS genera (ab)*, que es infinito, y no tiene ninguna producción A ::= xAy. Lo que sí vale es que existe una <strong>derivación</strong> recursiva S → aT → abS.</p>
</details>

## Tipo examen ([04-tipo-examen.md](./04-tipo-examen.md))

<details>
<summary>Solución - Ejercicio 4.1</summary>
<p><strong>La falsa es c).</strong> Primero, no existe el concepto de lenguajes equivalentes: dos lenguajes son <strong>iguales o no</strong>. La equivalencia se define entre gramáticas (G ≡ G' ⇔ L(G) = L(G')) o entre autómatas. Segundo, una gramática genera <strong>un único</strong> lenguaje, así que &quot;dos lenguajes generados con la misma gramática&quot; son el mismo lenguaje. Y lenguajes iguales pueden venir de gramáticas distintas (ej. G1 y G2 del apunte generan {1, 100}).
a) es verdadera (L ⊆ A*). b) es verdadera: el alfabeto es no vacío, así que con un símbolo a se forman a, aa, aaa, …</p>
</details>

<details>
<summary>Solución - Ejercicio 4.2</summary>
<p><strong>Sí.</strong> L = A* (o L = a*): A*·A* = A* (ver ejercicio 2.2). Más en general, cualquier L* cumple L* = (L*)².
Condición necesaria: si L = L² con L ≠ ∅, entonces λ ∈ L. Sea w ∈ L de longitud mínima: si |w| &gt; 0, toda palabra de L² mide al menos 2|w| &gt; |w|, entonces w ∉ L², lo cual es absurdo. Por eso los ejemplos siempre contienen λ.</p>
</details>

<details>
<summary>Solución - Ejercicio 4.3</summary>
<p>a) <strong>F.</strong> La ambigüedad es de la gramática. S ::= SS | a | λ es ambigua y genera a*, que tiene la gramática no ambigua S ::= aS | λ. Es inherentemente ambiguo solo si <strong>toda</strong> gramática del lenguaje es ambigua.
b) <strong>V.</strong> A ::= a, A ::= aB y S ::= λ tienen un solo VN a la izquierda, que es la forma A ::= v del tipo 2. (En la jerarquía, G3 ⊂ G2.)
c) <strong>V.</strong> Por definición L* = ⋃ᵢ≥₀ Lⁱ = L⁰ ∪ ⋃ᵢ≥₁ Lⁱ = {λ} ∪ L⁺.
d) <strong>F.</strong> Son <strong>equivalentes</strong> pero no iguales. S ::= aS | λ y S ::= Sa | λ generan a* y son gramáticas distintas.</p>
</details>

<details>
<summary>Solución - Ejercicio 4.4</summary>
<p>A genera cadenas de a's de longitud impar: A ::= a da 1, y AaA da |x| + 1 + |y|, que es impar si x e y lo son. Todas las impares se generan (A → AaA con el A derecho → a suma 2). <strong>L(G) = {a²ⁿ⁺¹ / n ≥ 0} ∪ {λ}</strong>. Observá que b nunca aparece.
<strong>G es tipo 2</strong> (A ::= AaA) y <strong>L(G) es tipo 3</strong>: su ER es λ | a(aa)*.
<strong>G es ambigua:</strong> aaaaa tiene dos árboles, A → AaA con el A izquierdo expandido a aaa, o con el A derecho expandido a aaa.</p>
</details>

## Guía de TP ([05-guia-tp.md](./05-guia-tp.md))

<details>
<summary>Solución - Ejercicio 1</summary>
<p>a) A = {0, 1}
b) A = {a, b, c, …, z}
c) A = {0, 2, 4, 6, 8}</p>
<p>Los tres son conjuntos <strong>finitos y no vacíos</strong> de símbolos, que es lo que exige la definición de alfabeto. Un número binario como 1011 es una <em>palabra</em> sobre {0,1}, no un símbolo.</p>
<p><strong>Concepto clave:</strong> alfabeto = conjunto finito y no vacío de símbolos.</p>
</details>

<details>
<summary>Solución - Ejercicio 2</summary>
<p>|d| = 1, |fff| = 3, |efdg| = 4, |λ| = 0.</p>
<p><strong>Concepto clave:</strong> λ es la única palabra de longitud 0, y existe sobre cualquier alfabeto.</p>
</details>

<details>
<summary>Solución - Ejercicio 3</summary>
<table>
<thead>
<tr>
<th></th>
<th>Afirmación</th>
<th>V/F</th>
<th>Justificación</th>
</tr>
</thead>
<tbody>
<tr>
<td>a</td>
<td>1 ∈ A</td>
<td><strong>V</strong></td>
<td>1 es elemento de A</td>
</tr>
<tr>
<td>b</td>
<td>c ∉ B</td>
<td><strong>F</strong></td>
<td>c es elemento de B</td>
</tr>
<tr>
<td>c</td>
<td>a ⊂ C</td>
<td><strong>F</strong></td>
<td>a es un <strong>elemento</strong>, no un conjunto: lo correcto es a ∈ C. La inclusión relaciona conjuntos</td>
</tr>
<tr>
<td>d</td>
<td>{a} ⊂ C</td>
<td><strong>V</strong></td>
<td>{a} ⊆ C y {a} ≠ C (inclusión estricta)</td>
</tr>
<tr>
<td>e</td>
<td>C ⊆ B</td>
<td><strong>V</strong></td>
<td>a ∈ B y b ∈ B</td>
</tr>
<tr>
<td>f</td>
<td>{a, b} ⊂ C</td>
<td><strong>F</strong></td>
<td>{a,b} = C, así que no es inclusión <strong>estricta</strong>. Si ⊂ se leyera como ⊆ sería V: aclaralo en el examen</td>
</tr>
<tr>
<td>g</td>
<td>∅ ⊆ C</td>
<td><strong>V</strong></td>
<td>∅ es subconjunto de todo conjunto</td>
</tr>
<tr>
<td>h</td>
<td>C ⊆ ∅</td>
<td><strong>F</strong></td>
<td>C tiene elementos que no están en ∅</td>
</tr>
</tbody>
</table>
<p><strong>Concepto clave:</strong> ∈ relaciona un elemento con un conjunto; ⊆ y ⊂ relacionan conjuntos. Lo mismo pasa con palabras y lenguajes: w ∈ L, pero {w} ⊆ L.</p>
</details>

<details>
<summary>Solución - Ejercicio 4</summary>
<table>
<thead>
<tr>
<th>Expresión</th>
<th>Desarrollo</th>
<th>Resultado</th>
<th>Longitud</th>
</tr>
</thead>
<tbody>
<tr>
<td>x.x</td>
<td>aa·aa</td>
<td>aaaa</td>
<td>4</td>
</tr>
<tr>
<td>x.y</td>
<td>aa·b</td>
<td>aab</td>
<td>3</td>
</tr>
<tr>
<td>zʳ.x</td>
<td>abc·aa</td>
<td>abcaa</td>
<td>5</td>
</tr>
<tr>
<td>y².x³</td>
<td>bb·aaaaaa</td>
<td>bbaaaaaa</td>
<td>8</td>
</tr>
<tr>
<td>z⁰.(xz)²</td>
<td>λ·(aacba)(aacba)</td>
<td>aacbaaacba</td>
<td>10</td>
</tr>
</tbody>
</table>
<p>Para controlar: |y².x³| = 2|y| + 3|x| = 2 + 6 = 8 y |(xz)²| = 2(|x| + |z|) = 2·5 = 10.</p>
<p><strong>Concepto clave:</strong> |xⁱ| = i|x|, x⁰ = λ y |xʳ| = |x|.</p>
</details>

<details>
<summary>Solución - Ejercicio 5</summary>
<p>a) A ∪ B = {01, 10, 1, 0}
b) A ∩ B = {10}
c) A − B = {01}
d) A² = {01·01, 01·10, 10·01, 10·10} = {0101, 0110, 1001, 1010}
e) A·B = {01·1, 01·0, 01·10, 10·1, 10·0, 10·10} = {011, 010, 0110, 101, 100, 1010}</p>
<p><strong>Concepto clave:</strong> concatenación de lenguajes = todas las combinaciones (palabra de A)·(palabra de B), en ese orden.</p>
</details>

<details>
<summary>Solución - Ejercicio 6</summary>
<p>a) {λ, b, aa, ab, bb}
b) L3 (λ ya estaba en L3)
c) {λ} (∅ es neutro de la unión)
d) ∅ (λ ∉ L2)
e) {b, aa, bb}
f) ∅
g) ∅. ¡Ojo! {λ} ∩ ∅ = ∅: {λ} no es vacío pero ∅ no tiene nada en común con él.
h) ∅ (λ ∈ L3)
i) L2* ({λ} es neutro de la concatenación)
j) {b, aa, ba, bb}
k) L1² = {λ}, así que L1² ∩ L3 = {λ}
l) L2² tiene 4 × 4 = 16 combinaciones, pero <strong>bbb</strong> aparece dos veces (b·bb = bb·b), así que quedan 15 palabras:
L2² = {bb, aab, abb, baa, bab, bbb, aaaa, aaab, aabb, abaa, abab, abbb, bbaa, bbab, bbbb}
L1 ∪ L2² = {λ} ∪ L2² (16 palabras).</p>
<p><strong>Concepto clave:</strong> ∅ es neutro de ∪ y absorbente de ·; {λ} es neutro de ·. |L·M| puede ser menor que |L|·|M|.</p>
</details>

<details>
<summary>Solución - Ejercicio 7</summary>
<p>La gramática es lineal por izquierda: construye la palabra de derecha a izquierda y <strong>termina</strong> con S ::= a|b|c, que queda en el primer lugar. L(G) son las palabras que empiezan con letra seguidas de letras o dígitos.</p>
<table>
<thead>
<tr>
<th>Cadena</th>
<th>¿∈ L(G)?</th>
<th>Derivación / motivo</th>
</tr>
</thead>
<tbody>
<tr>
<td>a</td>
<td>Sí</td>
<td>S → a</td>
</tr>
<tr>
<td>ab0</td>
<td>Sí</td>
<td>S → S0 → Sb0 → ab0</td>
</tr>
<tr>
<td>a0c01</td>
<td>Sí</td>
<td>S → S1 → S01 → Sc01 → S0c01 → a0c01</td>
</tr>
<tr>
<td>0a</td>
<td>No</td>
<td>Empieza con dígito: el primer símbolo siempre sale de S ::= a|b|c</td>
</tr>
<tr>
<td>11</td>
<td>No</td>
<td>Ídem</td>
</tr>
<tr>
<td>aaa</td>
<td>Sí</td>
<td>S → Sa → Saa → aaa</td>
</tr>
</tbody>
</table>
<p><strong>Concepto clave:</strong> para probar que w ∈ L(G) se da una derivación; para probar que w ∉ L(G) se argumenta con una propiedad invariante de todas las cadenas generadas.</p>
</details>

<details>
<summary>Solución - Ejercicio 8</summary>
<p><strong>A</strong> (incluye λ y las que empiezan con 0):
GA = &lt;{0,1}, {S, R}, S, {S ::= λ | 0 | 0R, R ::= 0R | 1R | 0 | 1}&gt;</p>
<p><strong>B</strong> (incluye la cadena 1):
GB = &lt;{0,1}, {S, R}, S, {S ::= 1 | 1R, R ::= 0R | 1R | 1}&gt;</p>
<p>Las dos son <strong>regulares (tipo 3)</strong>, lineales por derecha. Chequeo: en GA, 0110 sale por S → 0R → 01R → 011R → 0110 y 10 no se puede generar. En GB, 101 sale por S → 1R → 10R → 101 y 10 no se puede generar, porque R siempre termina en 1.</p>
<p><strong>Concepto clave:</strong> en una GR lineal por derecha, cada no terminal &quot;recuerda&quot; en qué situación está la cadena (R = &quot;ya empezó bien, falta el resto&quot;).</p>
</details>

<details>
<summary>Solución - Ejercicio 9</summary>
<p><strong>a)</strong> L(G) = {baⁿ / n ≥ 1}.</p>
<pre><code>ba:      S              baaa:     S
        / \                      / \
       b   A                    b   A
           |                       / \
           a                      a   A
                                     / \
                                    a   A
                                        |
                                        a
</code></pre>
<p>aab (empieza con a) y λ <strong>no se pueden generar</strong>.</p>
<p><strong>b)</strong> A genera λ o a. B ::= b | BA genera b seguida de una secuencia de A's (cada una λ o a), o sea b·a*. L(G) = {λ, a} ∪ {baⁿ / n ≥ 0}.</p>
<pre><code>a:   S      b:   S      λ:   S      baa:      S
     |           |           |                |
     A           B           A                B
     |           |           |               / \
     a           b           λ              B   A
                                           / \   \
                                          B   A   a
                                          |   |
                                          b   a
</code></pre>
<p>aab y bbaa <strong>no se pueden generar</strong>: solo hay una b y está al principio.</p>
<p>Observación: esta gramática es <strong>ambigua</strong>. b tiene infinitos árboles (B → b, B → BA → bλ, B → BAA → bλλ, …).</p>
<p><strong>Concepto clave:</strong> las hojas del árbol, leídas de izquierda a derecha, dan la cadena; λ aparece como hoja de A ::= λ.</p>
</details>

<details>
<summary>Solución - Ejercicio 10</summary>
<p><strong>a)</strong> Cadena <strong>a</strong>:</p>
<pre><code> S        S
 |       / \
 a      a   S
            |
            λ
</code></pre>
<p>(También S → SS con S → a y S → λ.)</p>
<p><strong>b)</strong> Cadena <strong>aab</strong>:</p>
<pre><code>     S                    S
    / \               / | | \
   a   S             a  S b  S
     / | | \            |    |
    a  S b  S         / \    λ
       |    |        a   S
       λ    λ            |
                         λ
</code></pre>
<p>En el primer árbol la b se empareja con la segunda a; en el segundo, con la primera.</p>
<p><strong>c)</strong> Cadena <strong>aabcc</strong> (L(G) = {λ} ∪ a⁺b⁺c⁺):</p>
<pre><code>      S                      S
    / | \                  / | \
   a  A  c                a  A  c
     / \                    / \
    a   A                  A   c
       / \                / \
      A   c              a   A
      |                      |
      B                      B
      |                      |
      b                      b
</code></pre>
<p>La primera agrega a antes que c y la segunda al revés.</p>
<p><strong>Característica común:</strong> las tres gramáticas son <strong>ambiguas</strong>: existe al menos una cadena con dos árboles distintos. Son ambigüedades de la gramática, no del lenguaje: cada uno de esos lenguajes tiene gramáticas no ambiguas. Por ejemplo, a) genera a*, y S ::= aS | λ no es ambigua.</p>
<p><strong>Concepto clave:</strong> ambigua = una sentencia con dos árboles (o dos derivaciones más a la izquierda) distintos.</p>
</details>

<details>
<summary>Solución - Ejercicio 11</summary>
<p><strong>No.</strong> L(G1) = {aⁿbⁿ / n ≥ 0} y L(G2) = {aⁿbⁿ / n ≥ 1}: A genera aⁿbⁿ con n ≥ 0, y S ::= aAb le agrega un par. λ ∈ L(G1) pero λ ∉ L(G2), así que L(G1) ≠ L(G2) y las gramáticas no son equivalentes.</p>
<p><strong>Concepto clave:</strong> para refutar la equivalencia alcanza con <strong>una cadena</strong> que esté en un lenguaje y no en el otro.</p>
</details>

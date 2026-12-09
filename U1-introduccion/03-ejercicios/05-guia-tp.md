# Práctica 1 — Introducción a Lenguajes Formales (resuelta)

> **Unidad:** U1 · **Fuente:** `docs/Unidad 1 - Introduccion a LF/Practica 1 Intro Lenguajes Formales.pdf`
> **Soluciones:** desplegá cada bloque; también están en [00-soluciones.md](./00-soluciones.md).

> Resolvé cada ejercicio en papel antes de abrir la solución.

## Mapa de la guía

| Ej. | Tema | Tipo | Teoría |
|---|---|---|---|
| 1–2 | Alfabeto, longitud | Definición | [U1.1](../01-resumen/01-palabras-y-lenguajes.md#alfabeto-palabra-y-longitud) |
| 3 | Pertenencia e inclusión | V/F | Conjuntos (prerrequisito) |
| 4 | Operaciones con palabras | Cálculo | [U1.1](../01-resumen/01-palabras-y-lenguajes.md#operaciones-con-palabras) |
| 5–6 | Operaciones con lenguajes | Cálculo | [U1.1](../01-resumen/01-palabras-y-lenguajes.md#operaciones-con-lenguajes) |
| 7 | Pertenencia a L(G) | Derivación | [U1.2](../01-resumen/02-gramaticas-y-chomsky.md#gramática-formal) |
| 8 | Diseño de gramáticas | Construcción | [U1.2](../01-resumen/02-gramaticas-y-chomsky.md) |
| 9 | Árboles de derivación | Construcción | [U1.2](../01-resumen/02-gramaticas-y-chomsky.md#árboles-de-derivación) |
| 10 | Ambigüedad | Construcción + teoría | [U1.2](../01-resumen/02-gramaticas-y-chomsky.md#ambigüedad) |
| 11 | Equivalencia de gramáticas | Justificación | [U1.2](../01-resumen/02-gramaticas-y-chomsky.md#gramática-formal) |

---

## Ejercicio 1

> Definir el alfabeto para: a) los números binarios b) las letras minúsculas c) los dígitos pares

<details>
<summary>Solución - Ejercicio 1</summary>
<p>a) A = {0, 1}
b) A = {a, b, c, …, z}
c) A = {0, 2, 4, 6, 8}</p>
<p>Los tres son conjuntos <strong>finitos y no vacíos</strong> de símbolos, que es lo que exige la definición de alfabeto. Un número binario como 1011 es una <em>palabra</em> sobre {0,1}, no un símbolo.</p>
<p><strong>Concepto clave:</strong> alfabeto = conjunto finito y no vacío de símbolos.</p>
</details>

---

## Ejercicio 2

> Definir la longitud de las siguientes sartas sobre A = {e, f, d, g}: a) d b) fff c) efdg d) λ

<details>
<summary>Solución - Ejercicio 2</summary>
<p>|d| = 1, |fff| = 3, |efdg| = 4, |λ| = 0.</p>
<p><strong>Concepto clave:</strong> λ es la única palabra de longitud 0, y existe sobre cualquier alfabeto.</p>
</details>

---

## Ejercicio 3

> Dados A = {1,2,3}, B = {a,b,c,d} y C = {a,b}, determinar y justificar si son V o F:
> a) 1 ∈ A b) c ∉ B c) a ⊂ C d) {a} ⊂ C e) C ⊆ B f) {a, b} ⊂ C g) ∅ ⊆ C h) C ⊆ ∅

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

---

## Ejercicio 4

> Sea A = {a,b,c} y x = aa, y = b, z = cba. Definir x.x, x.y, zʳ.x, y².x³, z⁰.(xz)² y dar sus longitudes.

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

---

## Ejercicio 5

> Dados A = {01,10} y B = {1,0,10}, encontrar: a) A ∪ B b) A ∩ B c) A – B d) A² e) A.B

<details>
<summary>Solución - Ejercicio 5</summary>
<p>a) A ∪ B = {01, 10, 1, 0}
b) A ∩ B = {10}
c) A − B = {01}
d) A² = {01·01, 01·10, 10·01, 10·10} = {0101, 0110, 1001, 1010}
e) A·B = {01·1, 01·0, 01·10, 10·1, 10·0, 10·10} = {011, 010, 0110, 101, 100, 1010}</p>
<p><strong>Concepto clave:</strong> concatenación de lenguajes = todas las combinaciones (palabra de A)·(palabra de B), en ese orden.</p>
</details>

---

## Ejercicio 6

> Sean L1 = {λ}, L2 = {b, aa, ab, bb}, L3 = {λ, a, b, aa, bb} y L4 = ∅ sobre A = {a, b}. Obtener:
> a) L1 ∪ L2 b) L1 ∪ L3 c) L1 ∪ L4 d) L1 ∩ L2 e) L2 ∩ L3 f) L3 ∩ L4 g) L1 ∩ L4 h) L1 − L3 i) L1 . L2\* j) L2ᴿ k) L1² ∩ L3 l) L1 ∪ L2²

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

---

## Ejercicio 7

> Sea G = <{a,b,c,0,1}, {S}, S, {S ::= a|b|c|Sa|Sb|Sc|S0|S1}>. Determinar si pertenecen a L(G): a, ab0, a0c01, 0a, 11, aaa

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

---

## Ejercicio 8

> Escribir gramáticas para: A = cadenas de bits que no comiencen con 1; B = cadenas de bits que comiencen y terminen con 1

<details>
<summary>Solución - Ejercicio 8</summary>
<p><strong>A</strong> (incluye λ y las que empiezan con 0):
GA = &lt;{0,1}, {S, R}, S, {S ::= λ | 0 | 0R, R ::= 0R | 1R | 0 | 1}&gt;</p>
<p><strong>B</strong> (incluye la cadena 1):
GB = &lt;{0,1}, {S, R}, S, {S ::= 1 | 1R, R ::= 0R | 1R | 1}&gt;</p>
<p>Las dos son <strong>regulares (tipo 3)</strong>, lineales por derecha. Chequeo: en GA, 0110 sale por S → 0R → 01R → 011R → 0110 y 10 no se puede generar. En GB, 101 sale por S → 1R → 10R → 101 y 10 no se puede generar, porque R siempre termina en 1.</p>
<p><strong>Concepto clave:</strong> en una GR lineal por derecha, cada no terminal &quot;recuerda&quot; en qué situación está la cadena (R = &quot;ya empezó bien, falta el resto&quot;).</p>
</details>

---

## Ejercicio 9

> Graficar el árbol de derivación para las sartas que puedan generarse:
> a) S ::= bA, A ::= aA | a. Sartas: ba, aab, baaa, λ
> b) S ::= A | B, A ::= λ | a, B ::= b | BA. Sartas: a, b, aab, bbaa, baa, λ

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

---

## Ejercicio 10

> Construir dos árboles de derivación diferentes para una misma cadena de L(G). ¿Qué características tienen estas gramáticas?
> a) S ::= SS | a | aS | λ b) S ::= aS | aSbS | λ c) S ::= λ | aAc, A ::= aA | Ac | B, B ::= b | Bb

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

---

## Ejercicio 11

> ¿Son equivalentes las gramáticas {S::=aSb|ab|λ} y {S::=aAb|ab, A::=aAb|λ}? Justificar.

<details>
<summary>Solución - Ejercicio 11</summary>
<p><strong>No.</strong> L(G1) = {aⁿbⁿ / n ≥ 0} y L(G2) = {aⁿbⁿ / n ≥ 1}: A genera aⁿbⁿ con n ≥ 0, y S ::= aAb le agrega un par. λ ∈ L(G1) pero λ ∉ L(G2), así que L(G1) ≠ L(G2) y las gramáticas no son equivalentes.</p>
<p><strong>Concepto clave:</strong> para refutar la equivalencia alcanza con <strong>una cadena</strong> que esté en un lenguaje y no en el otro.</p>
</details>

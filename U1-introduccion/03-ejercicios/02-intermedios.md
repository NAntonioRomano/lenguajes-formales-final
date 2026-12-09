# Ejercicios intermedios — U1 Introducción

> **Dificultad:** intermedia · **Tipos:** diseño de gramáticas, demostraciones cortas, clasificación

---

## Ejercicio 2.1

**Tipo:** construcción · *(Jurado 2.5)*

Diseñá gramáticas para: a) L2 = {aᵐbⁿ / m ≥ n ≥ 0} b) L3 = {aᵏbᵐaⁿ / n = k + m} c) L4 = {w a w⁻¹ / w ∈ {0,1}\*}. Clasificalas.

<details>
<summary>Pista</summary>
<p>En b), cada a o b del principio necesita &quot;su&quot; a al final: generá de afuera hacia adentro.</p>
</details>

<details>
<summary>Solución - Ejercicio 2.1</summary>
<p>a) S ::= aSb | aS | λ. aSb agrega un par y aS agrega una a sobrante, así que siempre hay m ≥ n. Es tipo 2. (Es ambigua: aab sale como aS→a(aSb) o como aSb→a(aS)b. Una no ambigua: S ::= aSb | A, A ::= aA | λ.)
b) S ::= aSa | B, B ::= bBa | λ. Primero las k a's emparejadas con k a's finales, después las m b's emparejadas con m a's. Tipo 2. Ej.: abaa = a(b(λ)a)a con k = 1, m = 1, n = 2 ✓.
c) S ::= 0S0 | 1S1 | a. Tipo 2 (palíndromos con marca central).
Los tres lenguajes son <strong>CFL no regulares</strong>: exigen recordar una cantidad no acotada (ver U2.7, lema del bombeo).</p>
</details>

---

## Ejercicio 2.2

**Tipo:** demostración

Probá que para todo lenguaje L: (L\*)\* = L\* y L\*·L\* = L\*.

<details>
<summary>Solución - Ejercicio 2.2</summary>
<p><strong>L*·L* = L*.</strong> (⊇) w ∈ L* ⇒ w = w·λ con λ ∈ L*. (⊆) w = xy con x concatenación de i palabras de L e y de j palabras de L ⇒ w es concatenación de i + j palabras de L ⇒ w ∈ L*.
<strong>(L*)* = L*.</strong> (⊇) L* = (L*)¹ ⊆ (L*)*. (⊆) Una palabra de (L*)* es una concatenación de k palabras de L*. Por lo anterior aplicado k veces, está en L*. (k = 0 da λ ∈ L*.)</p>
</details>

---

## Ejercicio 2.3

**Tipo:** clasificación

Para cada gramática, indicá su tipo de Chomsky (el más restrictivo) y el tipo del lenguaje que genera:
a) S ::= aS | Sb | λ b) S ::= aSBC | aBC, CB ::= BC, aB ::= ab, bB ::= bb, bC ::= bc, cC ::= cc c) S ::= aA, A ::= bS | b

<details>
<summary>Solución - Ejercicio 2.3</summary>
<p>a) La gramática es <strong>tipo 2</strong> (mezcla aS con Sb). Genera a*b*, que es <strong>tipo 3</strong>.
b) Las producciones dependen del contexto y ninguna es compresora (CB ::= BC va de longitud 2 a 2), así que la gramática es <strong>tipo 1</strong>. Estrictamente, CB ::= BC no tiene la forma xAy ::= xvy de Jurado, pero las gramáticas no compresoras tienen el mismo poder generativo que las de tipo 1 y por eso se clasifica igual. Genera {aⁿbⁿcⁿ / n ≥ 1}, que es <strong>tipo 1</strong> (no es CFL, ver U3.3).
c) <strong>Tipo 3</strong>, lineal por derecha. Genera (ab)⁺, <strong>tipo 3</strong>.</p>
</details>

---

## Ejercicio 2.4

**Tipo:** simplificación

Hacé limpia la gramática: S ::= aA | bB | c, A ::= aA | D, B ::= b | bC, C ::= cC, D ::= d, E ::= eS.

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

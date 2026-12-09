# Ejercicios básicos — U1 Introducción

> **Dificultad:** básica · **Tipos:** cálculo, V/F, construcción simple
> **Soluciones:** desplegá cada bloque o mirá [00-soluciones.md](./00-soluciones.md).

---

## Ejercicio 1.1

**Tipo:** cálculo · *(Jurado, problema 2.1)*

Sobre Σ = {a, b}, ¿cuántas palabras tiene AⁿB (n fijo) y cómo son, si:
a) A = {a}, B = {b} b) A = {a}, B = {b, λ} c) A = {a, λ}, B = {b, λ} d) A = {a, λ}, B = {b}?

<details>
<summary>Pista</summary>
<p>Calculá primero Aⁿ: si λ ∈ A, en cada uno de los n factores podés &quot;no poner nada&quot;.</p>
</details>

<details>
<summary>Solución - Ejercicio 1.1</summary>
<p>a) Aⁿ = {aⁿ}, así que AⁿB = {aⁿb}: <strong>1 palabra</strong>.
b) AⁿB = {aⁿb, aⁿ}: <strong>2 palabras</strong>.
c) Aⁿ = {λ, a, a², …, aⁿ} (n+1 palabras, porque cada factor aporta a o λ). Al concatenar con {b, λ} quedan {aᵏb, aᵏ / 0 ≤ k ≤ n}: <strong>2(n+1) palabras</strong>, todas distintas.
d) {aᵏb / 0 ≤ k ≤ n}: <strong>n+1 palabras</strong>.</p>
<p><strong>Concepto clave:</strong> si λ ∈ A, entonces Aⁱ ⊆ Aⁿ para i ≤ n.</p>
</details>

---

## Ejercicio 1.2

**Tipo:** V/F justificado

a) λ ∈ ∅\* b) ∅⁺ = ∅ c) {λ}⁺ = {λ} d) Si L es infinito, L\* ≠ L

<details>
<summary>Solución - Ejercicio 1.2</summary>
<p>a) <strong>V.</strong> ∅* = ∅⁰ ∪ ∅¹ ∪ … = {λ} ∪ ∅ ∪ … = {λ}.
b) <strong>V.</strong> ∅⁺ = ∅¹ ∪ ∅² ∪ … y cada ∅ⁱ (i ≥ 1) es ∅, porque ∅ es absorbente.
c) <strong>V.</strong> {λ}ⁱ = {λ} para todo i ≥ 1.
d) <strong>F.</strong> Contraejemplo: L = a* es infinito y L* = (a*)* = a* = L.</p>
<p><strong>Concepto clave:</strong> ∅* = {λ} es un clásico de V/F: la clausura <strong>siempre</strong> contiene λ.</p>
</details>

---

## Ejercicio 1.3

**Tipo:** construcción

Dada G = <{0,1}, {S, B}, S, {S ::= 1B | 1, B ::= 0S}>, listá las 4 palabras más cortas de L(G), describí L(G) y clasificá G.

<details>
<summary>Solución - Ejercicio 1.3</summary>
<p>S → 1; S → 1B → 10S → 101; S → 1B → 10S → 101B → 10101; …
Palabras más cortas: 1, 101, 10101, 1010101. <strong>L(G) = {1(01)ⁿ / n ≥ 0} = 1(01)*</strong>.
G es <strong>tipo 3</strong>, lineal por derecha. Es la G2 del apunte <code>ER GR.pdf</code>.</p>
</details>

---

## Ejercicio 1.4

**Tipo:** V/F justificado

"La gramática S ::= aSb | λ es ambigua porque aabb se puede obtener con más de una derivación."

<details>
<summary>Solución - Ejercicio 1.4</summary>
<p><strong>F.</strong> La única derivación es S → aSb → aaSbb → aabb, pero aunque hubiera varias <em>derivaciones</em> eso no alcanza: la ambigüedad requiere <strong>dos árboles distintos</strong>. Acá cada palabra aⁿbⁿ tiene un único árbol (la regla aplicada en cada nivel queda determinada por la cantidad de a's), así que la gramática <strong>no es ambigua</strong>.</p>
</details>

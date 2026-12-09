# Ejercicios tipo examen — U1 Introducción

> Consignas redactadas como en los finales. Indicá V/F **y justificá y/o ejemplificá** siempre: sin justificación no suma.

---

## Ejercicio 4.1

*(Inspirado en Coloquio 2025, consigna 2)* Señalar la afirmación **falsa** y justificar:
a) Un lenguaje formal es un subconjunto del lenguaje universal sobre un alfabeto.
b) El lenguaje universal sobre cualquier alfabeto es infinito.
c) Dos lenguajes son equivalentes si fueron generados con la misma gramática.

<details>
<summary>Solución - Ejercicio 4.1</summary>
<p><strong>La falsa es c).</strong> Primero, no existe el concepto de lenguajes equivalentes: dos lenguajes son <strong>iguales o no</strong>. La equivalencia se define entre gramáticas (G ≡ G' ⇔ L(G) = L(G')) o entre autómatas. Segundo, una gramática genera <strong>un único</strong> lenguaje, así que &quot;dos lenguajes generados con la misma gramática&quot; son el mismo lenguaje. Y lenguajes iguales pueden venir de gramáticas distintas (ej. G1 y G2 del apunte generan {1, 100}).
a) es verdadera (L ⊆ A*). b) es verdadera: el alfabeto es no vacío, así que con un símbolo a se forman a, aa, aaa, …</p>
</details>

---

## Ejercicio 4.2

*(Inspirado en Final 14/7/25, 2a)* ¿Existe algún lenguaje L **infinito** tal que L = L²? Justificá.

<details>
<summary>Solución - Ejercicio 4.2</summary>
<p><strong>Sí.</strong> L = A* (o L = a*): A*·A* = A* (ver ejercicio 2.2). Más en general, cualquier L* cumple L* = (L*)².
Condición necesaria: si L = L² con L ≠ ∅, entonces λ ∈ L. Sea w ∈ L de longitud mínima: si |w| &gt; 0, toda palabra de L² mide al menos 2|w| &gt; |w|, entonces w ∉ L², lo cual es absurdo. Por eso los ejemplos siempre contienen λ.</p>
</details>

---

## Ejercicio 4.3

Indicar V o F. Justificar y/o ejemplificar:
a) Si una gramática es ambigua, el lenguaje que genera es inherentemente ambiguo.
b) Toda gramática tipo 3 es también tipo 2.
c) L\* = L⁺ ∪ {λ} para todo lenguaje L.
d) Si G1 y G2 son de tipo 2 y L(G1) = L(G2), entonces G1 = G2.

<details>
<summary>Solución - Ejercicio 4.3</summary>
<p>a) <strong>F.</strong> La ambigüedad es de la gramática. S ::= SS | a | λ es ambigua y genera a*, que tiene la gramática no ambigua S ::= aS | λ. Es inherentemente ambiguo solo si <strong>toda</strong> gramática del lenguaje es ambigua.
b) <strong>V.</strong> A ::= a, A ::= aB y S ::= λ tienen un solo VN a la izquierda, que es la forma A ::= v del tipo 2. (En la jerarquía, G3 ⊂ G2.)
c) <strong>V.</strong> Por definición L* = ⋃ᵢ≥₀ Lⁱ = L⁰ ∪ ⋃ᵢ≥₁ Lⁱ = {λ} ∪ L⁺.
d) <strong>F.</strong> Son <strong>equivalentes</strong> pero no iguales. S ::= aS | λ y S ::= Sa | λ generan a* y son gramáticas distintas.</p>
</details>

---

## Ejercicio 4.4

Dada G = <{a,b}, {S, A}, S, {S ::= A | λ, A ::= AaA | a}> *(Jurado 2.4.4)*: describir L(G), clasificar G y L(G) en la jerarquía de Chomsky, y decidir si G es ambigua.

<details>
<summary>Solución - Ejercicio 4.4</summary>
<p>A genera cadenas de a's de longitud impar: A ::= a da 1, y AaA da |x| + 1 + |y|, que es impar si x e y lo son. Todas las impares se generan (A → AaA con el A derecho → a suma 2). <strong>L(G) = {a²ⁿ⁺¹ / n ≥ 0} ∪ {λ}</strong>. Observá que b nunca aparece.
<strong>G es tipo 2</strong> (A ::= AaA) y <strong>L(G) es tipo 3</strong>: su ER es λ | a(aa)*.
<strong>G es ambigua:</strong> aaaaa tiene dos árboles, A → AaA con el A izquierdo expandido a aaa, o con el A derecho expandido a aaa.</p>
</details>

# Ejercicios intermedios — U5 Análisis semántico

> **Dificultad:** intermedia · diseñar atributos para una condición.

---

## Ejercicio 2.1

**Tipo:** diseño con sintetizados

Con S ::= AB, A ::= aA | a, B ::= bB | b, aceptar solo aⁿbᵐ con m = 2n.

<details>
<summary>Solución - Ejercicio 2.1</summary>
<p><strong>A.n, B.n</strong> (enteros, sintetizados): A ::= aA': A.n &lt;&lt; A'.n + 1 · A ::= a: A.n &lt;&lt; 1 (igual para B).
S ::= AB: <strong>¡B.n = 2 · A.n!</strong>
Árbol de abb: A(1), B(2), y ¡2 = 2·1! ✓. aab: A(2), B(1), y ¡1 = 4! ✗.</p>
</details>

---

## Ejercicio 2.2

**Tipo:** mismo problema con heredados

Resolvé el 2.1 usando un heredado para B.

<details>
<summary>Solución - Ejercicio 2.2</summary>
<p>A.n sintetizado como antes. <strong>B.r</strong> (entero, <strong>heredado</strong>: &quot;b que faltan&quot;).
S ::= AB: 2 · A.n &gt;&gt; B.r
B ::= bB': B.r − 1 &gt;&gt; B'.r
B ::= b: <strong>¡B.r = 1!</strong>
abb: A.n = 1 → B.r = 2 → B'.r = 1 → la hoja verifica ¡1 = 1! ✓.
Observá que <strong>A.n tiene que ser sintetizado</strong>: sin al menos un sintetizado no hay forma de que la cantidad de a &quot;llegue&quot; a B.</p>
</details>

---

## Ejercicio 2.3

**Tipo:** paréntesis

S ::= (S)S | λ genera los paréntesis balanceados. Agregá un atributo que calcule la **profundidad máxima** de anidamiento.

<details>
<summary>Solución - Ejercicio 2.3</summary>
<p><strong>S.p</strong> (entero, sintetizado):
S1 ::= ( S2 ) S3: S1.p &lt;&lt; max(S2.p + 1, S3.p)
S ::= λ: S.p &lt;&lt; 0
(()()): el S interno de &quot;()()&quot; tiene p = max(0 + 1, max(0 + 1, 0)) = 1, y el exterior p = max(1 + 1, 0) = <strong>2</strong>.</p>
</details>

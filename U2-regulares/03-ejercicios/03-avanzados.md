# Ejercicios avanzados — U2 Lenguajes regulares

> **Dificultad:** avanzada · diseño con varias condiciones, demostraciones.

---

## Ejercicio 3.1

**Tipo:** diseño completo *(1P 2022, Ej. 2a)*

L = {w ∈ {0,1,%}\* / w es una secuencia de números binarios separados por un único %, donde cada número en posición impar es **par** y cada número en posición par es **impar**; al menos un número}. Ejemplos: 10 ∈ L; 0110%11 ∈ L; 0110%100 ∉ L; λ ∉ L. Dá el AFD mínimo, una GR y clasificá L.

<details>
<summary>Pista</summary>
<p>Un binario es par si termina en 0 e impar si termina en 1. Hay que recordar la posición (impar/par) y el último dígito.</p>
</details>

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

---

## Ejercicio 3.2

**Tipo:** demostración

Probá que L = {ww / w ∈ {a,b}\*} no es regular.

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

---

## Ejercicio 3.3

**Tipo:** equivalencia

¿Son equivalentes (a|b)\*a(a|b) y (a|b)\*(aa|ab)? ¿Y (a\*b)\*a\* con (a|b)\*? Justificá con el método más corto.

<details>
<summary>Solución - Ejercicio 3.3</summary>
<ol>
<li><strong>Sí.</strong> a(a|b) = aa | ab por distributividad, así que son la misma ER reescrita. Las dos describen &quot;el penúltimo símbolo es a&quot;.</li>
<li><strong>Sí.</strong> (a*b)*a* contiene a y b sueltas y es cerrada por concatenación: toda w ∈ {a,b}* se escribe cortando después de cada b: w = (a*b)(a*b)…(a*b)a*. Es la identidad (α*β)*α* = (α|β)*.</li>
</ol>
</details>

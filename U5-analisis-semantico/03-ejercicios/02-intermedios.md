# Ejercicios intermedios — U5 Análisis semántico

> **Dificultad:** intermedia · diseñar atributos para una condición.

---

## Ejercicio 2.1

**Tipo:** diseño con sintetizados

Con S ::= AB, A ::= aA | a, B ::= bB | b, aceptar solo aⁿbᵐ con m = 2n.

<details>
<summary>Solución - Ejercicio 2.1</summary>
<table>
<thead>
<tr>
<th>Atributo</th>
<th>En</th>
<th>Clase</th>
<th>Tipo</th>
<th>Significado</th>
</tr>
</thead>
<tbody>
<tr>
<td>n</td>
<td>A, B</td>
<td>sintetizado</td>
<td>entero</td>
<td>cantidad de letras que genera el nodo</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr>
<th>Regla gramatical</th>
<th>Regla semántica</th>
</tr>
</thead>
<tbody>
<tr>
<td>S ::= A B</td>
<td><strong>¡B.n = 2 · A.n!</strong></td>
</tr>
<tr>
<td>A ::= a A'</td>
<td>A.n &lt;&lt; A'.n + 1</td>
</tr>
<tr>
<td>A ::= a</td>
<td>A.n &lt;&lt; 1</td>
</tr>
<tr>
<td>B ::= b B'</td>
<td>B.n &lt;&lt; B'.n + 1</td>
</tr>
<tr>
<td>B ::= b</td>
<td>B.n &lt;&lt; 1</td>
</tr>
</tbody>
</table>
<p><strong>abb</strong>: A.n = 1, B.n = 2, y ¡2 = 2·1! ✓.</p>
<p align="center"><img src="../img/u5-i21-abb.svg" alt="Árbol de abb"></p>
<p><strong>aab</strong>: A.n = 2, B.n = 1, y ¡1 = 4! ✗.</p>
<p align="center"><img src="../img/u5-i21-aab.svg" alt="Árbol de aab"></p>
</details>

---

## Ejercicio 2.2

**Tipo:** mismo problema con heredados

Resolvé el 2.1 usando un heredado para B.

<details>
<summary>Solución - Ejercicio 2.2</summary>
<table>
<thead>
<tr>
<th>Atributo</th>
<th>En</th>
<th>Clase</th>
<th>Tipo</th>
<th>Significado</th>
</tr>
</thead>
<tbody>
<tr>
<td>n</td>
<td>A</td>
<td>sintetizado</td>
<td>entero</td>
<td>cantidad de a (igual que en 2.1)</td>
</tr>
<tr>
<td>r</td>
<td>B</td>
<td><strong>heredado</strong></td>
<td>entero</td>
<td>cuántas b <strong>faltan</strong> generar</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr>
<th>Regla gramatical</th>
<th>Regla semántica</th>
</tr>
</thead>
<tbody>
<tr>
<td>S ::= A B</td>
<td>2 · A.n &gt;&gt; B.r</td>
</tr>
<tr>
<td>A ::= a A'</td>
<td>A.n &lt;&lt; A'.n + 1</td>
</tr>
<tr>
<td>A ::= a</td>
<td>A.n &lt;&lt; 1</td>
</tr>
<tr>
<td>B ::= b B'</td>
<td>B.r − 1 &gt;&gt; B'.r</td>
</tr>
<tr>
<td>B ::= b</td>
<td><strong>¡B.r = 1!</strong></td>
</tr>
</tbody>
</table>
<p><strong>abb</strong>: A.n = 1, así que B.r = 2, después B'.r = 1, y la hoja verifica ¡1 = 1! ✓.</p>
<p align="center"><img src="../img/u5-i22-abb.svg" alt="Árbol de abb con heredado"></p>
<p>Observá que <strong>A.n tiene que ser sintetizado</strong>: sin al menos un sintetizado, la cantidad de a no tiene forma de &quot;llegar&quot; a B.</p>
</details>

---

## Ejercicio 2.3

**Tipo:** paréntesis

S ::= (S)S | λ genera los paréntesis balanceados. Agregá un atributo que calcule la **profundidad máxima** de anidamiento.

<details>
<summary>Solución - Ejercicio 2.3</summary>
<table>
<thead>
<tr>
<th>Atributo</th>
<th>En</th>
<th>Clase</th>
<th>Tipo</th>
<th>Significado</th>
</tr>
</thead>
<tbody>
<tr>
<td>p</td>
<td>S</td>
<td>sintetizado</td>
<td>entero</td>
<td>profundidad máxima de anidamiento</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr>
<th>Regla gramatical</th>
<th>Regla semántica</th>
</tr>
</thead>
<tbody>
<tr>
<td>S1 ::= ( S2 ) S3</td>
<td>S1.p &lt;&lt; max(S2.p + 1, S3.p)</td>
</tr>
<tr>
<td>S ::= λ</td>
<td>S.p &lt;&lt; 0</td>
</tr>
</tbody>
</table>
<p>Lo de <strong>adentro</strong> del paréntesis suma 1 de profundidad (S2.p + 1). Lo de <strong>al lado</strong> (S3) no suma nada: solo compite por el máximo.</p>
<p><strong>(()())</strong>: el S de &quot;()()&quot; tiene p = max(0 + 1, 1) = 1, y el exterior p = max(1 + 1, 0) = <strong>2</strong>.</p>
<p align="center"><img src="../img/u5-i23-par.svg" alt="Árbol de (()())"></p>
</details>

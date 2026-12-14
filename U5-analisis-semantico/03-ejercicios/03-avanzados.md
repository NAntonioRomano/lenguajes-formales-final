# Ejercicios avanzados — U5 Análisis semántico

> **Dificultad:** avanzada · L-atribución, tablas de símbolos, condiciones complejas.

---

## Ejercicio 3.1

**Tipo:** L-atribuida (📘 Jurado Ej. 6.4)

D ::= T L, T ::= int | real, L ::= L , id | id. Diseñá atributos que registren cada id con su tipo en la tabla de símbolos. ¿Es L-atribuida? Decorá int a, b.

<details>
<summary>Solución - Ejercicio 3.1</summary>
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
<td>tipo</td>
<td>T</td>
<td>sintetizado</td>
<td>tipo (entero, real)</td>
<td>tipo declarado</td>
</tr>
<tr>
<td>th</td>
<td>L</td>
<td><strong>heredado</strong></td>
<td>tipo</td>
<td>tipo que reciben los id de la lista</td>
</tr>
<tr>
<td>nombre</td>
<td>id</td>
<td>sintetizado (léxico)</td>
<td>cadena</td>
<td>nombre del identificador</td>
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
<td>D ::= T L</td>
<td>T.tipo &gt;&gt; L.th</td>
</tr>
<tr>
<td>T ::= int</td>
<td>T.tipo &lt;&lt; entero</td>
</tr>
<tr>
<td>T ::= real</td>
<td>T.tipo &lt;&lt; real</td>
</tr>
<tr>
<td>L1 ::= L2 , id</td>
<td>L1.th &gt;&gt; L2.th<br>añadir_tabla(id.nombre, L1.th)</td>
</tr>
<tr>
<td>L ::= id</td>
<td>añadir_tabla(id.nombre, L.th)</td>
</tr>
</tbody>
</table>
<p><strong>Es L-atribuida</strong>: el único heredado (L.th) depende del hermano <strong>izquierdo</strong> T y del padre.</p>
<p><strong>int a, b:</strong></p>
<p align="center"><img src="../img/u5-a31-intab.svg" alt="Árbol de int a, b"></p>
</details>

---

## Ejercicio 3.2

**Tipo:** condición sobre todo el árbol

Con S ::= A, A ::= aA | bA | λ, aceptar solo las cadenas donde **toda** a esté seguida inmediatamente por una b.

<details>
<summary>Solución - Ejercicio 3.2</summary>
<p>Se resuelve con sintetizados, &quot;desde la derecha&quot;: cada A sabe si lo que genera está bien y si empieza con b.</p>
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
<td>ok</td>
<td>A</td>
<td>sintetizado</td>
<td>booleano</td>
<td>¿toda a de lo que genera A va seguida de b?</td>
</tr>
<tr>
<td>pb</td>
<td>A</td>
<td>sintetizado</td>
<td>booleano</td>
<td>¿lo que genera A <strong>empieza</strong> con b?</td>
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
<td>S ::= A</td>
<td><strong>¡A.ok!</strong></td>
</tr>
<tr>
<td>A ::= a A'</td>
<td>A.ok &lt;&lt; A'.ok ∧ A'.pb<br>A.pb &lt;&lt; falso</td>
</tr>
<tr>
<td>A ::= b A'</td>
<td>A.ok &lt;&lt; A'.ok<br>A.pb &lt;&lt; verdadero</td>
</tr>
<tr>
<td>A ::= λ</td>
<td>A.ok &lt;&lt; verdadero<br>A.pb &lt;&lt; falso</td>
</tr>
</tbody>
</table>
<p><strong>abab</strong> ✓:</p>
<p align="center"><img src="../img/u5-a32-abab.svg" alt="Árbol de abab"></p>
<p><strong>aab</strong> ✗: la 1.ª a va seguida de otra a, y esa A' tiene pb = F.</p>
<p align="center"><img src="../img/u5-a32-aab.svg" alt="Árbol de aab"></p>
<p>ba también falla: la a está al final y λ tiene pb = falso. El lenguaje es regular, (b | ab)*, así que no harían falta atributos, pero sirve para practicar condiciones booleanas.</p>
</details>

# Soluciones — U5-analisis-semantico

> Todas las soluciones de `03-ejercicios/` en un solo lugar. Abrí solo después de intentar.

## Básicos ([01-basicos.md](./01-basicos.md))

<details>
<summary>Solución - Ejercicio 1.1</summary>
<p>a) <strong>Sintetizado</strong> (el padre se calcula con los hijos).
b) <strong>Heredado</strong> (L recibe información de su hermano izquierdo T).
c) <strong>Heredado</strong> (el hijo B2 recibe del padre B1).
d) <strong>Heredado</strong> (el ambiente baja del comando a la expresión).</p>
</details>

<details>
<summary>Solución - Ejercicio 1.2</summary>
<table>
<thead>
<tr>
<th>Regla gramatical</th>
<th>Regla semántica</th>
</tr>
</thead>
<tbody>
<tr>
<td>E1 → E2 + T</td>
<td>E1.val &lt;&lt; E2.val + T.val</td>
</tr>
<tr>
<td>E → T</td>
<td>E.val &lt;&lt; T.val</td>
</tr>
<tr>
<td>T1 → T2 * F</td>
<td>T1.val &lt;&lt; T2.val * F.val</td>
</tr>
<tr>
<td>T → F</td>
<td>T.val &lt;&lt; F.val</td>
</tr>
<tr>
<td>F → num</td>
<td>F.val &lt;&lt; num.lex</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/u5-b12-expr.svg" alt="Árbol decorado de 2 + 3 * 4"></p>
<p>Como la gramática respeta la precedencia, el * queda <strong>más abajo</strong> y se evalúa primero: 2 + 12 = <strong>14</strong>.</p>
</details>

<details>
<summary>Solución - Ejercicio 1.3</summary>
<p>a) <strong>F.</strong> Los terminales solo tienen sintetizados (valores léxicos que da el analizador léxico).
b) <strong>F.</strong> El sintetizado se calcula con los <strong>hijos</strong>. Con hermanos o padre es heredado.
c) <strong>V</strong> (📘 Jurado §6.3.1). Se evalúa directamente en un análisis ascendente.</p>
</details>

<details>
<summary>Solución - Ejercicio 1.4</summary>
<p>a) sup{Z, R} = <strong>R</strong> ✓
b) 1 ≤ 2 es B; B &amp; B = <strong>B</strong> ✓
c) ¡𝒯e' ∈ {Z, R}! falla con B: <strong>error</strong>
d) Condición B ✓; Z ⊆ R ✓, así que el tipo es sup{Z, R} = <strong>R</strong></p>
</details>

## Intermedios ([02-intermedios.md](./02-intermedios.md))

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

## Avanzados ([03-avanzados.md](./03-avanzados.md))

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

## Tipo examen ([04-tipo-examen.md](./04-tipo-examen.md))

<details>
<summary>Solución - Ejercicio 4.1</summary>
<p><strong>a)</strong> S ::= 0A | 1B · A ::= 2S · B ::= 1B | 0C | λ · C ::= 0C | λ</p>
<p>S lee los bloques 02, B lee los 1 y C lee los 0 finales.</p>
<p><strong>b)</strong> En una GR lineal por derecha, lo que ya se leyó tiene que <strong>bajar</strong>, así que los atributos son heredados.</p>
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
<td>S, A, B, C</td>
<td><strong>heredado</strong></td>
<td>entero</td>
<td>cantidad de bloques 02 leídos</td>
</tr>
<tr>
<td>m</td>
<td>B, C</td>
<td><strong>heredado</strong></td>
<td>entero</td>
<td>cantidad de 1 leídos</td>
</tr>
<tr>
<td>k</td>
<td>C</td>
<td><strong>heredado</strong></td>
<td>entero</td>
<td>cantidad de 0 finales leídos</td>
</tr>
</tbody>
</table>
<p>En la raíz: 0 &gt;&gt; S.n (inicialización).</p>
<table>
<thead>
<tr>
<th>Regla gramatical</th>
<th>Regla semántica</th>
</tr>
</thead>
<tbody>
<tr>
<td>S ::= 0A</td>
<td>S.n &gt;&gt; A.n</td>
</tr>
<tr>
<td>A ::= 2S'</td>
<td>A.n + 1 &gt;&gt; S'.n</td>
</tr>
<tr>
<td>S ::= 1B</td>
<td>S.n &gt;&gt; B.n<br>1 &gt;&gt; B.m</td>
</tr>
<tr>
<td>B ::= 1B'</td>
<td>B.n &gt;&gt; B'.n<br>B.m + 1 &gt;&gt; B'.m</td>
</tr>
<tr>
<td>B ::= 0C</td>
<td>B.n &gt;&gt; C.n<br>B.m &gt;&gt; C.m<br>1 &gt;&gt; C.k</td>
</tr>
<tr>
<td>B ::= λ</td>
<td><strong>¡falso!</strong> (con n ≥ 1 hace falta al menos un 0 final)</td>
</tr>
<tr>
<td>C ::= 0C'</td>
<td>C.n &gt;&gt; C'.n<br>C.m &gt;&gt; C'.m<br>C.k + 1 &gt;&gt; C'.k</td>
</tr>
<tr>
<td>C ::= λ</td>
<td><strong>¡C.k = C.n ∧ C.n ≥ 1 ∧ (C.n = C.m ∨ C.m &gt; 2·C.n)!</strong></td>
</tr>
</tbody>
</table>
<p>Para B ::= λ también vale ¡B.n = 0 ∧ B.n ≥ 1!, que nunca se cumple. Otra opción es eliminar B ::= λ de la gramática, pero el enunciado pide agregar atributos, no cambiar producciones.</p>
<p><strong>c) 021110</strong> = (02)¹ 1³ 0¹, con n = 1 y m = 3.</p>
<p align="center"><img src="../img/u5-x41-021110.svg" alt="Árbol de 021110"></p>
<p><strong>Aceptada</strong> (m = 3 &gt; 2n = 2).</p>
</details>

<details>
<summary>Solución - Ejercicio 4.2</summary>
<p><strong>a)</strong> L(G) = {0,1}*·1*·2*: A genera 0 y 1 mezclados, y B genera 1* y después 2*. Todos los atributos son <strong>sintetizados y enteros</strong>:</p>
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
<td>c0, c1</td>
<td>A</td>
<td>sintetizado</td>
<td>entero</td>
<td>cantidad de 0 y de 1 en A</td>
</tr>
<tr>
<td>c1, c2</td>
<td>B</td>
<td>sintetizado</td>
<td>entero</td>
<td>cantidad de 1 y de 2 en B</td>
</tr>
<tr>
<td>c2</td>
<td>C</td>
<td>sintetizado</td>
<td>entero</td>
<td>cantidad de 2 en C</td>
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
<td>A ::= 0A'</td>
<td>A.c0 &lt;&lt; A'.c0 + 1<br>A.c1 &lt;&lt; A'.c1</td>
</tr>
<tr>
<td>A ::= 0</td>
<td>A.c0 &lt;&lt; 1<br>A.c1 &lt;&lt; 0</td>
</tr>
<tr>
<td>A ::= 1A'</td>
<td>A.c0 &lt;&lt; A'.c0<br>A.c1 &lt;&lt; A'.c1 + 1</td>
</tr>
<tr>
<td>A ::= λ</td>
<td>A.c0 &lt;&lt; 0<br>A.c1 &lt;&lt; 0</td>
</tr>
<tr>
<td>B ::= 1B'</td>
<td>B.c1 &lt;&lt; B'.c1 + 1<br>B.c2 &lt;&lt; B'.c2</td>
</tr>
<tr>
<td>B ::= 2C</td>
<td>B.c1 &lt;&lt; 0<br>B.c2 &lt;&lt; C.c2 + 1</td>
</tr>
<tr>
<td>B ::= λ</td>
<td>B.c1 &lt;&lt; 0<br>B.c2 &lt;&lt; 0</td>
</tr>
<tr>
<td>C ::= 2C'</td>
<td>C.c2 &lt;&lt; C'.c2 + 1</td>
</tr>
<tr>
<td>C ::= 2</td>
<td>C.c2 &lt;&lt; 1</td>
</tr>
<tr>
<td>C ::= λ</td>
<td>C.c2 &lt;&lt; 0</td>
</tr>
<tr>
<td><strong>S ::= AB</strong></td>
<td>con n0 = A.c0, n1 = A.c1 + B.c1 y n2 = B.c2:<br><strong>¡n0 &gt; n1 &gt; 0 ∧ (n0 par ∨ n1 par ∨ (n2 &gt; 0 ∧ n2 par))!</strong></td>
</tr>
<tr>
<td><strong>S ::= λ</strong></td>
<td><strong>¡falso!</strong> (λ tiene n1 = 0)</td>
</tr>
</tbody>
</table>
<ul>
<li>&quot;El único que puede no aparecer es el 2&quot; ya queda garantizado por n0 &gt; n1 &gt; 0, porque aparecen 0 y 1.</li>
<li><strong>Interpretación de &quot;par&quot;:</strong> se pide (n2 &gt; 0 ∧ n2 par) para que un 2 <strong>ausente</strong> (0 ocurrencias) no cuente como &quot;par&quot; y vuelva trivial la condición. Si se acepta 0 como par, la condición es n0 par ∨ n1 par ∨ n2 par. Conviene <strong>aclarar la interpretación</strong> en el examen.</li>
</ul>
<p><strong>b) 0100122</strong>: n0 = 3, n1 = 2, n2 = 2. La gramática es <strong>ambigua</strong>, porque los 1 pueden ir en A o en B. Se elige A = 01001 y B = 22:</p>
<p align="center"><img src="../img/u5-x42-0100122.svg" alt="Árbol de 0100122"></p>
<p><strong>Aceptada.</strong></p>
</details>

<details>
<summary>Solución - Ejercicio 4.3</summary>
<p><strong>Falso.</strong> Contraejemplo: S → ABC, A → aA | a, B → bB | b, C → cC | c, aceptando solo |a| = |b| = |c|.</p>
<p><strong>Resolución 1: tres sintetizados.</strong></p>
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
<td>A, B, C</td>
<td>sintetizado</td>
<td>entero</td>
<td>cantidad de letras del bloque</td>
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
<td>S → ABC</td>
<td><strong>¡A.n = B.n = C.n!</strong></td>
</tr>
<tr>
<td>A → aA'</td>
<td>A.n &lt;&lt; A'.n + 1</td>
</tr>
<tr>
<td>A → a</td>
<td>A.n &lt;&lt; 1</td>
</tr>
<tr>
<td>(B y C igual)</td>
<td></td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/u5-x43-res1.svg" alt="aabbcc con tres sintetizados"></p>
<p><strong>Resolución 2: un sintetizado y dos heredados.</strong></p>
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
<td>cantidad de a</td>
</tr>
<tr>
<td>r</td>
<td>B, C</td>
<td><strong>heredado</strong></td>
<td>entero</td>
<td>cuántas letras faltan generar</td>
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
<td>S → ABC</td>
<td>A.n &gt;&gt; B.r<br>A.n &gt;&gt; C.r</td>
</tr>
<tr>
<td>A → aA'</td>
<td>A.n &lt;&lt; A'.n + 1</td>
</tr>
<tr>
<td>A → a</td>
<td>A.n &lt;&lt; 1</td>
</tr>
<tr>
<td>B → bB'</td>
<td>B.r − 1 &gt;&gt; B'.r</td>
</tr>
<tr>
<td>B → b</td>
<td><strong>¡B.r = 1!</strong></td>
</tr>
<tr>
<td>C → cC'</td>
<td>C.r − 1 &gt;&gt; C'.r</td>
</tr>
<tr>
<td>C → c</td>
<td><strong>¡C.r = 1!</strong></td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/u5-x43-res2.svg" alt="aabbcc con un sintetizado y dos heredados"></p>
<p><strong>¿Por qué no solo con heredados?</strong> Los heredados <strong>bajan</strong> desde la raíz, y la raíz no tiene padre: no puede &quot;saber&quot; cuántas a hay. Esa información solo existe en las <strong>hojas</strong> y tiene que <strong>subir</strong> al menos una vez. Es obligatorio tener <strong>al menos un sintetizado</strong>.</p>
</details>

<details>
<summary>Solución - Ejercicio 4.4</summary>
<p><strong>Falso</strong> (la respuesta esperada por la cátedra): en la <strong>raíz</strong> no, porque no tiene padre ni hermanos de los que heredar. Solo se le puede asignar un valor inicial por convención (por ejemplo, ∅ → 𝒜c en p ::= c).</p>
</details>

## Guía de TP ([05-guia-tp.md](./05-guia-tp.md))

<details>
<summary>Solución - Ejercicio 1</summary>
<p>Resuelto en <a href="../01-resumen/01-gramaticas-de-atributos.md#e1">U5.1, E1</a>. Atributo <strong>p</strong> (entero, sintetizado); D.p &lt;&lt; 1 si el dígito es par, 0 si no; N1.p &lt;&lt; N2.p + D.p; S.p &lt;&lt; N.p + D.p. Resultado para 405218: <strong>S.p = 4</strong>.</p>
</details>

<details>
<summary>Solución - Ejercicio 2</summary>
<p>Atributos comunes a las tres variantes:</p>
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
<td>val</td>
<td>D</td>
<td>sintetizado</td>
<td>entero</td>
<td>el dígito</td>
</tr>
<tr>
<td>sg</td>
<td>S</td>
<td>sintetizado</td>
<td>entero (±1)</td>
<td>signo</td>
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
<td>D ::= k (k = 0…9)</td>
<td>D.val &lt;&lt; k</td>
</tr>
<tr>
<td>S ::= +</td>
<td>S.sg &lt;&lt; 1</td>
</tr>
<tr>
<td>S ::= −</td>
<td>S.sg &lt;&lt; −1</td>
</tr>
</tbody>
</table>
<p><strong>a) V recursiva por izquierda.</strong> El dígito nuevo es el <strong>menos</strong> significativo.</p>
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
<td>val</td>
<td>V, E</td>
<td>sintetizado</td>
<td>entero</td>
<td>valor del número</td>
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
<td>V1 ::= V2 D</td>
<td>V1.val &lt;&lt; V2.val · 10 + D.val</td>
</tr>
<tr>
<td>V ::= D</td>
<td>V.val &lt;&lt; D.val</td>
</tr>
<tr>
<td>E ::= S V</td>
<td>E.val &lt;&lt; S.sg · V.val</td>
</tr>
<tr>
<td>E ::= V</td>
<td>E.val &lt;&lt; V.val</td>
</tr>
</tbody>
</table>
<p>Ejemplo −305:</p>
<p align="center"><img src="../img/u5-g2a-305.svg" alt="−305 con V por izquierda"></p>
<p><strong>b) V recursiva por derecha.</strong> El dígito nuevo es el <strong>más</strong> significativo, así que también se sintetiza la cantidad de dígitos.</p>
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
<td>val</td>
<td>V, E</td>
<td>sintetizado</td>
<td>entero</td>
<td>valor</td>
</tr>
<tr>
<td>lg</td>
<td>V</td>
<td>sintetizado</td>
<td>entero</td>
<td>cantidad de dígitos</td>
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
<td>V1 ::= D V2</td>
<td>V1.val &lt;&lt; D.val · 10^(V2.lg) + V2.val<br>V1.lg &lt;&lt; V2.lg + 1</td>
</tr>
<tr>
<td>V ::= D</td>
<td>V.val &lt;&lt; D.val<br>V.lg &lt;&lt; 1</td>
</tr>
<tr>
<td>E ::= S V / E ::= V</td>
<td>igual que en a)</td>
</tr>
</tbody>
</table>
<p>Ejemplo 305:</p>
<p align="center"><img src="../img/u5-g2b-305.svg" alt="305 con V por derecha"></p>
<p>Alternativa con un heredado acumulador: D V2 ⇒ V1.ac · 10 + D.val &gt;&gt; V2.ac, y en la hoja V.val &lt;&lt; V.ac · 10 + D.val.</p>
<p><strong>c) Parte entera (V por derecha, como en b) y parte decimal (R por izquierda).</strong> En R el dígito nuevo es el <strong>último</strong> decimal, así que hay que saber en qué posición cae. Además, el signo afecta a <strong>todo</strong> el número, así que E sintetiza el signo y el valor absoluto por separado.</p>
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
<td>val, lg</td>
<td>R</td>
<td>sintetizado</td>
<td>real / entero</td>
<td>valor de la parte decimal y cantidad de decimales</td>
</tr>
<tr>
<td>sg, abs</td>
<td>E</td>
<td>sintetizado</td>
<td>entero</td>
<td>signo y valor absoluto de la parte entera</td>
</tr>
<tr>
<td>val</td>
<td>N</td>
<td>sintetizado</td>
<td>real</td>
<td>valor del número completo</td>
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
<td>R1 ::= R2 D</td>
<td>R1.lg &lt;&lt; R2.lg + 1<br>R1.val &lt;&lt; R2.val + D.val / 10^(R1.lg)</td>
</tr>
<tr>
<td>R ::= D</td>
<td>R.lg &lt;&lt; 1<br>R.val &lt;&lt; D.val / 10</td>
</tr>
<tr>
<td>E ::= S V</td>
<td>E.sg &lt;&lt; S.sg<br>E.abs &lt;&lt; V.val</td>
</tr>
<tr>
<td>E ::= V</td>
<td>E.sg &lt;&lt; 1<br>E.abs &lt;&lt; V.val</td>
</tr>
<tr>
<td>N ::= E . R</td>
<td>N.val &lt;&lt; E.sg · (E.abs + R.val)</td>
</tr>
</tbody>
</table>
<p>Ejemplo −12.25:</p>
<p align="center"><img src="../img/u5-g2c-1225.svg" alt="−12.25"></p>
<p>Si se calculara N.val &lt;&lt; E.val + R.val con E.val = −12, daría −11.75: el signo tiene que aplicarse a la suma.</p>
</details>

<details>
<summary>Solución - Ejercicio 3</summary>
<p>Resuelto en <a href="../01-resumen/01-gramaticas-de-atributos.md#e3">U5.1, E3</a>, con dos variantes: solo sintetizados (val y lg) o un heredado acumulador.</p>
</details>

<details>
<summary>Solución - Ejercicio 4</summary>
<p>Llamamos L1 a la letra izquierda y L2 a la derecha de cada producción de cadena.</p>
<p>Atributos comunes:</p>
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
<td>c</td>
<td>letra</td>
<td>sintetizado (léxico)</td>
<td>carácter</td>
<td>la letra</td>
</tr>
<tr>
<td>v</td>
<td>digito</td>
<td>sintetizado (léxico)</td>
<td>entero</td>
<td>el dígito</td>
</tr>
<tr>
<td>dig</td>
<td>cadena</td>
<td>sintetizado</td>
<td>entero</td>
<td>el dígito central, que sube sin cambios</td>
</tr>
</tbody>
</table>
<p><strong>a)</strong></p>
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
<td>izqA</td>
<td>cadena</td>
<td>sintetizado</td>
<td>booleano</td>
<td>¿la subcadena izquierda es toda de a?</td>
</tr>
<tr>
<td>derB</td>
<td>cadena</td>
<td>sintetizado</td>
<td>booleano</td>
<td>¿la subcadena derecha es toda de b?</td>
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
<td>cadena ::= L1 cadena' L2</td>
<td>cadena.dig &lt;&lt; cadena'.dig<br>cadena.izqA &lt;&lt; (L1.c = a) ∧ cadena'.izqA<br>cadena.derB &lt;&lt; (L2.c = b) ∧ cadena'.derB</td>
</tr>
<tr>
<td>cadena ::= L1 digito L2</td>
<td>cadena.dig &lt;&lt; digito.v<br>cadena.izqA &lt;&lt; (L1.c = a)<br>cadena.derB &lt;&lt; (L2.c = b)</td>
</tr>
<tr>
<td>clave ::= cadena</td>
<td><strong>¡(cadena.dig = 0 ∧ cadena.izqA) ∨ (cadena.dig = 1 ∧ cadena.derB)!</strong></td>
</tr>
</tbody>
</table>
<p>Ejemplos: aa0bb ✓ (izquierda &quot;aa&quot;), ab1bb ✓ (derecha &quot;bb&quot;), ba0aa ✗.</p>
<p align="center"><img src="../img/u5-g4a-aa0bb.svg" alt="Árbol de aa0bb"></p>
<p><strong>b)</strong> Interpretación: &quot;en ambas subcadenas&quot;, contando las dos juntas, la cantidad de a es igual a la de b.</p>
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
<td>na, nb</td>
<td>cadena</td>
<td>sintetizado</td>
<td>entero</td>
<td>cantidad de a y de b (sin el dígito)</td>
</tr>
<tr>
<td>cap</td>
<td>cadena</td>
<td>sintetizado</td>
<td>booleano</td>
<td>¿es capicúa?</td>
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
<td>cadena ::= L1 cadena' L2</td>
<td>cadena.na &lt;&lt; cadena'.na + [L1.c = a] + [L2.c = a]<br>cadena.nb &lt;&lt; cadena'.nb + [L1.c = b] + [L2.c = b]<br>cadena.cap &lt;&lt; (L1.c = L2.c) ∧ cadena'.cap<br>cadena.dig &lt;&lt; cadena'.dig</td>
</tr>
<tr>
<td>cadena ::= L1 digito L2</td>
<td>cadena.na &lt;&lt; [L1.c = a] + [L2.c = a]<br>cadena.nb &lt;&lt; [L1.c = b] + [L2.c = b]<br>cadena.cap &lt;&lt; (L1.c = L2.c)<br>cadena.dig &lt;&lt; digito.v</td>
</tr>
<tr>
<td>clave ::= cadena</td>
<td><strong>¡(cadena.dig = 0 ∧ cadena.na = cadena.nb) ∨ (cadena.dig = 1 ∧ cadena.cap)!</strong></td>
</tr>
</tbody>
</table>
<p>[x] vale 1 si x es verdadero y 0 si no. Como las letras se generan de a pares (una a cada lado), cap compara cada par <strong>simétrico</strong>, que es exactamente lo que define un capicúa.</p>
<p>Ejemplos: ab0ba ✓ (2 a, 2 b), ab1ba ✓ (capicúa), ab1ab ✗.</p>
<p align="center"><img src="../img/u5-g4b-ab1ba.svg" alt="Árbol de ab1ba"></p>
<p>Otra interpretación válida: cada subcadena <strong>por separado</strong> tiene la misma cantidad de a que de b. En ese caso se cuentan na y nb a izquierda y a derecha por separado.</p>
</details>

<details>
<summary>Solución - Ejercicio 5</summary>
<p>&quot;Distinta cantidad&quot; quiere decir que las tres cantidades son distintas de a pares: |x| ≠ |y|, |y| ≠ |z| y |x| ≠ |z|.</p>
<p><strong>b) No regular</strong> (más natural): <strong>S ::= X Y Z</strong>, X ::= xX | λ, Y ::= yY | λ, Z ::= zZ | λ.</p>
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
<td>X, Y, Z</td>
<td>sintetizado</td>
<td>entero</td>
<td>cantidad de letras del bloque</td>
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
<td>X ::= xX'</td>
<td>X.n &lt;&lt; X'.n + 1</td>
</tr>
<tr>
<td>X ::= λ</td>
<td>X.n &lt;&lt; 0</td>
</tr>
<tr>
<td>(Y y Z igual)</td>
<td></td>
</tr>
<tr>
<td>S ::= X Y Z</td>
<td><strong>¡X.n ≠ Y.n ∧ Y.n ≠ Z.n ∧ X.n ≠ Z.n!</strong></td>
</tr>
</tbody>
</table>
<p><strong>a) Regular</strong> (lineal por derecha): <strong>S ::= xS | yA | zB | λ</strong>, <strong>A ::= yA | zB | λ</strong>, <strong>B ::= zB | λ</strong>.</p>
<p>Como la recursión es por derecha, lo leído tiene que <strong>bajar</strong>: se usan heredados.</p>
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
<td>nx, ny, nz</td>
<td>S, A, B</td>
<td><strong>heredado</strong></td>
<td>entero</td>
<td>cantidad de x, y, z leídas hasta ahí (en la raíz, 0, 0, 0)</td>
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
<td>S ::= x S'</td>
<td>S.nx + 1 &gt;&gt; S'.nx<br>S.ny &gt;&gt; S'.ny<br>S.nz &gt;&gt; S'.nz</td>
</tr>
<tr>
<td>S ::= y A</td>
<td>S.nx &gt;&gt; A.nx<br>S.ny + 1 &gt;&gt; A.ny<br>S.nz &gt;&gt; A.nz</td>
</tr>
<tr>
<td>S ::= z B</td>
<td>S.nx &gt;&gt; B.nx<br>S.ny &gt;&gt; B.ny<br>S.nz + 1 &gt;&gt; B.nz</td>
</tr>
<tr>
<td>A ::= y A'</td>
<td>ny + 1 &gt;&gt; A'.ny (nx y nz pasan igual)</td>
</tr>
<tr>
<td>A ::= z B</td>
<td>nz + 1 &gt;&gt; B.nz (nx y ny pasan igual)</td>
</tr>
<tr>
<td>B ::= z B'</td>
<td>nz + 1 &gt;&gt; B'.nz (nx y ny pasan igual)</td>
</tr>
<tr>
<td>S, A, B ::= λ</td>
<td><strong>¡nx ≠ ny ∧ ny ≠ nz ∧ nx ≠ nz!</strong></td>
</tr>
</tbody>
</table>
<p>En las producciones finales (λ) es donde está toda la información, y por eso ahí se verifica.</p>
<p><strong>Árboles</strong></p>
<p><strong>xyy</strong> (1, 2, 0): ✓ aceptada</p>
<p>b) No regular:</p>
<p align="center"><img src="../img/u5-g5b-xyy.svg" alt="xyy b"></p>
<p>a) Regular:</p>
<p align="center"><img src="../img/u5-g5a-xyy.svg" alt="xyy a"></p>
<p><strong>xxxyzz</strong> (3, 1, 2): ✓ aceptada</p>
<p>b) No regular:</p>
<p align="center"><img src="../img/u5-g5b-xxxyzz.svg" alt="xxxyzz b"></p>
<p>a) Regular:</p>
<p align="center"><img src="../img/u5-g5a-xxxyzz.svg" alt="xxxyzz a"></p>
<p><strong>xxyyz</strong> (2, 2, 1): ✗ rechazada: x = y</p>
<p>b) No regular:</p>
<p align="center"><img src="../img/u5-g5b-xxyyz.svg" alt="xxyyz b"></p>
<p>a) Regular:</p>
<p align="center"><img src="../img/u5-g5a-xxyyz.svg" alt="xxyyz a"></p>
</details>

<details>
<summary>Solución - Ejercicio 6</summary>
<p>Resuelto en <a href="../01-resumen/01-gramaticas-de-atributos.md#e4">U5.1, E4</a>: <strong>N.obj</strong> heredado (el dígito buscado, que baja), <strong>N.esta</strong> sintetizado (booleano, sube), y la condición en S: ¡N.esta ∨ D1.v = D2.v!.</p>
</details>

<details>
<summary>Solución - Ejercicio 7</summary>
<p>Notación: 𝒜₁ = ext(∅, …), 𝒜₂ = ext(𝒜₁, …), etc.</p>
<table>
<thead>
<tr>
<th></th>
<th>Programa</th>
<th>Análisis</th>
<th>Resultado</th>
</tr>
</thead>
<tbody>
<tr>
<td>a</td>
<td>{var X: integer; X := 0}</td>
<td>𝒜₁ = ext(∅,X,Z,V). bus(X) = &lt;Z,V&gt;; 𝒯0 = Z; ¡Z ⊆ Z! ✓ ¡V = V! ✓</td>
<td>✅ correcto</td>
</tr>
<tr>
<td>b</td>
<td>{var X: boolean; X := X + 2}</td>
<td>𝒜₁ = ext(∅,X,B,V). En X + 2: 𝒯X = B ∉ {Z,R}</td>
<td>❌ error: ¡𝒯e', 𝒯e'' ∈ {Z,R}! en +</td>
</tr>
<tr>
<td>c</td>
<td>{var X: real; X := X − 1}</td>
<td>La gramática <strong>solo tiene − unario</strong>: &quot;X − 1&quot; no es derivable</td>
<td>❌ error <strong>sintáctico</strong>. Con el − binario del Ej. 8a: sup{R, Z} = R ⊆ R ✓, sería correcto</td>
</tr>
<tr>
<td>d</td>
<td>{var X: integer; {var Y: real; X := Z}}</td>
<td>𝒜₂ = ext(ext(∅,X,Z,V),Y,R,V). bus('Z', 𝒜₂) = bus('Z', ∅) = ⊥</td>
<td>❌ error: <strong>Z no declarada</strong></td>
</tr>
<tr>
<td>e</td>
<td>{var X: real; {var Y: integer; {var X: boolean; X := Y ≤ 0}; X := Y}}</td>
<td>Bloque interno: 𝒜₃ = ext(𝒜₂,X,B,V), así que X <strong>tapa</strong> a la real. Y ≤ 0: Z, Z ∈ {Z,R} ✓ → B; ¡B ⊆ B! ✓. Después, en 𝒜₂ (ya fuera del bloque interno): X := Y con bus(X) = &lt;R,V&gt;, 𝒯Y = Z; ¡Z ⊆ R! ✓</td>
<td>✅ correcto</td>
</tr>
<tr>
<td>f</td>
<td>{var X: integer; {var Y: real; Y := X ≤ 20}}</td>
<td>X ≤ 20 → B; ¡B ⊆ R! ✗</td>
<td>❌ error: asignar booleano a real</td>
</tr>
<tr>
<td>g</td>
<td>{const E = 2.7182; {var X: real; X := 0; E := X}}</td>
<td>𝒜₁ = ext(∅,E,R,K); 𝒜₂ = ext(𝒜₁,X,R,V). X := 0: ¡Z ⊆ R! ✓. E := X: bus(E) = &lt;R,<strong>K</strong>&gt;; ¡ℳi = V! ✗</td>
<td>❌ error: <strong>asignación a una constante</strong></td>
</tr>
</tbody>
</table>
<p><strong>Detalle de e)</strong>, el más largo: el bloque {var Y: integer; s} tiene s = s' ; c, con s' = {var X: boolean; X := Y ≤ 0} y c = X := Y. El ambiente 𝒜₂ baja <strong>igual</strong> a s' y a c (𝒜s → 𝒜s' → 𝒜c). La extensión con X booleana <strong>solo vale dentro</strong> de s'. Por eso en c, X vuelve a ser la real del bloque exterior.</p>
</details>

<details>
<summary>Solución - Ejercicio 8</summary>
<p><strong>a)</strong>
e ::= e' − e'' 𝒜e → 𝒜e' → 𝒜e'' ¡𝒯e', 𝒯e'' ∈ {Z, R}! 𝒯e ← sup{𝒯e', 𝒯e''}
e ::= e' * e'' (ídem)</p>
<p><strong>b)</strong> c ::= if e then c' 𝒜c → 𝒜e → 𝒜c' ¡𝒯e = B!</p>
<p><strong>c)</strong> c ::= if e then c' else c'' 𝒜c → 𝒜e → 𝒜c' → 𝒜c'' ¡𝒯e = B!
Con b) y c) juntas, la gramática tiene la ambigüedad del <strong>else colgante</strong> (if e1 then if e2 then c1 else c2).</p>
<p><strong>d)</strong>
e ::= e' div e'' 𝒜e → 𝒜e' → 𝒜e'' ¡𝒯e' = 𝒯e'' = Z! 𝒯e ← Z
e ::= e' mod e'' (ídem)
e ::= e' / e'' 𝒜e → 𝒜e' → 𝒜e'' ¡𝒯e', 𝒯e'' ∈ {Z, R}! <strong>𝒯e ← R</strong> (el cociente real siempre da real)</p>
<p>En todos los casos se agregan las palabras nuevas (if, then, else, div, mod) a la lista de reservadas de i ::= m, y los símbolos (−, *, /) al vocabulario terminal.</p>
</details>

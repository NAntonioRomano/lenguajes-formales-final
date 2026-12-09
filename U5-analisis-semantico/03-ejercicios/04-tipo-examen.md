# Ejercicios tipo examen — U5 Análisis semántico

> Consignas reales: 2.º parciales 2022 y 2023 (ej. 2), Final 14/7/25 (1.c) y Coloquio 2025 (1.c).

---

## Ejercicio 4.1

**Tipo:** GR + atributos + árbol *(2P 16/6/2022, ej. 2)*

a) Escribir una gramática regular que genere (02)\*1⁺0\*.
b) Agregar atributos para generar solamente L = {(02)ⁿ1ᵐ0ⁿ / n ≥ 1, m ≥ 1, (n = m ó m > 2n)}. Indicar, para cada atributo, si es sintetizado o heredado, y su tipo.
c) Árbol de derivación con atributos para **021110**.

<details>
<summary>Pista</summary>
<p>En una GR lineal por derecha la información de lo que ya se leyó tiene que <strong>bajar</strong>: heredados que acumulan n, m y la cantidad de 0 finales, y la verificación en la producción final.</p>
</details>

<details>
<summary>Solución - Ejercicio 4.1</summary>
<p><strong>a)</strong> S ::= 0A | 1B · A ::= 2S · B ::= 1B | 0C | λ · C ::= 0C | λ
(S = leyendo bloques 02, B = leyendo 1, C = leyendo los 0 finales.)</p>
<p><strong>b)</strong> Atributos, todos <strong>heredados y enteros</strong>:</p>
<ul>
<li><strong>n</strong>: cantidad de bloques 02 leídos (en S, A, B, C)</li>
<li><strong>m</strong>: cantidad de 1 leídos (en B, C)</li>
<li><strong>k</strong>: cantidad de 0 finales leídos (en C)</li>
<li>En la raíz: 0 &gt;&gt; S.n (inicialización)</li>
</ul>
<table>
<thead>
<tr>
<th>Producción</th>
<th>Reglas</th>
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
<td>S.n &gt;&gt; B.n ; 1 &gt;&gt; B.m</td>
</tr>
<tr>
<td>B ::= 1B'</td>
<td>B.n &gt;&gt; B'.n ; B.m + 1 &gt;&gt; B'.m</td>
</tr>
<tr>
<td>B ::= 0C</td>
<td>B.n &gt;&gt; C.n ; B.m &gt;&gt; C.m ; 1 &gt;&gt; C.k</td>
</tr>
<tr>
<td>B ::= λ</td>
<td><strong>¡falso!</strong> (con n ≥ 1 hace falta al menos un 0 final)</td>
</tr>
<tr>
<td>C ::= 0C'</td>
<td>C.n &gt;&gt; C'.n ; C.m &gt;&gt; C'.m ; C.k + 1 &gt;&gt; C'.k</td>
</tr>
<tr>
<td>C ::= λ</td>
<td><strong>¡C.k = C.n ∧ C.n ≥ 1 ∧ (C.n = C.m ∨ C.m &gt; 2·C.n)!</strong></td>
</tr>
</tbody>
</table>
<p>(Equivalente para B ::= λ: ¡B.n = 0 ∧ B.n ≥ 1!, que nunca se cumple. Otra opción es eliminar B ::= λ de la gramática, pero el enunciado pide agregar atributos, no cambiar producciones.)</p>
<p><strong>c) 021110</strong>: (02)¹ 1³ 0¹, con n = 1, m = 3.</p>
<pre><code>S [n=0]
├── 0
└── A [n=0]
    ├── 2
    └── S [n=1]
        ├── 1
        └── B [n=1, m=1]
            ├── 1
            └── B [n=1, m=2]
                ├── 1
                └── B [n=1, m=3]
                    ├── 0
                    └── C [n=1, m=3, k=1]
                        └── λ   ¡k=1=n ✓ ∧ n≥1 ✓ ∧ (1=3 ✗ ∨ 3&gt;2 ✓)! → ✓
</code></pre>
<p><strong>Aceptada</strong> (m = 3 &gt; 2n = 2).</p>
</details>

---

## Ejercicio 4.2

**Tipo:** atributos sobre una CFG dada + árbol *(2P 15/6/2023, ej. 2)*

S ::= AB | λ · A ::= 0A | 0 | 1A | λ · B ::= 1B | 2C | λ · C ::= 2C | 2 | λ
a) Agregar atributos para aceptar solo las w con **|w|₀ > |w|₁ > 0**. El único símbolo que puede no aparecer es el 2. Al menos uno de los símbolos debe tener cantidad **par** de ocurrencias. Indicar para cada atributo si es sintetizado o heredado, y su tipo.
b) Árbol con atributos para **0100122**.

<details>
<summary>Solución - Ejercicio 4.2</summary>
<p><strong>a)</strong> L(G) = {0,1}*·1*·2* (A genera 0 y 1 mezclados; B genera 1* y después 2*). Atributos <strong>sintetizados, enteros</strong>:</p>
<ul>
<li><strong>A.c0, A.c1</strong>: cantidad de 0 y de 1 en A</li>
<li><strong>B.c1, B.c2</strong>: cantidad de 1 y de 2 en B</li>
<li><strong>C.c2</strong>: cantidad de 2 en C</li>
</ul>
<table>
<thead>
<tr>
<th>Producción</th>
<th>Reglas</th>
</tr>
</thead>
<tbody>
<tr>
<td>A ::= 0A'</td>
<td>A.c0 &lt;&lt; A'.c0 + 1 ; A.c1 &lt;&lt; A'.c1</td>
</tr>
<tr>
<td>A ::= 0</td>
<td>A.c0 &lt;&lt; 1 ; A.c1 &lt;&lt; 0</td>
</tr>
<tr>
<td>A ::= 1A'</td>
<td>A.c0 &lt;&lt; A'.c0 ; A.c1 &lt;&lt; A'.c1 + 1</td>
</tr>
<tr>
<td>A ::= λ</td>
<td>A.c0 &lt;&lt; 0 ; A.c1 &lt;&lt; 0</td>
</tr>
<tr>
<td>B ::= 1B'</td>
<td>B.c1 &lt;&lt; B'.c1 + 1 ; B.c2 &lt;&lt; B'.c2</td>
</tr>
<tr>
<td>B ::= 2C</td>
<td>B.c1 &lt;&lt; 0 ; B.c2 &lt;&lt; C.c2 + 1</td>
</tr>
<tr>
<td>B ::= λ</td>
<td>B.c1 &lt;&lt; 0 ; B.c2 &lt;&lt; 0</td>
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
<td>con n0 = A.c0, n1 = A.c1 + B.c1, n2 = B.c2: <strong>¡n0 &gt; n1 &gt; 0 ∧ (n0 par ∨ n1 par ∨ (n2 &gt; 0 ∧ n2 par))!</strong></td>
</tr>
<tr>
<td><strong>S ::= λ</strong></td>
<td><strong>¡falso!</strong> (λ tiene n1 = 0)</td>
</tr>
</tbody>
</table>
<ul>
<li>&quot;El único que puede no aparecer es el 2&quot; ya queda garantizado por n0 &gt; n1 &gt; 0 (aparecen 0 y 1).</li>
<li><strong>Interpretación de &quot;par&quot;:</strong> se pide (n2 &gt; 0 ∧ n2 par) para que un 2 <strong>ausente</strong> (0 ocurrencias) no cuente como &quot;par&quot; y vuelva trivial la condición. Si se acepta 0 como par, la condición es n0 par ∨ n1 par ∨ n2 par. Conviene <strong>aclarar la interpretación</strong> en el examen.</li>
</ul>
<p><strong>b) 0100122</strong>: n0 = 3, n1 = 2, n2 = 2. La gramática es <strong>ambigua</strong> (los 1 pueden ir en A o en B); se elige A = 01001 y B = 22:</p>
<pre><code>S   ¡ 3 &gt; 2 &gt; 0 ✓ ∧ (3 par ✗ ∨ 2 par ✓ ∨ …) ! → ✓
├── A [c0=3, c1=2]
│   ├── 0
│   └── A [c0=2, c1=2]
│       ├── 1
│       └── A [c0=2, c1=1]
│           ├── 0
│           └── A [c0=1, c1=1]
│               ├── 0
│               └── A [c0=0, c1=1]
│                   ├── 1
│                   └── A [c0=0, c1=0] ── λ
└── B [c1=0, c2=2]
    ├── 2
    └── C [c2=1] ── 2
</code></pre>
<p><strong>Aceptada.</strong></p>
</details>

---

## Ejercicio 4.3

**Tipo:** V/F con árbol *(Final 14/7/25, 1.c)*

"Todo problema que puede resolverse con atributos sintetizados podría resolverse con atributos heredados". Justificar y ejemplificar, con el árbol y las resoluciones con atributos.

<details>
<summary>Solución - Ejercicio 4.3</summary>
<p><strong>Falso.</strong> Contraejemplo: S → ABC, A → aA | a, B → bB | b, C → cC | c, aceptando solo |a| = |b| = |c|.</p>
<p><strong>Resolución 1: tres sintetizados.</strong> A.n, B.n, C.n (enteros, sintetizados) cuentan hacia arriba; S → ABC: ¡A.n = B.n = C.n!</p>
<p><strong>Resolución 2: un sintetizado y dos heredados.</strong> A.n sintetizado; S → ABC: A.n &gt;&gt; B.r; A.n &gt;&gt; C.r. B → bB': B.r − 1 &gt;&gt; B'.r; B → b: ¡B.r = 1! (igual para C).</p>
<p>Árbol de aabbcc con la resolución 2:</p>
<pre><code>S              (A.n = 2 se pasa a B.r y a C.r)
├── A [n=2] ⬆
│   ├── a
│   └── A [n=1] ⬆ ── a
├── B [r=2] ⬇
│   ├── b
│   └── B [r=1] ⬇ ── b    ¡r = 1! ✓
└── C [r=2] ⬇
    ├── c
    └── C [r=1] ⬇ ── c    ¡r = 1! ✓
</code></pre>
<p><strong>¿Por qué no solo con heredados?</strong> Los heredados <strong>bajan</strong> desde la raíz, y la raíz no tiene padre: no puede &quot;saber&quot; cuántas a hay. Esa información solo existe en las <strong>hojas</strong> y tiene que <strong>subir</strong> al menos una vez. Es obligatorio tener <strong>al menos un sintetizado</strong>.</p>
</details>

---

## Ejercicio 4.4

**Tipo:** V/F *(Coloquio 2025, 1.c)*

"Un atributo heredado puede ser analizado en cualquier nodo VN del árbol de derivación."

<details>
<summary>Solución - Ejercicio 4.4</summary>
<p><strong>Falso</strong> (la respuesta esperada por la cátedra): en la <strong>raíz</strong> no, porque no tiene padre ni hermanos de los que heredar. Solo se le puede asignar un valor inicial por convención (por ejemplo, ∅ → 𝒜c en p ::= c).</p>
</details>

# Soluciones — 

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
<pre><code>E (14)
├── E (2) ── T (2) ── F (2) ── 2
├── +
└── T (12)
    ├── T (3) ── F (3) ── 3
    ├── *
    └── F (4) ── 4
</code></pre>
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
<p><strong>A.n, B.n</strong> (enteros, sintetizados): A ::= aA': A.n &lt;&lt; A'.n + 1 · A ::= a: A.n &lt;&lt; 1 (igual para B).
S ::= AB: <strong>¡B.n = 2 · A.n!</strong>
Árbol de abb: A(1), B(2), y ¡2 = 2·1! ✓. aab: A(2), B(1), y ¡1 = 4! ✗.</p>
</details>

<details>
<summary>Solución - Ejercicio 2.2</summary>
<p>A.n sintetizado como antes. <strong>B.r</strong> (entero, <strong>heredado</strong>: &quot;b que faltan&quot;).
S ::= AB: 2 · A.n &gt;&gt; B.r
B ::= bB': B.r − 1 &gt;&gt; B'.r
B ::= b: <strong>¡B.r = 1!</strong>
abb: A.n = 1 → B.r = 2 → B'.r = 1 → la hoja verifica ¡1 = 1! ✓.
Observá que <strong>A.n tiene que ser sintetizado</strong>: sin al menos un sintetizado no hay forma de que la cantidad de a &quot;llegue&quot; a B.</p>
</details>

<details>
<summary>Solución - Ejercicio 2.3</summary>
<p><strong>S.p</strong> (entero, sintetizado):
S1 ::= ( S2 ) S3: S1.p &lt;&lt; max(S2.p + 1, S3.p)
S ::= λ: S.p &lt;&lt; 0
(()()): el S interno de &quot;()()&quot; tiene p = max(0 + 1, max(0 + 1, 0)) = 1, y el exterior p = max(1 + 1, 0) = <strong>2</strong>.</p>
</details>

## Avanzados ([03-avanzados.md](./03-avanzados.md))

<details>
<summary>Solución - Ejercicio 3.1</summary>
<p><strong>T.tipo</strong> (sintetizado): T ::= int ⇒ T.tipo &lt;&lt; entero; T ::= real ⇒ T.tipo &lt;&lt; real.
<strong>L.th</strong> (heredado): D ::= T L ⇒ T.tipo &gt;&gt; L.th
L1 ::= L2 , id ⇒ L1.th &gt;&gt; L2.th; añadir_tabla(id.nombre, L1.th)
L ::= id ⇒ añadir_tabla(id.nombre, L.th)
<strong>Es L-atribuida</strong>: el único heredado (L.th) depende del hermano <strong>izquierdo</strong> T y del padre.
int a, b: T(entero) → L(th = entero) → L(th = entero) → id a: añadir(a, entero); después id b: añadir(b, entero).</p>
</details>

<details>
<summary>Solución - Ejercicio 3.2</summary>
<p>Con sintetizados, desde la derecha: <strong>A.ok</strong> (booleano) y <strong>A.pb</strong> (&quot;empieza con b&quot;, booleano).
A ::= aA': A.ok &lt;&lt; A'.ok ∧ A'.pb; A.pb &lt;&lt; falso
A ::= bA': A.ok &lt;&lt; A'.ok; A.pb &lt;&lt; verdadero
A ::= λ: A.ok &lt;&lt; verdadero; A.pb &lt;&lt; falso
S ::= A: ¡A.ok!
abab ✓; aab: la 1.ª a va seguida de otra a (pb = falso) ✗; ba: la a está al final (λ tiene pb = falso) ✗.
(El lenguaje es regular, (b | ab)*, así que no harían falta atributos, pero sirve para practicar condiciones booleanas.)</p>
</details>

## Tipo examen ([04-tipo-examen.md](./04-tipo-examen.md))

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
<p>En todos: <strong>D.val</strong> (entero, sintetizado): D ::= k ⇒ D.val &lt;&lt; k. <strong>S.sg</strong> (entero ±1, sintetizado): S ::= + ⇒ S.sg &lt;&lt; 1; S ::= − ⇒ S.sg &lt;&lt; −1.</p>
<p><strong>a) V recursiva por izquierda</strong>: el dígito nuevo es el <strong>menos</strong> significativo. <strong>V.val</strong> (entero, sintetizado):
V1 ::= V2 D: V1.val &lt;&lt; V2.val · 10 + D.val · V ::= D: V.val &lt;&lt; D.val
E ::= S V: E.val &lt;&lt; S.sg · V.val · E ::= V: E.val &lt;&lt; V.val
Ejemplo −305: V(3) = 3 → V(30) = 30 → V(305) = 305 → E = −305.</p>
<p><strong>b) V recursiva por derecha</strong>: el dígito nuevo es el <strong>más</strong> significativo. Se sintetiza también la cantidad de dígitos, <strong>V.lg</strong> (entero, sintetizado):
V1 ::= D V2: V1.val &lt;&lt; D.val · 10^(V2.lg) + V2.val; V1.lg &lt;&lt; V2.lg + 1
V ::= D: V.val &lt;&lt; D.val; V.lg &lt;&lt; 1
E igual que en a).
Ejemplo 305: V(5) = 5, lg 1 → V(05) = 0·10 + 5 = 5, lg 2 → V(305) = 3·100 + 5 = 305.
(Alternativa con un heredado acumulador: D V2 ⇒ V1.ac·10 + D.val &gt;&gt; V2.ac, y en la hoja V.val &lt;&lt; V.ac·10 + D.val.)</p>
<p><strong>c) Parte entera (V por derecha, como en b) y parte decimal (R por izquierda).</strong> En R el dígito nuevo es el <strong>último</strong> decimal, así que hay que saber en qué posición cae: <strong>R.val</strong> (real) y <strong>R.lg</strong> (entero), sintetizados.
R1 ::= R2 D: R1.lg &lt;&lt; R2.lg + 1; R1.val &lt;&lt; R2.val + D.val / 10^(R1.lg)
R ::= D: R.lg &lt;&lt; 1; R.val &lt;&lt; D.val / 10
El signo afecta a <strong>todo</strong> el número, así que E sintetiza el signo y el valor absoluto por separado: <strong>E.sg</strong> y <strong>E.abs</strong>:
E ::= S V: E.sg &lt;&lt; S.sg; E.abs &lt;&lt; V.val · E ::= V: E.sg &lt;&lt; 1; E.abs &lt;&lt; V.val
N ::= E . R: N.val &lt;&lt; E.sg · (E.abs + R.val)
Ejemplo −12.25: E.sg = −1, E.abs = 12; R(2) = 0.2, lg 1 → R(25) = 0.2 + 5/100 = 0.25, lg 2 → N = −1 · (12 + 0.25) = <strong>−12.25</strong>.
(Si se calculara N.val &lt;&lt; E.val + R.val con E.val = −12, daría −11.75: el signo tiene que aplicarse a la suma.)</p>
</details>

<details>
<summary>Solución - Ejercicio 3</summary>
<p>Resuelto en <a href="../01-resumen/01-gramaticas-de-atributos.md#e3">U5.1, E3</a>, con dos variantes: solo sintetizados (val y lg) o un heredado acumulador.</p>
</details>

<details>
<summary>Solución - Ejercicio 4</summary>
<p>Atributos comunes: <strong>letra.c</strong> (carácter, sintetizado, léxico); <strong>digito.v</strong> (entero, sintetizado); <strong>cadena.dig</strong> (entero, sintetizado: el dígito central, que se sube sin cambios).
Llamamos L1 a la letra izquierda y L2 a la derecha de cada producción de cadena.</p>
<p><strong>a)</strong> <strong>cadena.izqA</strong> y <strong>cadena.derB</strong> (booleanos, sintetizados):
cadena ::= L1 cadena' L2: dig &lt;&lt; cadena'.dig; izqA &lt;&lt; (L1.c = a) ∧ cadena'.izqA; derB &lt;&lt; (L2.c = b) ∧ cadena'.derB
cadena ::= L1 digito L2: dig &lt;&lt; digito.v; izqA &lt;&lt; (L1.c = a); derB &lt;&lt; (L2.c = b)
clave ::= cadena: <strong>¡(cadena.dig = 0 ∧ cadena.izqA) ∨ (cadena.dig = 1 ∧ cadena.derB)!</strong>
Ejemplos: aa0bb ✓ (izquierda &quot;aa&quot;); ab1bb ✓ (derecha &quot;bb&quot;); ba0aa ✗.</p>
<p><strong>b)</strong> Interpretación: &quot;en ambas subcadenas&quot;, contando las dos juntas, la cantidad de a es igual a la de b. <strong>cadena.na</strong>, <strong>cadena.nb</strong> (enteros, sintetizados) y <strong>cadena.cap</strong> (booleano, sintetizado):
cadena ::= L1 cadena' L2: na &lt;&lt; cadena'.na + [L1.c = a] + [L2.c = a]; nb análogo con b; cap &lt;&lt; (L1.c = L2.c) ∧ cadena'.cap; dig &lt;&lt; cadena'.dig
cadena ::= L1 digito L2: na &lt;&lt; [L1.c = a] + [L2.c = a]; nb análogo; cap &lt;&lt; (L1.c = L2.c); dig &lt;&lt; digito.v
clave ::= cadena: <strong>¡(cadena.dig = 0 ∧ cadena.na = cadena.nb) ∨ (cadena.dig = 1 ∧ cadena.cap)!</strong>
([x] vale 1 si x es verdadero y 0 si no.)
Como las letras se generan de a pares (una a cada lado), cap compara cada par <strong>simétrico</strong>, que es exactamente lo que define un capicúa.
Ejemplos: ab0ba ✓ (2 a, 2 b); ab1ba ✓ (capicúa); ab1ab ✗.
(Otra interpretación válida: cada subcadena <strong>por separado</strong> tiene la misma cantidad de a que de b. En ese caso se cuentan na/nb a izquierda y a derecha por separado.)</p>
</details>

<details>
<summary>Solución - Ejercicio 5</summary>
<p>&quot;Distinta cantidad&quot; = las tres cantidades distintas de a pares: |x| ≠ |y|, |y| ≠ |z|, |x| ≠ |z|.</p>
<p><strong>b) No regular</strong> (más natural): <strong>S ::= X Y Z</strong>, X ::= xX | λ, Y ::= yY | λ, Z ::= zZ | λ.
<strong>X.n, Y.n, Z.n</strong> (enteros, sintetizados): X ::= xX': X.n &lt;&lt; X'.n + 1 · X ::= λ: X.n &lt;&lt; 0 (igual para Y y Z).
S ::= X Y Z: <strong>¡X.n ≠ Y.n ∧ Y.n ≠ Z.n ∧ X.n ≠ Z.n!</strong></p>
<p><strong>a) Regular</strong> (lineal por derecha): <strong>S ::= xS | yA | zB | λ</strong>, <strong>A ::= yA | zB | λ</strong>, <strong>B ::= zB | λ</strong>.
Como la recursión es por derecha, lo leído tiene que <strong>bajar</strong>: heredados <strong>nx, ny, nz</strong> (enteros) en S, A y B, con nx = ny = nz = 0 en la raíz (inicialización).
S ::= x S': S.nx + 1 &gt;&gt; S'.nx; S.ny &gt;&gt; S'.ny; S.nz &gt;&gt; S'.nz
S ::= y A: S.nx &gt;&gt; A.nx; S.ny + 1 &gt;&gt; A.ny; S.nz &gt;&gt; A.nz
S ::= z B y A ::= z B: … + 1 en nz
A ::= y A': ny + 1 &gt;&gt; A'.ny (los demás pasan igual) · B ::= z B': nz + 1 &gt;&gt; B'.nz
<strong>Producciones finales</strong> (S, A, B ::= λ): <strong>¡nx ≠ ny ∧ ny ≠ nz ∧ nx ≠ nz!</strong>. Acá se verifica, porque es donde está toda la información.</p>
<p><strong>Árboles:</strong></p>
<p>xyy (1, 2, 0) → <strong>aceptada</strong></p>
<ul>
<li>b) S[¡1≠2 ∧ 2≠0 ∧ 1≠0! ✓] → X(n=1) [x], Y(n=2) [y y], Z(n=0) [λ]</li>
<li>a) S(0,0,0) –x→ S(1,0,0) –y→ A(1,1,0) –y→ A(1,2,0) → λ: ¡1≠2 ∧ 2≠0 ∧ 1≠0! ✓</li>
</ul>
<p>xxxyzz (3, 1, 2) → <strong>aceptada</strong></p>
<ul>
<li>b) X(3), Y(1), Z(2): todas distintas ✓</li>
<li>a) S(0,0,0) → S(1,0,0) → S(2,0,0) → S(3,0,0) –y→ A(3,1,0) –z→ B(3,1,1) –z→ B(3,1,2) → λ ✓</li>
</ul>
<p>xxyyz (2, 2, 1) → <strong>rechazada</strong></p>
<ul>
<li>b) X(2) = Y(2): ¡X.n ≠ Y.n! falla ✗</li>
<li>a) … B(2,2,1) → λ: ¡2 ≠ 2! falla ✗</li>
</ul>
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

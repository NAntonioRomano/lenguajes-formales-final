# Práctica 5 — Gramáticas de atributos y sistemas de tipos (resuelta)

> **Unidad:** U5 · **Fuente:** `docs/Unidad 5 - Analisis Semántico/Practica 5 GA. Semántica LengProg.pdf`
> **Notación:** X.a << expr (**sintetizado**), expr >> X.a (**heredado**), ¡cond! (condición). Para cada atributo se indica clase y tipo, como piden los parciales.

## Mapa de la guía

| Ej. | Tema | Teoría |
|---|---|---|
| 1–6 | Diseño de atributos y árboles decorados | [U5.1](../01-resumen/01-gramaticas-de-atributos.md) |
| 7, 8 | Gramática de tipos de la cátedra | [U5.2](../01-resumen/02-sistemas-de-tipos.md) |

---

## Ejercicio 1

> S ::= ND, D ::= 0…9, N ::= ND | D. Atributos para contar los dígitos pares; árbol de 405218.

<details>
<summary>Solución - Ejercicio 1</summary>
<p>Resuelto en <a href="../01-resumen/01-gramaticas-de-atributos.md#e1">U5.1, E1</a>. Atributo <strong>p</strong> (entero, sintetizado); D.p &lt;&lt; 1 si el dígito es par, 0 si no; N1.p &lt;&lt; N2.p + D.p; S.p &lt;&lt; N.p + D.p. Resultado para 405218: <strong>S.p = 4</strong>.</p>
</details>

---

## Ejercicio 2

> Atributos que sinteticen el valor numérico de:
> a) E ::= SV | V, V ::= VD | D, S ::= + | −
> b) E ::= SV | V, V ::= DV | D, S ::= + | −
> c) N ::= E.R, E ::= SV | V, V ::= DV | D, R ::= RD | D, S ::= + | −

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

---

## Ejercicio 3

> S ::= B, B ::= 0B | 1B | 0 | 1. Valor decimal del binario.

<details>
<summary>Solución - Ejercicio 3</summary>
<p>Resuelto en <a href="../01-resumen/01-gramaticas-de-atributos.md#e3">U5.1, E3</a>, con dos variantes: solo sintetizados (val y lg) o un heredado acumulador.</p>
</details>

---

## Ejercicio 4

> ⟨clave⟩ ::= ⟨cadena⟩, ⟨cadena⟩ ::= ⟨letra⟩⟨cadena⟩⟨letra⟩ | ⟨letra⟩⟨digito⟩⟨letra⟩, ⟨letra⟩ ::= a | b, ⟨digito⟩ ::= 0 | 1.
> a) Aceptar si: el dígito central es 0 y la subcadena izquierda es toda de a; **o** el dígito central es 1 y la subcadena derecha es toda de b.
> b) Aceptar si: el dígito central es 0 y hay en ambas subcadenas la misma cantidad de a que de b; **o** el dígito central es 1 y es capicúa.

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

---

## Ejercicio 5

> Gramática de atributos para x\*y\*z\* con **distinta** cantidad de x, de y y de z. a) La gramática debe ser regular. b) La gramática **no** debe ser regular. Árboles para xyy, xxxyzz y xxyyz.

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

---

## Ejercicio 6

> S ::= ND#D, N ::= ND | D. Con sintetizados y heredados, verificar que en la subcadena anterior a # exista el dígito posterior a #.

<details>
<summary>Solución - Ejercicio 6</summary>
<p>Resuelto en <a href="../01-resumen/01-gramaticas-de-atributos.md#e4">U5.1, E4</a>: <strong>N.obj</strong> heredado (el dígito buscado, que baja), <strong>N.esta</strong> sintetizado (booleano, sube), y la condición en S: ¡N.esta ∨ D1.v = D2.v!.</p>
</details>

---

## Ejercicio 7

> Con la gramática de tipos de la cátedra, analizar los programas a) a g).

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

---

## Ejercicio 8

> Ampliar la gramática con: a) − y \* (binarios) b) if … then … c) if … then … else … d) div, mod, / (cociente real)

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

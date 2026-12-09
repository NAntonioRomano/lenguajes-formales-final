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

---

## Ejercicio 5

> Gramática de atributos para x\*y\*z\* con **distinta** cantidad de x, de y y de z. a) La gramática debe ser regular. b) La gramática **no** debe ser regular. Árboles para xyy, xxxyzz y xxyyz.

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

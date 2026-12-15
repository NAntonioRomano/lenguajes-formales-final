# Final sin fecha (consignas manuscritas)

> **Fuente:** foto de una hoja con las consignas copiadas a mano (sin fecha).
> **Temas:** U1 L(G) y Chomsky · U5 análisis semántico · U2 minimización y AFND · U3 AP + CFG con "ó" · U5 atributos.
> Notación: [metalenguaje-y-formalismos.md](../metalenguaje-y-formalismos.md).

## Consignas

1. i) Defina formalmente el lenguaje generado por una CFG.
   ii) Defina formalmente la estructura de las producciones para las G tipo 3, tipo 2 y tipo 1. Ejemplifique.
2. V o F. Justifique o ejemplifique.
   a) El análisis semántico verifica restricciones que no pueden expresarse mediante una gramática libre de contexto.
   b) Si un AFD no posee estados inaccesibles, ya es un autómata mínimo.
3. Señale la verdadera y justifique las falsas.
   ☐ Todo AFND posee exactamente un AFD equivalente.
   ☐ Todo lenguaje reconocido por un AFD puede ser reconocido por un AFND.
   ☐ Todo AFND tiene menos estados que cualquier AFD equivalente.
4. i) Escriba el autómata y la gramática para L1 = { aⁿ bᵖ aᵖ bᵏ / n > 0, p > 0, (k = n ∨ k = 2n) }.
   ii) Agregue atributos para reconocer L2 ⊂ L1, con L2 = { aᵏ bᵖ aᵖ bᵏ / k > 0, p > 0, (p mod 3 = 0) }.

---

## Resolución

### 1.i

<details>
<summary>Resolución - 1.i</summary>
<p>Sea G = &lt; VT, VN, S, P &gt; una CFG: VT finito de terminales, VN finito de no terminales, VT ∩ VN = ∅, S ∈ VN, y P ⊆ VN × V* finito (producciones A ::= α con A ∈ VN, α ∈ V*), con V = VT ∪ VN.</p>
<ul>
<li>Derivación directa: α1Aα2 ⇒ α1γα2 ⇔ (A ::= γ) ∈ P, con α1, α2 ∈ V*.</li>
<li>⇒*: cero o más derivaciones directas.</li>
</ul>
<p align="center"><strong>L(G) = { ω ∈ VT* / S ⇒* ω }</strong></p>
<p>En una CFG, cada ω ∈ L(G) tiene al menos un árbol de derivación con raíz S y hojas ω. Se puede restringir a derivaciones más a la izquierda sin cambiar el lenguaje: L(G) = { ω ∈ VT* / S ⇒*lm ω }.</p>
</details>

### 1.ii

<details>
<summary>Resolución - 1.ii</summary>
<p>Con G = &lt; VT, VN, S, P &gt;, V = VT ∪ VN, A, B ∈ VN, a ∈ VT:</p>
<table>
<thead><tr><th>Tipo</th><th>Forma de P</th><th>Ejemplo</th></tr></thead>
<tbody>
<tr><td>3 (regular)</td><td>Lineal a derecha: P ⊆ { A ::= aB, A ::= a, A ::= λ }<br>o lineal a izquierda: P ⊆ { A ::= Ba, A ::= a, A ::= λ }<br>(sin mezclar las dos formas)</td><td>S ::= aS | bB, B ::= bB | λ<br>L = L(a*b⁺)</td></tr>
<tr><td>2 (libre de contexto)</td><td>P ⊆ { A ::= α / A ∈ VN, α ∈ V* }<br>un único no terminal a la izquierda</td><td>S ::= aSb | ab<br>L = { aⁿbⁿ / n ≥ 1 }</td></tr>
<tr><td>1 (sensible al contexto)</td><td>P ⊆ { αAβ ::= αγβ / A ∈ VN, α, β ∈ V*, γ ∈ V⁺ }<br>(se reemplaza A por γ ≠ λ solo en el contexto α_β; |izq| ≤ |der|). Se admite S ::= λ si S no aparece a la derecha</td><td>S ::= aSBC | aBC, CB ::= BC, aB ::= ab, bB ::= bb, bC ::= bc, cC ::= cc<br>L = { aⁿbⁿcⁿ / n ≥ 1 }</td></tr>
</tbody>
</table>
<p>Jerarquía: toda gramática de tipo 3 es de tipo 2 (A ::= aB tiene la forma A ::= α) y toda de tipo 2 sin λ es de tipo 1 (α = β = λ). ℒ3 ⊂ ℒ2 ⊂ ℒ1.</p>
<p>⚠️ CB ::= BC no tiene literalmente la forma αAβ ::= αγβ, pero es <strong>no compresora</strong> (|izq| ≤ |der|), y las no compresoras generan exactamente los lenguajes de tipo 1. Si se pide la forma estricta, se reemplaza por CB ::= XB, XB ::= XC, XC ::= BC, con X nuevo.</p>
</details>

### 2.a

<details>
<summary>Resolución - 2.a</summary>
<p><strong>Verdadero.</strong> El análisis sintáctico se basa en una CFG. Hay restricciones de los lenguajes de programación que no son libres de contexto, y esas quedan para el análisis semántico (gramáticas de atributos, tabla de símbolos, verificación de tipos).</p>
<p>Ejemplos:</p>
<ul>
<li><strong>Declaración antes del uso:</strong> un identificador usado tiene que haber sido declarado antes. Abstraído, es el lenguaje { ωcω / ω ∈ {a, b}* } (declarar ω, usar ω), que no es CF (lema de bombeo para CFL).</li>
<li><strong>Cantidad y tipo de los parámetros</strong> en la llamada igual a la declaración: tiene la forma aⁿbᵐcⁿdᵐ, que no es CF.</li>
<li><strong>Compatibilidad de tipos:</strong> en i := e, T(e) ≤ T(i). En <code>Lenguaje con Atributos.pdf</code> son las condiciones ¡ Te ≤ Ti ! ¡ Mi = V !.</li>
</ul>
<p>∴ Hay restricciones que la CFG no puede expresar, y el análisis semántico las verifica con atributos y condiciones agregados a la CFG.</p>
</details>

### 2.b

<details>
<summary>Resolución - 2.b</summary>
<p><strong>Falso.</strong> M es mínimo ⇔ no tiene inaccesibles <strong>y</strong> no tiene dos estados distintos indistinguibles (p ≢ q ∀p ≠ q, con p ≡ q ⇔ ∀x ∈ A* (δ*(p, x) ∈ F ⇔ δ*(q, x) ∈ F)). Sin inaccesibles se cumple solo la primera condición.</p>
<p>Contraejemplo: M = &lt; {q0, q1, q2}, {a}, δ, q0, {q1, q2} &gt;, con δ(q0, a) = q1, δ(q1, a) = q2, δ(q2, a) = q2. L(M) = { aⁿ / n ≥ 1 }.</p>
<p align="center"><img src="img/fin-noinac.svg" alt="sin inaccesibles, no mínimo"></p>
<ul>
<li>Todos son accesibles: δ*(q0, λ) = q0, δ*(q0, a) = q1, δ*(q0, aa) = q2.</li>
<li>q1 ≡ q2: ∀x ∈ {a}*, δ*(q1, x) ∈ {q1, q2} ⊆ F y δ*(q2, x) = q2 ∈ F. Los dos aceptan toda continuación.</li>
</ul>
<p>Juntando q1 y q2 queda el AFD mínimo, con 2 estados:</p>
<p align="center"><img src="img/fin-noinac-min.svg" alt="AFD mínimo"></p>
<p>∴ M no tiene inaccesibles y no es mínimo.</p>
</details>

### 3.

<details>
<summary>Resolución - 3</summary>
<p><strong>La verdadera es la segunda:</strong> "Todo lenguaje reconocido por un AFD puede ser reconocido por un AFND."</p>
<p>Todo AFD M = &lt; Q, A, δ, q0, F &gt; <strong>es</strong> un AFND: basta con tomar δ'(q, a) = {δ(q, a)}. Entonces M' = &lt; Q, A, δ', q0, F &gt; cumple δ'*(q0, ω) = {δ*(q0, ω)}, y ω ∈ L(M') ⇔ δ'*(q0, ω) ∩ F ≠ ∅ ⇔ δ*(q0, ω) ∈ F ⇔ ω ∈ L(M). ∴ L(M') = L(M).</p>
<p><strong>Primera, falsa:</strong> "exactamente un AFD equivalente". Si M ≡ M' (AFD equivalente al AFND), agregar a M' un estado inaccesible da otro AFD distinto que reconoce el mismo lenguaje. Hay <strong>infinitos</strong> AFD equivalentes. Lo único es el AFD <strong>mínimo</strong>, y solo salvo isomorfismo. Ejemplo: para L(a*), M1 = &lt; {q0}, {a}, δ, q0, {q0} &gt; con δ(q0, a) = q0, y M2 = &lt; {q0, q1}, … &gt; con δ(q0, a) = q1, δ(q1, a) = q0, F = {q0, q1}. Son distintos y los dos aceptan a*.</p>
<p><strong>Tercera, falsa:</strong> "Todo AFND tiene menos estados que cualquier AFD equivalente." Un AFD es un AFND (como se vio arriba), así que el mismo autómata visto como AFND tiene <strong>igual</strong> cantidad de estados, no menos. También hay AFND con estados de más: agregar a cualquier AFND un estado inaccesible da un AFND con más estados que el AFD mínimo. Lo cierto es que un AFND <strong>puede</strong> ser exponencialmente más chico (el AFD de subconjuntos puede tener hasta 2^|Q| estados), pero no siempre.</p>
</details>

### 4.i

<details>
<summary>Resolución - 4.i</summary>
<p><strong>Clasificación:</strong> hay que comparar bᵖ con aᵖ y bᵏ con aⁿ sin cota (no alcanza memoria finita) ∴ no es regular. Los pares están <strong>anidados</strong> (aⁿ ( bᵖ aᵖ ) bᵏ), así que una pila alcanza ∴ L1 es <strong>tipo 2</strong> (CF). "Acorde" = AP + CFG.</p>
<p><strong>Gramática:</strong> G = &lt; {a, b}, {S, X, Y, M}, S, P &gt;, con P:</p>
<pre><code>S ::= X | Y               (k = n  ó  k = 2n)
X ::= aXb | aMb           (aⁿ … bⁿ,  n ≥ 1)
Y ::= aYbb | aMbb         (aⁿ … b²ⁿ, n ≥ 1)
M ::= bMa | ba            (bᵖaᵖ,     p ≥ 1)
</code></pre>
<p>Derivaciones: abab (n = p = k = 1): S ⇒ X ⇒ aMb ⇒ abab ✓. ababb (n = 1, p = 1, k = 2): S ⇒ Y ⇒ aMbb ⇒ ababb ✓.</p>
<p><strong>AP</strong> = &lt; {a, b}, {z0, A, B}, z0, {ini, q0, q1, q2, q3, q4, r1, r2, f1, f2}, ini, {f1, f2}, δ &gt;, modo T, <strong>no determinista</strong>: en q3, con b, elige la rama k = n o k = 2n.</p>
<p align="center"><img src="img/fin-man-ap.svg" alt="AP para L1"></p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>Lee</th>
<th>Tope</th>
<th>Apila</th>
<th>Va a</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ ini</td>
<td>λ</td>
<td>λ</td>
<td>z0</td>
<td>q0</td>
</tr>
<tr>
<td>q0</td>
<td>a</td>
<td>λ</td>
<td>A</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>a</td>
<td>λ</td>
<td>A</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>b</td>
<td>λ</td>
<td>B</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>b</td>
<td>λ</td>
<td>B</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>a</td>
<td>B</td>
<td>λ</td>
<td>q3</td>
</tr>
<tr>
<td>q3</td>
<td>a</td>
<td>B</td>
<td>λ</td>
<td>q3</td>
</tr>
<tr>
<td>q3</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>q4</td>
</tr>
<tr>
<td>q4</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>q4</td>
</tr>
<tr>
<td>q4</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f1 *</td>
</tr>
<tr>
<td>q3</td>
<td>b</td>
<td>λ</td>
<td>λ</td>
<td>r1</td>
</tr>
<tr>
<td>r1</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>r2</td>
</tr>
<tr>
<td>r2</td>
<td>b</td>
<td>λ</td>
<td>λ</td>
<td>r1</td>
</tr>
<tr>
<td>r2</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f2 *</td>
</tr>
</tbody>
</table>
<p><em>F = {f1, f2} · modo T</em></p>
<ul>
<li>q1: apila una A por cada a (n ≥ 1).</li>
<li>q2: apila una B por cada b (p ≥ 1).</li>
<li>q3: desapila una B por cada a. Cuando vuelve a aparecer A en el tope, bᵖaᵖ está completo.</li>
<li>Rama k = n (q4): cada b desapila una A. Con z0 en el tope pasa a f1.</li>
<li>Rama k = 2n (r1/r2): la primera b de cada par no toca la pila, la segunda desapila una A. Con z0 en r2 (pares completos) pasa a f2.</li>
</ul>
<p><strong>Trazas:</strong></p>
<ul>
<li>abab, rama k = n: (ini, abab, λ) ⊢ (q0, abab, z0) ⊢ (q1, bab, Az0) ⊢ (q2, ab, BAz0) ⊢ (q3, b, Az0) ⊢ (q4, λ, z0) ⊢ (f1, λ, z0), f1 ∈ F ✓.</li>
<li>ababb, rama k = 2n: (ini, ababb, λ) ⊢ (q0, ababb, z0) ⊢ (q1, babb, Az0) ⊢ (q2, abb, BAz0) ⊢ (q3, bb, Az0) ⊢ (r1, b, Az0) ⊢ (r2, λ, z0) ⊢ (f2, λ, z0), f2 ∈ F ✓.</li>
<li>abaab ∉ L1 (2 a en el medio contra 1 b): (ini, abaab, λ) ⊢ (q0, abaab, z0) ⊢ (q1, baab, Az0) ⊢ (q2, aab, BAz0) ⊢ (q3, ab, Az0). Con a y A en el tope no hay transición: se rechaza ✗.</li>
</ul>
<p>✅ Gramática y AP verificados por fuerza bruta (hasta longitud 9 y 11).</p>
</details>

### 4.ii

<details>
<summary>Resolución - 4.ii</summary>
<p>L2 ⊂ L1 es la rama k = n con p múltiplo de 3. Se usa la gramática de L1 y se agregan atributos que <strong>filtran</strong>:</p>
<ol>
<li>que la cantidad de a del principio sea igual a la de b del final (descarta la rama Y);</li>
<li>que p mod 3 = 0.</li>
</ol>
<table>
<thead><tr><th>Atributo</th><th>En</th><th>Clase</th><th>Tipo</th><th>Significado</th></tr></thead>
<tbody>
<tr><td>n</td><td>X, Y</td><td>sintetizado</td><td>entero ≥ 1</td><td>cantidad de a del primer bloque</td></tr>
<tr><td>k</td><td>X, Y</td><td>sintetizado</td><td>entero ≥ 1</td><td>cantidad de b del último bloque</td></tr>
<tr><td>p</td><td>X, Y, M</td><td>sintetizado</td><td>entero ≥ 1</td><td>longitud del bloque bᵖ (= la de aᵖ)</td></tr>
</tbody>
</table>
<table>
<thead><tr><th>Regla gramatical</th><th>Regla semántica</th></tr></thead>
<tbody>
<tr><td>S ::= X</td><td>¡ X.n = X.k ∧ X.p mod 3 = 0 !</td></tr>
<tr><td>S ::= Y</td><td>¡ Y.n = Y.k ∧ Y.p mod 3 = 0 !</td></tr>
<tr><td>X ::= aX'b</td><td>X.n &lt;&lt; X'.n + 1<br>X.k &lt;&lt; X'.k + 1<br>X.p &lt;&lt; X'.p</td></tr>
<tr><td>X ::= aMb</td><td>X.n &lt;&lt; 1<br>X.k &lt;&lt; 1<br>X.p &lt;&lt; M.p</td></tr>
<tr><td>Y ::= aY'bb</td><td>Y.n &lt;&lt; Y'.n + 1<br>Y.k &lt;&lt; Y'.k + 2<br>Y.p &lt;&lt; Y'.p</td></tr>
<tr><td>Y ::= aMbb</td><td>Y.n &lt;&lt; 1<br>Y.k &lt;&lt; 2<br>Y.p &lt;&lt; M.p</td></tr>
<tr><td>M ::= bM'a</td><td>M.p &lt;&lt; M'.p + 1</td></tr>
<tr><td>M ::= ba</td><td>M.p &lt;&lt; 1</td></tr>
</tbody>
</table>
<p>Por qué funciona: en la rama Y, Y.k = 2·Y.n ≠ Y.n (porque n ≥ 1), así que la condición de S ::= Y nunca se cumple. En la rama X, X.n = X.k siempre, y la condición se reduce a p mod 3 = 0. ∴ Se aceptan exactamente las aᵏbᵖaᵖbᵏ con k ≥ 1 y p ∈ {3, 6, 9, …} = L2.</p>
<p>Todos los atributos son <strong>sintetizados</strong>: la información (n, k, p) está en las hojas y sube hasta la raíz, que es donde se compara. La condición está en S, que no es recursivo, así que se evalúa una sola vez.</p>
<p><strong>Árboles decorados:</strong> abbbaaab ∈ L2 (k = 1, p = 3) y abbaab ∉ L2 (p = 2):</p>
<p align="center"><img src="img/fin-man-abbbaaab.svg" alt="abbbaaab aceptada"> <img src="img/fin-man-abbaab.svg" alt="abbaab rechazada"></p>
<p>✅ Atributos verificados por fuerza bruta hasta longitud 14: la condición acepta exactamente L2.</p>
</details>

## Autoevaluación

| Consigna | Tema | ¿Bien? | Repasar |
|---|---|---|---|
| 1 | L(G), formas de Chomsky | | [U1.2](../U1-introduccion/01-resumen/02-gramaticas-y-chomsky.md) |
| 2.a | Límite de las CFG | | [U5.2](../U5-analisis-semantico/01-resumen/02-sistemas-de-tipos.md) |
| 2.b | Mínimo ≠ sin inaccesibles | | [U2.5](../U2-regulares/01-resumen/05-minimizacion.md) |
| 3 | AFD vs AFND | | [U2.4](../U2-regulares/01-resumen/04-afnd-y-determinizacion.md) |
| 4.i | AP + CFG con "ó" | | [U3.2](../U3-libres-de-contexto/01-resumen/02-automatas-de-pila.md) |
| 4.ii | Atributos que filtran | | [U5.1](../U5-analisis-semantico/01-resumen/01-gramaticas-de-atributos.md) |

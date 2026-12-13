# Simulacro 3 — Lenguajes Formales (final)

> **Formato basado en:** Final 4/8/25, con V/F de U4–U5 como en el Final 14/7/25 y el Coloquio 2025.
> **Tiempo sugerido:** 120 min · Sin apuntes. Resolvé todo antes de abrir cualquier respuesta.
> **Temas que cubre:** U3 operaciones con CFG (reverso) · U3 APD · U2 propiedades de los LR · U4 jerarquía LR · U5 atributos · U3 APD + CFG.

## Consignas

1. Se tiene la gramática libre de contexto G = <S, VT, VN, P> que genera L. Obtener la gramática que genera **Lᴿ** (el reverso de L: las palabras de L escritas al revés). Aplicarlo a P = { S ::= aSbb | A, A ::= cA | c }.
2. ¿Qué características distinguen a un **autómata de pila determinista**? ¿Todo lenguaje independiente del contexto puede reconocerse con uno?
3. Indicar si es verdadero o falso, y justificar o ejemplificar: *"Si L1 ⊆ L2 y L2 es regular, entonces L1 es regular."*
4. Indicar si cada afirmación es verdadera o falsa, y justificar:
   a) *"Toda gramática SLR es LR(0)."*
   b) *"Un atributo sintetizado de un nodo puede calcularse a partir de atributos de su nodo padre."*
5. Dar un autómata y una gramática acordes para:
   L = { ω ∈ {a, b, c}\* / ω = aᵖ bᑫ cʳ, q = p + 2r, p ≥ 1, r ≥ 0 }.
   ¿Se puede reconocer con un autómata determinista?

---

## Resolución

### 1.

<details>
<summary>Resolución - Consigna 1</summary>
<p>Gᴿ = &lt; S, VT, VN, Pᴿ &gt; con <strong>Pᴿ = { A ::= αᴿ / A ::= α ∈ P }</strong>: se <strong>invierte el lado derecho</strong> de cada producción, con los no terminales incluidos.
Justificación: si S ⇒* w con un árbol, invertir el orden de los hijos de <strong>cada</strong> nodo da un árbol de Gᴿ cuya frontera es wᴿ (inducción sobre la derivación). Por lo tanto, <strong>los CFL son cerrados bajo reverso</strong>.</p>
<p>Aplicación: L = {aⁿ cᵐ b²ⁿ / n ≥ 0, m ≥ 1}.
Pᴿ = { S ::= bbSa | A, A ::= Ac | c }, que genera Lᴿ = {b²ⁿ cᵐ aⁿ}.
(A ::= Ac genera c⁺ igual que A ::= cA. Se puede dejar así.)</p>
<p><strong>Qué evalúa:</strong> construcciones con CFG · <strong>Ver:</strong> <a href="../U3-libres-de-contexto/01-resumen/01-gramaticas-cf.md">U3.1</a></p>
</details>

### 2.

<details>
<summary>Resolución - Consigna 2</summary>
<p>Un AP es <strong>determinista</strong> (APD) si para cada configuración hay <strong>a lo sumo un</strong> movimiento posible:</p>
<ul>
<li>|δ(q, a, z)| ≤ 1 para todo q, a, z (a ∈ AE ∪ {λ}).</li>
<li>Si δ(q, λ, z) ≠ ∅, entonces δ(q, a, z) = ∅ para todo a ∈ AE: <strong>no puede competir una transición λ con una que lee</strong>, con el mismo estado y el mismo tope.</li>
</ul>
<p><strong>No</strong> todo CFL tiene un APD: los APD reconocen los CFL <strong>deterministas</strong>, un subconjunto <strong>propio</strong>. Ejemplos que necesitan no determinismo: {wwᴿ} (hay que &quot;adivinar&quot; la mitad) y las uniones del tipo aⁿbⁿ ∪ aⁿb²ⁿ. A diferencia de los AF (AFND ≡ AFD) y de las MT, en los AP <strong>el no determinismo agrega poder</strong>.
Además, los CFL deterministas son <strong>no ambiguos</strong> (tienen gramáticas LR(1)).</p>
<p><strong>Qué evalúa:</strong> AP deterministas · <strong>Ver:</strong> <a href="../U3-libres-de-contexto/01-resumen/02-automatas-de-pila.md">U3.2</a></p>
</details>

### 3.

<details>
<summary>Resolución - Consigna 3</summary>
<p><strong>Falso.</strong> Ser subconjunto de un regular no hace regular a un lenguaje. Contraejemplo: L1 = {aⁿbⁿ / n ≥ 0} ⊆ L2 = a*b*. L2 es regular y L1 no (lema de bombeo: con w = aᵖbᵖ, la parte que se bombea es solo de a).
Caso extremo: <strong>todo</strong> lenguaje sobre A es subconjunto de A*, que es regular.</p>
<p><strong>Qué evalúa:</strong> propiedades de los regulares · <strong>Ver:</strong> <a href="../U2-regulares/01-resumen/07-propiedades-lr.md">U2.7</a></p>
</details>

### 4.

<details>
<summary>Resolución - Consigna 4</summary>
<p><strong>a) Falso.</strong> La inclusión es al revés: <strong>LR(0) ⊂ SLR</strong> (toda LR(0) es SLR, porque SLR solo <strong>saca</strong> reducciones de la tabla LR(0) y no puede crear conflictos). Contraejemplo: E ::= T + E | T, T ::= num (2P 2023). El estado con E → T· y E → T·+E tiene un conflicto D/R en LR(0) con +, pero SIGUIENTE(E) = {$} no contiene +, así que en SLR el conflicto desaparece: es <strong>SLR y no LR(0)</strong>.</p>
<p><strong>b) Falso.</strong> Un atributo <strong>sintetizado</strong> se calcula con atributos de los <strong>hijos</strong> (sube ⬆). El que depende del <strong>padre</strong> (y/o de los hermanos) es <strong>heredado</strong> (baja ⬇). Ejemplo: en N1 ::= N2 D, N1.val &lt;&lt; N2.val · 10 + D.val es sintetizado; en S ::= ABC, A.lg &gt;&gt; B.lg es heredado.</p>
<p><strong>Qué evalúa:</strong> jerarquía LR y clases de atributos · <strong>Ver:</strong> <a href="../U4-analisis-sintactico/01-resumen/03-slr-y-lr1.md">U4.3</a>, <a href="../U5-analisis-semantico/01-resumen/01-gramaticas-de-atributos.md">U5.1</a></p>
</details>

### 5.

<details>
<summary>Resolución - Consigna 5</summary>
<p><strong>Clasificación:</strong> q = p + 2r exige contar sin cota, así que no es regular. Es <strong>CF</strong>: ω = (aᵖ bᵖ)(b²ʳ cʳ), concatenación de dos CFL.</p>
<p><strong>Gramática</strong> G = &lt;{a, b, c}, {S, X, Y}, S, P&gt;:</p>
<pre><code>S ::= X Y
X ::= a X b | a b       (aᵖbᵖ, p ≥ 1)
Y ::= b b Y c | λ       (b²ʳcʳ, r ≥ 0)
</code></pre>
<p><strong>AP determinista</strong> (modo T, z0 = Z, F = {q4, q6}). Para no necesitar λ con el tope Z, se usan <strong>marcadores de fondo</strong>: la <strong>primera</strong> a apila X (en lugar de A) y la primera b sobrante apila Y (en lugar de B).</p>
<table>
<thead>
<tr>
<th>Transición</th>
<th>Significado</th>
</tr>
</thead>
<tbody>
<tr>
<td>δ(ini, λ, λ) = (q0, Z)</td>
<td>carga z0: la pila arranca vacía</td>
</tr>
<tr>
<td>δ(q0, a, Z) = (q1, XZ)</td>
<td>primera a: marcador X</td>
</tr>
<tr>
<td>δ(q1, a, X) = (q1, AX); δ(q1, a, A) = (q1, AA)</td>
<td>resto de las a</td>
</tr>
<tr>
<td>δ(q1, b, A) = (q2, λ); δ(q2, b, A) = (q2, λ)</td>
<td>cada b se come una a</td>
</tr>
<tr>
<td>δ(q1, b, X) = (q4, λ); δ(q2, b, X) = (q4, λ)</td>
<td>la b que se come la última a → <strong>q4 final</strong> (r = 0)</td>
</tr>
<tr>
<td>δ(q4, b, Z) = (q3, YZ)</td>
<td>primera b sobrante: marcador Y</td>
</tr>
<tr>
<td>δ(q3, b, Y) = (q3, BY); δ(q3, b, B) = (q3, BB)</td>
<td>resto de las b sobrantes</td>
</tr>
<tr>
<td>δ(q3, c, B) = (t, λ); δ(q5, c, B) = (t, λ)</td>
<td>cada c saca <strong>dos</strong> símbolos: uno al leerla…</td>
</tr>
<tr>
<td>δ(t, λ, B) = (q5, λ); δ(t, λ, Y) = (q6, λ)</td>
<td>…y otro con λ; si el segundo es Y, se vació → <strong>q6 final</strong></td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/sim3-c5.svg" alt="Grafo sim3-c5"></p>
<p>Es <strong>determinista</strong>: en t solo hay transiciones λ (con topes distintos) y ninguna compite con una lectura. Con un número <strong>impar</strong> de b sobrantes, q5 queda con Y en el tope y no tiene transición con c, así que rechaza.
Chequeo: ab ✓ (r = 0); abbbc ✓ (p = 1, r = 1, q = 3); aabbbbc ✓; abbc ✗ (q = 2 ≠ 3); abbbcc ✗.
✅ APD y gramática verificados por fuerza bruta sobre todas las cadenas de hasta 10 símbolos.</p>
<p><strong>¿Determinista?</strong> <strong>Sí</strong>, el de arriba (L es un CFL determinista).</p>
<p><strong>Qué evalúa:</strong> APD con marcadores, CFG por concatenación · <strong>Ver:</strong> <a href="../U3-libres-de-contexto/01-resumen/02-automatas-de-pila.md">U3.2</a></p>
</details>

## Autoevaluación

| Consigna | Tema | ¿Bien? | Repasar |
|---|---|---|---|
| 1 | Reverso de CFG | | [U3.1](../U3-libres-de-contexto/01-resumen/01-gramaticas-cf.md) |
| 2 | APD | | [U3.2](../U3-libres-de-contexto/01-resumen/02-automatas-de-pila.md) |
| 3 | Subconjunto de regular | | [U2.7](../U2-regulares/01-resumen/07-propiedades-lr.md) |
| 4 | LR(0) ⊂ SLR · atributos | | [U4.3](../U4-analisis-sintactico/01-resumen/03-slr-y-lr1.md) · [U5.1](../U5-analisis-semantico/01-resumen/01-gramaticas-de-atributos.md) |
| 5 | APD + CFG | | [U3.2](../U3-libres-de-contexto/01-resumen/02-automatas-de-pila.md) |

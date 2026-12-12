# Simulacro 2 — Lenguajes Formales (final)

> **Formato basado en:** Final 4/8/25, con una consigna de análisis sintáctico como en el Final 14/7/25.
> **Tiempo sugerido:** 120 min · Sin apuntes. Resolvé todo antes de abrir cualquier respuesta.
> **Temas que cubre:** U2 operaciones con GR · U4 conflictos LR/SLR · U2 AFND-λ · U3 cierre de CFL · U2 AFD + GR.

## Consignas

1. Se tiene una gramática regular G1 = <S1, VT, VN1, P1> (con producciones de la forma A ::= aB | a) que genera L1. Obtener una gramática **regular** que genere **L1\***.
2. ¿Qué indica un conflicto **desplazamiento/reducción** en una tabla de análisis LR(0)? ¿Cómo intenta resolverlo el método SLR y cuándo no alcanza?
3. Indicar si es verdadero o falso, y justificar o ejemplificar: *"Los AFND-λ reconocen lenguajes que ningún AFD puede reconocer, porque las transiciones λ les dan más poder."*
4. Indicar si es verdadero o falso, y justificar o ejemplificar: *"La intersección de dos lenguajes independientes del contexto es independiente del contexto."*
5. Dar un autómata y una gramática acordes para:
   L = { ω ∈ {a, b}\* / la cantidad de a de ω es par y ω no contiene la subcadena bb }.
   ¿El autómata es mínimo? Justificar.

---

## Resolución

### 1.

<details>
<summary>Resolución - Consigna 1</summary>
<p>Con S nuevo (S ∉ VN1):</p>
<p>P = P1 ∪ { A ::= a S1 / A ::= a ∈ P1 } ∪ { S ::= α / S1 ::= α ∈ P1 } ∪ { S ::= λ }</p>
<p>G = &lt; S, VT, VN1 ∪ {S}, P &gt;</p>
<ul>
<li><strong>A ::= aS1</strong>: cada vez que una derivación podría <strong>terminar</strong> una palabra de L1, se permite <strong>empezar otra</strong> (como agregar una λ de los finales al inicial en el AF).</li>
<li><strong>S nuevo con S ::= λ</strong>: λ ∈ L1*. No se pone S1 ::= λ porque S1 aparece a la derecha (en A ::= aS1) y se generarían palabras de más.</li>
<li>Todas las producciones siguen siendo de la forma A ::= aB | a (+ S ::= λ, con S que no aparece a la derecha): la gramática es <strong>regular</strong>.</li>
<li>Si G1 usa la forma de la cátedra con B ::= λ, primero se eliminan (agregando A ::= a por cada A ::= aB).</li>
</ul>
<p>Ejemplo verificado: P1 = {S1 ::= aA | b, A ::= b} (L1 = {ab, b}) da
S ::= aA | b | bS1 | λ, S1 ::= aA | b | bS1, A ::= b | bS1, que genera (ab | b)*. ✅</p>
<p><strong>Qué evalúa:</strong> cierre de los regulares con gramáticas · <strong>Ver:</strong> <a href="../U2-regulares/01-resumen/07-propiedades-lr.md">U2.7</a></p>
</details>

### 2.

<details>
<summary>Resolución - Consigna 2</summary>
<ul>
<li>En LR(0), un estado del AFD canónico que tiene un ítem <strong>completo</strong> A → α· y otro ítem con un <strong>terminal después del punto</strong> (B → β·aγ) produce, en la columna a, las dos acciones: <strong>desplazar</strong> (D) y <strong>reducir</strong> por A → α. LR(0) pone el reduce <strong>en toda la fila</strong>, sin mirar el símbolo siguiente. Con ese conflicto la gramática <strong>no es LR(0)</strong>: con la pila no alcanza para decidir.</li>
<li><strong>SLR</strong> pone la reducción por A → α <strong>solo en las columnas de SIGUIENTE(A)</strong>. Si a ∉ SIGUIENTE(A), el conflicto desaparece y la gramática es SLR.</li>
<li><strong>No alcanza</strong> cuando a ∈ SIGUIENTE(A): SIGUIENTE es global (no depende del estado), así que SLR puede ver conflictos que LR(1) resuelve con lookaheads por ítem. Si la gramática es <strong>ambigua</strong>, no es LR(k) para ningún k y ningún método lo resuelve.</li>
</ul>
<p>Jerarquía: LR(0) ⊂ SLR ⊂ LALR ⊂ LR(1).</p>
<p><strong>Qué evalúa:</strong> análisis LR · <strong>Ver:</strong> <a href="../U4-analisis-sintactico/01-resumen/03-slr-y-lr1.md">U4.3</a></p>
</details>

### 3.

<details>
<summary>Resolución - Consigna 3</summary>
<p><strong>Falso.</strong> AFD, AFND y AFND-λ tienen el <strong>mismo poder</strong>: reconocen exactamente los lenguajes regulares. Todo AFND-λ se convierte en un AFD equivalente con la <strong>construcción de subconjuntos</strong> usando λ-clausuras (los estados del AFD son conjuntos de estados del AFND-λ). Las transiciones λ solo dan <strong>comodidad</strong> de diseño (por ejemplo, para unir o concatenar autómatas), no más potencia. El costo puede ser una explosión de estados (hasta 2ⁿ).
Contraste: en los AP el no determinismo <strong>sí</strong> agrega poder.</p>
<p><strong>Qué evalúa:</strong> equivalencia de autómatas finitos · <strong>Ver:</strong> <a href="../U2-regulares/01-resumen/04-afnd-y-determinizacion.md">U2.4</a></p>
</details>

### 4.

<details>
<summary>Resolución - Consigna 4</summary>
<p><strong>Falso</strong> (en general). Contraejemplo:</p>
<ul>
<li>L1 = {aⁿbⁿcᵐ / n, m ≥ 0} es CF (S ::= XC, X ::= aXb | λ, C ::= cC | λ).</li>
<li>L2 = {aᵐbⁿcⁿ / n, m ≥ 0} es CF.</li>
<li>L1 ∩ L2 = {aⁿbⁿcⁿ}, que <strong>no</strong> es CF (lema de bombeo para CFL).</li>
</ul>
<p>Sí vale: CFL ∩ <strong>regular</strong> = CFL (se corre el AP en paralelo con el AFD, producto de estados). También se deduce que los CFL <strong>no</strong> son cerrados bajo complemento (si lo fueran, por De Morgan lo serían bajo ∩).</p>
<p><strong>Qué evalúa:</strong> propiedades de cierre de CFL · <strong>Ver:</strong> <a href="../U3-libres-de-contexto/01-resumen/03-propiedades-cfl.md">U3.3</a></p>
</details>

### 5.

<details>
<summary>Resolución - Consigna 5</summary>
<p><strong>Clasificación:</strong> las dos condiciones se controlan con memoria finita (paridad de a + &quot;el último fue b&quot;), así que es <strong>regular</strong>. &quot;Acorde&quot; = <strong>AFD</strong> y <strong>gramática regular</strong>.</p>
<p><strong>AFD</strong> M = &lt;{E, F, O, P, M}, {a, b}, δ, E, {E, F}&gt;:</p>
<ul>
<li>E = cantidad par de a, no terminó en b</li>
<li>F = par, terminó en b</li>
<li>O = impar, no terminó en b</li>
<li>P = impar, terminó en b</li>
<li>M = sumidero (apareció bb)</li>
</ul>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ * E</td>
<td>O</td>
<td>F</td>
</tr>
<tr>
<td>* F</td>
<td>O</td>
<td>M</td>
</tr>
<tr>
<td>O</td>
<td>E</td>
<td>P</td>
</tr>
<tr>
<td>P</td>
<td>E</td>
<td>M</td>
</tr>
<tr>
<td>M</td>
<td>M</td>
<td>M</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-si-l88.svg" alt="Grafo"></p>
<p><strong>Gramática regular</strong> (forma de la cátedra, con λ en los estados de aceptación), G = &lt;{a, b}, {E, F, O, P}, E, P&gt;:</p>
<pre><code>E ::= aO | bF | λ
F ::= aO | λ
O ::= aE | bP
P ::= aE
</code></pre>
<p>(Sin λ, al estilo Jurado: S ::= aO | bF | b | λ, E ::= aO | bF | b, F ::= aO, O ::= aE | a | bP, P ::= aE | a.)</p>
<p><strong>¿Es mínimo?</strong> Sí. Todos los estados son alcanzables y las particiones no se pueden juntar:</p>
<ul>
<li>P0 = { {E, F}, {O, P, M} }</li>
<li>P1: F con b va a M (no final) y E con b va a F (final), así que E y F se separan. M con a se queda en M (no final) y O, P con a van a E (final), así que M se separa: { {E}, {F}, {O, P}, {M} }</li>
<li>P2: O con b va a P y P con b va a M (clases distintas): { {E}, {F}, {O}, {P}, {M} }</li>
</ul>
<p>Son <strong>5 estados</strong>, ya mínimo (y completamente especificado gracias a M).
✅ AFD, gramáticas y minimización verificados por fuerza bruta (cadenas de hasta 10 símbolos).</p>
<p><strong>Qué evalúa:</strong> AFD + GR + minimización · <strong>Ver:</strong> <a href="../U2-regulares/01-resumen/03-afd.md">U2.3</a>, <a href="../U2-regulares/01-resumen/05-minimizacion.md">U2.5</a></p>
</details>

## Autoevaluación

| Consigna | Tema | ¿Bien? | Repasar |
|---|---|---|---|
| 1 | GR para L\* | | [U2.7](../U2-regulares/01-resumen/07-propiedades-lr.md) |
| 2 | Conflictos LR(0)/SLR | | [U4.3](../U4-analisis-sintactico/01-resumen/03-slr-y-lr1.md) |
| 3 | AFND-λ vs AFD | | [U2.4](../U2-regulares/01-resumen/04-afnd-y-determinizacion.md) |
| 4 | Cierre de CFL | | [U3.3](../U3-libres-de-contexto/01-resumen/03-propiedades-cfl.md) |
| 5 | AFD + GR + mínimo | | [U2.5](../U2-regulares/01-resumen/05-minimizacion.md) |

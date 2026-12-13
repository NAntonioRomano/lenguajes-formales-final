# Simulacro 1 — Lenguajes Formales (final)

> **Formato basado en:** Final 4/8/25 (5 consignas: operación con gramáticas, teoría, dos V/F, autómata + gramática).
> **Tiempo sugerido:** 120 min · Sin apuntes. Resolvé todo antes de abrir cualquier respuesta.
> **Temas que cubre:** U3 operaciones con CFG · U2 minimización · U3 ambigüedad · U1/U2 clasificación de gramáticas · U3 AP + CFG con "ó".

## Consignas

1. Se tienen las gramáticas libres de contexto G1 = <S1, VT1, VN1, P1>, que genera L1, y G2 = <S2, VT2, VN2, P2>, que genera L2, con VN1 ∩ VN2 = ∅. Obtener la gramática que genera **L1 · L2⁺**.
2. ¿Qué características tiene un AFD **mínimo**? ¿Es único?
3. Indicar si es verdadero o falso, y justificar o ejemplificar: *"Si una gramática libre de contexto es ambigua, el lenguaje que genera es inherentemente ambiguo."*
4. Indicar si es verdadero o falso, y justificar o ejemplificar: *"Si una gramática genera un lenguaje finito, entonces es una gramática regular."*
5. Dar un autómata y una gramática acordes para:
   L = { ω ∈ {a, b, c}\* / ω = aⁿ bᵐ cᵏ, n ≥ 1, m ≥ 0, k ≥ 0, (m = n **ó** k = 2n) }

---

## Resolución

### 1.

<details>
<summary>Resolución - Consigna 1</summary>
<p>Con S y T nuevos (S, T ∉ VN1 ∪ VN2):</p>
<p>G = &lt; S, VT1 ∪ VT2, VN1 ∪ VN2 ∪ {S, T}, P1 ∪ P2 ∪ { S ::= S1 T, T ::= S2 T | S2 } &gt;</p>
<ul>
<li>T ⇒* S2 S2 … S2 (k ≥ 1 veces) genera L2⁺ (al menos una palabra de L2, por eso T ::= S2 y no T ::= λ).</li>
<li>S ::= S1 T concatena una palabra de L1 con una de L2⁺.</li>
<li>VN1 ∩ VN2 = ∅ evita que las derivaciones de G1 y G2 se mezclen. Los símbolos nuevos evitan tocar P1 y P2.</li>
</ul>
<p><strong>Qué evalúa:</strong> construcciones de cierre de CFG · <strong>Ver:</strong> <a href="../U3-libres-de-contexto/01-resumen/01-gramaticas-cf.md">U3.1</a></p>
</details>

### 2.

<details>
<summary>Resolución - Consigna 2</summary>
<p>Un AFD mínimo (para el lenguaje L que reconoce):</p>
<ul>
<li><strong>No tiene estados inalcanzables</strong> (todos se alcanzan desde q0).</li>
<li><strong>No tiene dos estados equivalentes (indistinguibles):</strong> para todo par p ≠ q hay alguna cadena x con δ*(p, x) ∈ F y δ*(q, x) ∉ F, o al revés.</li>
<li>Tiene la <strong>menor cantidad de estados</strong> entre todos los AFD que reconocen L.</li>
<li>Es <strong>único salvo el nombre de los estados</strong> (isomorfismo). Por eso se usa para decidir la equivalencia de dos AF: se minimizan y se comparan.</li>
<li>Si se pide completamente especificado, puede incluir <strong>un</strong> estado sumidero (todos los sumideros son equivalentes entre sí).</li>
</ul>
<p><strong>Qué evalúa:</strong> minimización · <strong>Ver:</strong> <a href="../U2-regulares/01-resumen/05-minimizacion.md">U2.5</a></p>
</details>

### 3.

<details>
<summary>Resolución - Consigna 3</summary>
<p><strong>Falso.</strong> La ambigüedad es una propiedad de la <strong>gramática</strong>. Un lenguaje es <strong>inherentemente ambiguo</strong> si <strong>todas</strong> sus gramáticas son ambiguas.
Contraejemplo: G: E ::= E + E | a es ambigua (a + a + a tiene dos árboles), pero L(G) = a(+a)* también se genera con E ::= E + a | a, que no es ambigua. Entonces L(G) no es inherentemente ambiguo.
(Sí es verdadero al revés: si L es inherentemente ambiguo, cualquier gramática que lo genera es ambigua. Ejemplo clásico: {aⁱbʲcᵏ / i = j ó j = k}.)</p>
<p><strong>Qué evalúa:</strong> ambigüedad · <strong>Ver:</strong> <a href="../U3-libres-de-contexto/01-resumen/01-gramaticas-cf.md">U3.1</a></p>
</details>

### 4.

<details>
<summary>Resolución - Consigna 4</summary>
<p><strong>Falso.</strong> El <strong>lenguaje</strong> finito <strong>sí</strong> es regular (todo lenguaje finito es regular), pero la <strong>gramática</strong> puede no serlo.
Ejemplo: G: S ::= AB, A ::= a, B ::= b genera L = {ab}, que es finito, pero S ::= AB <strong>no</strong> tiene la forma A ::= aB | a: G es libre de contexto, no regular. Existe <strong>otra</strong> gramática regular equivalente (S ::= aB, B ::= b).
Trampa típica: confundir la clasificación de la <strong>gramática</strong> (por la forma de sus producciones) con la del <strong>lenguaje</strong> (el tipo de la gramática más restrictiva que lo genera).</p>
<p><strong>Qué evalúa:</strong> jerarquía de Chomsky · <strong>Ver:</strong> <a href="../U1-introduccion/01-resumen/02-gramaticas-y-chomsky.md">U1.2</a></p>
</details>

### 5.

<details>
<summary>Resolución - Consigna 5</summary>
<p><strong>Clasificación:</strong> cada rama exige contar sin cota (aⁿbⁿ, aⁿc²ⁿ), así que no es regular. Es <strong>libre de contexto</strong> (unión de dos CFL). &quot;Acorde&quot; = <strong>AP</strong> y <strong>CFG</strong>.</p>
<p><strong>Gramática</strong> G = &lt;{a, b, c}, {S, X, C, Y, B}, S, P&gt;:</p>
<pre><code>S ::= X C | Y
X ::= a X b | a b          (aⁿbⁿ, n ≥ 1)
C ::= c C | λ              (c*)
Y ::= a Y c c | a B c c    (aⁿ b* c²ⁿ, n ≥ 1)
B ::= b B | λ              (b*)
</code></pre>
<p><strong>AP</strong> (modo T, z0 = Z, F = {p2, rf}). Con λ elige la rama al empezar (<strong>no determinista</strong>: hasta leer las b o las c no se sabe qué condición se va a cumplir):</p>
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
<td>δ(q0, λ, Z) = {(p0, Z), (r0, Z)}</td>
<td>adivina la rama</td>
</tr>
<tr>
<td>δ(p0, a, Z) = (p0, AZ); δ(p0, a, A) = (p0, AA)</td>
<td>rama m = n: apila una A por a</td>
</tr>
<tr>
<td>δ(p0, b, A) = (p1, λ); δ(p1, b, A) = (p1, λ)</td>
<td>desapila una A por b</td>
</tr>
<tr>
<td>δ(p1, λ, Z) = (p2, Z); δ(p2, c, Z) = (p2, Z)</td>
<td>se vació: acepta y lee c*</td>
</tr>
<tr>
<td>δ(r0, a, Z) = (r0, AAZ); δ(r0, a, A) = (r0, AAA)</td>
<td>rama k = 2n: <strong>dos</strong> A por a</td>
</tr>
<tr>
<td>δ(r0, b, A) = (r1, A); δ(r1, b, A) = (r1, A)</td>
<td>ignora las b</td>
</tr>
<tr>
<td>δ(r0, c, A) = (r2, λ); δ(r1, c, A) = (r2, λ); δ(r2, c, A) = (r2, λ)</td>
<td>una A por c</td>
</tr>
<tr>
<td>δ(r2, λ, Z) = (rf, Z)</td>
<td>k = 2n → acepta</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/sim1-c5.svg" alt="Grafo sim1-c5"></p>
<p>Chequeo: abc (m = n = 1) ✓; aacccc (k = 4 = 2n) ✓; aabcccc ✓ (rama 2); aabc ✗ (m ≠ 2, k ≠ 4).
✅ AP y gramática verificados por fuerza bruta sobre todas las cadenas de hasta 9 símbolos.</p>
<p><strong>Qué evalúa:</strong> AP no determinista para &quot;ó&quot;, CFG por bloques · <strong>Ver:</strong> <a href="../U3-libres-de-contexto/01-resumen/02-automatas-de-pila.md">U3.2</a></p>
</details>

## Autoevaluación

| Consigna | Tema | ¿Bien? | Repasar |
|---|---|---|---|
| 1 | Operaciones con CFG | | [U3.1](../U3-libres-de-contexto/01-resumen/01-gramaticas-cf.md) |
| 2 | AFD mínimo | | [U2.5](../U2-regulares/01-resumen/05-minimizacion.md) |
| 3 | Ambigüedad | | [U3.1](../U3-libres-de-contexto/01-resumen/01-gramaticas-cf.md) |
| 4 | Gramática vs lenguaje | | [U1.2](../U1-introduccion/01-resumen/02-gramaticas-y-chomsky.md) |
| 5 | AP + CFG | | [U3.2](../U3-libres-de-contexto/01-resumen/02-automatas-de-pila.md) |

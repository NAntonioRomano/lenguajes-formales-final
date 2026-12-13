# Ejercicios tipo examen — U4 Análisis sintáctico

> Consignas reales de 2.º parciales (2022, 2023) y V/F de finales y coloquios. En el final, el tema aparece sobre todo como **V/F justificado**.

---

## Ejercicio 4.1

**Tipo:** AFD canónico + tabla + LR(0)/SLR + traza *(2P 16/6/2022, ej. 1)*

S ::= ABt, A ::= Aa | t, B ::= bB | b.
a) Generar el AFD canónico que reconoce los prefijos viables y la tabla de análisis sintáctico.
b) Indicar si es LR(0) y, si no, señalar los conflictos. Indicar si es SLR y, si no, señalar los conflictos. Si es posible con alguno de los dos métodos, realizar la traza de **taaatbbt**; si no, indicar si se podría quitar una producción (aunque cambie el lenguaje) para que sea SLR.

<details>
<summary>Solución - Ejercicio 4.1</summary>
<p><strong>a)</strong> Gramática aumentada: (0) S' → S · (1) S → A B t · (2) A → A a · (3) A → t · (4) B → b B · (5) B → b.</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>Ítems</th>
<th>Transiciones</th>
</tr>
</thead>
<tbody>
<tr>
<td>I0</td>
<td>S' → . S · S → . A B t · A → . A a · A → . t</td>
<td>S → I1, A → I2, t → I3</td>
</tr>
<tr>
<td>I1</td>
<td>S' → S .</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>S → A . B t · A → A . a · B → . b B · B → . b</td>
<td>B → I4, a → I5, b → I6</td>
</tr>
<tr>
<td>I3</td>
<td>A → t .</td>
<td>—</td>
</tr>
<tr>
<td>I4</td>
<td>S → A B . t</td>
<td>t → I7</td>
</tr>
<tr>
<td>I5</td>
<td>A → A a .</td>
<td>—</td>
</tr>
<tr>
<td>I6</td>
<td>B → b . B · B → b . · B → . b B · B → . b</td>
<td>B → I8, b → I6</td>
</tr>
<tr>
<td>I7</td>
<td>S → A B t .</td>
<td>—</td>
</tr>
<tr>
<td>I8</td>
<td>B → b B .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-04-l18.svg" alt="AFD de ítems"></p>
<p>Tabla LR(0):</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>t</th>
<th>a</th>
<th>b</th>
<th>$</th>
<th>S</th>
<th>A</th>
<th>B</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td>S3</td>
<td></td>
<td></td>
<td></td>
<td>1</td>
<td>2</td>
<td></td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td></td>
<td>S5</td>
<td>S6</td>
<td></td>
<td></td>
<td></td>
<td>4</td>
</tr>
<tr>
<td>3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>5</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td>R5</td>
<td>R5</td>
<td><strong>R5/S6</strong></td>
<td>R5</td>
<td></td>
<td></td>
<td>8</td>
</tr>
<tr>
<td>7</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>8</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>b)</strong> <strong>No es LR(0):</strong> I6 = {B → b·B, <strong>B → b·</strong>, B → ·bB, B → ·b} tiene un ítem completo (R5) y un shift por b, así que hay <strong>conflicto S/R en [6, b]</strong>.</p>
<p><strong>Es SLR.</strong> PRIMERO(A) = {t}, PRIMERO(B) = {b}. SIGUIENTE(S) = {$}, <strong>SIGUIENTE(A) = {a, b}</strong> (por A → A·a y S → A·Bt), <strong>SIGUIENTE(B) = {t}</strong> (por S → AB·t, y B → bB lo hereda de sí mismo). R5 va solo en t y el conflicto desaparece:</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>t</th>
<th>a</th>
<th>b</th>
<th>$</th>
<th>S</th>
<th>A</th>
<th>B</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td>S3</td>
<td></td>
<td></td>
<td></td>
<td>1</td>
<td>2</td>
<td></td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td></td>
<td>S5</td>
<td>S6</td>
<td></td>
<td></td>
<td></td>
<td>4</td>
</tr>
<tr>
<td>3</td>
<td></td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>5</td>
<td></td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td>R5</td>
<td></td>
<td>S6</td>
<td></td>
<td></td>
<td></td>
<td>8</td>
</tr>
<tr>
<td>7</td>
<td></td>
<td></td>
<td></td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>8</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>Traza de taaatbbt (SLR):</strong></p>
<table>
<thead>
<tr>
<th>Pila</th>
<th>Entrada</th>
<th>Acción</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>0</code><br><code>&nbsp;</code></td>
<td>t a a a t b b t $</td>
<td>S3</td>
</tr>
<tr>
<td><code>03</code><br><code>&nbsp;t</code></td>
<td>a a a t b b t $</td>
<td>R3: A → t; Ir_A[0, A] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;A</code></td>
<td>a a a t b b t $</td>
<td>S5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;Aa</code></td>
<td>a a t b b t $</td>
<td>R2: A → A a; Ir_A[0, A] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;A</code></td>
<td>a a t b b t $</td>
<td>S5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;Aa</code></td>
<td>a t b b t $</td>
<td>R2: A → A a; Ir_A[0, A] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;A</code></td>
<td>a t b b t $</td>
<td>S5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;Aa</code></td>
<td>t b b t $</td>
<td><strong>ERROR</strong></td>
</tr>
</tbody>
</table>
<p><strong>La cadena es rechazada</strong>, y es correcto: L(G) = t a* b⁺ t, y en taaa<strong>t</strong>bbt aparece una t donde hacía falta una b. El analizador detecta el error en el estado 5 al leer la segunda t.
Para comparar, la traza de taaabbt (que sí pertenece a L) termina en <strong>Acepta</strong>:</p>
<table>
<thead>
<tr>
<th>Pila</th>
<th>Entrada</th>
<th>Acción</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>0</code><br><code>&nbsp;</code></td>
<td>t a a a b b t $</td>
<td>S3</td>
</tr>
<tr>
<td><code>03</code><br><code>&nbsp;t</code></td>
<td>a a a b b t $</td>
<td>R3: A → t; Ir_A[0, A] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;A</code></td>
<td>a a a b b t $</td>
<td>S5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;Aa</code></td>
<td>a a b b t $</td>
<td>R2: A → A a; Ir_A[0, A] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;A</code></td>
<td>a a b b t $</td>
<td>S5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;Aa</code></td>
<td>a b b t $</td>
<td>R2: A → A a; Ir_A[0, A] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;A</code></td>
<td>a b b t $</td>
<td>S5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;Aa</code></td>
<td>b b t $</td>
<td>R2: A → A a; Ir_A[0, A] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;A</code></td>
<td>b b t $</td>
<td>S6</td>
</tr>
<tr>
<td><code>026</code><br><code>&nbsp;Ab</code></td>
<td>b t $</td>
<td>S6</td>
</tr>
<tr>
<td><code>0266</code><br><code>&nbsp;Abb</code></td>
<td>t $</td>
<td>R5: B → b; Ir_A[6, B] = 8</td>
</tr>
<tr>
<td><code>0268</code><br><code>&nbsp;AbB</code></td>
<td>t $</td>
<td>R4: B → b B; Ir_A[2, B] = 4</td>
</tr>
<tr>
<td><code>024</code><br><code>&nbsp;AB</code></td>
<td>t $</td>
<td>S7</td>
</tr>
<tr>
<td><code>0247</code><br><code>&nbsp;ABt</code></td>
<td>$</td>
<td>R1: S → A B t; Ir_A[0, S] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;S</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
</details>

---

## Ejercicio 4.2

**Tipo:** AFD canónico + tabla + LR(0)/SLR + traza *(2P 15/6/2023, ej. 1)*

E ::= T + E | T, T ::= ⟨dig⟩.
a) AFD canónico y tabla. b) ¿Es LR(0)? ¿Es SLR? Traza de **8+4+6**, indicando con qué método se hace.

<details>
<summary>Solución - Ejercicio 4.2</summary>
<p><strong>a)</strong> (0) E' → E · (1) E → T + E · (2) E → T · (3) T → dig.</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>Ítems</th>
<th>Transiciones</th>
</tr>
</thead>
<tbody>
<tr>
<td>I0</td>
<td>E' → . E · E → . T + E · E → . T · T → . dig</td>
<td>E → I1, T → I2, dig → I3</td>
</tr>
<tr>
<td>I1</td>
<td>E' → E .</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>E → T . + E · E → T .</td>
<td>+ → I4</td>
</tr>
<tr>
<td>I3</td>
<td>T → dig .</td>
<td>—</td>
</tr>
<tr>
<td>I4</td>
<td>E → T + . E · E → . T + E · E → . T · T → . dig</td>
<td>E → I5, T → I2, dig → I3</td>
</tr>
<tr>
<td>I5</td>
<td>E → T + E .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-04-l443.svg" alt="AFD de ítems"></p>
<p>Tabla LR(0):</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>+</th>
<th>dig</th>
<th>$</th>
<th>E</th>
<th>T</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td></td>
<td>S3</td>
<td></td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td><strong>S4/R2</strong></td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
</tr>
<tr>
<td>3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td>S3</td>
<td></td>
<td>5</td>
<td>2</td>
</tr>
<tr>
<td>5</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>b)</strong> <strong>No es LR(0):</strong> I2 = {E → T·+E, E → T·} tiene un <strong>conflicto S/R en [2, +]</strong>.
<strong>Es SLR:</strong> SIGUIENTE(E) = {$} (E solo aparece al final), así que R2 va solo en $:</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>+</th>
<th>dig</th>
<th>$</th>
<th>E</th>
<th>T</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td></td>
<td>S3</td>
<td></td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td>S4</td>
<td></td>
<td>R2</td>
<td></td>
<td></td>
</tr>
<tr>
<td>3</td>
<td>R3</td>
<td></td>
<td>R3</td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td>S3</td>
<td></td>
<td>5</td>
<td>2</td>
</tr>
<tr>
<td>5</td>
<td></td>
<td></td>
<td>R1</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>Traza de 8+4+6 con SLR</strong> (cada dígito es el token dig):</p>
<table>
<thead>
<tr>
<th>Pila</th>
<th>Entrada</th>
<th>Acción</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>0</code><br><code>&nbsp;</code></td>
<td>dig + dig + dig $</td>
<td>S3</td>
</tr>
<tr>
<td><code>0&nbsp;3</code><br><code>&nbsp;&nbsp;dig</code></td>
<td>+ dig + dig $</td>
<td>R3: T → dig; Ir_A[0, T] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;T</code></td>
<td>+ dig + dig $</td>
<td>S4</td>
</tr>
<tr>
<td><code>024</code><br><code>&nbsp;T+</code></td>
<td>dig + dig $</td>
<td>S3</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;4&nbsp;3</code><br><code>&nbsp;&nbsp;T&nbsp;+&nbsp;dig</code></td>
<td>+ dig $</td>
<td>R3: T → dig; Ir_A[4, T] = 2</td>
</tr>
<tr>
<td><code>0242</code><br><code>&nbsp;T+T</code></td>
<td>+ dig $</td>
<td>S4</td>
</tr>
<tr>
<td><code>02424</code><br><code>&nbsp;T+T+</code></td>
<td>dig $</td>
<td>S3</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;4&nbsp;2&nbsp;4&nbsp;3</code><br><code>&nbsp;&nbsp;T&nbsp;+&nbsp;T&nbsp;+&nbsp;dig</code></td>
<td>$</td>
<td>R3: T → dig; Ir_A[4, T] = 2</td>
</tr>
<tr>
<td><code>024242</code><br><code>&nbsp;T+T+T</code></td>
<td>$</td>
<td>R2: E → T; Ir_A[4, E] = 5</td>
</tr>
<tr>
<td><code>024245</code><br><code>&nbsp;T+T+E</code></td>
<td>$</td>
<td>R1: E → T + E; Ir_A[4, E] = 5</td>
</tr>
<tr>
<td><code>0245</code><br><code>&nbsp;T+E</code></td>
<td>$</td>
<td>R1: E → T + E; Ir_A[0, E] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;E</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p>La recursividad <strong>por derecha</strong> (E → T + E) hace que se apilen todos los T y se reduzca al final, en cascada.</p>
</details>

---

## Ejercicio 4.3

**Tipo:** V/F justificado *(finales y coloquios)*

a) Un AFD canónico que surge de aplicar algún método shift-reduce puede representarse mediante una ER. *(Final 14/7/25)*
b) Si una gramática es SLR, será LR(1) también. *(Coloquio 2025)*
c) En el análisis LR de una cadena válida, en la pila en todo momento hay un prefijo viable. *(Coloquio 2025)*
d) Si una gramática tiene un conflicto S/R en su tabla LR(0), no es LR(1).
e) La tabla de símbolos es la segunda etapa del compilador.
f) En SLR, la reducción por A → β se coloca en las columnas de PRIMERO(β).

<details>
<summary>Solución - Ejercicio 4.3</summary>
<p>a) <strong>V.</strong> Es un AFD, así que reconoce un lenguaje regular (el de los prefijos viables), y todo lenguaje regular tiene ER.
b) <strong>V.</strong> SLR ⊂ LALR ⊂ LR(1): si la tabla SLR no tiene conflictos, la LR(1) tampoco, porque sus lookaheads son subconjuntos de SIGUIENTE.
c) <strong>V.</strong> Es la definición: lo que hay en la pila de un analizador shift-reduce es un prefijo de una forma sentencial derecha que no se extiende más allá del pivote. Si deja de serlo, la entrada es inválida.
d) <strong>F.</strong> E → T + E | T, T → dig tiene S/R en LR(0) y es SLR (y por lo tanto LR(1)).
e) <strong>F.</strong> No es una etapa sino una <strong>función</strong> que acceden todas las etapas (la crea el léxico y la completan el sintáctico y el semántico).
f) <strong>F.</strong> Va en las columnas de <strong>SIGUIENTE(A)</strong>, el VN de la <strong>izquierda</strong>.</p>
</details>

# Práctica 4 — Análisis sintáctico (resuelta)

> **Unidad:** U4 · **Fuente:** `docs/Unidad 4 - Analisis Sintáctico/Practica 4 Análisis Sintáctico.pdf`
> **Verificación:** todas las colecciones de ítems, tablas y trazas se generaron y verificaron con un generador LR(0)/SLR/LR(1). Los estados están numerados en el orden de la cátedra (siguiendo los ítems de cada estado); otra numeración es igual de válida si las transiciones coinciden.
> **Notación de traza (cátedra):** la celda Pila tiene dos renglones: arriba los **estados**, abajo los **símbolos**, corridos un lugar porque el 0 del fondo no tiene símbolo. Por ejemplo, `024` / ` ab` = estados 0, 2, 4 con los símbolos a, b. La fila de la tabla es el último estado de arriba.

## Mapa de la guía

| Ej. | Tema | Teoría |
|---|---|---|
| 1, 2 | Reducciones / pivotes | [U4.1](../01-resumen/01-shift-reduce.md) |
| 3 | Traza con tabla dada | [U4.1](../01-resumen/01-shift-reduce.md) |
| 4, 5, 6 | AFD canónico LR(0), tabla | [U4.2](../01-resumen/02-lr0.md) |
| 7 | Colección LR(1) | [U4.3](../01-resumen/03-slr-y-lr1.md) |
| 8, 9 | Tabla SLR | [U4.3](../01-resumen/03-slr-y-lr1.md) |

---

## Ejercicio 1

> S ::= a | (T), T ::= T, S | S. Pasos desde w hasta S para w1 = (a,(a,a)), w2 = ((a,a),a), w3 = (a,a),(a).

<details>
<summary>Solución - Ejercicio 1</summary>
<p>Se aplica <strong>shift-reduce</strong> reduciendo siempre el <strong>pivote</strong> (rm al revés). Las decisiones las toma la tabla SLR de la gramática (sin conflictos). Acá se muestran las formas sentenciales derechas.</p>
<p><strong>w1 = (a,(a,a))</strong></p>
<table>
<thead>
<tr>
<th>Forma sentencial derecha</th>
<th>Pivote</th>
<th>Reducción</th>
</tr>
</thead>
<tbody>
<tr>
<td>(a,(a,a))</td>
<td>a</td>
<td>S → a</td>
</tr>
<tr>
<td>(S,(a,a))</td>
<td>S</td>
<td>T → S</td>
</tr>
<tr>
<td>(T,(a,a))</td>
<td>a</td>
<td>S → a</td>
</tr>
<tr>
<td>(T,(S,a))</td>
<td>S</td>
<td>T → S</td>
</tr>
<tr>
<td>(T,(T,a))</td>
<td>a</td>
<td>S → a</td>
</tr>
<tr>
<td>(T,(T,S))</td>
<td>T,S</td>
<td>T → T , S</td>
</tr>
<tr>
<td>(T,(T))</td>
<td>(T)</td>
<td>S → ( T )</td>
</tr>
<tr>
<td>(T,S)</td>
<td>T,S</td>
<td>T → T , S</td>
</tr>
<tr>
<td>(T)</td>
<td>(T)</td>
<td>S → ( T )</td>
</tr>
<tr>
<td>S</td>
<td></td>
<td><strong>acepta</strong></td>
</tr>
</tbody>
</table>
<p><strong>w2 = ((a,a),a)</strong></p>
<table>
<thead>
<tr>
<th>Forma sentencial derecha</th>
<th>Pivote</th>
<th>Reducción</th>
</tr>
</thead>
<tbody>
<tr>
<td>((a,a),a)</td>
<td>a</td>
<td>S → a</td>
</tr>
<tr>
<td>((S,a),a)</td>
<td>S</td>
<td>T → S</td>
</tr>
<tr>
<td>((T,a),a)</td>
<td>a</td>
<td>S → a</td>
</tr>
<tr>
<td>((T,S),a)</td>
<td>T,S</td>
<td>T → T , S</td>
</tr>
<tr>
<td>((T),a)</td>
<td>(T)</td>
<td>S → ( T )</td>
</tr>
<tr>
<td>(S,a)</td>
<td>S</td>
<td>T → S</td>
</tr>
<tr>
<td>(T,a)</td>
<td>a</td>
<td>S → a</td>
</tr>
<tr>
<td>(T,S)</td>
<td>T,S</td>
<td>T → T , S</td>
</tr>
<tr>
<td>(T)</td>
<td>(T)</td>
<td>S → ( T )</td>
</tr>
<tr>
<td>S</td>
<td></td>
<td><strong>acepta</strong></td>
</tr>
</tbody>
</table>
<p><strong>w3 = (a,a),(a)</strong></p>
<table>
<thead>
<tr>
<th>Forma sentencial derecha</th>
<th>Pivote</th>
<th>Reducción</th>
</tr>
</thead>
<tbody>
<tr>
<td>(a,a),(a)</td>
<td>a</td>
<td>S → a</td>
</tr>
<tr>
<td>(S,a),(a)</td>
<td>S</td>
<td>T → S</td>
</tr>
<tr>
<td>(T,a),(a)</td>
<td>a</td>
<td>S → a</td>
</tr>
<tr>
<td>(T,S),(a)</td>
<td>T,S</td>
<td>T → T , S</td>
</tr>
<tr>
<td>(T),(a)</td>
<td>(T)</td>
<td>S → ( T )</td>
</tr>
<tr>
<td>S,(a)</td>
<td>—</td>
<td><strong>error</strong>: no hay acción</td>
</tr>
</tbody>
</table>
<p><strong>w3 no pertenece a L(G).</strong> Después de reducir (a,a) a S, queda &quot;S,(a)&quot;: hay una coma <strong>fuera</strong> de los paréntesis, y la única producción con coma es T → T, S, que solo aparece <strong>dentro</strong> de ( ). (a,a),(a) se puede derivar desde <strong>T</strong>, pero no desde S.</p>
</details>

---

## Ejercicio 2

> S ::= aAcBe, A ::= Ab | b, B ::= Bd | d. Análisis ascendente de w1 = abbbbcdde y w2 = abbce.

<details>
<summary>Solución - Ejercicio 2</summary>
<p>Producciones: (0) S' → S · (1) S → a A c B e · (2) A → A b · (3) A → b · (4) B → B d · (5) B → d.</p>
<p><strong>w1 = abbbbcdde</strong></p>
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
<td>a b b b b c d d e $</td>
<td>S2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;a</code></td>
<td>b b b b c d d e $</td>
<td>S4</td>
</tr>
<tr>
<td><code>024</code><br><code>&nbsp;ab</code></td>
<td>b b b c d d e $</td>
<td>R3: A → b; Ir_A[2, A] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aA</code></td>
<td>b b b c d d e $</td>
<td>S6</td>
</tr>
<tr>
<td><code>0236</code><br><code>&nbsp;aAb</code></td>
<td>b b c d d e $</td>
<td>R2: A → A b; Ir_A[2, A] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aA</code></td>
<td>b b c d d e $</td>
<td>S6</td>
</tr>
<tr>
<td><code>0236</code><br><code>&nbsp;aAb</code></td>
<td>b c d d e $</td>
<td>R2: A → A b; Ir_A[2, A] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aA</code></td>
<td>b c d d e $</td>
<td>S6</td>
</tr>
<tr>
<td><code>0236</code><br><code>&nbsp;aAb</code></td>
<td>c d d e $</td>
<td>R2: A → A b; Ir_A[2, A] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aA</code></td>
<td>c d d e $</td>
<td>S5</td>
</tr>
<tr>
<td><code>0235</code><br><code>&nbsp;aAc</code></td>
<td>d d e $</td>
<td>S8</td>
</tr>
<tr>
<td><code>02358</code><br><code>&nbsp;aAcd</code></td>
<td>d e $</td>
<td>R5: B → d; Ir_A[5, B] = 7</td>
</tr>
<tr>
<td><code>02357</code><br><code>&nbsp;aAcB</code></td>
<td>d e $</td>
<td>S10</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;3&nbsp;5&nbsp;7&nbsp;10</code><br><code>&nbsp;&nbsp;a&nbsp;A&nbsp;c&nbsp;B&nbsp;d</code></td>
<td>e $</td>
<td>R4: B → B d; Ir_A[5, B] = 7</td>
</tr>
<tr>
<td><code>02357</code><br><code>&nbsp;aAcB</code></td>
<td>e $</td>
<td>S9</td>
</tr>
<tr>
<td><code>023579</code><br><code>&nbsp;aAcBe</code></td>
<td>$</td>
<td>R1: S → a A c B e; Ir_A[0, S] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;S</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p><strong>w2 = abbce</strong></p>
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
<td>a b b c e $</td>
<td>S2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;a</code></td>
<td>b b c e $</td>
<td>S4</td>
</tr>
<tr>
<td><code>024</code><br><code>&nbsp;ab</code></td>
<td>b c e $</td>
<td>R3: A → b; Ir_A[2, A] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aA</code></td>
<td>b c e $</td>
<td>S6</td>
</tr>
<tr>
<td><code>0236</code><br><code>&nbsp;aAb</code></td>
<td>c e $</td>
<td>R2: A → A b; Ir_A[2, A] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aA</code></td>
<td>c e $</td>
<td>S5</td>
</tr>
<tr>
<td><code>0235</code><br><code>&nbsp;aAc</code></td>
<td>e $</td>
<td><strong>ERROR</strong></td>
</tr>
</tbody>
</table>
<p><strong>w2 se rechaza</strong>: después de c hace falta al menos una d (B → d). La tabla usada es la SLR de la gramática:</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>a</th>
<th>c</th>
<th>e</th>
<th>b</th>
<th>d</th>
<th>$</th>
<th>S</th>
<th>A</th>
<th>B</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td>S2</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>1</td>
<td></td>
<td></td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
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
<td></td>
<td></td>
<td>S4</td>
<td></td>
<td></td>
<td></td>
<td>3</td>
<td></td>
</tr>
<tr>
<td>3</td>
<td></td>
<td>S5</td>
<td></td>
<td>S6</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td>R3</td>
<td></td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>5</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S8</td>
<td></td>
<td></td>
<td></td>
<td>7</td>
</tr>
<tr>
<td>6</td>
<td></td>
<td>R2</td>
<td></td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>7</td>
<td></td>
<td></td>
<td>S9</td>
<td></td>
<td>S10</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>8</td>
<td></td>
<td></td>
<td>R5</td>
<td></td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>9</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>10</td>
<td></td>
<td></td>
<td>R4</td>
<td></td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
</details>

---

## Ejercicio 3

> S → B A end, A → Begin C, C → Codigo, B → Tipo, B → Id B, con la tabla dada. Analizar w = id tipo Begin Codigo end.

<details>
<summary>Solución - Ejercicio 3</summary>
<p>Producciones: (0) S' → S · (1) S → B A end · (2) A → Begin C · (3) C → Codigo · (4) B → Tipo · (5) B → Id B.</p>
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
<td>Id Tipo Begin Codigo end $</td>
<td>S4</td>
</tr>
<tr>
<td><code>0&nbsp;4</code><br><code>&nbsp;&nbsp;Id</code></td>
<td>Tipo Begin Codigo end $</td>
<td>S3</td>
</tr>
<tr>
<td><code>0&nbsp;4&nbsp;&nbsp;3</code><br><code>&nbsp;&nbsp;Id&nbsp;Tipo</code></td>
<td>Begin Codigo end $</td>
<td>R4: B → Tipo; Ir_A[4, B] = 7</td>
</tr>
<tr>
<td><code>0&nbsp;4&nbsp;&nbsp;7</code><br><code>&nbsp;&nbsp;Id&nbsp;B</code></td>
<td>Begin Codigo end $</td>
<td>R5: B → Id B; Ir_A[0, B] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;B</code></td>
<td>Begin Codigo end $</td>
<td>S6</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;6</code><br><code>&nbsp;&nbsp;B&nbsp;Begin</code></td>
<td>Codigo end $</td>
<td>S10</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10</code><br><code>&nbsp;&nbsp;B&nbsp;Begin&nbsp;Codigo</code></td>
<td>end $</td>
<td>R3: C → Codigo; Ir_A[6, C] = 9</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;9</code><br><code>&nbsp;&nbsp;B&nbsp;Begin&nbsp;C</code></td>
<td>end $</td>
<td>R2: A → Begin C; Ir_A[2, A] = 5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;BA</code></td>
<td>end $</td>
<td>S8</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;5&nbsp;8</code><br><code>&nbsp;&nbsp;B&nbsp;A&nbsp;end</code></td>
<td>$</td>
<td>R1: S → B A end; Ir_A[0, S] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;S</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p>La tabla de la consigna coincide <strong>exactamente</strong> con la tabla LR(0) generada en el Ej. 4. Observá que <strong>Id B</strong> se reduce después de reducir Tipo: B → Id B es recursiva por derecha, así que primero se apilan todos los Id.</p>
</details>

---

## Ejercicio 4

> Generar el AFD que reconoce los prefijos viables de la gramática anterior.

<details>
<summary>Solución - Ejercicio 4</summary>
<p>Gramática aumentada: (0) S' → S · (1) S → B A end · (2) A → Begin C · (3) C → Codigo · (4) B → Tipo · (5) B → Id B.</p>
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
<td>S' → . S · S → . B A end · B → . Tipo · B → . Id B</td>
<td>S → I1, B → I2, Tipo → I3, Id → I4</td>
</tr>
<tr>
<td>I1</td>
<td>S' → S .</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>S → B . A end · A → . Begin C</td>
<td>A → I5, Begin → I6</td>
</tr>
<tr>
<td>I3</td>
<td>B → Tipo .</td>
<td>—</td>
</tr>
<tr>
<td>I4</td>
<td>B → Id . B · B → . Tipo · B → . Id B</td>
<td>B → I7, Tipo → I3, Id → I4</td>
</tr>
<tr>
<td>I5</td>
<td>S → B A . end</td>
<td>end → I8</td>
</tr>
<tr>
<td>I6</td>
<td>A → Begin . C · C → . Codigo</td>
<td>C → I9, Codigo → I10</td>
</tr>
<tr>
<td>I7</td>
<td>B → Id B .</td>
<td>—</td>
</tr>
<tr>
<td>I8</td>
<td>S → B A end .</td>
<td>—</td>
</tr>
<tr>
<td>I9</td>
<td>A → Begin C .</td>
<td>—</td>
</tr>
<tr>
<td>I10</td>
<td>C → Codigo .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-05-l588.svg" alt="AFD de ítems"></p>
<p>La tabla que sale de este AFD (LR(0): reduce en toda la fila) es la del enunciado:</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>end</th>
<th>Begin</th>
<th>Codigo</th>
<th>Tipo</th>
<th>Id</th>
<th>$</th>
<th>S</th>
<th>A</th>
<th>C</th>
<th>B</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td></td>
<td></td>
<td></td>
<td>S3</td>
<td>S4</td>
<td></td>
<td>1</td>
<td></td>
<td></td>
<td>2</td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td></td>
<td>S6</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>5</td>
<td></td>
<td></td>
</tr>
<tr>
<td>3</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td></td>
<td></td>
<td>S3</td>
<td>S4</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>7</td>
</tr>
<tr>
<td>5</td>
<td>S8</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td></td>
<td></td>
<td>S10</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>9</td>
<td></td>
</tr>
<tr>
<td>7</td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>8</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>9</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>10</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>Es LR(0)</strong>: ningún estado mezcla un ítem completo con otro ítem.</p>
</details>

---

## Ejercicio 5

> AFD canónico (Clausura e Ir_A), tabla y trazas.
> a) A' → A, A → aB, B → bB | c; cadenas ac, abbcc, abbbc
> b) S' → S, S → CC, C → cC | d; cadenas dd, ccdcd, cdcc

<details>
<summary>Solución - Ejercicio 5</summary>
<h3>a)</h3>
<p>Producciones: (0) A' → A · (1) A → a B · (2) B → b B · (3) B → c.</p>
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
<td>A' → . A · A → . a B</td>
<td>A → I1, a → I2</td>
</tr>
<tr>
<td>I1</td>
<td>A' → A .</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>A → a . B · B → . b B · B → . c</td>
<td>B → I3, b → I4, c → I5</td>
</tr>
<tr>
<td>I3</td>
<td>A → a B .</td>
<td>—</td>
</tr>
<tr>
<td>I4</td>
<td>B → b . B · B → . b B · B → . c</td>
<td>B → I6, b → I4, c → I5</td>
</tr>
<tr>
<td>I5</td>
<td>B → c .</td>
<td>—</td>
</tr>
<tr>
<td>I6</td>
<td>B → b B .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-05-l832.svg" alt="AFD de ítems"></p>
<p>Tabla LR(0) (no hay conflictos, así que <strong>es LR(0)</strong>):</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>a</th>
<th>b</th>
<th>c</th>
<th>$</th>
<th>A</th>
<th>B</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td>S2</td>
<td></td>
<td></td>
<td></td>
<td>1</td>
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
</tr>
<tr>
<td>2</td>
<td></td>
<td>S4</td>
<td>S5</td>
<td></td>
<td></td>
<td>3</td>
</tr>
<tr>
<td>3</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td>S4</td>
<td>S5</td>
<td></td>
<td></td>
<td>6</td>
</tr>
<tr>
<td>5</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>ac</strong></p>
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
<td>a c $</td>
<td>S2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;a</code></td>
<td>c $</td>
<td>S5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;ac</code></td>
<td>$</td>
<td>R3: B → c; Ir_A[2, B] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aB</code></td>
<td>$</td>
<td>R1: A → a B; Ir_A[0, A] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;A</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p><strong>abbcc</strong></p>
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
<td>a b b c c $</td>
<td>S2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;a</code></td>
<td>b b c c $</td>
<td>S4</td>
</tr>
<tr>
<td><code>024</code><br><code>&nbsp;ab</code></td>
<td>b c c $</td>
<td>S4</td>
</tr>
<tr>
<td><code>0244</code><br><code>&nbsp;abb</code></td>
<td>c c $</td>
<td>S5</td>
</tr>
<tr>
<td><code>02445</code><br><code>&nbsp;abbc</code></td>
<td>c $</td>
<td>R3: B → c; Ir_A[4, B] = 6</td>
</tr>
<tr>
<td><code>02446</code><br><code>&nbsp;abbB</code></td>
<td>c $</td>
<td>R2: B → b B; Ir_A[4, B] = 6</td>
</tr>
<tr>
<td><code>0246</code><br><code>&nbsp;abB</code></td>
<td>c $</td>
<td>R2: B → b B; Ir_A[2, B] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aB</code></td>
<td>c $</td>
<td>R1: A → a B; Ir_A[0, A] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;A</code></td>
<td>c $</td>
<td><strong>ERROR</strong></td>
</tr>
</tbody>
</table>
<p><strong>abbbc</strong></p>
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
<td>a b b b c $</td>
<td>S2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;a</code></td>
<td>b b b c $</td>
<td>S4</td>
</tr>
<tr>
<td><code>024</code><br><code>&nbsp;ab</code></td>
<td>b b c $</td>
<td>S4</td>
</tr>
<tr>
<td><code>0244</code><br><code>&nbsp;abb</code></td>
<td>b c $</td>
<td>S4</td>
</tr>
<tr>
<td><code>02444</code><br><code>&nbsp;abbb</code></td>
<td>c $</td>
<td>S5</td>
</tr>
<tr>
<td><code>024445</code><br><code>&nbsp;abbbc</code></td>
<td>$</td>
<td>R3: B → c; Ir_A[4, B] = 6</td>
</tr>
<tr>
<td><code>024446</code><br><code>&nbsp;abbbB</code></td>
<td>$</td>
<td>R2: B → b B; Ir_A[4, B] = 6</td>
</tr>
<tr>
<td><code>02446</code><br><code>&nbsp;abbB</code></td>
<td>$</td>
<td>R2: B → b B; Ir_A[4, B] = 6</td>
</tr>
<tr>
<td><code>0246</code><br><code>&nbsp;abB</code></td>
<td>$</td>
<td>R2: B → b B; Ir_A[2, B] = 3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;aB</code></td>
<td>$</td>
<td>R1: A → a B; Ir_A[0, A] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;A</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<h3>b)</h3>
<p>Producciones: (0) S' → S · (1) S → C C · (2) C → c C · (3) C → d.</p>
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
<td>S' → . S · S → . C C · C → . c C · C → . d</td>
<td>S → I1, C → I2, c → I3, d → I4</td>
</tr>
<tr>
<td>I1</td>
<td>S' → S .</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>S → C . C · C → . c C · C → . d</td>
<td>C → I5, c → I3, d → I4</td>
</tr>
<tr>
<td>I3</td>
<td>C → c . C · C → . c C · C → . d</td>
<td>C → I6, c → I3, d → I4</td>
</tr>
<tr>
<td>I4</td>
<td>C → d .</td>
<td>—</td>
</tr>
<tr>
<td>I5</td>
<td>S → C C .</td>
<td>—</td>
</tr>
<tr>
<td>I6</td>
<td>C → c C .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-05-l1120.svg" alt="AFD de ítems"></p>
<p>Tabla LR(0) (no hay conflictos, así que <strong>es LR(0)</strong>):</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>c</th>
<th>d</th>
<th>$</th>
<th>S</th>
<th>C</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td>S3</td>
<td>S4</td>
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
<td>S3</td>
<td>S4</td>
<td></td>
<td></td>
<td>5</td>
</tr>
<tr>
<td>3</td>
<td>S3</td>
<td>S4</td>
<td></td>
<td></td>
<td>6</td>
</tr>
<tr>
<td>4</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
</tr>
<tr>
<td>5</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>dd</strong></p>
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
<td>d d $</td>
<td>S4</td>
</tr>
<tr>
<td><code>04</code><br><code>&nbsp;d</code></td>
<td>d $</td>
<td>R3: C → d; Ir_A[0, C] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;C</code></td>
<td>d $</td>
<td>S4</td>
</tr>
<tr>
<td><code>024</code><br><code>&nbsp;Cd</code></td>
<td>$</td>
<td>R3: C → d; Ir_A[2, C] = 5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;CC</code></td>
<td>$</td>
<td>R1: S → C C; Ir_A[0, S] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;S</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p><strong>ccdcd</strong></p>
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
<td>c c d c d $</td>
<td>S3</td>
</tr>
<tr>
<td><code>03</code><br><code>&nbsp;c</code></td>
<td>c d c d $</td>
<td>S3</td>
</tr>
<tr>
<td><code>033</code><br><code>&nbsp;cc</code></td>
<td>d c d $</td>
<td>S4</td>
</tr>
<tr>
<td><code>0334</code><br><code>&nbsp;ccd</code></td>
<td>c d $</td>
<td>R3: C → d; Ir_A[3, C] = 6</td>
</tr>
<tr>
<td><code>0336</code><br><code>&nbsp;ccC</code></td>
<td>c d $</td>
<td>R2: C → c C; Ir_A[3, C] = 6</td>
</tr>
<tr>
<td><code>036</code><br><code>&nbsp;cC</code></td>
<td>c d $</td>
<td>R2: C → c C; Ir_A[0, C] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;C</code></td>
<td>c d $</td>
<td>S3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;Cc</code></td>
<td>d $</td>
<td>S4</td>
</tr>
<tr>
<td><code>0234</code><br><code>&nbsp;Ccd</code></td>
<td>$</td>
<td>R3: C → d; Ir_A[3, C] = 6</td>
</tr>
<tr>
<td><code>0236</code><br><code>&nbsp;CcC</code></td>
<td>$</td>
<td>R2: C → c C; Ir_A[2, C] = 5</td>
</tr>
<tr>
<td><code>025</code><br><code>&nbsp;CC</code></td>
<td>$</td>
<td>R1: S → C C; Ir_A[0, S] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;S</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p><strong>cdcc</strong></p>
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
<td>c d c c $</td>
<td>S3</td>
</tr>
<tr>
<td><code>03</code><br><code>&nbsp;c</code></td>
<td>d c c $</td>
<td>S4</td>
</tr>
<tr>
<td><code>034</code><br><code>&nbsp;cd</code></td>
<td>c c $</td>
<td>R3: C → d; Ir_A[3, C] = 6</td>
</tr>
<tr>
<td><code>036</code><br><code>&nbsp;cC</code></td>
<td>c c $</td>
<td>R2: C → c C; Ir_A[0, C] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;C</code></td>
<td>c c $</td>
<td>S3</td>
</tr>
<tr>
<td><code>023</code><br><code>&nbsp;Cc</code></td>
<td>c $</td>
<td>S3</td>
</tr>
<tr>
<td><code>0233</code><br><code>&nbsp;Ccc</code></td>
<td>$</td>
<td><strong>ERROR</strong></td>
</tr>
</tbody>
</table>
<p><strong>Observación (5a, abbcc):</strong> la cadena se rechaza recién con <strong>0 A 1</strong> y una c en la entrada, después de tres reducciones. LR(0) reduce sin mirar el próximo token y detecta el error <strong>tarde</strong>. Con SLR (R solo en SIGUIENTE = {$}) el error aparece apenas se lee la segunda c en el estado 5.</p>
</details>

---

## Ejercicio 6

> ¿Son LR(0)? a) E ::= E + E | E \* E | (E) | id b) S ::= A | xB, A ::= aAb | B, B ::= x

<details>
<summary>Solución - Ejercicio 6</summary>
<p><strong>a) No es LR(0)</strong> (ni SLR, ni LR(1)).</p>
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
<td>E' → . E · E → . E + E · E → . E * E · E → . ( E ) · E → . id</td>
<td>E → I1, ( → I2, id → I3</td>
</tr>
<tr>
<td>I1</td>
<td>E' → E . · E → E . + E · E → E . * E</td>
<td>+ → I4, * → I5</td>
</tr>
<tr>
<td>I2</td>
<td>E → ( . E ) · E → . E + E · E → . E * E · E → . ( E ) · E → . id</td>
<td>E → I6, ( → I2, id → I3</td>
</tr>
<tr>
<td>I3</td>
<td>E → id .</td>
<td>—</td>
</tr>
<tr>
<td>I4</td>
<td>E → E + . E · E → . E + E · E → . E * E · E → . ( E ) · E → . id</td>
<td>E → I7, ( → I2, id → I3</td>
</tr>
<tr>
<td>I5</td>
<td>E → E * . E · E → . E + E · E → . E * E · E → . ( E ) · E → . id</td>
<td>E → I8, ( → I2, id → I3</td>
</tr>
<tr>
<td>I6</td>
<td>E → ( E . ) · E → E . + E · E → E . * E</td>
<td>) → I9, + → I4, * → I5</td>
</tr>
<tr>
<td>I7</td>
<td>E → E + E . · E → E . + E · E → E . * E</td>
<td>+ → I4, * → I5</td>
</tr>
<tr>
<td>I8</td>
<td>E → E * E . · E → E . + E · E → E . * E</td>
<td>+ → I4, * → I5</td>
</tr>
<tr>
<td>I9</td>
<td>E → ( E ) .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-05-l1410.svg" alt="AFD de ítems"></p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>+</th>
<th>*</th>
<th>(</th>
<th>)</th>
<th>id</th>
<th>$</th>
<th>E</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td></td>
<td></td>
<td>S2</td>
<td></td>
<td>S3</td>
<td></td>
<td>1</td>
</tr>
<tr>
<td>1</td>
<td>S4</td>
<td>S5</td>
<td></td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
</tr>
<tr>
<td>2</td>
<td></td>
<td></td>
<td>S2</td>
<td></td>
<td>S3</td>
<td></td>
<td>6</td>
</tr>
<tr>
<td>3</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td></td>
<td>S2</td>
<td></td>
<td>S3</td>
<td></td>
<td>7</td>
</tr>
<tr>
<td>5</td>
<td></td>
<td></td>
<td>S2</td>
<td></td>
<td>S3</td>
<td></td>
<td>8</td>
</tr>
<tr>
<td>6</td>
<td>S4</td>
<td>S5</td>
<td></td>
<td>S9</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>7</td>
<td><strong>R1/S4</strong></td>
<td><strong>R1/S5</strong></td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td></td>
</tr>
<tr>
<td>8</td>
<td><strong>R2/S4</strong></td>
<td><strong>R2/S5</strong></td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td></td>
</tr>
<tr>
<td>9</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td></td>
</tr>
</tbody>
</table>
<p>I7 = {E → E + E·, E → E·+E, E → E·*E} tiene un ítem completo y shifts: conflictos S/R en + y * (igual I8). La causa de fondo es que la gramática es <strong>ambigua</strong> (id + id * id tiene dos árboles), y ninguna gramática ambigua es LR(k).</p>
<p><strong>b) No es LR(0), pero sí SLR.</strong></p>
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
<td>S' → . S · S → . A · S → . x B · A → . a A b · A → . B · B → . x</td>
<td>S → I1, A → I2, x → I3, a → I4, B → I5</td>
</tr>
<tr>
<td>I1</td>
<td>S' → S .</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>S → A .</td>
<td>—</td>
</tr>
<tr>
<td>I3</td>
<td>S → x . B · B → x . · B → . x</td>
<td>B → I6, x → I7</td>
</tr>
<tr>
<td>I4</td>
<td>A → a . A b · A → . a A b · A → . B · B → . x</td>
<td>A → I8, a → I4, B → I5, x → I7</td>
</tr>
<tr>
<td>I5</td>
<td>A → B .</td>
<td>—</td>
</tr>
<tr>
<td>I6</td>
<td>S → x B .</td>
<td>—</td>
</tr>
<tr>
<td>I7</td>
<td>B → x .</td>
<td>—</td>
</tr>
<tr>
<td>I8</td>
<td>A → a A . b</td>
<td>b → I9</td>
</tr>
<tr>
<td>I9</td>
<td>A → a A b .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-05-l1589.svg" alt="AFD de ítems"></p>
<p>LR(0):</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>x</th>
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
<td>S4</td>
<td></td>
<td></td>
<td>1</td>
<td>2</td>
<td>5</td>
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
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>3</td>
<td><strong>R5/S7</strong></td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td>6</td>
</tr>
<tr>
<td>4</td>
<td>S7</td>
<td>S4</td>
<td></td>
<td></td>
<td></td>
<td>8</td>
<td>5</td>
</tr>
<tr>
<td>5</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>7</td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>8</td>
<td></td>
<td></td>
<td>S9</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>9</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p>I3 = {S → x·B, B → x·, B → ·x}: R5 en toda la fila choca con S7 en x. SLR, con SIGUIENTE(B) = {$, b}, pone R5 solo en $ y b:</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>x</th>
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
<td>S4</td>
<td></td>
<td></td>
<td>1</td>
<td>2</td>
<td>5</td>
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
<td></td>
<td></td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>3</td>
<td>S7</td>
<td></td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td>6</td>
</tr>
<tr>
<td>4</td>
<td>S7</td>
<td>S4</td>
<td></td>
<td></td>
<td></td>
<td>8</td>
<td>5</td>
</tr>
<tr>
<td>5</td>
<td></td>
<td></td>
<td>R4</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td></td>
<td></td>
<td></td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>7</td>
<td></td>
<td></td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>8</td>
<td></td>
<td></td>
<td>S9</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>9</td>
<td></td>
<td></td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
</details>

---

## Ejercicio 7

> B ::= Begin D ; S end, D ::= D ; d | d, S ::= S ; s | s. a) Colección de ítems LR(1) b) Análisis de w = Begin d ; d ; s ; s end

<details>
<summary>Solución - Ejercicio 7</summary>
<p>Producciones: (0) B' → B · (1) B → Begin D ; S end · (2) D → D ; d · (3) D → d · (4) S → S ; s · (5) S → s.</p>
<p><strong>a)</strong> Colección LR(1):</p>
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
<td>[B' → . B, $] · [B → . Begin D ; S end, $]</td>
<td>B → I1, Begin → I2</td>
</tr>
<tr>
<td>I1</td>
<td>[B' → B ., $]</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>[B → Begin . D ; S end, $] · [D → . D ; d, ;] · [D → . d, ;]</td>
<td>D → I3, d → I4</td>
</tr>
<tr>
<td>I3</td>
<td>[B → Begin D . ; S end, $] · [D → D . ; d, ;]</td>
<td>; → I5</td>
</tr>
<tr>
<td>I4</td>
<td>[D → d ., ;]</td>
<td>—</td>
</tr>
<tr>
<td>I5</td>
<td>[B → Begin D ; . S end, $] · [D → D ; . d, ;] · [S → . S ; s, ;/end] · [S → . s, ;/end]</td>
<td>S → I6, d → I7, s → I8</td>
</tr>
<tr>
<td>I6</td>
<td>[B → Begin D ; S . end, $] · [S → S . ; s, ;/end]</td>
<td>end → I9, ; → I10</td>
</tr>
<tr>
<td>I7</td>
<td>[D → D ; d ., ;]</td>
<td>—</td>
</tr>
<tr>
<td>I8</td>
<td>[S → s ., ;/end]</td>
<td>—</td>
</tr>
<tr>
<td>I9</td>
<td>[B → Begin D ; S end ., $]</td>
<td>—</td>
</tr>
<tr>
<td>I10</td>
<td>[S → S ; . s, ;/end]</td>
<td>s → I11</td>
</tr>
<tr>
<td>I11</td>
<td>[S → S ; s ., ;/end]</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-05-l1896.svg" alt="AFD de ítems"></p>
<p>Cómo salen los lookaheads de I2: [B → Begin·D ; S end, $] tiene el punto antes de D, seguido de &quot;; S end&quot;. Entonces las producciones de D se agregan con PRIMERO(; S end $) = {;}. Después, [D → ·D ; d, ;] vuelve a agregar las de D con PRIMERO(; d ;) = {;}.
En I5, las de S se agregan con PRIMERO(end) = {end} (desde B → Begin D ;·S end) y con PRIMERO(; s) = {;} (desde S → ·S ; s), así que el lookahead es <strong>; / end</strong>.</p>
<p>Tabla LR(1):</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>Begin</th>
<th>;</th>
<th>end</th>
<th>d</th>
<th>s</th>
<th>$</th>
<th>B</th>
<th>D</th>
<th>S</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td>S2</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>1</td>
<td></td>
<td></td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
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
<td></td>
<td></td>
<td>S4</td>
<td></td>
<td></td>
<td></td>
<td>3</td>
<td></td>
</tr>
<tr>
<td>3</td>
<td></td>
<td>S5</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td>R3</td>
<td></td>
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
<td></td>
<td></td>
<td>S7</td>
<td>S8</td>
<td></td>
<td></td>
<td></td>
<td>6</td>
</tr>
<tr>
<td>6</td>
<td></td>
<td>S10</td>
<td>S9</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>7</td>
<td></td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>8</td>
<td></td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>9</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>10</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S11</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>11</td>
<td></td>
<td>R4</td>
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
<p><strong>b)</strong></p>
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
<td>Begin d ; d ; s ; s end $</td>
<td>S2</td>
</tr>
<tr>
<td><code>0&nbsp;2</code><br><code>&nbsp;&nbsp;Begin</code></td>
<td>d ; d ; s ; s end $</td>
<td>S4</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4</code><br><code>&nbsp;&nbsp;Begin&nbsp;d</code></td>
<td>; d ; s ; s end $</td>
<td>R3: D → d; Ir_A[2, D] = 3</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3</code><br><code>&nbsp;&nbsp;Begin&nbsp;D</code></td>
<td>; d ; s ; s end $</td>
<td>S5</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;</code></td>
<td>d ; s ; s end $</td>
<td>S7</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5&nbsp;7</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;&nbsp;d</code></td>
<td>; s ; s end $</td>
<td>R2: D → D ; d; Ir_A[2, D] = 3</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3</code><br><code>&nbsp;&nbsp;Begin&nbsp;D</code></td>
<td>; s ; s end $</td>
<td>S5</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;</code></td>
<td>s ; s end $</td>
<td>S8</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5&nbsp;8</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;&nbsp;s</code></td>
<td>; s end $</td>
<td>R5: S → s; Ir_A[5, S] = 6</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5&nbsp;6</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;&nbsp;S</code></td>
<td>; s end $</td>
<td>S10</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5&nbsp;6&nbsp;10</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;&nbsp;S&nbsp;;</code></td>
<td>s end $</td>
<td>S11</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5&nbsp;6&nbsp;10&nbsp;11</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;&nbsp;S&nbsp;;&nbsp;&nbsp;s</code></td>
<td>end $</td>
<td>R4: S → S ; s; Ir_A[5, S] = 6</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5&nbsp;6</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;&nbsp;S</code></td>
<td>end $</td>
<td>S9</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;5&nbsp;6&nbsp;9</code><br><code>&nbsp;&nbsp;Begin&nbsp;D&nbsp;;&nbsp;S&nbsp;end</code></td>
<td>$</td>
<td>R1: B → Begin D ; S end; Ir_A[0, B] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;B</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p>No hay conflictos. De hecho, esta gramática ya es LR(0): después de &quot;D ;&quot;, el próximo token (d o s) decide si se sigue la lista de D o empieza la de S.</p>
</details>

---

## Ejercicio 8

> E ::= E v C | C, C ::= C ^ L | L, L ::= ¬L | true | false | (E). a) Estados y transiciones del AFD de prefijos viables b) Tabla SLR

<details>
<summary>Solución - Ejercicio 8</summary>
<p>Producciones: (0) E' → E · (1) E → E v C · (2) E → C · (3) C → C ^ L · (4) C → L · (5) L → ¬ L · (6) L → true · (7) L → false · (8) L → ( E ).</p>
<p>SIGUIENTE(E) = {$, v, )} · SIGUIENTE(C) = {$, v, ), ^} · SIGUIENTE(L) = {$, v, ), ^}</p>
<p><strong>a)</strong></p>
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
<td>E' → . E · E → . E v C · E → . C · C → . C ^ L · C → . L · L → . ¬ L · L → . true · L → . false · L → . ( E )</td>
<td>E → I1, C → I2, L → I3, ¬ → I4, true → I5, false → I6, ( → I7</td>
</tr>
<tr>
<td>I1</td>
<td>E' → E . · E → E . v C</td>
<td>v → I8</td>
</tr>
<tr>
<td>I2</td>
<td>E → C . · C → C . ^ L</td>
<td>^ → I9</td>
</tr>
<tr>
<td>I3</td>
<td>C → L .</td>
<td>—</td>
</tr>
<tr>
<td>I4</td>
<td>L → ¬ . L · L → . ¬ L · L → . true · L → . false · L → . ( E )</td>
<td>L → I10, ¬ → I4, true → I5, false → I6, ( → I7</td>
</tr>
<tr>
<td>I5</td>
<td>L → true .</td>
<td>—</td>
</tr>
<tr>
<td>I6</td>
<td>L → false .</td>
<td>—</td>
</tr>
<tr>
<td>I7</td>
<td>L → ( . E ) · E → . E v C · E → . C · C → . C ^ L · C → . L · L → . ¬ L · L → . true · L → . false · L → . ( E )</td>
<td>E → I11, C → I2, L → I3, ¬ → I4, true → I5, false → I6, ( → I7</td>
</tr>
<tr>
<td>I8</td>
<td>E → E v . C · C → . C ^ L · C → . L · L → . ¬ L · L → . true · L → . false · L → . ( E )</td>
<td>C → I12, L → I3, ¬ → I4, true → I5, false → I6, ( → I7</td>
</tr>
<tr>
<td>I9</td>
<td>C → C ^ . L · L → . ¬ L · L → . true · L → . false · L → . ( E )</td>
<td>L → I13, ¬ → I4, true → I5, false → I6, ( → I7</td>
</tr>
<tr>
<td>I10</td>
<td>L → ¬ L .</td>
<td>—</td>
</tr>
<tr>
<td>I11</td>
<td>L → ( E . ) · E → E . v C</td>
<td>) → I14, v → I8</td>
</tr>
<tr>
<td>I12</td>
<td>E → E v C . · C → C . ^ L</td>
<td>^ → I9</td>
</tr>
<tr>
<td>I13</td>
<td>C → C ^ L .</td>
<td>—</td>
</tr>
<tr>
<td>I14</td>
<td>L → ( E ) .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-05-l2233.svg" alt="AFD de ítems"></p>
<p><strong>b)</strong> Tabla SLR (sin conflictos, <strong>es SLR</strong>). No es LR(0): I2 = {E → C·, C → C·^L} y I12 tienen S/R en ^.</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>v</th>
<th>^</th>
<th>¬</th>
<th>true</th>
<th>false</th>
<th>(</th>
<th>)</th>
<th>$</th>
<th>E</th>
<th>C</th>
<th>L</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td></td>
<td></td>
<td>S4</td>
<td>S5</td>
<td>S6</td>
<td>S7</td>
<td></td>
<td></td>
<td>1</td>
<td>2</td>
<td>3</td>
</tr>
<tr>
<td>1</td>
<td>S8</td>
<td></td>
<td></td>
<td></td>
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
<td>R2</td>
<td>S9</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>3</td>
<td>R4</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R4</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td></td>
<td>S4</td>
<td>S5</td>
<td>S6</td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>10</td>
</tr>
<tr>
<td>5</td>
<td>R6</td>
<td>R6</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R6</td>
<td>R6</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td>R7</td>
<td>R7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R7</td>
<td>R7</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>7</td>
<td></td>
<td></td>
<td>S4</td>
<td>S5</td>
<td>S6</td>
<td>S7</td>
<td></td>
<td></td>
<td>11</td>
<td>2</td>
<td>3</td>
</tr>
<tr>
<td>8</td>
<td></td>
<td></td>
<td>S4</td>
<td>S5</td>
<td>S6</td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td>12</td>
<td>3</td>
</tr>
<tr>
<td>9</td>
<td></td>
<td></td>
<td>S4</td>
<td>S5</td>
<td>S6</td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>13</td>
</tr>
<tr>
<td>10</td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>11</td>
<td>S8</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S14</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>12</td>
<td>R1</td>
<td>S9</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R1</td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>13</td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>14</td>
<td>R8</td>
<td>R8</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R8</td>
<td>R8</td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p>Traza de ejemplo, ¬true v false ^ (true):</p>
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
<td>¬ true v false ^ ( true ) $</td>
<td>S4</td>
</tr>
<tr>
<td><code>04</code><br><code>&nbsp;¬</code></td>
<td>true v false ^ ( true ) $</td>
<td>S5</td>
</tr>
<tr>
<td><code>0&nbsp;4&nbsp;5</code><br><code>&nbsp;&nbsp;¬&nbsp;true</code></td>
<td>v false ^ ( true ) $</td>
<td>R6: L → true; Ir_A[4, L] = 10</td>
</tr>
<tr>
<td><code>0&nbsp;4&nbsp;10</code><br><code>&nbsp;&nbsp;¬&nbsp;L</code></td>
<td>v false ^ ( true ) $</td>
<td>R5: L → ¬ L; Ir_A[0, L] = 3</td>
</tr>
<tr>
<td><code>03</code><br><code>&nbsp;L</code></td>
<td>v false ^ ( true ) $</td>
<td>R4: C → L; Ir_A[0, C] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;C</code></td>
<td>v false ^ ( true ) $</td>
<td>R2: E → C; Ir_A[0, E] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;E</code></td>
<td>v false ^ ( true ) $</td>
<td>S8</td>
</tr>
<tr>
<td><code>018</code><br><code>&nbsp;Ev</code></td>
<td>false ^ ( true ) $</td>
<td>S6</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;6</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;false</code></td>
<td>^ ( true ) $</td>
<td>R7: L → false; Ir_A[8, L] = 3</td>
</tr>
<tr>
<td><code>0183</code><br><code>&nbsp;EvL</code></td>
<td>^ ( true ) $</td>
<td>R4: C → L; Ir_A[8, C] = 12</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C</code></td>
<td>^ ( true ) $</td>
<td>S9</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12&nbsp;9</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C&nbsp;&nbsp;^</code></td>
<td>( true ) $</td>
<td>S7</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12&nbsp;9&nbsp;7</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C&nbsp;&nbsp;^&nbsp;(</code></td>
<td>true ) $</td>
<td>S5</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12&nbsp;9&nbsp;7&nbsp;5</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C&nbsp;&nbsp;^&nbsp;(&nbsp;true</code></td>
<td>) $</td>
<td>R6: L → true; Ir_A[7, L] = 3</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12&nbsp;9&nbsp;7&nbsp;3</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C&nbsp;&nbsp;^&nbsp;(&nbsp;L</code></td>
<td>) $</td>
<td>R4: C → L; Ir_A[7, C] = 2</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12&nbsp;9&nbsp;7&nbsp;2</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C&nbsp;&nbsp;^&nbsp;(&nbsp;C</code></td>
<td>) $</td>
<td>R2: E → C; Ir_A[7, E] = 11</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12&nbsp;9&nbsp;7&nbsp;11</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C&nbsp;&nbsp;^&nbsp;(&nbsp;E</code></td>
<td>) $</td>
<td>S14</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12&nbsp;9&nbsp;7&nbsp;11&nbsp;14</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C&nbsp;&nbsp;^&nbsp;(&nbsp;E&nbsp;&nbsp;)</code></td>
<td>$</td>
<td>R8: L → ( E ); Ir_A[9, L] = 13</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12&nbsp;9&nbsp;13</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C&nbsp;&nbsp;^&nbsp;L</code></td>
<td>$</td>
<td>R3: C → C ^ L; Ir_A[8, C] = 12</td>
</tr>
<tr>
<td><code>0&nbsp;1&nbsp;8&nbsp;12</code><br><code>&nbsp;&nbsp;E&nbsp;v&nbsp;C</code></td>
<td>$</td>
<td>R1: E → E v C; Ir_A[0, E] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;E</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p>La gramática respeta la precedencia ¬ &gt; ^ &gt; v: false ^ (true) se reduce a C <strong>antes</strong> de combinarse con la v.</p>
</details>

---

## Ejercicio 9

> Asig ::= id = Expr ; · Expr ::= Base | Expr ∪ Base | Expr ∩ Base · Base ::= { Elem } | ( Expr ) · Elem ::= num | Elem , num
> a) Estados y transiciones del AFD de prefijos viables b) Tabla SLR

<details>
<summary>Solución - Ejercicio 9</summary>
<p>Producciones: (0) Asig' → Asig · (1) Asig → id = Expr ; · (2) Expr → Base · (3) Expr → Expr ∪ Base · (4) Expr → Expr ∩ Base · (5) Base → { Elem } · (6) Base → ( Expr ) · (7) Elem → num · (8) Elem → Elem , num.</p>
<p>SIGUIENTE(Asig) = {$} · SIGUIENTE(Expr) = {;, ∪, ∩, )} · SIGUIENTE(Base) = {;, ∪, ∩, )} · SIGUIENTE(Elem) = {}, ,}</p>
<p><strong>a)</strong></p>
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
<td>Asig' → . Asig · Asig → . id = Expr ;</td>
<td>Asig → I1, id → I2</td>
</tr>
<tr>
<td>I1</td>
<td>Asig' → Asig .</td>
<td>—</td>
</tr>
<tr>
<td>I2</td>
<td>Asig → id . = Expr ;</td>
<td>= → I3</td>
</tr>
<tr>
<td>I3</td>
<td>Asig → id = . Expr ; · Expr → . Base · Expr → . Expr ∪ Base · Expr → . Expr ∩ Base · Base → . { Elem } · Base → . ( Expr )</td>
<td>Expr → I4, Base → I5, { → I6, ( → I7</td>
</tr>
<tr>
<td>I4</td>
<td>Asig → id = Expr . ; · Expr → Expr . ∪ Base · Expr → Expr . ∩ Base</td>
<td>; → I8, ∪ → I9, ∩ → I10</td>
</tr>
<tr>
<td>I5</td>
<td>Expr → Base .</td>
<td>—</td>
</tr>
<tr>
<td>I6</td>
<td>Base → { . Elem } · Elem → . num · Elem → . Elem , num</td>
<td>Elem → I11, num → I12</td>
</tr>
<tr>
<td>I7</td>
<td>Base → ( . Expr ) · Expr → . Base · Expr → . Expr ∪ Base · Expr → . Expr ∩ Base · Base → . { Elem } · Base → . ( Expr )</td>
<td>Expr → I13, Base → I5, { → I6, ( → I7</td>
</tr>
<tr>
<td>I8</td>
<td>Asig → id = Expr ; .</td>
<td>—</td>
</tr>
<tr>
<td>I9</td>
<td>Expr → Expr ∪ . Base · Base → . { Elem } · Base → . ( Expr )</td>
<td>Base → I14, { → I6, ( → I7</td>
</tr>
<tr>
<td>I10</td>
<td>Expr → Expr ∩ . Base · Base → . { Elem } · Base → . ( Expr )</td>
<td>Base → I15, { → I6, ( → I7</td>
</tr>
<tr>
<td>I11</td>
<td>Base → { Elem . } · Elem → Elem . , num</td>
<td>} → I16, , → I17</td>
</tr>
<tr>
<td>I12</td>
<td>Elem → num .</td>
<td>—</td>
</tr>
<tr>
<td>I13</td>
<td>Base → ( Expr . ) · Expr → Expr . ∪ Base · Expr → Expr . ∩ Base</td>
<td>) → I18, ∪ → I9, ∩ → I10</td>
</tr>
<tr>
<td>I14</td>
<td>Expr → Expr ∪ Base .</td>
<td>—</td>
</tr>
<tr>
<td>I15</td>
<td>Expr → Expr ∩ Base .</td>
<td>—</td>
</tr>
<tr>
<td>I16</td>
<td>Base → { Elem } .</td>
<td>—</td>
</tr>
<tr>
<td>I17</td>
<td>Elem → Elem , . num</td>
<td>num → I19</td>
</tr>
<tr>
<td>I18</td>
<td>Base → ( Expr ) .</td>
<td>—</td>
</tr>
<tr>
<td>I19</td>
<td>Elem → Elem , num .</td>
<td>—</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-05-l2682.svg" alt="AFD de ítems"></p>
<p><strong>b)</strong> Tabla SLR (sin conflictos):</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>id</th>
<th>=</th>
<th>;</th>
<th>∪</th>
<th>∩</th>
<th>{</th>
<th>}</th>
<th>(</th>
<th>)</th>
<th>num</th>
<th>,</th>
<th>$</th>
<th>Asig</th>
<th>Expr</th>
<th>Base</th>
<th>Elem</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td>S2</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>1</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Acc</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td></td>
<td>S3</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>3</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S6</td>
<td></td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>4</td>
<td>5</td>
<td></td>
</tr>
<tr>
<td>4</td>
<td></td>
<td></td>
<td>S8</td>
<td>S9</td>
<td>S10</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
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
<td></td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
<td>R2</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>6</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S12</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>11</td>
</tr>
<tr>
<td>7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S6</td>
<td></td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>13</td>
<td>5</td>
<td></td>
</tr>
<tr>
<td>8</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R1</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>9</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S6</td>
<td></td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>14</td>
<td></td>
</tr>
<tr>
<td>10</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S6</td>
<td></td>
<td>S7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>15</td>
<td></td>
</tr>
<tr>
<td>11</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S16</td>
<td></td>
<td></td>
<td></td>
<td>S17</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>12</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R7</td>
<td></td>
<td></td>
<td></td>
<td>R7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>13</td>
<td></td>
<td></td>
<td></td>
<td>S9</td>
<td>S10</td>
<td></td>
<td></td>
<td></td>
<td>S18</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>14</td>
<td></td>
<td></td>
<td>R3</td>
<td>R3</td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
<td>R3</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>15</td>
<td></td>
<td></td>
<td>R4</td>
<td>R4</td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
<td>R4</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>16</td>
<td></td>
<td></td>
<td>R5</td>
<td>R5</td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
<td>R5</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>17</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>S19</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>18</td>
<td></td>
<td></td>
<td>R6</td>
<td>R6</td>
<td>R6</td>
<td></td>
<td></td>
<td></td>
<td>R6</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>19</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>R8</td>
<td></td>
<td></td>
<td></td>
<td>R8</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p>La cadena del ejemplo, A = {1,2} ∪ ({3,4,5} ∩ {3,5}); (con id, num como tokens), es <strong>aceptada</strong>: se verificó con la tabla.</p>
</details>

---

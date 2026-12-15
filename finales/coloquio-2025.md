# Coloquio 2025

> **Fuente:** `docs/Examenes/Final/LF_Finales/Coloquio 2025.pdf`, reconstruido de memoria por un estudiante, con las respuestas que la cátedra esperaba. Hay dos opciones que no se recuerdan.
> **Temas:** U2 AF finitos · U1 tipos · U5 heredados · U1 definiciones · U4 SLR y prefijos viables.
> Notación: [metalenguaje-y-formalismos.md](../metalenguaje-y-formalismos.md).

## Consignas

1. Señalar Verdadero o Falso. Justificar y/o ejemplificar adecuadamente (2 puntos cada uno).
   a) Si un AF no contiene bucles, el LR resultante será finito.
   b) Las CFG pueden o no generar CFL.
   c) Un atributo heredado puede ser analizado en cualquier nodo VN del árbol de derivación.
2. Señalar la afirmación **falsa** y justificar por qué lo es (2 puntos):
   a) [no se recuerda]
   b) Un lenguaje formal es [definición de lenguaje formal]
   c) Dos lenguajes son equivalentes si fueron generados con la misma gramática.
3. Señalar la afirmación **verdadera** y justificar por qué lo es (2 puntos):
   a) Si una gramática es SLR, será LR1 también.
   b) [no se recuerda]
   c) En el análisis LR de una cadena válida que será aceptada, en la pila en todo momento hay un prefijo viable de algún lado derecho de alguna regla gramatical del lenguaje.

---

## Resolución

### 1.a

<details>
<summary>Resolución - 1.a</summary>
<p><strong>Falso.</strong> Un <strong>bucle</strong> es una transición de un estado a sí mismo (δ(q, a) = q). Un <strong>ciclo</strong> es un camino q → … → q de longitud ≥ 1: un bucle es el caso de longitud 1. Sin bucles puede haber ciclos de longitud ≥ 2, y un ciclo en un camino de q0 a F permite repetir indefinidamente.</p>
<p>Contraejemplo: M = &lt; {q0, q1}, {a, b}, δ, q0, {q0} &gt;, con δ(q0, a) = q1 y δ(q1, b) = q0. No tiene bucles, y L(M) = L((ab)*) = { (ab)ⁿ / n ≥ 0 } es infinito.</p>
<p align="center"><img src="img/fin-ciclo.svg" alt="ciclo sin bucles"></p>
<p>Lo correcto: L(M) es infinito ⇔ hay un ciclo en algún camino de q0 a un estado de F. (Equivalente: ∃ω ∈ L(M) con |Q| ≤ |ω| &lt; 2|Q|.)</p>
</details>

### 1.b

<details>
<summary>Resolución - 1.b</summary>
<p><strong>Verdadero</strong> (lo que esperaba la cátedra), entendiendo CFL como "libre de contexto <strong>no regular</strong>". Una CFG genera un lenguaje de tipo 2, que puede ser estrictamente tipo 2 o también tipo 3, porque ℒ3 ⊂ ℒ2.</p>
<ul>
<li>CFG que genera un regular: G = &lt; {a, b}, {S, A, B}, S, { S ::= AB, A ::= aA | a, B ::= bB | b } &gt;, L(G) = L(a⁺b⁺), que es regular porque se describe con una ER.</li>
<li>CFG que genera un CF no regular: S ::= aSb | ab, L = { aⁿbⁿ / n ≥ 1 }.</li>
</ul>
<p>⚠️ <strong>Matiz para escribir en el examen:</strong> en sentido estricto, todo lenguaje generado por una CFG <strong>es</strong> CFL, porque ℒ3 ⊂ ℒ2 y a⁺b⁺ también es CFL. La afirmación es verdadera si "CFL" se lee como "el lenguaje se clasifica como tipo 2 (el más restrictivo)". Conviene aclarar la lectura antes de responder.</p>
</details>

### 1.c

<details>
<summary>Resolución - 1.c</summary>
<p><strong>Falso</strong> (lo que esperaba la cátedra): en la <strong>raíz</strong> no. Un heredado de Xi se define en la producción X0 ::= X1…Xn a partir del padre X0 y de los hermanos. La raíz S no tiene padre ni hermanos, así que no tiene heredados. Lo que hace la raíz es <strong>inicializar los heredados de sus hijos</strong> (p ::= c con ∅ &gt;&gt; 𝒜c).</p>
<p>En cualquier otro nodo VN del árbol sí puede haber heredados.</p>
<p>(La resolución de `docs/` aclara que "en realidad sí se podría" asignar un valor inicial a la raíz por convención, pero que se consideraba mal responder verdadero.)</p>
</details>

### 2.

<details>
<summary>Resolución - 2</summary>
<p><strong>La falsa es c).</strong></p>
<ol>
<li><strong>No existe el concepto de "lenguajes equivalentes".</strong> Un lenguaje es un conjunto (L ⊆ A*): dos lenguajes son <strong>iguales</strong> (L1 = L2 ⇔ L1 ⊆ L2 ∧ L2 ⊆ L1) o no lo son. La equivalencia se define entre <strong>descripciones</strong> de lenguajes: G1 ≡ G2 ⇔ L(G1) = L(G2), y lo mismo para AF y ER.</li>
<li><strong>Una gramática genera un único lenguaje:</strong> L(G) = { ω ∈ VT* / S ⇒* ω } está unívocamente determinado por G. "Dos lenguajes generados con la misma gramática" son el mismo lenguaje.</li>
<li>Y al revés: lenguajes iguales pueden venir de gramáticas distintas. G1 = &lt; {a}, {S}, S, {S ::= aS | λ} &gt; y G2 = &lt; {a}, {S}, S, {S ::= Sa | λ} &gt; son distintas y L(G1) = L(G2) = L(a*).</li>
</ol>
<p>b) es verdadera si dice, en esencia: dado un alfabeto A, un lenguaje formal sobre A es cualquier subconjunto L ⊆ A*.</p>
</details>

### 3.

<details>
<summary>Resolución - 3</summary>
<p><strong>La verdadera es c)</strong> (respuesta esperada).</p>
<p>Un <strong>prefijo viable</strong> es un γ ∈ V* que es prefijo de una forma sentencial derecha y no se extiende más allá del pivote: ∃ S' ⇒*rm αAω ⇒rm αβω, con γ prefijo de αβ.</p>
<p>Durante el análisis LR de una cadena válida, la pila (los símbolos de gramática que representan los estados) siempre contiene un prefijo viable. Por eso el analizador puede usar un AFD (el canónico, que reconoce exactamente los prefijos viables) para decidir cuándo el tope es un pivote y hay que reducir. Si el contenido de la pila deja de ser un prefijo viable, la cadena no es válida: es el momento en que se detecta el error.</p>
<p>⚠️ <strong>Sobre a):</strong> "si una gramática es SLR, será LR(1) también" también es verdadera. SLR ⊂ LALR ⊂ LR(1): si la tabla SLR no tiene conflictos, la LR(1) tampoco, porque los símbolos de anticipación de cada ítem LR(1) de reducción A ::= β· son un subconjunto de SIGUIENTE(A). En el examen, marcar c) (la esperada) y agregar una línea sobre a). Si una de las dos estaba pensada como falsa, el argumento escrito muestra que lo sabés.</p>
</details>

## Autoevaluación

| Consigna | Tema | ¿Bien? | Repasar |
|---|---|---|---|
| 1.a | Bucle vs ciclo | | [U2.3](../U2-regulares/01-resumen/03-afd.md) |
| 1.b | CFG y lenguajes regulares | | [U1.2](../U1-introduccion/01-resumen/02-gramaticas-y-chomsky.md) |
| 1.c | Heredados en la raíz | | [U5.1](../U5-analisis-semantico/01-resumen/01-gramaticas-de-atributos.md) |
| 2 | "Lenguajes equivalentes" | | [U1.2](../U1-introduccion/01-resumen/02-gramaticas-y-chomsky.md) |
| 3 | Prefijos viables, SLR ⊂ LR(1) | | [U4.3](../U4-analisis-sintactico/01-resumen/03-slr-y-lr1.md) |

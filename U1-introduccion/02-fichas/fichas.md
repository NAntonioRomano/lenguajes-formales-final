# Fichas — U1 Introducción

> Tapá la respuesta e intentá responder de memoria. Marcá las que fallaste y repetilas al día siguiente.

## Palabras y lenguajes

**1.** ¿Qué condiciones debe cumplir un conjunto para ser alfabeto?

<details>
<summary>Respuesta</summary>
<p>Ser <strong>finito y no vacío</strong>. ℕ no es alfabeto (es infinito) y ∅ tampoco (es vacío).</p>
</details>

**2.** ¿λ pertenece al alfabeto? ¿Y a A\*?

<details>
<summary>Respuesta</summary>
<p>λ <strong>no</strong> pertenece a ningún alfabeto (por convención). Sí pertenece a A* para cualquier alfabeto A.</p>
</details>

**3.** Diferencia entre ∅ y {λ}

<details>
<summary>Respuesta</summary>
<p>∅ no tiene palabras (|∅| = 0), es neutro de ∪ y absorbente de ·. {λ} tiene una palabra (|{λ}| = 1) y es neutro de ·. Ambos cumplen X* = {λ}.</p>
</details>

**4.** Propiedades de la concatenación de palabras

<details>
<summary>Respuesta</summary>
<p>Cerrada, asociativa, neutro λ, <strong>no conmutativa</strong>, |xy| = |x| + |y|.</p>
</details>

**5.** ¿Qué es Lⁱ? ¿Es {xⁱ / x ∈ L}?

<details>
<summary>Respuesta</summary>
<p>Concatenar i palabras de L elegidas <strong>independientemente</strong>. No es {xⁱ}: con L = {a,b}, ab ∈ L².</p>
</details>

**6.** Relación entre L\* y L⁺

<details>
<summary>Respuesta</summary>
<p>L* = L⁺ ∪ {λ}; L⁺ = L·L* = L*·L. L⁺ = L* si y solo si λ ∈ L.</p>
</details>

**7.** ¿Cuánto vale ∅\*?

<details>
<summary>Respuesta</summary>
<p>{λ}, porque la potencia 0 siempre aporta λ.</p>
</details>

**8.** ¿Existe L finito no vacío con L = L² = L³?

<details>
<summary>Respuesta</summary>
<p>Sí, y es único: L = {λ}.</p>
</details>

## Gramáticas y Chomsky

**1.** Componentes de una gramática formal

<details>
<summary>Respuesta</summary>
<p>G = &lt;VT, VN, S, P&gt;: terminales, no terminales, símbolo inicial S ∈ VN y producciones. VT ∩ VN = ∅.</p>
</details>

**2.** Definición de L(G)

<details>
<summary>Respuesta</summary>
<p>L(G) = {ω ∈ VT* / S →* ω}: solo cadenas de <strong>terminales</strong> derivables desde S.</p>
</details>

**3.** ¿Cuándo dos gramáticas son equivalentes? ¿Existen lenguajes equivalentes?

<details>
<summary>Respuesta</summary>
<p>G ≡ G' ⇔ L(G) = L(G'). No existen lenguajes equivalentes: los lenguajes son iguales o distintos.</p>
</details>

**4.** Forma de las producciones en los 4 tipos de Chomsky

<details>
<summary>Respuesta</summary>
<p>T0: xAy ::= v · T1: xAy ::= xvy, v ≠ λ (no compresoras) · T2: A ::= v · T3: A ::= aB | a (o A ::= Ba | a), más S ::= λ.</p>
</details>

**5.** Máquina asociada a cada tipo

<details>
<summary>Respuesta</summary>
<p>T3: AF · T2: AP · T1: autómata linealmente acotado · T0: máquina de Turing.</p>
</details>

**6.** ¿Una CFG genera siempre un CFL no regular?

<details>
<summary>Respuesta</summary>
<p>No: puede generar un lenguaje regular. Ej.: S ::= AB, A ::= aA | a, B ::= bB | b genera a⁺b⁺.</p>
</details>

**7.** ¿Cuándo una gramática es ambigua?

<details>
<summary>Respuesta</summary>
<p>Cuando existe una sentencia con <strong>dos árboles de derivación distintos</strong> (o dos derivaciones más a la izquierda distintas).</p>
</details>

**8.** Lenguaje inherentemente ambiguo

<details>
<summary>Respuesta</summary>
<p>Aquel para el cual <strong>toda</strong> gramática que lo genera es ambigua. Ej.: {aⁱbʲcᵏ / i = j ∨ j = k}.</p>
</details>

**9.** 📘 Teorema 2.1 de Jurado

<details>
<summary>Respuesta</summary>
<p>Un lenguaje es infinito si y solo si existe una gramática <strong>recursiva</strong> (A →⁺ xAy) que lo genera.</p>
</details>

**10.** 📘 Gramática limpia y bien formada

<details>
<summary>Respuesta</summary>
<p>Limpia: sin reglas A ::= A, sin símbolos inaccesibles ni no generativos. Bien formada: además sin reglas A ::= B ni A ::= λ (salvo S ::= λ).</p>
</details>

**11.** ¿Se puede mezclar A ::= aB con C ::= Ba en una gramática regular?

<details>
<summary>Respuesta</summary>
<p>No. Una GR es toda lineal por derecha o toda lineal por izquierda.</p>
</details>

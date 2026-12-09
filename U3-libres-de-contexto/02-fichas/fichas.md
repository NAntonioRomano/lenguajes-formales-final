# Fichas — U3 Lenguajes independientes del contexto

> Tapá la respuesta e intentá responder de memoria. Marcá las que fallaste y repetilas al día siguiente.

## Gramáticas independientes del contexto

**1.** Forma de las producciones de una CFG

<details>
<summary>Respuesta</summary>
<p>A ::= α, con A ∈ VN y α ∈ (VN ∪ VT)*. Un único VN a la izquierda: se reemplaza <strong>sin importar el contexto</strong>.</p>
</details>

**2.** ¿Una CFG siempre genera un lenguaje CF no regular?

<details>
<summary>Respuesta</summary>
<p><strong>No.</strong> S ::= AB, A ::= aA | a, B ::= bB | b es CF y genera a⁺b⁺ (regular). Se clasifica el <strong>lenguaje</strong> por el tipo más restrictivo.</p>
</details>

**3.** Diferencia entre derivación lm y rm

<details>
<summary>Respuesta</summary>
<p>lm: en cada paso se reemplaza el VN <strong>más a la izquierda</strong>. rm: el <strong>más a la derecha</strong>. Un árbol corresponde a una única lm y a una única rm.</p>
</details>

**4.** ¿Cuándo una gramática es ambigua?

<details>
<summary>Respuesta</summary>
<p>Cuando alguna palabra tiene <strong>dos árboles</strong> de derivación distintos (o dos derivaciones lm distintas).</p>
</details>

**5.** ¿Hay un algoritmo para decidir o eliminar la ambigüedad?

<details>
<summary>Respuesta</summary>
<p><strong>No</strong>, es indecidible. Se resuelve caso por caso (por ejemplo, niveles de precedencia E/T/F). Si todas las gramáticas de un lenguaje son ambiguas, el lenguaje es <strong>inherentemente ambiguo</strong>.</p>
</details>

**6.** Gramática de (L1 ∪ L2)\* dadas G1 y G2

<details>
<summary>Respuesta</summary>
<p>VN1 ∩ VN2 = ∅ y S nuevo: P1 ∪ P2 ∪ {S ::= S1S | S2S | λ}.</p>
</details>

**7.** ¿Por qué hace falta que VN1 ∩ VN2 = ∅?

<details>
<summary>Respuesta</summary>
<p>Si comparten un VN, las producciones de G1 y G2 se mezclan y se generan palabras que no están en el resultado.</p>
</details>

**8.** 📘 Eliminar la recursión por izquierda de A ::= Aα | β

<details>
<summary>Respuesta</summary>
<p>A ::= βA', A' ::= αA' | λ.</p>
</details>

## Autómatas de pila

**9.** Definición de AP (cátedra)

<details>
<summary>Respuesta</summary>

<AE, AP, z0, Q, q0, F, δ>, con δ: Q × (AE ∪ λ) × (AP ∪ λ) → Q × AP\*.

</details>

**10.** ¿Qué hace δ(q, a, z) = (q', ω)?

<details>
<summary>Respuesta</summary>
<p>En q, leyendo a con z en el tope: pasa a q', <strong>saca z</strong> y <strong>apila ω</strong>, quedando el primer símbolo de ω en el tope.</p>
</details>

**11.** ¿Qué es una DI?

<details>
<summary>Respuesta</summary>
<p>(q, α, β): estado, entrada que falta leer y contenido de la pila (tope a la izquierda).</p>
</details>

**12.** Modos de aceptación

<details>
<summary>Respuesta</summary>
<p><strong>T</strong>: consume la entrada y termina en q ∈ F. <strong>N</strong>: consume la entrada y la pila queda en z0 (Jurado: realmente vacía). Son equivalentes.</p>
</details>

**13.** ¿Cuándo un AP es determinista?

<details>
<summary>Respuesta</summary>
<p>Si para cada (q, a, z) hay a lo sumo un movimiento y, si existe δ(q, λ, z), no existe δ(q, a, z) para ningún a.</p>
</details>

**14.** ¿APD y APND tienen la misma potencia?

<details>
<summary>Respuesta</summary>
<p><strong>No</strong> (a diferencia de los AF). wwᴿ es CF y solo tiene AP no deterministas. w@wᴿ sí tiene APD.</p>
</details>

**15.** Construcción CFG → AP (cátedra)

<details>
<summary>Respuesta</summary>
<p>q0 –λ,λ/S→ q1; en q1, λ,X/W por cada X ::= W y a,a/λ por cada terminal; q1 –λ,z0/λ→ q2 (final).</p>
</details>

**16.** ¿Qué tiene de distintivo un AP que reconoce un tipo 3?

<details>
<summary>Respuesta</summary>
<p><strong>No necesita usar la pila</strong>: las transiciones son a, z0/z0, la memoria está en los estados, y puede ser determinista.</p>
</details>

**17.** Truco de la marca de fondo

<details>
<summary>Respuesta</summary>
<p>El primer símbolo apilado es especial (X). Al desapilarlo se sabe que el contador volvió a 0 sin λ-movimientos: ayuda a lograr determinismo.</p>
</details>

## Propiedades de los CFL

**18.** ¿Bajo qué operaciones son cerrados los CFL?

<details>
<summary>Respuesta</summary>
<p>Unión, concatenación, clausura, sustitución y homomorfismo. <strong>No</strong> bajo intersección ni complemento.</p>
</details>

**19.** Contraejemplo de intersección

<details>
<summary>Respuesta</summary>
<p>aⁿbⁿcᵐ ∩ aᵐbⁿcⁿ = aⁿbⁿcⁿ, que no es CF.</p>
</details>

**20.** ¿Por qué no son cerrados bajo complemento?

<details>
<summary>Respuesta</summary>
<p>Si lo fueran, L1 ∩ L2 = ¬(¬L1 ∪ ¬L2) sería CF (la unión es cerrada). Absurdo.</p>
</details>

**21.** CFL ∩ regular

<details>
<summary>Respuesta</summary>
<p>Es <strong>CFL</strong> (AP × AFD en paralelo). Sirve para probar que algo no es CF.</p>
</details>

**22.** Lema del bombeo para CFL

<details>
<summary>Respuesta</summary>
<p>Si L es CF, ∃ n: ∀ z ∈ L con |z| ≥ n, z = uvwxy con |vx| ≥ 1, |vwx| ≤ n y uvⁱwxⁱy ∈ L para todo i ≥ 0.</p>
</details>

**23.** ¿aⁿbᵐcⁿdᵐ es CF? ¿Y aⁿbᵐcᵐdⁿ?

<details>
<summary>Respuesta</summary>
<p>El primero <strong>no</strong> (dependencias cruzadas). El segundo <strong>sí</strong> (anidadas: S ::= aSd | B, B ::= bBc | λ).</p>
</details>

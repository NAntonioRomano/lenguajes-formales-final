# Fichas — U6 Máquinas de Turing y lenguajes tipo 0/1

> Tapá la respuesta e intentá responder de memoria. Marcá las que fallaste y repetilas al día siguiente.

## Máquina de Turing

**1.** Definición formal de MT (cátedra)

<details>
<summary>Respuesta</summary>
<p>MT = &lt;Q, A, Γ, q0, F, δ&gt;, con A ⊂ Γ, □ ∈ Γ − A y δ : Q × Γ → Q × Γ × {R, L, H}.</p>
</details>

**2.** ¿Qué hace un movimiento de la MT?

<details>
<summary>Respuesta</summary>
<p>Según (estado, símbolo leído): cambia de estado, <strong>escribe</strong> un símbolo y mueve la cabeza <strong>L</strong>, <strong>R</strong> o <strong>H</strong> (no se mueve y termina el análisis).</p>
</details>

**3.** Descripción instantánea

<details>
<summary>Respuesta</summary>
<p>(α, q, β): α a la izquierda de la cabeza, q el estado, β desde la celda bajo la cabeza (su primer símbolo es el que se lee).</p>
</details>

**4.** Lenguaje aceptado por una MT

<details>
<summary>Respuesta</summary>
<p>L(MT) = {α ∈ A* / (λ, q0, α) ⊢* (γ, q', μ), q' ∈ F}: se acepta si se llega a un estado final.</p>
</details>

**5.** Tres comportamientos posibles ante una entrada

<details>
<summary>Respuesta</summary>
<p>Para en F (acepta), se traba en un estado no final (rechaza) o <strong>no para nunca</strong> (loop).</p>
</details>

**6.** Convenciones de la Práctica 6

<details>
<summary>Respuesta</summary>
<p>La cabeza arranca en el extremo izquierdo y la sarta <strong>no se destruye</strong> (hay que restaurar las marcas), salvo que se diga otra cosa.</p>
</details>

**7.** ¿Cómo se convierte un AFD en MT?

<details>
<summary>Respuesta</summary>
<p>δ(q, a) = (δ_AF(q, a), a, R) y, para q ∈ F, δ(q, □) = (qf, □, H).</p>
</details>

**8.** Técnicas de construcción

<details>
<summary>Respuesta</summary>
<p>Marcar símbolos, ir y volver al □, memoria en el estado (símbolo que se lleva, acarreo, resto), verificar el formato primero, escribir el separador + el resultado al final, restaurar, encadenar subrutinas.</p>
</details>

**9.** Error típico con H

<details>
<summary>Respuesta</summary>
<p>H <strong>termina</strong> la máquina: no sirve como &quot;quedarse quieto y seguir&quot;.</p>
</details>

**10.** 📘 Variantes de la MT

<details>
<summary>Respuesta</summary>
<p>Alfabeto binario, cinta semi-infinita, una operación por paso, memoria en el control, pistas múltiples, multicinta, no determinista: <strong>todas equivalentes</strong> al modelo básico.</p>
</details>

**11.** 📘 MT universal

<details>
<summary>Respuesta</summary>
<p>Recibe la codificación de otra MT + su entrada y la <strong>simula</strong>; se arma con una MT que localiza la transición y otra que copia (programa almacenado).</p>
</details>

**12.** 📘 Tesis de Church-Turing

<details>
<summary>Respuesta</summary>
<p>Todo procedimiento algorítmico puede ejecutarse en una MT. <strong>No se demuestra</strong> (algoritmo no tiene definición formal); se acepta porque todas las variantes y modelos alternativos son equivalentes.</p>
</details>

## Jerarquía y computabilidad

**13.** Gramática tipo 0

<details>
<summary>Respuesta</summary>
<p>u ::= v con al menos un VN en u; puede ser <strong>compresora</strong> (v más corta, incluso λ). Genera los lenguajes <strong>RE</strong>, que reconoce la <strong>MT</strong>.</p>
</details>

**14.** Gramática tipo 1

<details>
<summary>Respuesta</summary>
<p>xAy ::= xvy con v ≠ λ (+ S ::= λ si λ ∈ L); <strong>no compresora</strong>. Reconocida por el <strong>ALA</strong> (MT con la cinta acotada por &lt; y &gt;).</p>
</details>

**15.** RE vs recursivo

<details>
<summary>Respuesta</summary>
<p>RE: hay una MT que para y acepta si w ∈ L (si w ∉ L puede no parar). Recursivo: hay una MT que <strong>para siempre</strong>. Rec ⊂ RE, estricto.</p>
</details>

**16.** 📘 Teorema 8.1 (complemento)

<details>
<summary>Respuesta</summary>
<p>L recursivo ⟺ L y L̄ son RE. L recursivo ⟺ L̄ recursivo. Los dos son cerrados bajo ∪.</p>
</details>

**17.** Problema de la parada

<details>
<summary>Respuesta</summary>
<p>No existe una MT que decida, para cualquier MT y dato, si va a parar: es <strong>indecidible</strong>. Su lenguaje es RE pero no recursivo.</p>
</details>

**18.** ¿Por qué tipo 1 ⇒ recursivo?

<details>
<summary>Respuesta</summary>
<p>Sin producciones compresoras, derivar w solo usa formas de longitud ≤ |w|, que son finitas, y se pueden probar todas.</p>
</details>

**19.** Jerarquía completa con inclusiones

<details>
<summary>Respuesta</summary>
<p>L3 ⊂ L2 ⊂ L1 ⊂ Recursivos ⊂ L0 (RE) ⊂ todos, todas estrictas. Ejemplos: a*, aⁿbⁿ, aⁿbⁿcⁿ, parada; y hay lenguajes no RE (los lenguajes son no numerables y las MT sí).</p>
</details>

**20.** ¿El no determinismo agrega potencia?

<details>
<summary>Respuesta</summary>
<p>En AF <strong>no</strong>, en AP <strong>sí</strong> (APD ⊂ AP), en MT <strong>no</strong>.</p>
</details>

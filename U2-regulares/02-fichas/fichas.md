# Fichas — U2 Lenguajes regulares

> Tapá la respuesta e intentá responder de memoria. Marcá las que fallaste y repetilas al día siguiente.

## Expresiones regulares

**1.** ¿Cuáles son las ER primitivas y las operaciones que permiten construir ER?

<details>
<summary>Respuesta</summary>
<p>Primitivas: ∅, λ y cada a ∈ A. Operaciones: unión (α|β), concatenación (αβ) y clausura (α*). α⁺ = αα* y [α] = (α|λ) son abreviaturas.</p>
</details>

**2.** ¿Qué notación de unión usa la cátedra y cuál Jurado?

<details>
<summary>Respuesta</summary>
<p>La cátedra usa <strong>|</strong>, Jurado usa <strong>+</strong>. Ojo: en Jurado α⁺ con superíndice sigue siendo clausura positiva.</p>
</details>

**3.** ¿Cuánto valen ∅\* y λ\*? ¿Y α∅?

<details>
<summary>Respuesta</summary>
<p>∅* = λ* = λ (= {λ}). α∅ = ∅ (∅ es absorbente de la concatenación). α|∅ = α.</p>
</details>

**4.** Dos identidades útiles para simplificar

<details>
<summary>Respuesta</summary>
<p>(α*)* = α*, α*α* = α*, (α*β*)* = (α|β)* y (α*β)*α* = (α|β)*.</p>
</details>

**5.** ¿Cómo se prueba que dos ER NO son equivalentes?

<details>
<summary>Respuesta</summary>
<p>Con <strong>una palabra</strong> que esté en una y no en la otra. Para probar que SÍ lo son: identidades, o AFD mínimos iguales.</p>
</details>

## Gramáticas regulares

**6.** Forma de las producciones de una GR lineal por derecha (cátedra)

<details>
<summary>Respuesta</summary>
<p>A ::= aB, A ::= a, y A ::= λ. Jurado solo admite S ::= λ, con S sin aparecer a la derecha.</p>
</details>

**7.** ¿Se pueden mezclar producciones lineales por derecha e izquierda?

<details>
<summary>Respuesta</summary>
<p><strong>No.</strong> Una gramática con A ::= aB y C ::= Bb no es regular (puede generar no regulares, como aⁿbⁿ).</p>
</details>

**8.** ¿Cómo se pasa de GR (por derecha) a AF?

<details>
<summary>Respuesta</summary>
<p>Un estado por VN, inicial = S. A ::= aB da A –a→ B. A ::= a da A –a→ Z (Z final nuevo). A ::= λ hace final a A.</p>
</details>

**9.** ¿Cómo se pasa de AF a GR?

<details>
<summary>Respuesta</summary>
<p>Por cada transición p –a→ q, p ::= aq. Por cada estado final p, p ::= λ (o, sin λ, agregar p ::= a por cada p –a→ q con q final).</p>
</details>

## Autómatas finitos

**10.** Definición formal de AFD (notación cátedra)

<details>
<summary>Respuesta</summary>
<p>M = &lt;Q, A, δ, q0, F&gt;, con δ: Q × A → Q. Q y A finitos, q0 ∈ Q, F ⊆ Q.</p>
</details>

**11.** ¿Qué es un AFD completamente especificado?

<details>
<summary>Respuesta</summary>
<p>δ está definida para todo par (q, a). Se completa agregando un <strong>sumidero</strong> (estado trampa no final que se cicla con todo).</p>
</details>

**12.** Diferencia entre AFD, AFND y AFND-λ

<details>
<summary>Respuesta</summary>
<p>AFND: δ: Q × A → P(Q) (varios destinos o ninguno). AFND-λ: además transiciones sin consumir. Los tres reconocen exactamente los lenguajes regulares.</p>
</details>

**13.** ¿Qué es Clau(q)?

<details>
<summary>Respuesta</summary>
<p>El conjunto de estados alcanzables desde q <strong>solo con λ</strong>, incluido q.</p>
</details>

**14.** Construcción de subconjuntos con λ: estado inicial y transición

<details>
<summary>Respuesta</summary>
<p>Inicial = Clau(q0). δ'(S, a) = Clau(⋃ δ(q, a) para q ∈ S). Es final si contiene algún final del AFND.</p>
</details>

## Minimización y equivalencia

**15.** ¿Qué significa que p y q sean indistinguibles?

<details>
<summary>Respuesta</summary>
<p>∀ w ∈ A*: δ*(p, w) ∈ F ⟺ δ*(q, w) ∈ F.</p>
</details>

**16.** Algoritmo de minimización (cátedra)

<details>
<summary>Respuesta</summary>
<ol>
<li>Eliminar inaccesibles. 2) Completar. 3) Π₀ = {Q − F, F}. 4) Partir los bloques cuyos estados van, con algún símbolo, a bloques distintos. 5) Repetir hasta que no cambie (Πₖ₊₁ = Πₖ). Cada bloque es un estado.</li>
</ol>
</details>

**17.** ¿El AFD mínimo es único?

<details>
<summary>Respuesta</summary>
<p><strong>Sí</strong>, salvo el renombre de los estados (Myhill-Nerode).</p>
</details>

**18.** ¿Cómo se decide si dos AF son equivalentes? (Jurado)

<details>
<summary>Respuesta</summary>
<p>Unirlos en un solo autómata, minimizar, y ver si los iniciales quedan en el mismo bloque. Alternativa: comparar los AFD mínimos.</p>
</details>

## Conversiones y propiedades

**19.** Lema de Arden

<details>
<summary>Respuesta</summary>
<p>X = αX | β tiene solución X = α*β (única si λ ∉ α).</p>
</details>

**20.** ¿Bajo qué operaciones son cerrados los regulares?

<details>
<summary>Respuesta</summary>
<p>Unión, concatenación, clausura, complemento, intersección, diferencia, inverso y homomorfismo.</p>
</details>

**21.** ¿Cómo se construye el AF del complemento?

<details>
<summary>Respuesta</summary>
<p>Sobre un <strong>AFD completo</strong>, F' = Q − F. Con un AFND o un AFD incompleto, no funciona.</p>
</details>

**22.** Autómata producto para L1 ∩ L2

<details>
<summary>Respuesta</summary>
<p>Estados (p, q), δ((p,q), a) = (δ1(p,a), δ2(q,a)), inicial (q01, q02), F = F1 × F2.</p>
</details>

**23.** Enunciado del lema del bombeo

<details>
<summary>Respuesta</summary>
<p>Si L es regular, ∃ n: ∀ z ∈ L con |z| ≥ n, z = uvw con |v| ≥ 1, |uv| ≤ n, y ∀ i ≥ 0, uvⁱw ∈ L. Sirve <strong>solo para probar que L no es regular</strong>.</p>
</details>

**24.** ¿Todo lenguaje finito es regular? ¿Todo subconjunto de un regular?

<details>
<summary>Respuesta</summary>
<p>Finito ⇒ regular: <strong>sí</strong>. Subconjunto de regular: <strong>no</strong> (aⁿbⁿ ⊆ a*b*).</p>
</details>

# U2.1 — Expresiones regulares

> **Unidad:** U2 Lenguajes regulares · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** Apunte `ER GR.pdf` (p. 1) · Jurado §3.1–3.2, 3.4–3.5 (pp. 33–38) · *Adicional:* Alfonseca et al. §3.2 (p. 67)

## Introducción

Una **expresión regular (ER)** es una notación algebraica para describir lenguajes regulares de forma declarativa: dice *cómo son* las palabras del lenguaje, no cómo reconocerlas. Por eso se usa en patrones de búsqueda, comandos como `grep` y generadores de analizadores léxicos (lex/flex). Formalmente, **un lenguaje es regular si existe una ER que lo describe**, y esta es una de las cuatro caracterizaciones equivalentes de los lenguajes regulares (ER, AFD, AFND, GR) que se ven en U2.6.

## Definición recursiva

Sea A un alfabeto. Las ER sobre A y los lenguajes que describen se definen así (apunte `ER GR.pdf`; Jurado §3.1, p. 34):

| ER | Lenguaje que describe |
|---|---|
| ∅ | ∅ (ninguna palabra) |
| λ | {λ} |
| a (a ∈ A) | {a} |
| α \| β | L(α) ∪ L(β) |
| αβ | L(α)·L(β) |
| α\* | L(α)\* |

**Solo son ER las que se obtienen aplicando estas reglas.** Los paréntesis cambian la prioridad, que de mayor a menor es **\*, concatenación, |**. Así, ab\*|c se lee (a(b\*))|c.

**Notación extendida** (abreviaturas, no agregan poder):

| Notación | Significado |
|---|---|
| α⁺ | αα\* (una o más veces) |
| [α] | α \| λ (opcional) |
| αⁿ | αα…α, n veces |

> ⚠️ **Diferencia cátedra/Jurado:** la cátedra escribe la unión con **|** y Jurado con **+**. En Jurado, a + b es unión y a⁺ es clausura positiva. En el examen usá **|**.

**Ejemplos** (Jurado p. 34):
- 0\*10\* son las cadenas binarias con **exactamente un** 1.
- a(a|b|c)\* son las que empiezan con a.
- (a|b|c)\* es el lenguaje universal sobre {a, b, c}.
- Identificadores tipo C: (letra | _)(letra | dígito | _)\* (Jurado p. 37).

> ✏️ **Probalo.** Describí en castellano: a) (a|b)\*c b) aa⁺bb\* c) (aa⁺)|(bb\*) *(Jurado 3.1)*

<details>
<summary>Respuesta</summary>
<p>a) Cualquier combinación de a's y b's terminada en <strong>una</strong> c (c aparece solo al final).
b) Dos o más a's seguidas de una o más b's: aⁿbᵐ con n ≥ 2, m ≥ 1.
c) <strong>O bien</strong> dos o más a's, <strong>o bien</strong> una o más b's (no las dos cosas a la vez).</p>
</details>

## Álgebra de las expresiones regulares

Dos ER son **equivalentes** (α = β) si describen el mismo lenguaje. Estas identidades permiten simplificar y comprobar equivalencias sin construir autómatas (Jurado §3.2, pp. 34–35):

| Unión | Concatenación | Clausura |
|---|---|---|
| (α\|β)\|γ = α\|(β\|γ) | (αβ)γ = α(βγ) | λ\* = λ |
| α\|β = β\|α | α(β\|γ) = αβ\|αγ y (β\|γ)α = βα\|γα | ∅\* = λ |
| α\|∅ = α | αλ = λα = α | α\*α\* = α\* |
| α\|α = α | α∅ = ∅α = ∅ | α\*α = αα\* (= α⁺) |
| | **no conmutativa** | (α\*)\* = α\* |
| | | α\* = λ \| αα\* |

Además, 📘 dos reglas de Jurado muy útiles para simplificar. Si f es cualquier ER armada con α, β, γ, …:

```
(8)  f(α, β, γ, …) | (α|β|γ|…)*  =  (α|β|γ|…)*
(9)  ( f(α*, β*, γ*, …) )*        =  (α|β|γ|…)*      (si f permite generar cada símbolo por separado)
```

La (9) dice que si dentro de una clausura aparecen las clausuras de todos los "ingredientes" y se puede obtener cada uno solo, el resultado es todo (α|β|…)\*. Es la que resuelve el clásico ((a\*b\*)\*(b\*a\*)\*)\* = (a|b)\*.

**Ejemplo (P2 Ej. 3).** Simplificar ((a\*b\*)\*(b\*a\*)\*)\*.
1. a\*b\* contiene a y b (tomando una de las dos clausuras vacía), así que (a\*b\*)\* ⊇ (a|b)\*, y como todo está sobre {a,b}, (a\*b\*)\* = (a|b)\*.
2. Igual, (b\*a\*)\* = (a|b)\*.
3. (a|b)\*(a|b)\* = (a|b)\* por α\*α\* = α\*.
4. ((a|b)\*)\* = (a|b)\*. **Resultado: (a|b)\***.

> ✏️ **Probalo.** Simplificá: a) (a|λ)\* b) a(a\*a|a\*)|a\* *(Jurado 3.4)*

<details>
<summary>Respuesta</summary>
<p>a) (a|λ)* = a*: λ no aporta nada dentro de la clausura.
b) a*a | a* = a* (porque a*a = a⁺ ⊆ a*), así que a(a*) = a⁺, y a⁺ | a* = <strong>a*</strong>.</p>
</details>

## Equivalencia de expresiones regulares

Para decidir si α = β hay tres caminos:

1. **Álgebra:** transformar una en la otra con las identidades.
2. **Contraejemplo:** si no son equivalentes, alcanza con **una palabra** que esté en una y no en la otra. Es lo más rápido para responder "no".
3. **Autómatas:** construir el AFD mínimo de cada una (U2.6 + U2.5) y comparar. El AFD mínimo es único salvo el nombre de los estados (U2.5).

**Ejemplo (P2 Ej. 4a).** ¿b(ab|b)\*a = aa\*b(aa\*b)\*? **No.** ba está en la primera (con (ab|b)\* = λ) y no en la segunda, que siempre empieza con a. Basta con ese contraejemplo.

## Errores frecuentes

- Leer ab\* como (ab)\* → la \* se aplica **solo al símbolo anterior**: ab\* = a seguida de b's.
- Escribir (a|b)\* para "a's y después b's" → eso es **cualquier mezcla**. "Primero a's y después b's" es a\*b\*.
- Olvidar que α\* incluye λ: (ab)\* contiene λ, (ab)⁺ no.
- Confundir ∅ con λ: ∅\* = λ, α∅ = ∅ y α|∅ = α, pero αλ = α.
- Responder "no son equivalentes" sin dar la palabra que las distingue.

## Puntos clave

- Un lenguaje es regular ⇔ existe una ER que lo describe.
- Prioridad: \* > concatenación > |. Notación extendida: α⁺, [α], αⁿ.
- Las identidades clave son α\*α\* = α\*, (α\*)\* = α\*, α\* = λ|αα\* y la regla (9) de Jurado.
- Para negar una equivalencia, alcanza con un contraejemplo.

---

## Ejercitación

### E1

Sobre A = {a, b, c}, escribí ER para: a) hay un número par de a's en w b) |w| = 3i, i ≥ 0 c) la cadena abc aparece en w *(P2 Ej. 2)*

<details>
<summary>Respuesta - E1</summary>
<p>a) <strong>(b|c)*(a(b|c)*a(b|c)*)*</strong>: entre a's puede haber cualquier cosa sin a, y las a's se agrupan de a pares. Incluye λ y las cadenas sin a (0 es par).
b) <strong>((a|b|c)(a|b|c)(a|b|c))*</strong> = ((a|b|c)³)*.
c) <strong>(a|b|c)*abc(a|b|c)*</strong>.</p>
<p>Chequeo de a): bcaab tiene 2 a's: (bc)(a·λ·a·b) ✓. aba tiene 2 a's: λ·(a·b·a·λ) ✓. abaa (3 a's) no se puede generar ✓.</p>
</details>

### E2

Para cada ER escribí una palabra que pertenezca y otra que no: a) (1\*|0\*)(1\*|0\*)(1\*|0\*) b) (1|0)\*10(1|0)\* c) 1\*(0|10\*)1\* d) 10\*|01\* *(Jurado 3.3)*

<details>
<summary>Respuesta - E2</summary>
<p>a) ∈: 1100 (1*·0*·λ). ∉: 0101 (hacen falta 4 bloques alternados y hay solo 3 factores).
b) ∈: 010 (contiene 10). ∉: 0011 (no contiene &quot;10&quot;).
c) ∈: 101 (1·0·1). ∉: 00. La alternativa 1*0 1* da un solo 0, y 1*10*1* exige un 1 antes de los 0. Ojo: 100 sí pertenece (λ·10*·λ).
d) ∈: 100. ∉: λ (las dos alternativas tienen al menos un símbolo).</p>
</details>

### E3

Simplificá: a) (a|b|ab|ba)\* b) (a|b)\*ba(a|b)\* | a\*b\* *(Jurado 3.4)*

<details>
<summary>Respuesta - E3</summary>
<p>a) ab y ba son concatenaciones de a y b, así que no agregan nada dentro de la clausura: <strong>(a|b)*</strong>.
b) La primera parte son las cadenas que <strong>contienen</strong> ba. a*b* son exactamente las que <strong>no contienen</strong> ba (en a*b* nunca hay una b seguida de una a). Unidas dan todo: <strong>(a|b)*</strong>.</p>
</details>

### E4

¿Son equivalentes ((a|b)\*bb(a|b))\* y ((a\*b)ba\*)\*? Justificá.

<details>
<summary>Respuesta - E4</summary>
<p><strong>No.</strong> bb ∈ ((a*b)ba*)* (a* = λ, b, b, a* = λ). Pero cada bloque de ((a|b)*bb(a|b)) mide al menos 3 (bb + un símbolo final), así que una palabra no vacía de la primera mide 3 o más. Entonces bb ∉ primera. Contraejemplo: <strong>bb</strong>.</p>
</details>

### E5

Sobre {a, b}, ER para: cadenas de longitud impar en las que los símbolos se alternan (abababa, bab, a…). *(Jurado 3.2.2)*

<details>
<summary>Respuesta - E5</summary>
<p>Longitud impar alternada: empieza y termina con el mismo símbolo. <strong>a(ba)* | b(ab)*</strong>.
Chequeo: abababa = a(ba)³ ✓; bab = b(ab) ✓; ab (par) no se puede generar ✓.</p>
</details>

### E6

V o F, justificando: "Si α y β son ER con α\* = β\*, entonces α = β".

<details>
<summary>Respuesta - E6</summary>
<p><strong>Falso.</strong> α = a y β = a|aa: α* = a* = (a|aa)* = β*, pero L(α) = {a} ≠ {a, aa} = L(β).</p>
</details>

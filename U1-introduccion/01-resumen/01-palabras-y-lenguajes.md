# U1.1 — Palabras, lenguajes y operaciones

> **Unidad:** U1 Introducción a los lenguajes formales · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** Apunte `Generalidades.pdf` (pp. 1–5) · Recorte `Introd Libro Jurado.pdf` · Jurado §2.1–2.3 (pp. 15–19) · *Adicional:* Alfonseca et al. §1.5–1.7 (pp. 5–11)

## Introducción

Toda la materia se apoya en un puñado de definiciones: qué es un símbolo, una palabra y un lenguaje, y qué operaciones se pueden hacer con ellos. Parecen triviales, pero buena parte de las preguntas de teoría del final son trampas sobre estas definiciones: confundir ∅ con {λ}, suponer que la concatenación conmuta, o creer que L⁺ nunca contiene λ. Este archivo fija las definiciones con la precisión que pide la cátedra y deja las propiedades listas para justificar V/F.

## Contexto histórico

La teoría de lenguajes formales nace en la confluencia de la lógica, la teoría de máquinas y la lingüística (Generalidades, p. 1):

| Año | Hito | Por qué importa |
|---|---|---|
| 1900 | **Hilbert** plantea el *problema de la decisión*: ¿existe un método general para decidir si una fórmula lógica es verdadera? | Motiva la pregunta "¿qué se puede computar?" |
| 1931 | **Gödel**: toda teoría matemática suficientemente rica contiene proposiciones *indecidibles* | Hay límites para lo demostrable |
| 1937 | **Turing** introduce la **máquina de Turing**, primera formalización de *algoritmo* | Origen oficial de la Informática Teórica |
| 1938 | **Shannon** aplica la lógica a circuitos de conmutación | Da origen a la teoría de **autómatas finitos** y máquinas secuenciales |
| 1956–59 | **Chomsky** define las gramáticas como sistemas de reglas de reescritura y las clasifica en 4 tipos | Base de la lingüística matemática y de la sintaxis de los lenguajes de programación (Backus las adopta: **BNF**) |

La idea de Chomsky que hay que retener: **la sintaxis es independiente de la semántica**. "Colorless green ideas sleep furiously" es una frase sin sentido pero gramaticalmente correcta. Por eso un compilador puede separar el análisis sintáctico (U4) del semántico (U5).

## Alfabeto, palabra y longitud

Un **alfabeto** es un **conjunto finito y no vacío** de símbolos (Jurado §2.1, p. 15). Ambas condiciones importan: `{}` no es alfabeto, y ℕ tampoco.

Una **palabra** (cadena, sarta, hilera) sobre un alfabeto A es una **secuencia finita** de símbolos de A. Las palabras se nombran con minúsculas del final (x, y, z, w). La **longitud** |x| (o lg(x)) es la cantidad de símbolos: si x = JUAN, |x| = 4.

La **palabra vacía λ** es la de longitud 0. Se puede formar sobre cualquier alfabeto ("no elegir ningún símbolo") y por **convención λ no pertenece a ningún alfabeto**: λ es una palabra, no un símbolo.

El **lenguaje universal** sobre A, **A\*** (Jurado lo escribe **ω(Σ)**), es el conjunto de todas las palabras que se pueden formar con A. Para cualquier alfabeto, A\* es **infinito** y **contiene a λ** (Jurado p. 16). Ejemplo: A = {a} ⇒ A\* = {λ, a, aa, aaa, …}.

> ⚠️ **Diferencia de notación:** la cátedra usa A para el alfabeto y A\* para el lenguaje universal; Jurado usa Σ y ω(Σ). Son lo mismo; en el examen usá la de la cátedra.

> ✏️ **Probalo.** ¿Es {0, 1, 2, …} (los naturales) un alfabeto? ¿Y {λ, a}?

<details>
<summary>Respuesta</summary>
<p>Ninguno. ℕ no es finito. {λ, a} no es un alfabeto porque λ no es un símbolo: por convención no pertenece a ningún alfabeto.</p>
</details>

## Operaciones con palabras

### Concatenación

Si x = a₁…aᵢ y w = b₁…bⱼ, la **concatenación** xw (o x.w) es a₁…aᵢb₁…bⱼ: los símbolos de w a continuación de los de x.

| Propiedad | Se cumple | Detalle |
|---|---|---|
| Cerrada | ✅ | x, y ∈ A\* ⇒ xy ∈ A\* |
| Asociativa | ✅ | x(yz) = (xy)z |
| Elemento neutro | ✅ | λx = xλ = x |
| **Conmutativa** | ❌ | x = ABC, y = CDE: xy = ABCCDE ≠ CDEABC = yx |
| Longitud | ✅ | \|xy\| = \|x\| + \|y\| (como log respecto del producto) |

(A\*, ·) es entonces un **monoide** no conmutativo. Ojo: que la concatenación no sea conmutativa *en general* no impide que xy = yx para palabras particulares (por ejemplo x = aa, y = a).

### Potencia

xⁱ es x concatenada consigo misma i veces. Se define recursivamente:

```
x⁰ = λ
x¹ = x
xⁱ⁺¹ = xⁱ x = x xⁱ      (i ≥ 0)
xⁱ xʲ = xⁱ⁺ʲ
|xⁱ| = i · |x|
```

### Trasposición (inversa, reflexión)

x⁻¹ (también xᴿ, xᵗ, x~) tiene los mismos símbolos en orden inverso: casa⁻¹ = asac. Se cumple |x⁻¹| = |x| y (xy)⁻¹ = y⁻¹x⁻¹. Una palabra es **capicúa** (palíndromo) si x = x⁻¹.

**Ejemplo (Práctica 1, Ej. 4).** A = {a, b, c}, x = aa, y = b, z = cba.

| Expresión | Resultado | Longitud |
|---|---|---|
| x.x | aaaa | 4 |
| x.y | aab | 3 |
| zᴿ.x | abc·aa = abcaa | 5 |
| y².x³ | bb·aaaaaa = bbaaaaaa | 8 |
| z⁰.(xz)² | λ·(aacba)² = aacbaaacba | 10 |

> ✏️ **Probalo.** Sean x = ab, y = ba. Calculá (xy)ᴿ y yᴿxᴿ. ¿Coinciden? ¿Y xᴿyᴿ?

<details>
<summary>Respuesta</summary>
<p>xy = abba ⇒ (xy)ᴿ = abba. yᴿxᴿ = ab·ba = abba: coinciden, porque siempre (xy)ᴿ = yᴿxᴿ. xᴿyᴿ = ba·ab = baab, distinto. El orden se invierte.</p>
</details>

## Lenguajes

Un **lenguaje** sobre A es **cualquier subconjunto** de A\*: L ⊆ A\*. No se exige nada más: puede ser finito, infinito, vacío o el propio A\*.

Hay dos lenguajes especiales que **no hay que confundir**:

| | ∅ | {λ} |
|---|---|---|
| Qué es | Lenguaje vacío: no tiene ninguna palabra | Lenguaje que contiene solo la palabra vacía |
| Cardinal | \|∅\| = 0 | \|{λ}\| = 1 |
| Neutro de | la **unión** | la **concatenación** |
| Concatenado con L | ∅·L = L·∅ = ∅ (absorbente) | {λ}·L = L |
| Clausura | ∅\* = {λ} | {λ}\* = {λ} |

El propio alfabeto A puede verse como el lenguaje de las palabras de longitud 1.

> ✏️ **Probalo.** ¿Cuántas palabras tiene ∅·{a, b}? ¿Y {λ}·{a, b}?

<details>
<summary>Respuesta</summary>
<p>∅·{a, b} = ∅ (0 palabras): para concatenar hace falta elegir una palabra de cada lenguaje, y ∅ no tiene ninguna. {λ}·{a, b} = {a, b} (2 palabras).</p>
</details>

## Operaciones con lenguajes

Sean L₁, L₂ ⊆ A\*.

**Unión.** L₁ ∪ L₂ = {x / x ∈ L₁ ∨ x ∈ L₂}. Cerrada, asociativa, **conmutativa**, **idempotente** (L ∪ L = L), neutro ∅.

**Intersección y diferencia** se definen como en conjuntos: L₁ ∩ L₂, L₁ − L₂. El **complemento** de L es A\* − L (depende del alfabeto).

**Concatenación.** L₁L₂ = {xy / x ∈ L₁ ∧ y ∈ L₂}. Cerrada, asociativa, neutro {λ}, **no conmutativa**, y ∅ es absorbente. Se distribuye respecto de la unión: L(M ∪ N) = LM ∪ LN.

**Potencia.** L⁰ = {λ}, Lⁱ⁺¹ = LⁱL. Lⁱ son las palabras que se obtienen concatenando **i palabras de L, elegidas independientemente** (no la misma palabra i veces).

**Clausura de Kleene (cierre, iteración).**

```
L* = L⁰ ∪ L¹ ∪ L² ∪ … = ⋃ᵢ≥₀ Lⁱ        siempre contiene λ
```

**Clausura positiva.**

```
L⁺ = L¹ ∪ L² ∪ … = ⋃ᵢ≥₁ Lⁱ
```

Relaciones que se usan todo el tiempo:

```
L* = L⁺ ∪ {λ}
L⁺ = L·L* = L*·L
A⁺ = A* − {λ}          (A alfabeto)
λ ∈ L⁺  ⇔  λ ∈ L       (Generalidades p. 5)
L* = L⁺  ⇔  λ ∈ L      (Jurado, problema 2.3)
(L*)* = L*,  ∅* = {λ}
```

**Trasposición.** Lᴿ = L⁻¹ = {x⁻¹ / x ∈ L}.

**Ejemplo (Práctica 1, Ej. 5).** A = {01, 10}, B = {1, 0, 10}.

- A ∪ B = {01, 10, 1, 0}
- A ∩ B = {10}
- A − B = {01}
- A² = {0101, 0110, 1001, 1010}
- A·B = {011, 010, 0110, 101, 100, 1010}: 3 × 2 = 6 combinaciones, todas distintas.

> ⚠️ **Trampa de cardinal.** |L₁L₂| ≤ |L₁|·|L₂|, no siempre igual: dos pares distintos pueden dar la misma palabra. Con L = {a, aa}: L² = {aa, aaa, aaaa} tiene 3 palabras, no 4 (a·aa = aa·a).

> ✏️ **Probalo.** Sea L = {a, ab}. Listá L² y decí si ab·a y a·ba producen la misma palabra.

<details>
<summary>Respuesta</summary>
<p>L² = {aa, aab, aba, abab}. a·ba no es una combinación válida, porque ba ∉ L. ab·a = aba sí lo es. Acá las 4 combinaciones dan palabras distintas.</p>
</details>

> ✏️ **Probalo.** ¿Existe un lenguaje L con L⁺ = L\*? Dá uno o justificá que no existe.

<details>
<summary>Respuesta</summary>
<p>Sí: cualquier L que contenga λ, por ejemplo L = {λ, a}. Como L* = L⁺ ∪ {λ} y λ ∈ L ⊆ L⁺, agregar λ no cambia nada.</p>
</details>

## Errores frecuentes

- "∅ y {λ} son lo mismo" → ∅ no tiene palabras; {λ} tiene una. ∅·L = ∅ pero {λ}·L = L.
- "L⁺ = L\* − {λ}" → falso si λ ∈ L: en ese caso L⁺ = L\* y ambos contienen λ. Lo correcto es L\* = L⁺ ∪ {λ}.
- "Lⁱ = {xⁱ / x ∈ L}" → no: Lⁱ concatena i palabras **cualesquiera** de L. Con L = {a, b}, L² incluye ab, que no es el cuadrado de ninguna palabra.
- "λ es un símbolo del alfabeto" → no: λ es una palabra y por convención no pertenece a ningún alfabeto.
- "Como la concatenación no es conmutativa, xy ≠ yx siempre" → no conmuta *en general*; para palabras particulares puede coincidir (x = a, y = aa).
- "Dos lenguajes son equivalentes" → los lenguajes son **iguales** o no. Lo que puede ser equivalente son gramáticas o autómatas (ver U1.2).

## Puntos clave

- Alfabeto: finito y no vacío. Palabra: secuencia finita. Lenguaje: cualquier subconjunto de A\*.
- A\* es infinito y siempre contiene λ.
- Concatenación: monoide no conmutativo con neutro λ (palabras) o {λ} (lenguajes); ∅ es absorbente.
- L\* siempre contiene λ; L⁺ contiene λ si y solo si L la contiene.
- Las propiedades se justifican con **contraejemplos concretos**: así se responde un V/F en el final.

## Para profundizar

- 📘 Alfonseca et al. §1.7 (pp. 7–11) trae más ejemplos de operaciones con lenguajes y la notación de **sublenguaje** y **morfismos**. Fuera de temario.

---

## Ejercitación

> Resolvé en papel antes de abrir cada respuesta.

### E1

Dados L₁ = {λ}, L₂ = {b, aa, ab, bb}, L₃ = {λ, a, b, aa, bb}, L₄ = ∅ sobre A = {a, b}, calculá:
a) L₁ ∪ L₄ b) L₂ ∩ L₃ c) L₁ − L₃ d) L₁·L₂\* e) L₂ᴿ f) L₁² ∩ L₃

<details>
<summary>Respuesta - E1</summary>
<p>a) L₁ ∪ L₄ = {λ}: ∅ es neutro de la unión.
b) L₂ ∩ L₃ = {b, aa, bb}.
c) L₁ − L₃ = ∅, porque λ ∈ L₃.
d) L₁·L₂* = L₂*: {λ} es neutro de la concatenación. Es infinito y contiene λ.
e) L₂ᴿ = {b, aa, ba, bb}: solo cambia ab → ba.
f) L₁² = {λ}·{λ} = {λ}, y {λ} ∩ L₃ = {λ}.</p>
</details>

### E2

V o F, justificando: "Para todo lenguaje L, L·L\* = L\*".

<details>
<summary>Respuesta - E2</summary>
<p><strong>Falso.</strong> L·L* = L⁺, y L⁺ = L* solo si λ ∈ L. Contraejemplo: L = {a}. L·L* = {a, aa, …} no contiene λ, pero L* sí.</p>
</details>

### E3

¿Existe algún lenguaje finito no vacío que verifique L = L² = L³? Justificá. *(Final 14/7/25)*

<details>
<summary>Respuesta - E3</summary>
<p><strong>Sí: L = {λ}.</strong> Es finito y no vacío (|L| = 1), y {λ}·{λ} = {λ·λ} = {λ}, así que L = L² = L³.</p>
<p>Es el único. Si L tuviera una palabra w ≠ λ, tomando la de longitud máxima m &gt; 0, L² tendría una palabra de longitud 2m &gt; m (w·w), y entonces L² ≠ L. El otro candidato sería ∅, que cumple ∅ = ∅² = ∅³ pero es vacío, y la consigna lo excluye.</p>
</details>

### E4

Sea A = {0, 1}. Describí con palabras y dá 3 elementos de: a) A³ b) ({0}·{1})\* c) {0, 1}\*·{1}

<details>
<summary>Respuesta - E4</summary>
<p>a) A³ son las palabras binarias de longitud exactamente 3 (hay 2³ = 8): 000, 101, 111.
b) ({01})* son las repeticiones de 01, incluida λ: λ, 01, 0101.
c) Las palabras binarias que terminan en 1: 1, 01, 0011.</p>
</details>

### E5

Sean L = {a, ab} y M = {b, λ}. Calculá L·M y M·L y mostrá con ellos que la concatenación de lenguajes no es conmutativa.

<details>
<summary>Respuesta - E5</summary>
<p>L·M = {ab, a, abb, ab} = {a, ab, abb}.
M·L = {ba, bab, a, ab} = {a, ab, ba, bab}.
ba ∈ M·L pero ba ∉ L·M, así que L·M ≠ M·L.</p>
</details>

### E6

V o F, justificando: "Si L₁ ⊆ L₂ entonces L₁\* ⊆ L₂\*". ¿Vale la recíproca?

<details>
<summary>Respuesta - E6</summary>
<p><strong>Verdadero.</strong> Toda palabra de L₁* es una concatenación de palabras de L₁; como todas están en L₂, esa misma concatenación está en L₂*.</p>
<p><strong>La recíproca es falsa.</strong> L₁ = {aa}, L₂ = {a}: L₁* = (aa)* ⊆ a* = L₂*, pero L₁ ⊄ L₂.</p>
</details>

### E7

Sea A = {a, b}. ¿Cuántas palabras tiene Aⁿ? ¿Cuántas tiene A⁰ ∪ A¹ ∪ … ∪ Aⁿ?

<details>
<summary>Respuesta - E7</summary>
<p>|Aⁿ| = 2ⁿ: en cada una de las n posiciones hay 2 opciones.
|A⁰ ∪ … ∪ Aⁿ| = 1 + 2 + 4 + … + 2ⁿ = 2ⁿ⁺¹ − 1. Las Aⁱ son disjuntas porque tienen longitudes distintas, así que los cardinales se suman. A⁰ = {λ} aporta el 1.</p>
</details>

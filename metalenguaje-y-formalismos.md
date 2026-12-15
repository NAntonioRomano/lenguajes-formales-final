# Metalenguaje y formalismos — cómo escribir el final

> Este apunte junta en un solo lugar **cómo se escribe** cada cosa en el examen. No explica de nuevo la teoría de cada unidad (para eso están los resúmenes): dice cuál es la definición formal exacta, cómo se lee, cómo se redacta una respuesta y qué errores de notación restan puntos.
> Fuente de la notación: `Generalidades.pdf` (sección *"Formalismos, definiciones y metalenguaje"*), `Material AF.pdf`, `Material CFL.pdf`, `Material MT.pdf`, `Lenguaje con Atributos.pdf` y 📘 Jurado.
> Las resoluciones completas de los finales están en [`finales/`](finales/README.md).

## Por qué importa

Los encabezados de los finales lo dicen textual:

- *"Se valorará el correcto uso del **metalenguaje** y los **formalismos**."* (21/12/2023, 20/2/2024)
- *"Definir sus componentes y luego **con precisión (no de modo coloquial)**: i) estado trampa ii) estado inaccesible."* (21/12/2023, Ej. 3)
- *"Indicar si cada una de las siguientes afirmaciones es o no válida y **justificar y/o ejemplificar** su respuesta, **de no hacerlo el puntaje será 0**."*
- *"La calificación será el puntaje obtenido **menos 2**."*

La última regla es la que más pesa. Con 5 consignas de 2 puntos, para tener un 4 hay que juntar **6 puntos de 10**. Una respuesta correcta pero coloquial suele valer 0,25 de 2. En un final real del 21/12/2023 calificado con **1 (uno)**, casi todas las respuestas tenían 0,25: la idea estaba, la formalización no.

**Regla práctica:** cada respuesta tiene que poder leerse **sin el dibujo y sin tu explicación oral**. Si un concepto tiene definición formal, escribila.

---

## 1. Lenguaje objeto y metalenguaje

| | Qué es | Ejemplos |
|---|---|---|
| **Lenguaje objeto** | El lenguaje que se estudia: cadenas sobre un alfabeto | aabb, la ER `(a|b)*`, la producción `S ::= aSb` |
| **Metalenguaje** | El lenguaje que se usa **para hablar** del lenguaje objeto: conjuntos, lógica, funciones | L = { aⁿbⁿ / n ≥ 1 }, ∀x ∈ A*, δ*(q0, ω) ∈ F, S ⇒* ω |

Hay símbolos que se parecen y significan cosas distintas según el nivel. Son la fuente principal de errores de notación:

| Símbolo | En el lenguaje objeto | En el metalenguaje |
|---|---|---|
| `|` | En una ER: unión (`a|b`). En una gramática: separa alternativas (`S ::= a | b`) | `|x|`: longitud de x. `|L|`: cardinal de L. En `{ x | P(x) }`: "tal que" (la cátedra usa **/**) |
| `*` | En una ER: clausura (`a*`) | A*: lenguaje universal. L*: clausura de un lenguaje. δ*, ⇒*, ⊢*: "cero o más pasos" |
| `+` | En una ER extendida: α⁺ = αα* | L⁺: clausura positiva. ⇒⁺: "uno o más pasos" |
| λ | La palabra vacía (una **palabra**) | — |
| ∅ | En una ER: la ER que describe ∅ | El conjunto vacío (un **lenguaje** sin palabras) |

---

## 2. Tabla de símbolos

### Lógica

| Símbolo | Se lee | Uso correcto | ⚠️ Error típico |
|---|---|---|---|
| ∀ | para todo | ∀a ∈ A: δ(q, a) = q | Cuantificar sin dominio: "∀a" a secas |
| ∃ / ∄ | existe / no existe | ∃x ∈ A* / δ*(q0, x) = q | — |
| ∃! | existe un único | ∀(q, a) ∃! q' / δ(q, a) = q' | — |
| ∧, ∨, ¬ | y, o, no | k = n ∨ k = 2n | Escribir "ó" ambiguo. Usá ∨ (o "ó" como en los enunciados, pero en la condición) |
| ⇒ | implica | L finito ⇒ L regular | Confundirlo con la derivación (ver §2.4) |
| ⇔ | si y solo si | ω ∈ L(M) ⇔ δ*(q0, ω) ∈ F | Usar ⇒ cuando la definición es un ⇔ |
| ∴ | por lo tanto | Cierra una justificación | — |
| ≡ | equivalente | G1 ≡ G2, M1 ≡ M2, α ≡ β (ER), p ≡ q (estados) | Escribir L1 ≡ L2: los **lenguajes** son iguales o no (L1 = L2) |

### Conjuntos

| Símbolo | Se lee | Uso correcto | ⚠️ Error típico |
|---|---|---|---|
| ∈ / ∉ | pertenece | ω ∈ L, q0 ∈ Q, S ∈ VN | a ∈ {a}* bien. {a} ∈ A* **mal**: {a} es un conjunto, se usa ⊆ |
| ⊆ / ⊂ | incluido / incluido estricto | L ⊆ A*, F ⊆ Q, L3 ⊂ L2 | Usar ∈ entre conjuntos |
| ∪, ∩, − | unión, intersección, diferencia | L1 ∪ L2, Q − F | — |
| A* − L, L̄, Lᶜ | complemento de L | Siempre **respecto de A***: A* − L | Escribir "¬L" sin decir el universo |
| × | producto cartesiano | δ: Q × A → Q | — |
| P(Q), 2^Q | partes de Q | δ: Q × A → P(Q) en un AFND | — |
| { … / … } | el conjunto de … tal que … | { ω ∈ A* / \|ω\| = 2 } | Omitir el universo: { ω / \|ω\| = 2 } |
| \|L\| | cardinal | \|∅\| = 0, \|{λ}\| = 1 | Confundir \|L\| (cantidad de palabras) con \|x\| (longitud) |

### Palabras y lenguajes

| Notación | Significado |
|---|---|
| \|x\|, lg(x) | Longitud de x |
| \|x\|ₐ | Cantidad de apariciones del símbolo a en x (útil para "igual cantidad de a que de b") |
| λ | Palabra vacía: \|λ\| = 0. Por convención λ ∉ A para todo alfabeto A |
| xy, x·y | Concatenación |
| xⁱ | Potencia: x⁰ = λ, xⁱ⁺¹ = xⁱx |
| x⁻¹, xᴿ, xᵗ | Traspuesta (inversa) |
| A*, A⁺ | Lenguaje universal; A⁺ = A* − {λ} |
| L1·L2, Lⁱ, L⁰ = {λ}, L⁺, L*, L⁻¹ | Operaciones con lenguajes (§5.2) |

### Gramáticas, autómatas y atributos

| Notación | Significado | Dónde |
|---|---|---|
| A ::= α | Producción (regla de reescritura) | P |
| α ⇒ β (la cátedra escribe α → β) | Derivación directa: β se obtiene de α aplicando **una** producción | — |
| α ⇒* β | Derivación en cero o más pasos | L(G) |
| α ⇒⁺ β | Derivación en uno o más pasos | Recursión |
| ⇒lm, ⇒rm | Derivación más a la izquierda / más a la derecha | CFG, LR |
| δ(q, a) | Transición con **un símbolo** | AF |
| δ*(q, x) | Transición extendida con **una palabra** | AF |
| (q, ω, γ) | Descripción instantánea (DI) del AP | AP |
| (α, q, β) | DI de la MT (la cabeza está sobre el primer símbolo de β) | MT |
| ⊢, ⊢* | Movimiento atómico; cero o más movimientos | AP, MT |
| X.a << e | Atributo **sintetizado**: X.a toma el valor e (sube ↑) | Atributos |
| e >> X.a | Atributo **heredado**: se pasa e a X.a (baja ↓) | Atributos |
| ¡ cond ! | Condición semántica: si es falsa, la cadena se rechaza | Atributos |

> ⚠️ **Producción vs derivación.** `::=` es una **regla** (está en P). `⇒` es un **paso** que usa una regla sobre una forma sentencial. "S ::= aaSbb" está mal si querés decir que S deriva aaSbb en dos pasos: eso es S ⇒ aSb ⇒ aaSbb, o S ⇒* aaSbb. La cátedra escribe la derivación con →. Cualquiera de las dos sirve, siempre que **no uses el mismo símbolo para las dos cosas**.

> ⚠️ **δ vs δ*.** δ recibe **un símbolo**: δ(q0, ab) no está definido. Con palabras va δ*: δ*(q0, ab) = δ(δ(q0, a), b).

---

## 3. Convenciones de nombres

Usar siempre la misma letra para la misma clase de objeto. Así el corrector entiende sin aclaraciones:

| Objeto | Letras | Ejemplo |
|---|---|---|
| Símbolos del alfabeto (terminales) | a, b, c, 0, 1 | a ∈ A |
| Palabras | x, y, z, w, ω | ω ∈ A* |
| No terminales | A, B, C, S (mayúsculas) | S ∈ VN |
| Formas sentenciales | α, β, γ | α ∈ V* |
| Lenguajes | L, L1, L2 | L ⊆ A* |
| Estados | q, p, q0, qf | q ∈ Q |
| Símbolos de pila | z, z0, A, B | z0 ∈ AP |
| Enteros (exponentes) | i, j, k, m, n, p, r | n ≥ 1 |

> ⚠️ En un AP, z0 es el fondo de pila. Si además llamás z a una palabra, la traza se vuelve ilegible. Elegí ω para palabras.

---

## 4. Cómo escribir un lenguaje

### Por comprensión (la forma que se pide)

**Plantilla:** L = { ω ∈ A* / ω = [forma] , [dominio de cada variable] , [condición] }

| Coloquial | Formal |
|---|---|
| "a's seguidas de la misma cantidad de b's" | L = { ω ∈ {a, b}* / ω = aⁿbⁿ, n ≥ 1 } |
| "palabras con igual cantidad de a que de b" | L = { ω ∈ {a, b}* / \|ω\|ₐ = \|ω\|_b } |
| "terminan en ab" | L = { ω ∈ {a, b}* / ω = xab, x ∈ {a, b}* } |
| "contienen aa" | L = { ω ∈ {a, b}* / ω = xaay, x, y ∈ {a, b}* } |
| "cantidad par de a" | L = { ω ∈ {a, b}* / \|ω\|ₐ mod 2 = 0 } |
| "palíndromos" | L = { ω ∈ {a, b}* / ω = ω⁻¹ } |
| "k igual a n o al doble" | L = { aⁿbᵏ / n ≥ 1, (k = n ∨ k = 2n) } |

**Las cuatro reglas:**

1. **Nombrar el universo**: ω ∈ {a, b}*. Sin eso, "todas las palabras" no dice de qué alfabeto.
2. **Dar el dominio de cada variable**: n ≥ 0, n ≥ 1, n > 0. aⁿbⁿ con n ≥ 0 contiene λ; con n ≥ 1 no. Es otro lenguaje.
3. **Conectar las condiciones con ∧ / ∨ y paréntesis.** "n ≥ 1, k = n ó k = 2n" es ambiguo. Escribí n ≥ 1 ∧ (k = n ∨ k = 2n).
4. **Llaves siempre**: "L = aⁿbⁿ" no es un conjunto. Es L = { aⁿbⁿ / n ≥ 1 }.

### Por enumeración

L = { λ, ab, aabb, … } **ilustra** pero no **define**: los puntos suspensivos no dicen la regla. En el examen usala solo como ejemplo, después de la definición por comprensión.

### Con una ER o una gramática

- L = L(α), por ejemplo L = L(a*b). La ER **describe** el lenguaje, no **es** el lenguaje. Escribir L = a*b es abuso de notación habitual y suele aceptarse, pero L = L(a*b) es lo correcto.
- L = L(G), con G = <VT, VN, S, P> completa.

> ✏️ **Probalo.** Escribí formalmente: "cadenas sobre {0, 1} de longitud par que empiezan con 1".

<details>
<summary>Respuesta</summary>
<p>L = { ω ∈ {0, 1}* / ω = 1x, x ∈ {0, 1}*, |ω| mod 2 = 0 }. Notá que λ ∉ L: no empieza con 1, aunque tiene longitud par.</p>
</details>

> ✏️ **Probalo.** ¿Qué tiene de malo "L = { aⁿbᵐ / n = m ó m = 2n }"?

<details>
<summary>Respuesta</summary>
<p>Falta el dominio de n y m (¿n ≥ 0? ¿n ≥ 1?) y el universo. Con n = m = 0 la palabra es λ: si no decís el dominio, no se sabe si λ ∈ L. Forma correcta: L = { ω ∈ {a, b}* / ω = aⁿbᵐ, n ≥ 1, m ≥ 0, (m = n ∨ m = 2n) }.</p>
</details>

---

## 5. Definiciones formales

Cada definición tiene la forma que va en el examen y, debajo, la lectura en una línea. Si la consigna dice "definir formalmente", escribí la fórmula **y** la lectura.

### 5.1 Alfabeto, palabra, lenguaje universal

| Concepto | Definición formal |
|---|---|
| Alfabeto | A: conjunto **finito, no vacío** de símbolos |
| Palabra (cadena, sarta, hilera) sobre A | Secuencia **finita** x = a₁a₂…aₙ con aᵢ ∈ A, n ≥ 0 |
| Longitud | \|x\| = n. \|λ\| = 0 |
| Palabra vacía | λ: la única palabra con \|λ\| = 0. λ ∉ A (convención) |
| Lenguaje universal | A* = { x / x es palabra sobre A } = ⋃ᵢ₌₀^∞ Aⁱ. Siempre es **infinito** y λ ∈ A* |
| A⁺ | A⁺ = A* − {λ} |
| Concatenación | Si x = a₁…aᵢ e y = b₁…bⱼ, xy = a₁…aᵢb₁…bⱼ. Cerrada, asociativa, neutro λ, **no** conmutativa. \|xy\| = \|x\| + \|y\| |
| Potencia | x⁰ = λ, xⁱ⁺¹ = xⁱx (i ≥ 0). \|xⁱ\| = i·\|x\| |
| Traspuesta | λ⁻¹ = λ, (ax)⁻¹ = x⁻¹a. Se cumple (xy)⁻¹ = y⁻¹x⁻¹ |

### 5.2 Lenguajes y operaciones

**Lenguaje** sobre A: cualquier L ⊆ A*.

| Operación | Definición formal | Propiedades para citar |
|---|---|---|
| Unión | L1 ∪ L2 = { x / x ∈ L1 ∨ x ∈ L2 } | Neutro ∅, conmutativa, idempotente |
| Intersección | L1 ∩ L2 = { x / x ∈ L1 ∧ x ∈ L2 } | — |
| Diferencia | L1 − L2 = { x / x ∈ L1 ∧ x ∉ L2 } | L1 − L2 = L1 ∩ (A* − L2) |
| Complemento | A* − L | — |
| Concatenación | L1·L2 = { xy / x ∈ L1 ∧ y ∈ L2 } | Neutro {λ}, **absorbente ∅**: L·∅ = ∅·L = ∅. No conmutativa |
| Potencia | L⁰ = {λ}, Lⁱ⁺¹ = LⁱL | ∅⁰ = {λ} |
| Clausura positiva | L⁺ = ⋃ᵢ₌₁^∞ Lⁱ | λ ∈ L⁺ ⇔ λ ∈ L |
| Clausura (estrella) | L* = ⋃ᵢ₌₀^∞ Lⁱ | λ ∈ L* siempre. L* = L⁺ ∪ {λ}. L⁺ = L·L* = L*·L. ∅* = {λ} |
| Traspuesto | L⁻¹ = { x⁻¹ / x ∈ L } | — |

> ⚠️ **∅ ≠ {λ}.** \|∅\| = 0 y \|{λ}\| = 1. L·∅ = ∅ pero L·{λ} = L. Es la trampa más repetida de U1.

### 5.3 Gramática, derivación y lenguaje generado

**Gramática:** G = < VT, VN, S, P >, donde:

- VT: conjunto finito de símbolos **terminales**.
- VN: conjunto finito de símbolos **no terminales** (variables), con **VT ∩ VN = ∅**.
- S ∈ VN: símbolo **inicial** (axioma).
- P: conjunto finito de **producciones** x ::= y, con x ∈ V*·VN·V* (al menos un no terminal a la izquierda) e y ∈ V*.
- V = VT ∪ VN: vocabulario.

El orden de los cuatro componentes cambia según la fuente (<VN, VT, S, P> en la diapo, <S, VT, VN, P> en algunos finales). No importa el orden: importa **nombrar y definir los cuatro**.

| Concepto | Definición formal |
|---|---|
| Derivación directa | α ⇒ β ⇔ ∃ (γ ::= δ) ∈ P y α1, α2 ∈ V* tales que α = α1γα2 ∧ β = α1δα2 |
| Derivación | α ⇒* β ⇔ α = β, o ∃ α0, …, αn (n ≥ 1) con α = α0 ⇒ α1 ⇒ … ⇒ αn = β |
| Forma sentencial | α ∈ V* tal que S ⇒* α |
| Sentencia | Forma sentencial con solo terminales: ω ∈ VT* tal que S ⇒* ω |
| **Lenguaje generado** | **L(G) = { ω ∈ VT* / S ⇒* ω }** |
| Gramáticas equivalentes | G1 ≡ G2 ⇔ L(G1) = L(G2) |
| Recursiva | A es recursiva si A ⇒⁺ αAβ (a izquierda si α = λ, a derecha si β = λ) |

**Árbol de derivación** (para CFG): la raíz es S. Cada nodo interior es un A ∈ VN cuyos hijos, de izquierda a derecha, son los símbolos de la parte derecha de una producción A ::= X1…Xn ∈ P (un solo hijo λ si A ::= λ). Las hojas, leídas de izquierda a derecha, forman la palabra derivada.

| Concepto | Definición formal |
|---|---|
| Gramática ambigua | G es ambigua ⇔ ∃ ω ∈ L(G) con **dos árboles de derivación distintos** (equivalentemente, dos derivaciones más a la izquierda distintas) |
| Lenguaje inherentemente ambiguo | L es inherentemente ambiguo ⇔ ∀G tal que L(G) = L, G es ambigua |

> ⚠️ La **ambigüedad** es de la **gramática**. "Lenguaje ambiguo" a secas no existe: existe "inherentemente ambiguo". Dos derivaciones distintas con **el mismo árbol** no son ambigüedad: solo cambia el orden en que se reemplazan los no terminales.

### 5.4 Jerarquía de Chomsky

| Tipo | Gramática | Forma de las producciones | Máquina |
|---|---|---|---|
| 0 | Sin restricciones | x ::= y, x ∈ V*VNV*, y ∈ V* | Máquina de Turing |
| 1 | Sensible al contexto | αAβ ::= αγβ, A ∈ VN, α, β ∈ V*, γ ∈ V⁺ (además S ::= λ si S no aparece a la derecha) | Autómata linealmente acotado |
| 2 | Libre (independiente) del contexto | A ::= α, A ∈ VN, α ∈ V* | Autómata de pila |
| 3 | Regular | Todas lineales a derecha: A ::= aB \| a \| λ, o todas lineales a izquierda: A ::= Ba \| a \| λ (A, B ∈ VN, a ∈ VT) | Autómata finito |

- **Tipo de una gramática:** el de la forma de **sus producciones**.
- **Tipo de un lenguaje:** L es de tipo k ⇔ ∃ G de tipo k con L(G) = L. Se informa el **más restrictivo** (el número más alto).
- **Inclusión de clases:** ℒ3 ⊂ ℒ2 ⊂ ℒ1 ⊂ ℒ0, todas estrictas. Un lenguaje regular **también es** CFL.

> ⚠️ "G es una CFG" no dice que L(G) sea "CFL no regular". Una CFG puede generar un lenguaje regular: S ::= AB, A ::= aA | a, B ::= bB | b genera a⁺b⁺ (Coloquio 2025).

### 5.5 Expresiones regulares

**Definición recursiva** sobre A, con su lenguaje L(·):

| ER | Lenguaje |
|---|---|
| ∅ | L(∅) = ∅ |
| λ | L(λ) = {λ} |
| a, con a ∈ A | L(a) = {a} |
| α \| β (α, β ER) | L(α) ∪ L(β) |
| αβ | L(α)·L(β) |
| α* | L(α)* |
| Extendida: α⁺ = αα*, αⁿ = α…α (n veces), α⁰ = λ, [α] = α \| λ | — |

Solo son ER las que se obtienen aplicando estas reglas un número finito de veces.

- **ER equivalentes:** α ≡ β ⇔ L(α) = L(β).
- **Lenguaje regular:** L es regular ⇔ ∃ ER α con L = L(α) (⇔ ∃ AFD ⇔ ∃ GR).

### 5.6 Gramáticas regulares y producciones lexicográficas

- **Lineal a derecha:** P ⊆ { A ::= aB, A ::= a, A ::= λ / A, B ∈ VN, a ∈ VT }.
- **Lineal a izquierda:** P ⊆ { A ::= Ba, A ::= a, A ::= λ / A, B ∈ VN, a ∈ VT }.
- No se pueden mezclar las dos formas en una misma gramática.
- **Producción lexicográfica:** una de la forma **A ::= a** (a ∈ VT): produce un terminal y **termina** la derivación sin pasar por otro no terminal.

**Eliminar las lexicográficas** (`LR.pdf`: *"AF → GR: la GR no debe tener lexicográficas"*). Se agrega un no terminal nuevo Z ∉ VN con Z ::= λ y se reemplaza cada A ::= a por A ::= aZ:

G' = < VT, VN ∪ {Z}, S, (P − { A ::= a ∈ P }) ∪ { A ::= aZ / (A ::= a) ∈ P } ∪ { Z ::= λ } >.

**Para qué:** con la gramática en la forma A ::= aB | λ, la correspondencia GR ↔ AF es directa, uno a uno:

| GR (lineal a derecha, sin lexicográficas) | AF |
|---|---|
| VN | Q |
| S | q0 |
| A ::= aB | δ(A, a) = B (o B ∈ δ(A, a) en un AFND) |
| A ::= λ | A ∈ F |

### 5.7 Autómata finito determinista

**AFD:** M = < Q, A, δ, q0, F >, donde Q es un conjunto finito de estados, A el alfabeto, δ: Q × A → Q la función de transición, q0 ∈ Q el estado inicial y F ⊆ Q el conjunto de estados de aceptación.

| Concepto | Definición formal |
|---|---|
| Transición extendida | δ*: Q × A* → Q. δ*(q, λ) = q. ∀ω ∈ A*, ∀a ∈ A: δ*(q, aω) = δ*(δ(q, a), ω) |
| Lenguaje aceptado | **L(M) = { ω ∈ A* / δ*(q0, ω) ∈ F }** |
| AF equivalentes | M1 ≡ M2 ⇔ L(M1) = L(M2) |
| Completamente especificado | δ es **total**: ∀q ∈ Q, ∀a ∈ A, δ(q, a) está definida |
| Parcialmente especificado | ∃q ∈ Q, ∃a ∈ A tales que δ(q, a) no está definida (si la lectura llega ahí, la palabra se rechaza) |
| **Estado accesible** | q es accesible ⇔ ∃x ∈ A* / δ*(q0, x) = q |
| **Estado inaccesible** | q es inaccesible ⇔ ∄x ∈ A* / δ*(q0, x) = q (⇔ ∀x ∈ A*: δ*(q0, x) ≠ q) |
| **Estado trampa (sumidero)** | q es trampa ⇔ q ∉ F ∧ ∀a ∈ A: δ(q, a) = q. Consecuencia: ∀x ∈ A*: δ*(q, x) = q ∉ F |
| Estado útil / no útil | q es útil ⇔ ∃x, y ∈ A* / δ*(q0, x) = q ∧ δ*(q, y) ∈ F. Si no, es no útil (inaccesible o sin camino a F) |
| **Estados indistinguibles** | p ≡ q ⇔ ∀x ∈ A*: (δ*(p, x) ∈ F ⇔ δ*(q, x) ∈ F) |
| Estados distinguibles | p ≢ q ⇔ ∃x ∈ A*: (δ*(p, x) ∈ F ∧ δ*(q, x) ∉ F) ∨ (δ*(p, x) ∉ F ∧ δ*(q, x) ∈ F) |
| k-indistinguibles | p ≡₀ q ⇔ (p ∈ F ⇔ q ∈ F). p ≡ₖ₊₁ q ⇔ p ≡ₖ q ∧ ∀a ∈ A: δ(p, a) ≡ₖ δ(q, a) |
| **AFD mínimo** | M es mínimo ⇔ ∀M' AFD con L(M') = L(M): \|Q\| ≤ \|Q'\|. Equivalente: no tiene estados inaccesibles **y** no tiene dos estados distintos indistinguibles. Es **único salvo isomorfismo** (nombre de los estados) |
| Complemento | Si M es **completamente especificado**: M' = < Q, A, δ, q0, Q − F > y L(M') = A* − L(M) |

> ⚠️ **Indistinguibles se define con palabras x ∈ A*, no con símbolos.** "δ(p, a) = δ(q, a) ∀a ∈ A" no es la definición: no dice nada de si p y q son finales (Final 4/8/25, ej. 4).

> ⚠️ **Inaccesible ≠ no útil.** Un estado trampa es accesible pero no útil: "no participa del reconocimiento de ninguna cadena" y sin embargo no es inaccesible (Final 4/8/25, ej. 3).

### 5.8 AFND y AFND-λ

| | Definición |
|---|---|
| AFND | M = < Q, A, δ, q0, F >, con δ ⊆ Q × A × Q (o δ: Q × A → P(Q)) |
| AFND-λ | Igual, con δ ⊆ Q × (A ∪ {λ}) × Q (o δ: Q × (A ∪ {λ}) → P(Q)) |
| δ* (AFND) | δ*(q, λ) = {q}. δ*(q, xa) = ⋃_{p ∈ δ*(q, x)} δ(p, a) |
| Lenguaje | L(M) = { ω ∈ A* / δ*(q0, ω) ∩ F ≠ ∅ } |
| λ-clausura | clau({q}) = { q' ∈ Q / q' se alcanza desde q con cero o más transiciones λ }. clau({q1, …, qn}) = ⋃ᵢ clau({qᵢ}) |
| AFND → AFD (subconjuntos) | Q' ⊆ P(Q), q0' = {q0} (con λ: clau({q0})), F' = { P ∈ Q' / P ∩ F ≠ ∅ }, δ'(P, a) = ⋃_{q ∈ P} δ(q, a) (con λ: se aplica clau al resultado) |

> ⚠️ Todo AFD **es** un AFND: el caso en que cada δ(q, a) tiene un solo elemento. Por eso "todo lenguaje reconocido por un AFD lo reconoce un AFND" es verdadero sin construir nada.

### 5.9 Autómata de pila

**AP:** < AE, AP, z0, Q, q0, F, δ >, donde:

- AE: alfabeto de entrada. AP: alfabeto de pila. z0 ∈ AP: símbolo de fondo de pila.
- Q: conjunto finito de estados. q0 ∈ Q: inicial. F ⊆ Q: aceptación (puede ser ∅ en modo N).
- δ: Q × AE' × AP' → P(Q × AP*), con AE' = AE ∪ {λ}, AP' = AP ∪ {λ}. La cátedra escribe → Q × AP*. En un AP no determinista hay que decir que la imagen es un **conjunto** de pares.

**Notación de una transición:** δ(q, a, z) = (q', ω) se dibuja como q –a, z / ω→ q'. Lee a (o λ), saca z del tope (λ = no mira la pila) y apila ω, con el **primer símbolo de ω en el tope**.

**Convención de la cátedra:** la pila **arranca vacía**. La primera transición carga el fondo: δ(ini, λ, λ) = (q0, z0).

| Concepto | Definición formal |
|---|---|
| Descripción instantánea | (q, α, β), con q ∈ Q (estado actual), α ∈ AE* (lo que falta leer), β ∈ AP* (contenido de la pila, tope a la izquierda) |
| Movimiento | (q, aα, zγ) ⊢ (q', α, ωγ) ⇔ (q', ω) ∈ δ(q, a, z), con a ∈ AE', z ∈ AP', γ ∈ AP* |
| ⊢* | Cero o más movimientos |
| Aceptación en modo T (estado final) | L(AP) = { α ∈ AE* / (q0, α, z0) ⊢* (q, λ, γ), q ∈ F, γ ∈ AP* } |
| Aceptación en modo N (pila vacía) | L(AP) = { α ∈ AE* / (q0, α, z0) ⊢* (q, λ, z0), q ∈ Q } |
| AP determinista | ∀q ∈ Q, ∀z ∈ AP: (1) ∀a ∈ AE': \|δ(q, a, z)\| ≤ 1, y (2) si δ(q, λ, z) ≠ ∅ entonces δ(q, a, z) = ∅ ∀a ∈ AE (y lo mismo comparando tope z con tope λ) |

- Todo CFL lo reconoce un AP (no determinista). Los AP deterministas reconocen una subclase propia (aⁿbⁿ sí, ωω⁻¹ no).
- Modo T y modo N son **equivalentes** para AP no deterministas: de un AP en un modo se construye otro en el otro modo que acepta el mismo lenguaje (construcción en [finales/2015-12](finales/2015-12.md#3c)).

**CFG → AP** (`Material CFL.pdf`), un estado de trabajo q1:

| Transición | Para qué |
|---|---|
| δ(ini, λ, λ) = (q0, z0) | Carga el fondo |
| δ(q0, λ, z0) = (q1, Sz0) | Ingreso: apila el símbolo inicial |
| δ(q1, λ, X) = (q1, W) por cada X ::= W ∈ P | Expande el no terminal del tope |
| δ(q1, a, a) = (q1, λ) por cada a ∈ VT | Compara el terminal del tope con la entrada |
| δ(q1, λ, z0) = (qf, λ), F = {qf} | Salida: se vació todo lo derivado |

### 5.10 Propiedades de cierre

**Esquema de toda respuesta de "obtener la gramática para…".** Dadas G1 = < VT1, VN1, S1, P1 > y G2 = < VT2, VN2, S2, P2 >, con **VN1 ∩ VN2 = ∅** y un símbolo **S ∉ VN1 ∪ VN2** nuevo:

| Lenguaje | Gramática G = < VT1 ∪ VT2, VN1 ∪ VN2 ∪ {S}, S, P > con P = P1 ∪ P2 ∪ … |
|---|---|
| L1 ∪ L2 | { S ::= S1 \| S2 } |
| L1 · L2 | { S ::= S1S2 } |
| L1* | { S ::= S1S \| λ } (solo G1) |
| L1⁺ | { S ::= S1S \| S1 } (solo G1) |
| (L1 ∪ L2)* | { S ::= S1S \| S2S \| λ } |
| L1 · L2⁺ | { S ::= S1T, T ::= S2T \| S2 } (con T también nuevo) |
| L1⁻¹ | Invertir la parte derecha de cada producción de P1 |

**Por qué se pide cada condición** (la explicación también suma puntos):

- **VN1 ∩ VN2 = ∅:** si G1 y G2 comparten un no terminal, las producciones de una pueden usarse dentro de una derivación de la otra y la gramática genera palabras que no son de ninguno de los dos lenguajes.
- **S nuevo:** si se agregara S1 ::= S1S1 directamente en P1, S1 también aparece en el medio de otras producciones de G1 y se cambiaría L1.
- **Justificación de la construcción:** se escribe la derivación. Ejemplo, concatenación: S ⇒ S1S2 ⇒* xS2 ⇒* xy, con x ∈ L1 (S1 ⇒* x) e y ∈ L2 (S2 ⇒* y) ∴ L(G) = L1·L2.

| Operación | Regulares (ℒ3) | Libres de contexto (ℒ2) |
|---|---|---|
| ∪, ·, *, ⁺, ⁻¹ | Cerrados | Cerrados |
| ∩ | Cerrados (producto de AFD) | **No** cerrados: {aⁿbⁿcᵐ} ∩ {aᵐbⁿcⁿ} = {aⁿbⁿcⁿ} |
| Complemento | Cerrados (intercambiar F por Q − F en un AFD completo) | **No** cerrados (si lo fueran, L1 ∩ L2 = A* − ((A* − L1) ∪ (A* − L2)) sería CF) |
| ∩ con un regular | Cerrados | **Cerrados**: CFL ∩ LR es CFL |
| Diferencia | Cerrados | No cerrados |

Tipo 1 y tipo 0 son cerrados por ∩. Tipo 1 también por complemento; tipo 0 no.

### 5.11 Análisis sintáctico

| Concepto | Definición formal |
|---|---|
| Gramática aumentada | G' = < VT, VN ∪ {S'}, S', P ∪ { S' ::= S } >, con S' nuevo |
| Ítem LR(0) | A ::= α·β, con (A ::= αβ) ∈ P. El punto marca cuánto se reconoció de la parte derecha |
| CLAUSURA(I) | Contiene I. Si A ::= α·Bβ ∈ CLAUSURA(I) y (B ::= γ) ∈ P, entonces B ::= ·γ ∈ CLAUSURA(I). Se repite hasta que no cambia |
| Ir_A(I, X) | CLAUSURA({ A ::= αX·β / A ::= α·Xβ ∈ I }), X ∈ V |
| Prefijo viable | γ ∈ V* es prefijo viable ⇔ ∃ S' ⇒*rm αAω ⇒rm αβω con γ prefijo de αβ. Son los contenidos posibles de la pila de un analizador shift-reduce. El conjunto de prefijos viables es **regular**: lo reconoce el AFD canónico |
| PRIMERO(α) | { a ∈ VT / α ⇒* aβ } ∪ ({λ} si α ⇒* λ) |
| SIGUIENTE(A) | { a ∈ VT / S' ⇒* αAaβ } ∪ ({$} si S' ⇒* αA) |
| Conflicto | Una celda de la tabla con dos acciones: desplazar/reducir (S/R) o reducir/reducir (R/R) |
| Gramática LR(0) / SLR | Su tabla LR(0) / SLR no tiene conflictos |

Inclusiones: LR(0) ⊂ SLR ⊂ LALR ⊂ LR(1). Toda gramática SLR es LR(1). Ninguna gramática ambigua es LR(k).

### 5.12 Gramáticas de atributos

**Gramática de atributos:** una CFG G = < VT, VN, S, P > a la que se le agrega:

- Para cada X ∈ VN, un conjunto de atributos A(X) = S(X) ∪ H(X), con S(X) ∩ H(X) = ∅.
- Para cada producción X0 ::= X1 X2 … Xn, un conjunto de **reglas semánticas** que calculan atributos y de **condiciones** ¡ … ! sobre ellos.

| Clase | Definición formal | Notación de cátedra | Dirección |
|---|---|---|---|
| **Sintetizado** | En X0 ::= X1…Xn, X0.s se calcula a partir de atributos de X1…Xn (y de los heredados de X0) | X0.s << f(…) | ↑ sube (hijos → padre) |
| **Heredado** | En X0 ::= X1…Xn, Xi.h se calcula a partir de atributos de X0 y de los hermanos X1…Xᵢ₋₁ | f(…) >> Xi.h | ↓ baja (padre/hermanos → hijo) |
| **Condición** | Predicado sobre atributos de la producción. Si es falso, la cadena se rechaza | ¡ X.a = Y.b ! | — |

- La **raíz no tiene atributos heredados**: no tiene padre ni hermanos. Lo que se hace en la raíz es **inicializar los heredados de sus hijos** (en `Lenguaje con Atributos.pdf`: p ::= c, con ∅ >> 𝒜c). Por eso el símbolo inicial conviene que **no** sea recursivo: así la condición final se evalúa una sola vez.
- Toda la información de la cadena está en las **hojas**: un problema que compara partes distintas de la cadena necesita **al menos un sintetizado** (Final 14/7/25, 1.c).

**Cómo se presenta** (siempre las dos tablas y un árbol decorado):

| Atributo | En | Clase | Tipo | Significado |
|---|---|---|---|---|
| na | A | sintetizado | entero ≥ 0 | cantidad de a generadas por A |

| Regla gramatical | Regla semántica |
|---|---|
| A ::= aA' | A.na << A'.na + 1 |

### 5.13 Máquina de Turing

**MT:** < Q, A, Γ, q0, F, δ >, donde:

- Q: conjunto finito de estados. A: alfabeto de entrada. Γ: alfabeto de cinta, con A ⊂ Γ y el blanco b ∈ Γ, b ∉ A.
- q0 ∈ Q: inicial. F ⊆ Q: aceptación.
- δ: Q × Γ → Q × Γ × {R, L, H}, función **parcial**: si no está definida, la máquina para.

| Concepto | Definición formal |
|---|---|
| Descripción instantánea | (α, q, β), con α, β ∈ Γ*: α es lo que está a la izquierda de la cabeza, la cabeza lee el primer símbolo de β |
| Movimiento a izquierda (L) | (αb, q, cμ) ⊢ (α, q', bhμ) ⇔ δ(q, c) = (q', h, L) |
| Movimiento a derecha (R) | (αb, q, cμ) ⊢ (αbh, q', μ) ⇔ δ(q, c) = (q', h, R) |
| Sin movimiento (H) | (αb, q, cμ) ⊢ (αb, q', hμ) ⇔ δ(q, c) = (q', h, H) (fin del análisis) |
| Lenguaje aceptado | L(MT) = { α ∈ A* / (λ, q0, α) ⊢* (γ, q', μ), q' ∈ F } |
| Lenguaje recursivamente enumerable | L = L(MT) para alguna MT (tipo 0) |
| Lenguaje recursivo (decidible) | L = L(MT) para alguna MT que **para con toda entrada** |
| ALA | MT cuya cabeza no sale de la porción de cinta que ocupa la entrada (tipo 1) |

En cada movimiento la MT hace **tres cosas** a la vez: cambia de estado, escribe un símbolo sobre el que leyó (puede ser el mismo) y mueve la cabeza (o no).

---

## 6. Cómo redactar cada tipo de consigna

### 6.1 Verdadero o falso, "justificar y/o ejemplificar"

**Estructura:**

1. **Veredicto** en la primera palabra: **Verdadero.** / **Falso.**
2. **Definición o propiedad** que decide la cuestión, escrita formalmente.
3. **Argumento:**
   - Si es **falso**, alcanza **un contraejemplo**, pero tiene que estar **completo**: el autómata o la gramática con todos sus componentes y la palabra concreta que muestra la falla.
   - Si es **verdadero**, hace falta un argumento **general** (un ejemplo no demuestra un "para todo"). Agregar un ejemplo suma, porque la consigna dice "y/o ejemplificar".
4. **Conclusión** con ∴.

**Ejemplo (Final 20/2/2024, 1.a):** "Sea G una CFG, L(G) puede ser regular."

> **Verdadero.** Un lenguaje es regular (tipo 3) si existe **alguna** gramática regular que lo genere; que G sea de tipo 2 no impide que exista otra G' de tipo 3 con L(G') = L(G).
> Ejemplo: G = < {a, b}, {S, A, B}, S, { S ::= AB, A ::= aA | a, B ::= bB | b } > es CFG (S ::= AB no es regular) y L(G) = { aⁿbᵐ / n, m ≥ 1 } = L(a⁺b⁺).
> G' = < {a, b}, {S, B}, S, { S ::= aS | aB, B ::= bB | b } > es regular y L(G') = L(G).
> ∴ L(G) es regular aunque G no lo sea.

**Versión coloquial que se lleva 0,25:** "Verdadero, porque una CFG puede generar cosas regulares como a*b*." No define, no da la gramática, no muestra la GR equivalente.

### 6.2 "Señalar la verdadera / la falsa y justificar"

Marcar la elegida y justificarla como en 6.1. Además conviene **una línea por cada una de las otras** (contraejemplo o motivo). Si el corrector no está de acuerdo con la elegida, esas líneas salvan puntos.

### 6.3 "Definir formalmente" / "definiendo previamente los elementos"

1. Declarar **todos** los objetos con su dominio: "Sea G = < VT, VN, S, P > con VT …, VN …, S ∈ VN, P ⊆ …".
2. Definir los conceptos **intermedios** que usa la definición pedida (para L(G): V, derivación directa, ⇒*).
3. La definición pedida.
4. Una línea de lectura en castellano.

### 6.4 "Dar un autómata y una gramática acordes"

1. **Clasificar** el lenguaje y justificar en una línea ("acorde" = del tipo del lenguaje): regular → AFD + GR; CF no regular → AP + CFG.
2. **Autómata completo:** M = < Q, A, δ, q0, F > (o la 7-upla del AP) con cada componente **enumerado**. δ como tabla o como grafo. Si es un AP, decir modo T o N y si es determinista.
3. **Gramática completa:** G = < VT, VN, S, P > con P enumerado.
4. **Verificación corta:** una palabra que entra (derivación o traza) y una que no.
5. Si hay "ó" entre condiciones: decirlo. La unión hace que el AP sea **no determinista** (elige la rama).

### 6.5 "Obtener la gramática que genera…" (operaciones)

Usar el esquema de §5.10: **condiciones** (VN disjuntos, S nuevo) → **G completa** → **derivación** que justifica → **por qué** cada condición.

### 6.6 "Agregar atributos para…"

1. Gramática base completa.
2. Tabla de atributos (Atributo | En | Clase | Tipo | Significado).
3. Tabla de reglas (Regla gramatical | Regla semántica), **una fila por producción**, incluidas las que no hacen nada.
4. Condición en la raíz (o donde corresponda) con ¡ … !.
5. **Árbol decorado** de una cadena aceptada y, si hay tiempo, de una rechazada.
6. Indicar explícitamente qué atributos son sintetizados y cuáles heredados.

### 6.7 "Demostrar que no es regular" (lema del bombeo)

1. Suponer que L es regular. Entonces ∃ n ∈ ℕ tal que ∀ω ∈ L con |ω| ≥ n, ω = xyz con |xy| ≤ n, |y| ≥ 1 y ∀i ≥ 0: xyⁱz ∈ L.
2. Elegir una ω concreta **que dependa de n**: ω = aⁿbⁿ ∈ L, |ω| = 2n ≥ n.
3. Por |xy| ≤ n, y = aᵏ con k ≥ 1.
4. Con i = 0: xz = aⁿ⁻ᵏbⁿ ∉ L, porque n − k ≠ n.
5. Contradicción ∴ L no es regular.

---

## 7. Coloquial → formal

| Coloquial (resta) | Formal (suma) |
|---|---|
| "La cadena es aceptada" | ω ∈ L(M) ⇔ δ*(q0, ω) ∈ F |
| "El autómata se traba / no tiene a dónde ir" | δ(q, a) no está definida: M es parcialmente especificado |
| "No se puede llegar a ese estado" | q es inaccesible: ∄x ∈ A* / δ*(q0, x) = q |
| "Estado del que no se sale" | q es trampa: q ∉ F ∧ ∀a ∈ A: δ(q, a) = q |
| "Los estados hacen lo mismo" | p ≡ q: ∀x ∈ A* (δ*(p, x) ∈ F ⇔ δ*(q, x) ∈ F) |
| "El AFD más chico" | AFD mínimo: sin inaccesibles y sin pares de estados indistinguibles; único salvo isomorfismo |
| "Las gramáticas generan lo mismo" | G1 ≡ G2 ⇔ L(G1) = L(G2) |
| "Los lenguajes son equivalentes" | No existe: L1 = L2 o L1 ≠ L2 |
| "S se convierte en aab" | S ⇒* aab |
| "El AP vacía la pila" | (q0, ω, z0) ⊢* (q, λ, z0) |
| "El AP termina en un final" | (q0, ω, z0) ⊢* (q, λ, γ), q ∈ F |
| "El atributo sube / baja" | Sintetizado (X.a << …) / heredado (… >> X.a) |
| "La MT escribe y se mueve" | δ(q, c) = (q', h, M), M ∈ {R, L, H} |
| "Es regular porque tiene un AF" | L es regular ⇔ ∃ AFD M / L(M) = L |
| "Hay más de una forma de derivarla" | ∃ ω ∈ L(G) con dos árboles de derivación distintos |
| "No tiene loops, entonces es finito" | Si el grafo de M no tiene **ciclos** alcanzables desde q0 que lleguen a F, L(M) es finito (un bucle es solo un ciclo de longitud 1) |
| "Tiene la misma cantidad de a y b" | \|ω\|ₐ = \|ω\|_b |
| "Termina con b" | ω = xb, x ∈ A* |

---

## 8. Errores de metalenguaje que restan puntos

1. **λ, ∅ y {λ}** usados como si fueran lo mismo.
2. Lenguaje **sin llaves, sin universo o sin dominio** de las variables: "L = aⁿbⁿ".
3. **∈ entre conjuntos** ({a} ∈ A*) o ⊆ entre elemento y conjunto.
4. **δ con una palabra**: δ(q0, ab). Con palabras va δ*.
5. **::= para derivar** o ⇒ para escribir una producción.
6. Gramática **sin los cuatro componentes**: escribir solo P.
7. Autómata **sin F**, sin estado inicial o sin decir el alfabeto.
8. AP con transiciones **sin el tope**: "a / A" en lugar de "a, λ / A". AP sin la carga de z0.
9. **"Lenguajes equivalentes"** o "lenguaje ambiguo".
10. "**El** AFD mínimo es único" sin "salvo isomorfismo (nombres de estados)".
11. Confundir el **tipo de la gramática** con el **tipo del lenguaje**.
12. Usar **"bucle" y "ciclo"** como sinónimos.
13. Mezclar **conceptos de modelos distintos**: hablar de δ o de Q en una **gramática** (Final 20/2/2024, 1.c).
14. Atributos **sin clase** (no decir si es sintetizado o heredado) o con la condición en un nodo recursivo, donde se evalúa muchas veces.
15. **Justificar un "verdadero" con un ejemplo** y un "falso" con un argumento vago, sin contraejemplo concreto.
16. Indistinguibilidad o equivalencia definidas **con símbolos** en lugar de con palabras.

## 9. Checklist antes de entregar

- [ ] Cada V/F arranca con el veredicto y tiene definición formal + contraejemplo concreto o argumento general.
- [ ] Cada gramática tiene sus 4 componentes; cada AF sus 5; cada AP sus 7 (con la carga de z0); cada MT sus 6.
- [ ] Cada lenguaje está escrito con llaves, universo y dominio de las variables.
- [ ] Usé δ* con palabras, ⇒* para derivar, ::= solo en P.
- [ ] En las operaciones con gramáticas puse VN disjuntos y S nuevo, y expliqué por qué.
- [ ] En los atributos están las dos tablas, la clase de cada atributo y un árbol decorado.
- [ ] Cada autómata dice si es determinista, completamente especificado (AF) y el modo de aceptación (AP).

---

## 10. Ejercicios

> ✏️ **Probalo.** Reescribí con formalismos: "Un estado es inaccesible si no hay forma de llegar a él."

<details>
<summary>Respuesta</summary>
<p>Sea M = &lt; Q, A, δ, q0, F &gt; un AF. q ∈ Q es inaccesible ⇔ ∄ x ∈ A* / δ*(q0, x) = q. Para un AFND: ∀x ∈ A*: q ∉ δ*(q0, x).</p>
</details>

> ✏️ **Probalo.** ¿Qué está mal en "L(G) = { ω / S ::= ω }"?

<details>
<summary>Respuesta</summary>
<p>Dos cosas. Falta el universo: ω ∈ VT* (si no, entran formas sentenciales con no terminales). Y ::= es una producción, no una derivación: lo correcto es S ⇒* ω (cero o más pasos). Bien: L(G) = { ω ∈ VT* / S ⇒* ω }.</p>
</details>

> ✏️ **Probalo.** Definí formalmente "el AP es determinista".

<details>
<summary>Respuesta</summary>
<p>Sea AP = &lt; AE, AP, z0, Q, q0, F, δ &gt;. Es determinista ⇔ ∀q ∈ Q, ∀z ∈ AP: (1) ∀a ∈ AE ∪ {λ}: |δ(q, a, z)| ≤ 1, y (2) δ(q, λ, z) ≠ ∅ ⇒ ∀a ∈ AE: δ(q, a, z) = ∅. En palabras: en cada configuración hay a lo sumo un movimiento posible.</p>
</details>

> ✏️ **Probalo.** Escribí formalmente la condición de "M es completamente especificado" y la de "q es trampa", y explicá por qué un AFD completamente especificado y mínimo tiene **a lo sumo un** estado trampa.

<details>
<summary>Respuesta</summary>
<p>Completamente especificado: ∀q ∈ Q, ∀a ∈ A, δ(q, a) está definida (δ es total). q trampa: q ∉ F ∧ ∀a ∈ A: δ(q, a) = q.</p>
<p>Si t1 y t2 son trampas, ∀x ∈ A*: δ*(t1, x) = t1 ∉ F y δ*(t2, x) = t2 ∉ F. Entonces ∀x (δ*(t1, x) ∈ F ⇔ δ*(t2, x) ∈ F) se cumple con los dos lados falsos: t1 ≡ t2. En un AFD mínimo no hay dos estados distintos indistinguibles ∴ t1 = t2.</p>
</details>

# U2.6 — Equivalencia entre ER, AF y GR

> **Unidad:** U2 Lenguajes regulares · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** Apunte `LR.pdf` (p. 1) · Apunte `ER GR.pdf` · Recorte `Varios LR Jurado.pdf` = Jurado §4.10 (pp. 55–65)

## Introducción

Las tres descripciones de los lenguajes regulares son **equivalentes**: todo lenguaje descrito por una ER se reconoce con un AF y se genera con una GR, y viceversa. El apunte lo resume como un ciclo de conversiones:

```
        ER ──(construcción por operaciones)──► AF
        ▲                                       │
        │ (sistema de ecuaciones                │ (estado = VN,
        │  + regla de Arden)                    │  transición = producción)
        │                                       ▼
        └──────────────────────────────────── GR
```

En los parciales esto se pide todo el tiempo: "dado L, dar AFD **y** gramática", "escribir la GR **y** la ER que corresponden al AF", "¿la ER dada corresponde al lenguaje del autómata? Justificar" (1P 2023).

## ER → AF (construcción por operaciones)

Como las ER se definen recursivamente, el AF se arma igual: un autómata para cada caso base y un esquema de ensamblado para cada operación (Jurado Fig. 4.13, p. 59). Todos los esquemas producen un AFND-λ con **un** inicial y **un** final:

```
∅     :  →(q1)        (qf)                sin transiciones
λ     :  →((q1))                          inicial y final
a     :  →(q1) ──a──► ((qf))

α|β   :  nuevo q0 ──λ──► [Mα] ──λ──► nuevo qf
                 └─λ──► [Mβ] ──λ──┘

αβ    :  [Mα] ──λ (de qf1 a q2)──► [Mβ]

α*    :  nuevo q0 ──λ──► [Mα] ──λ──► nuevo qf
             │            ▲   │           ▲
             │            └─λ─┘ (de qf1 a q1: repetir)
             └──────────λ─────────────────┘ (cero veces)
```

**En la práctica** casi nunca hace falta aplicar el esquema completo, que genera muchas λ: se arma un AFND chico leyendo la ER de izquierda a derecha, con un bucle por cada clausura y bifurcaciones en las uniones. Después se determiniza y se minimiza.

**Ejemplo (P2 Ej. 10a).** a\*ba\*ab\*:

| δ | a | b |
|---|---|---|
| → q0 | {q0} | {q1} |
| q1 | {q1, q2} | ∅ |
| \* q2 | ∅ | {q2} |

<p align="center"><img src="../img/eq-p210a.svg" alt="Grafo eq-p210a"></p>

q0 lee a\*, la b obligatoria lleva a q1, q1 lee a\* y "adivina" la a obligatoria hacia q2, y q2 lee b\*. Es un AFND (q1 con a tiene dos opciones).

> 📘 **ER → AFD directo (Jurado p. 59, método de las posiciones).** Se numeran los símbolos de la ER, se agrega # al final y se calcula para cada posición el conjunto **siguiente**. Cada estado del AFD es un conjunto de posiciones, y son finales los que contienen la posición de #. Para (a|b)\*abb da directamente el AFD de 4 estados. No está en el apunte, pero es del libro.

## AF ⇄ GR (lineal por derecha)

La correspondencia es directa (Jurado §4.10.3): **cada estado es un no terminal y cada transición una producción.**

**AF → GR** (requisito del apunte: el AF **no** debe tener transiciones λ; si las tiene, primero se eliminan determinizando):

| En el AF | En la GR (lineal por derecha) |
|---|---|
| estado inicial q0 | símbolo inicial S |
| transición p –a→ q | **P ::= aQ** |
| q ∈ F | **Q ::= λ** (cátedra) |
| alternativa sin λ (Jurado) | por cada p –a→ q con q ∈ F, agregar **P ::= a**; si q0 ∈ F, agregar S ::= λ |

**GR → AF** (el apunte pide que la GR no tenga producciones con varios terminales juntos: si hay A ::= abB, primero se parte con un no terminal intermedio):

| En la GR | En el AF |
|---|---|
| S | estado inicial |
| A ::= aB | transición A –a→ B |
| A ::= a | transición A –a→ **Z**, con Z un estado final nuevo |
| A ::= λ | A es final |

Una GR suele dar un **AFND**: A ::= aB | a genera dos transiciones con a. Hay que determinizar si piden AFD.

**Ejemplo AF → GR.** AFD de "termina en 01" (U2.3): A –0→ B, A –1→ A, B –0→ B, B –1→ C, C –0→ B, C –1→ A, F = {C}.

<p align="center"><img src="../img/afd-01.svg" alt="Grafo afd-01"></p>

```
Cátedra:  A ::= 0B | 1A          Jurado:  A ::= 0B | 1A
          B ::= 0B | 1C                   B ::= 0B | 1C | 1
          C ::= 0B | 1A | λ               C ::= 0B | 1A
```

**Ejemplo GR → AF (P2 Ej. 9a).** S ::= aS | bB | b, B ::= cC, C ::= aS:

| δ | a | b | c |
|---|---|---|---|
| → S | {S} | {B, Z} | ∅ |
| B | ∅ | ∅ | {C} |
| C | {S} | ∅ | ∅ |
| \* Z | ∅ | ∅ | ∅ |

<p align="center"><img src="../img/eq-p29a.svg" alt="Grafo eq-p29a"></p>

Es un AFND: S con b va a B o a Z. El lenguaje es (a|bca)\*b.

> 📘 **Gramáticas lineales por izquierda (Jurado p. 63).** Para GLI → AF se invierten los roles: el **estado final** es S, se agrega un **inicial nuevo** P, A ::= a da P –a→ A, A ::= Ba da B –a→ A y S ::= λ da P –λ→ S. AF → GLI es la vuelta (si hay varios finales, cada transición B –a→ A con A final da A ::= Ba **y** S ::= Ba).

> ✏️ **Probalo.** Escribí la GR del AFD de "|w|ₐ par" sobre {a, b}: P –a→ I, P –b→ P, I –a→ P, I –b→ I, P inicial y final.

<p align="center"><img src="../img/eq-par-a.svg" alt="Grafo eq-par-a"></p>

| δ | a | b |
|---|---|---|
| → \* P | I | P |
| I | P | I |

<details>
<summary>Respuesta</summary>
<p>P ::= aI | bP | λ, I ::= aP | bI.
(Sin λ, a lo Jurado: P ::= aI | bP | b | λ, I ::= aP | bI | a. Se mantiene P ::= λ porque P es inicial y final.)</p>
</details>

## GR → ER y AF → ER: sistema de ecuaciones

El apunte lo llama **sistema de sustitución**. Cada no terminal (o cada estado) se convierte en una **incógnita** que representa "las cadenas que se generan desde ahí" (o "las que llevan de ese estado a un final").

**Paso 1: producciones → ecuaciones.** Se reemplaza ::= por = y | por la unión:
- A ::= aB | bC | c pasa a ser A = aB | bC | c.
- Desde un AF: Xᵢ = Σ aXⱼ por cada transición qᵢ –a→ qⱼ, más λ si qᵢ ∈ F.

**Paso 2: resolver con la regla de Arden** (Jurado Teo. 4.1, *regla de inferencia*):

```
Si  X = S·X | T   y  λ ∉ L(S),   entonces   X = S* T
```

Se aplica cada vez que una incógnita aparece en su propio lado derecho, y después se sustituye en las demás ecuaciones. La ER buscada es la de S (o la de X₀).

**Ejemplo (apunte `ER GR.pdf`).** P2 = {S ::= 1B | 0, B ::= 0B | 1C, C ::= c | λ}:
1. C = c | λ = [c]
2. B = 0B | 1C. Por Arden (S = 0, T = 1C): B = 0\*1C = 0\*1[c]
3. S = 1B | 0 = **10\*1[c] | 0** ✓ (coincide con el apunte)

**Ejemplo (Jurado Ej. 4.7, AF → ER).** AFD con q0 –b→ q0, q0 –a→ q1, q1 –a→ q0, q1 –b→ q1, F = {q1}:

<p align="center"><img src="../img/eq-j47.svg" alt="Grafo eq-j47"></p>

| δ | a | b |
|---|---|---|
| → q0 | q1 | q0 |
| \* q1 | q0 | q1 |


```
X0 = bX0 | aX1
X1 = aX0 | bX1 | λ
```
(Jurado escribe X0 = bX0 + aX1 + a, sumando "a" porque a lleva a un final; es redundante si X1 incluye λ.)

1. En X1, Arden con S = b: X1 = b\*(aX0 | λ)
2. Sustituir en X0: X0 = bX0 | ab\*aX0 | ab\* = (b | ab\*a)X0 | ab\*
3. Arden con S = b | ab\*a: **X0 = (b | ab\*a)\* ab\***

Es el lenguaje de las cadenas con un número **impar** de a's.

> ✏️ **Probalo.** ER de P3 = {S ::= 1B | 0, B ::= 0B | 1C | 0, C ::= c | λ} *(el ejercicio que deja el apunte)*.

<details>
<summary>Respuesta</summary>
<p>C = [c]. B = 0B | 1[c] | 0, y por Arden B = 0*(1[c] | 0). S = 1B | 0 = <strong>10*(1[c] | 0) | 0</strong>.
Chequeo: 1000 = 1·00·0 ✓ (por la nueva alternativa B ::= 0); 101c = 1·0·1c ✓.</p>
</details>

> 📘 **Método de las funciones recursivas Rᵏᵢⱼ (Jurado p. 57).** Rᵏᵢⱼ son las cadenas que van de qᵢ a qⱼ pasando solo por q₁…qₖ, con Rᵏᵢⱼ = Rᵏ⁻¹ᵢⱼ | Rᵏ⁻¹ᵢₖ(Rᵏ⁻¹ₖₖ)\*Rᵏ⁻¹ₖⱼ. Es algorítmico pero largo; en el examen conviene el sistema de ecuaciones.

## Errores frecuentes

- Aplicar Arden a X = SX | T con λ ∈ L(S) → la regla exige λ ∉ L(S). Si no se cumple, la solución no es única.
- Escribir X = XS | T (incógnita a la izquierda) y aplicar X = S\*T → para GLI la forma es X = XS | T ⇒ **X = TS\***.
- Pasar un AF con transiciones λ a GR sin eliminarlas → hay que determinizar primero (o tratar A –λ→ B como A ::= B y después limpiar).
- Olvidar que A ::= a lleva a un estado final **nuevo**, no a A.
- Dar la ER de un AF sin verificarla con un par de cadenas (una aceptada y una rechazada).

## Puntos clave

- ER → AF: un esquema por operación (Thompson); en la práctica, AFND directo y después determinizar.
- AF ⇄ GR: estado = VN, transición p –a→ q = P ::= aQ, final = Q ::= λ.
- GR/AF → ER: ecuaciones + Arden: X = SX | T, λ ∉ S ⇒ X = S\*T.
- Las tres formas describen exactamente los lenguajes regulares.

---

## Ejercitación

### E1

Construí un AF para cada ER: a) b((aab\*|a⁴)b)\*a b) (00|(1|01)(11|0)\*10)\* *(P2 Ej. 10b, d)*

<details>
<summary>Respuesta - E1</summary>
<p>a) AFND: q0 –b→ q1. Desde q1, el bloque ((aab*|aaaa)b) vuelve a q1: rama 1 q1 –a→ r1 –a→ r2, r2 –b→ r2, r2 –b→ q1; rama 2 q1 –a→ s1 –a→ s2 –a→ s3 –a→ s4 –b→ q1. Al final q1 –a→ qf (final).
b) Un estado central C (inicial y final) por la clausura externa: C –0→ x –0→ C (rama 00). Rama 2: C –1→ M y C –0→ y –1→ M (el prefijo 1|01), M –1→ z –1→ M y M –0→ M (el bucle (11|0)*), M –1→ w –0→ C (el sufijo 10).
Los dos son AFND (en a: q1 con a tiene dos opciones; en b: C con 0 tiene dos opciones). Para AFD, determinizar.</p>
<p><strong>a)</strong></p>
<p align="center"><img src="../img/eq-e1a.svg" alt="Grafo eq-e1a"></p>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td></td>
<td>{q1}</td>
</tr>
<tr>
<td>q1</td>
<td>{r1, s1, qf}</td>
<td></td>
</tr>
<tr>
<td>r1</td>
<td>{r2}</td>
<td></td>
</tr>
<tr>
<td>r2</td>
<td></td>
<td>{r2, q1}</td>
</tr>
<tr>
<td>s1</td>
<td>{s2}</td>
<td></td>
</tr>
<tr>
<td>s2</td>
<td>{s3}</td>
<td></td>
</tr>
<tr>
<td>s3</td>
<td>{s4}</td>
<td></td>
</tr>
<tr>
<td>s4</td>
<td></td>
<td>{q1}</td>
</tr>
<tr>
<td>* qf</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>b)</strong></p>
<p align="center"><img src="../img/eq-e1b.svg" alt="Grafo eq-e1b"></p>
<table>
<thead>
<tr>
<th>δ</th>
<th>0</th>
<th>1</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ * C</td>
<td>{x, y}</td>
<td>{M}</td>
</tr>
<tr>
<td>x</td>
<td>{C}</td>
<td></td>
</tr>
<tr>
<td>M</td>
<td>{M}</td>
<td>{z, w}</td>
</tr>
<tr>
<td>y</td>
<td></td>
<td>{M}</td>
</tr>
<tr>
<td>z</td>
<td></td>
<td>{M}</td>
</tr>
<tr>
<td>w</td>
<td>{C}</td>
<td></td>
</tr>
</tbody>
</table>
</details>

### E2

GR equivalentes a: a) a | bc b) a⁺b | a c) 01\*0 | 11\* *(P2 Ej. 7)*

<details>
<summary>Respuesta - E2</summary>
<p>a) S ::= a | bB, B ::= c
b) S ::= aA | a, A ::= aA | b. (a⁺b es aA con A que lee a* y termina en b; la alternativa a sola es S ::= a.)
c) S ::= 0A | 1B, A ::= 1A | 0, B ::= 1B | λ. (11* = 1 seguido de 1*.)
Chequeo b): aab → S → aA → aaA → aab ✓. ab ✓. a ✓. b ✗ ✓.</p>
</details>

### E3

Transformá en ER por sustitución: M ::= aN | bH | bK, N ::= λ | bN, H ::= aK, K ::= λ | aH | aK. *(P2 Ej. 18a)*

<details>
<summary>Respuesta - E3</summary>
<p>N = bN | λ, así que N = b*.
K = aH | aK | λ y H = aK, así que K = aaK | aK | λ = (aa | a)K | λ = (a|aa)*, que es a*.
H = aK = aa* = a⁺.
M = aN | bH | bK = ab* | ba⁺ | ba* = <strong>ab* | ba*</strong> (porque ba⁺ ⊆ ba*).</p>
</details>

### E4

Dado el AF (Jurado 4.4, primer autómata) sobre {a, b}: A –a→ {B, D}, B –a→ C, B –λ→ A, D –b→ A, con A inicial y C, D finales. Escribí una GLD equivalente (sin transiciones λ) y su ER.

<p align="center"><img src="../img/eq-e4.svg" alt="Grafo eq-e4"></p>

| δ | a | b | λ |
|---|---|---|---|
| → A | {B, D} |  |  |
| B | {C} |  | {A} |
| \* D |  | {A} |  |
| \* C |  |  |  |

<details>
<summary>Respuesta - E4</summary>
<p>Primero se eliminan las λ determinizando. Clau(B) = {B, A}; las demás clausuras son unitarias.</p>
<ul>
<li>{A} –a→ Clau({B, D}) = {A, B, D} =: X (final, contiene D). {A} –b→ ∅.</li>
<li>X –a→ {B, D} ∪ {C} ∪ … = {A, B, C, D} =: Y (final). X –b→ Clau({A}) = {A}.</li>
<li>Y –a→ Y, Y –b→ {A}.</li>
</ul>
<p>Minimizando: X ≡ Y (los dos finales y con las mismas transiciones por bloque). Queda el AFD mínimo A –a→ X, X –a→ X, X –b→ A, con X final (más un sumidero para A –b→).
GLD: <strong>A ::= aX, X ::= aX | bA | λ</strong>.
ER por ecuaciones: X = aX | bA | λ, así que X = a*(bA | λ); A = aX = aa*(bA | λ) = aa*bA | aa*. Por Arden: <strong>A = (aa*b)*aa* = a(a | ba)*</strong>.
Son las cadenas que empiezan y terminan con a y no tienen bb. Chequeo: aba ✓, abba ✗, ab ✗.</p>
<p><strong>AFD mínimo</strong> (parcial, sin el sumidero):</p>
<p align="center"><img src="../img/eq-e4-min.svg" alt="Grafo eq-e4-min"></p>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ A</td>
<td>X</td>
<td></td>
</tr>
<tr>
<td>* X</td>
<td>X</td>
<td>A</td>
</tr>
</tbody>
</table>
</details>

### E5

¿La ER a | b\*(a|b) corresponde al lenguaje del AFD con q0 –a→ q1, q0 –b→ q0, q1 –a,b→ q2, q2 –a,b→ q2, F = {q1}? Justificá. *(estilo 1P 2023)*

<p align="center"><img src="../img/eq-e5.svg" alt="Grafo eq-e5"></p>

| δ | a | b |
|---|---|---|
| → q0 | q1 | q0 |
| \* q1 | q2 | q2 |
| q2 | q2 | q2 |

<details>
<summary>Respuesta - E5</summary>
<p>El AFD acepta b*a: b's en q0 y una a final para llegar a q1. Después de q1 cualquier símbolo lleva al sumidero q2.
La ER a | b*(a|b) incluye <strong>b</strong> (b* = λ, (a|b) = b), y b no es aceptada por el AFD (termina en q0 ∉ F). <strong>No corresponde.</strong> La ER correcta es <strong>b*a</strong>.</p>
</details>

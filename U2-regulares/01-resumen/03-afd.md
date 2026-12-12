# U2.3 — Autómatas finitos deterministas

> **Unidad:** U2 Lenguajes regulares · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** Apunte `Material AF.pdf` (p. 1) · Recorte `AF Jurado 2.pdf` = Jurado §4.1–4.4 (pp. 39–43) · *Adicional:* Alfonseca et al. §3.6 (p. 75)

## Introducción

Un **autómata finito (AF)** es una máquina abstracta que lee una cadena símbolo a símbolo, cambia de estado según lo que lee y, al terminar, responde una sola cosa: **acepta o rechaza**. Su única memoria es el **estado actual**, y como hay finitos estados solo puede recordar una cantidad **acotada** de información sobre lo que leyó. Esa limitación es exactamente la de los lenguajes regulares: puede contar módulo n o recordar los últimos k símbolos, pero no puede contar sin cota (por eso no reconoce aⁿbⁿ). En el compilador, los AF implementan el **analizador léxico**.

Según cómo funcionan, los AF son **deterministas (AFD)**, **no deterministas (AFND)** y **no deterministas con transiciones λ (AFND-λ)**. Los tres reconocen exactamente los lenguajes regulares (U2.4).

## Definición de AFD

Un **AFD** es una quíntupla (apunte `Material AF.pdf`):

```
M = < Q, A, δ, q0, F >
  Q              conjunto finito (no vacío) de estados
  A              alfabeto de entrada
  δ : Q × A → Q  función de transición
  q0 ∈ Q         estado inicial
  F ⊆ Q          conjunto de estados de aceptación
```

**Determinista** significa que desde cada estado, para cada símbolo, hay **a lo sumo un** estado siguiente (δ es una función), y no hay transiciones λ.

> ⚠️ **Diferencias con Jurado.** Jurado escribe AFD = (Σ, Q, f, q0, F) y exige F ≠ ∅ (p. 40). La cátedra no lo exige: un AFD con F = ∅ es válido y acepta ∅.

### Función de transición extendida δ\*

δ lee un símbolo. Para cadenas se extiende recursivamente:

```
δ*(q, λ)  = q
δ*(q, aω) = δ*( δ(q, a), ω )        a ∈ A, ω ∈ A*
```

**Lenguaje aceptado:** L(M) = { ω ∈ A\* / δ\*(q0, ω) ∈ F }.

Dos AF M y M' son **equivalentes** (M ≡ M') si L(M) = L(M'). Para eso tienen que estar definidos sobre el mismo alfabeto (Jurado Def. 4.4).

## Representación: tabla y diagrama

Jurado §4.3 muestra el mismo AFD de las dos maneras. A = {a, b}, Q = {p, q, r}, q0 = p, F = {q}:

| δ | a | b |
|---|---|---|
| → p | q | r |
| \* q | q | r |
| r | r | r |

→ marca el inicial (hay uno solo) y \* los de aceptación (puede haber varios).

<p align="center"><img src="../img/afd-amas.svg" alt="Grafo afd-amas"></p>

Acepta **a⁺**: las cadenas no vacías formadas solo por a's. Cualquier b lleva a r, de donde no se sale.

**Ejemplo de δ\*:** δ\*(p, aab) = δ\*(q, ab) = δ\*(q, b) = δ\*(r, λ) = r ∉ F, así que aab ∉ L(M).

## Completamente especificado, estado muerto y sumidero

Un AFD es **completamente especificado** (completo) si δ está definida **para todo par** (q, a) ∈ Q × A. Si falta alguna transición es **parcialmente especificado** (incompleto). Leer un símbolo sin transición definida equivale a **rechazar** (Jurado p. 41).

Para completar un AFD se agrega un **estado sumidero** (estado de error, "trampa"): no es de aceptación, recibe todas las transiciones que faltaban y tiene un bucle con todos los símbolos. Jurado lo llama **estado muerto**: *un estado que no es de aceptación y del que no sale ninguna transición hacia otro estado* (p. 41). En el ejemplo de arriba, r es un estado muerto.

¿Por qué importa? Completar no cambia el lenguaje, pero **es imprescindible para calcular el complemento** (U2.7): si se intercambian finales y no finales en un AFD incompleto, las cadenas que "se caían" siguen rechazadas en vez de pasar a aceptarse. Varios parciales piden "construir el AFD **completamente especificado**" o "¿qué estados podrían quitarse para que sea parcialmente especificado?" (1P 2024): la respuesta es **el sumidero** y sus transiciones.

> ✏️ **Probalo.** AFD parcial sobre {a, b}: q0 –a→ q1, q1 –b→ q0, F = {q0}. ¿Qué lenguaje acepta? Completalo.

<p align="center"><img src="../img/afd-ab-parcial.svg" alt="Grafo afd-ab-parcial"></p>

<details>
<summary>Respuesta</summary>
<p>Acepta (ab)*. Para completarlo se agrega el sumidero s con q0 –b→ s, q1 –a→ s y s –a,b→ s. El lenguaje no cambia.</p>
<p align="center"><img src="../img/afd-ab-completo.svg" alt="Grafo afd-ab-completo"></p>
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
<td>→ * q0</td>
<td>q1</td>
<td>s</td>
</tr>
<tr>
<td>q1</td>
<td>s</td>
<td>q0</td>
</tr>
<tr>
<td>s</td>
<td>s</td>
<td>s</td>
</tr>
</tbody>
</table>
</details>

## Estados inalcanzables y estados que no aportan

Hay dos maneras de que un estado "no participe" del reconocimiento de ninguna cadena aceptada:

| Tipo | Definición | ¿Se puede llegar desde q0? | ¿Se puede llegar a F desde él? |
|---|---|---|---|
| **Inalcanzable** (inaccesible) | No existe ω con δ\*(q0, ω) = q | ❌ | puede que sí |
| **Muerto / sumidero / no co-alcanzable** | Desde q no se llega nunca a F | puede que sí | ❌ |

Jurado define un **autómata conexo** como uno en el que todos los estados son accesibles desde q0 (Def. 4.1), y la **parte conexa** como el conjunto de estados accesibles (Def. 4.2). Jurado también distingue **minimizar** (fundir estados equivalentes, U2.5) de **simplificar** (eliminar estados muertos o inaccesibles) (p. 43).

**Final 4/8/25, consigna 3:** *"Si en un AFD hay estados que no participan del proceso de reconocimiento de ninguna cadena del lenguaje, significa que el autómata tiene estados inalcanzables"* → **Falso.** Un estado puede no participar por ser **inalcanzable**, pero también por ser **muerto** (alcanzable, pero sin camino a un final), como el sumidero de un AFD completo. Ejemplo: en el AFD de a⁺ de arriba, r es alcanzable (con b) y no participa en ninguna cadena aceptada.

> ✏️ **Probalo.** AFD con Q = {0,1,2,3}, q0 = 0, F = {1}: δ(0,a) = 1, δ(1,a) = 1, δ(0,b) = 2, δ(2,a) = 2, δ(3,a) = 1. ¿Cuáles estados son inalcanzables y cuáles muertos?

<p align="center"><img src="../img/afd-inal.svg" alt="Grafo afd-inal"></p>

| δ | a | b |
|---|---|---|
| → 0 | 1 | 2 |
| \* 1 | 1 |  |
| 2 | 2 |  |
| 3 | 1 |  |

<details>
<summary>Respuesta</summary>
<p><strong>Inalcanzable: 3</strong> (nadie llega a 3). <strong>Muerto: 2</strong> (se llega con b, pero desde 2 solo se va a 2, que no es final). Ninguno de los dos participa en las cadenas aceptadas, que son a⁺.</p>
</details>

## Diseño de AFD

Diseñar un AFD es decidir **qué hay que recordar** de lo leído. Cada estado es una "situación" y hace falta un estado por cada situación distinguible.

**Técnica 1: contar módulo n.** Para condiciones como "|w|ₐ par" o "|w| múltiplo de 3", los estados son los restos.

**Técnica 2: recordar el sufijo relevante.** Para "contiene / no contiene la subcadena x", los estados representan **cuánto del patrón x ya se leyó**.

**Ejemplo (P2 Ej. 11a).** Palabras sobre {a, b} que **no contienen aaa**. Estados: q0 = el sufijo no termina en a, q1 = termina en exactamente una a, q2 = termina en aa, q3 = ya apareció aaa (sumidero).

| δ | a | b |
|---|---|---|
| → \* q0 | q1 | q0 |
| \* q1 | q2 | q0 |
| \* q2 | q3 | q0 |
| q3 | q3 | q3 |

<p align="center"><img src="../img/afd-noaaa.svg" alt="Grafo afd-noaaa"></p>

La b "resetea" el conteo. Chequeo: aabaa termina en q2 (aceptada); baaab llega a q3 (rechazada).

**Técnica 3: combinar condiciones (autómata producto).** Si hay que cumplir dos condiciones independientes, los estados son **pares** (estado de la cond. 1, estado de la cond. 2). Esta es la construcción de la intersección (U2.7).

**Ejemplo.** |w|ₐ par **y** |w|_b par. Los estados son (paridad de a, paridad de b): 00, 01, 10, 11. Con a se cambia el primer bit y con b el segundo. Inicial y final: 00.

| δ | a | b |
|---|---|---|
| → \* 00 | 10 | 01 |
| 01 | 11 | 00 |
| 10 | 00 | 11 |
| 11 | 01 | 10 |

<p align="center"><img src="../img/afd-pares.svg" alt="Grafo afd-pares"></p>

> ⚠️ En P2 Ej. 11d la condición es |w|ₐ = 2n y |w|_b = 2m con **n, m ∈ ℕ = {1, 2, …}**: hacen falta **al menos 2 a's y al menos 2 b's**. Cambia el AFD (hay que distinguir "0 a's" de "2 o más pares"). Leé siempre las cotas.

**Técnica 4: aritmética con restos.** Para "número binario divisible por 3", el estado es el resto r. Leer un bit c lleva a (2r + c) mod 3:

| δ | 0 | 1 |
|---|---|---|
| → \* r0 | r0 | r1 |
| r1 | r2 | r0 |
| r2 | r1 | r2 |

<p align="center"><img src="../img/afd-mod3.svg" alt="Grafo afd-mod3"></p>

**Checklist para cerrar un diseño:**
1. ¿Cada estado tiene una "descripción" en palabras? (P2 Ej. 8 pide justamente eso.)
2. ¿Probaste al menos 2 cadenas aceptadas y 2 rechazadas, incluidos λ y los casos borde?
3. ¿Es completamente especificado si te lo piden? ¿Hace falta sumidero?
4. ¿Se puede minimizar? (U2.5)

> ✏️ **Probalo.** AFD sobre {0, 1} para las cadenas que terminan en 01.

<details>
<summary>Respuesta</summary>
<p>Estados según cuánto de &quot;01&quot; está al final: A = nada, B = termina en 0, C = termina en 01 (final).</p>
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
<td>→ A</td>
<td>B</td>
<td>A</td>
</tr>
<tr>
<td>B</td>
<td>B</td>
<td>C</td>
</tr>
<tr>
<td>* C</td>
<td>B</td>
<td>A</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/afd-01.svg" alt="Grafo afd-01"></p>
<p>Chequeo: 1101 → A, A, B, C ✓. 010 → B, C, B ✗ ✓.</p>
</details>

## Errores frecuentes

- "Si no está definida la transición, el AF se queda en el mismo estado" → **no**: se rechaza la cadena.
- Calcular el complemento intercambiando finales en un AFD **incompleto** → primero hay que completar con sumidero.
- "Estado que no participa = inalcanzable" → también puede ser muerto (Final 4/8/25).
- Olvidar λ: si q0 ∈ F, λ ∈ L(M).
- Diseñar un AFD con un estado por cadena en vez de por **situación** → autómatas enormes o infinitos.

## Puntos clave

- AFD: M = <Q, A, δ, q0, F>, δ : Q × A → Q. L(M) = {ω / δ\*(q0, ω) ∈ F}.
- Completo = δ total; se completa con un sumidero no final.
- Inalcanzable ≠ muerto: los dos son "inútiles" pero por motivos distintos.
- Diseño = elegir qué recordar: restos (contar módulo n), prefijo del patrón (subcadenas), pares (condiciones combinadas).

---

## Ejercitación

### E1

Dado el AF de la Práctica 2 (Ej. 8), con estados q0 (inicial y final), q1, q2, q3, transiciones con 1 entre q0 ↔ q1 y q2 ↔ q3, y con 0 entre q0 ↔ q2 y q1 ↔ q3: ¿qué cadenas acepta y qué representa cada estado?

<details>
<summary>Respuesta - E1</summary>
<p>Es el autómata de paridades. Con 1 se cambia la paridad de unos y con 0 la de ceros:</p>
<ul>
<li>q0: cantidad <strong>par</strong> de 0's y <strong>par</strong> de 1's (inicial y final).</li>
<li>q1: par de 0's, impar de 1's.</li>
<li>q2: impar de 0's, par de 1's.</li>
<li>q3: impar de 0's, impar de 1's.
Acepta las cadenas con <strong>cantidad par de 0's y par de 1's</strong> (incluida λ).</li>
</ul>
<p align="center"><img src="../img/afd-paridad01.svg" alt="Grafo afd-paridad01"></p>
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
<td>→ * q0</td>
<td>q2</td>
<td>q1</td>
</tr>
<tr>
<td>q2</td>
<td>q0</td>
<td>q3</td>
</tr>
<tr>
<td>q1</td>
<td>q3</td>
<td>q0</td>
</tr>
<tr>
<td>q3</td>
<td>q1</td>
<td>q2</td>
</tr>
</tbody>
</table>
</details>

### E2

AFD completamente especificado para las cadenas sobre {a, b} con **exactamente dos** b's.

<details>
<summary>Respuesta - E2</summary>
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
<td>→ s0</td>
<td>s0</td>
<td>s1</td>
</tr>
<tr>
<td>s1</td>
<td>s1</td>
<td>s2</td>
</tr>
<tr>
<td>* s2</td>
<td>s2</td>
<td>s3</td>
</tr>
<tr>
<td>s3</td>
<td>s3</td>
<td>s3</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/afd-dosb.svg" alt="Grafo afd-dosb"></p>
<p>s_k = &quot;leí k b's&quot;, y s3 = &quot;más de dos&quot; (sumidero). Chequeo: abab → s2 ✓. bbb → s3 ✗ ✓.</p>
</details>

### E3

AFD sobre {a, b} para las palabras de cinco símbolos que contienen **como mínimo dos** a's. *(P2 Ej. 11c)*

<details>
<summary>Respuesta - E3</summary>
<p>Hay que recordar (longitud leída, cantidad de a's hasta 2). Los estados son (ℓ, k) con ℓ ∈ {0..5} y k ∈ {0,1,2}, más un sumidero para longitud &gt; 5. Final: (5, 2).
Transiciones: (ℓ, k) –a→ (ℓ+1, min(k+1, 2)) y (ℓ, k) –b→ (ℓ+1, k), para ℓ &lt; 5; (5, k) –a,b→ sumidero.
Se pueden podar los estados inalcanzables y los que ya no llegan a (5, 2). Por ejemplo, (4, 0) no puede llegar a 2 a's con un solo símbolo más, así que es equivalente al sumidero (U2.5).
Chequeo: aabbb → (5,2) ✓. abbbb → (5,1) ✗ ✓. aaaaaa → sumidero ✗ ✓.</p>
<p>Ya podado: (ℓ,k) se escribe &quot;ℓ,k&quot; y sum es el sumidero, que absorbe (4,0), (5,0), (5,1) y la longitud &gt; 5. Son 12 estados útiles + sumidero = 13.</p>
<p align="center"><img src="../img/afd-e3-cinco.svg" alt="Grafo afd-e3-cinco"></p>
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
<td>→ 0,0</td>
<td>1,1</td>
<td>1,0</td>
</tr>
<tr>
<td>1,1</td>
<td>2,2</td>
<td>2,1</td>
</tr>
<tr>
<td>1,0</td>
<td>2,1</td>
<td>2,0</td>
</tr>
<tr>
<td>2,1</td>
<td>3,2</td>
<td>3,1</td>
</tr>
<tr>
<td>2,0</td>
<td>3,1</td>
<td>3,0</td>
</tr>
<tr>
<td>2,2</td>
<td>3,2</td>
<td>3,2</td>
</tr>
<tr>
<td>3,1</td>
<td>4,2</td>
<td>4,1</td>
</tr>
<tr>
<td>3,0</td>
<td>4,1</td>
<td>sum</td>
</tr>
<tr>
<td>3,2</td>
<td>4,2</td>
<td>4,2</td>
</tr>
<tr>
<td>4,1</td>
<td>5,2</td>
<td>sum</td>
</tr>
<tr>
<td>sum</td>
<td>sum</td>
<td>sum</td>
</tr>
<tr>
<td>4,2</td>
<td>5,2</td>
<td>5,2</td>
</tr>
<tr>
<td>* 5,2</td>
<td>sum</td>
<td>sum</td>
</tr>
</tbody>
</table>
</details>

### E4

V o F, justificando: "Si un AFD no tiene estados inalcanzables, entonces todos sus estados participan del reconocimiento de alguna cadena del lenguaje".

<details>
<summary>Respuesta - E4</summary>
<p><strong>Falso.</strong> Puede tener estados <strong>muertos</strong>. El AFD completo de a⁺ (p –a→ q, p –b→ r, q –a→ q, q –b→ r, r –a,b→ r) no tiene inalcanzables, pero r no participa en ninguna cadena aceptada.</p>
<p align="center"><img src="../img/afd-amas.svg" alt="Grafo afd-amas"></p>
</details>

### E5

AFD que acepte los números binarios (palabras sobre {0, 1}, se admiten ceros a la izquierda) que son **múltiplos de 3**. Hacé la traza para 110 y 111.

<details>
<summary>Respuesta - E5</summary>
<p>Estados = resto módulo 3. δ(r, c) = (2r + c) mod 3. Inicial y final: r0.</p>
<p align="center"><img src="../img/afd-mod3.svg" alt="Grafo afd-mod3"></p>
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
<td>→ * r0</td>
<td>r0</td>
<td>r1</td>
</tr>
<tr>
<td>r1</td>
<td>r2</td>
<td>r0</td>
</tr>
<tr>
<td>r2</td>
<td>r1</td>
<td>r2</td>
</tr>
</tbody>
</table>
<p>110 (= 6): r0 –1→ r1 –1→ r0 –0→ r0 ✓ (acepta).
111 (= 7): r0 –1→ r1 –1→ r0 –1→ r1 ✗ (rechaza: 7 mod 3 = 1).
Ojo: este AFD acepta λ. Si se pide excluirla, se agrega un estado inicial no final que con 0 o 1 se comporta como r0.</p>
</details>

### E6

V o F, justificando: "Si un AF no contiene bucles, el lenguaje que reconoce es finito". *(Coloquio 2025)*

<details>
<summary>Respuesta - E6</summary>
<p><strong>Falso.</strong> Un <strong>bucle</strong> es una transición de un estado a sí mismo. Un AF puede no tener bucles y sí tener <strong>ciclos</strong> entre varios estados (q0 –a→ q1 –b→ q0), y con eso el lenguaje es infinito: (ab)* en este caso. Lo correcto: L(M) es infinito ⇔ existe un ciclo en algún camino de q0 a un estado final.</p>
<p align="center"><img src="../img/afd-ab-parcial.svg" alt="Grafo afd-ab-parcial"></p>
</details>

# U2.4 — AFND, AFND-λ y determinización

> **Unidad:** U2 Lenguajes regulares · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** Apunte `Material AF.pdf` (pp. 1–2) · Recorte `AF Jurado 2.pdf` = Jurado §4.6–4.9 (pp. 47–55) · *Adicional:* Alfonseca et al. §3.3–3.4 (pp. 68–73)

## Introducción

El no determinismo permite que, desde un estado y con un símbolo, el autómata pase a **varios** estados a la vez, o a ninguno, o que cambie de estado **sin leer nada** (transición λ). No es una máquina más potente: **AFD, AFND y AFND-λ reconocen exactamente los mismos lenguajes**. Lo que da es **comodidad de diseño**: un AFND suele ser mucho más chico y más fácil de construir (por ejemplo a partir de una ER, U2.6). El precio aparece al implementarlo: hay que **determinizarlo** con la construcción de subconjuntos, y el AFD resultante puede tener hasta 2^|Q| estados.

## AFND

Un **AFND** es M = <Q, A, δ, q0, F> igual que un AFD, salvo la transición (apunte):

```
δ ⊆ Q × A × Q          (relación de transición)
o equivalentemente
δ : Q × A → P(Q)       (a cada par le asigna un CONJUNTO de estados, posiblemente ∅)
```

**Lenguaje aceptado:** una cadena es aceptada si **existe al menos un** camino que la consume entera y termina en un estado final:

```
L(M) = { ω ∈ A* / δ*(q0, ω) ∩ F ≠ ∅ }
```

donde δ\*(q, ω) es el **conjunto** de estados alcanzables desde q leyendo ω.

Un AFD es un caso particular de AFND en el que |δ(q, a)| = 1 para todo q, a (Jurado p. 49). Por eso AFD ⊆ AFND como máquinas, aunque tienen el mismo poder.

**Ejemplo.** AFND para las cadenas sobre {a, b} que **terminan en ab**: el autómata "adivina" cuándo empieza el ab final.

| δ | a | b |
|---|---|---|
| → q0 | {q0, q1} | {q0} |
| q1 | ∅ | {q2} |
| \* q2 | ∅ | ∅ |

<p align="center"><img src="../img/afnd-ab.svg" alt="Grafo afnd-ab"></p>

Con aab: q0 –a→ {q0,q1} –a→ {q0,q1} –b→ {q0,q2}, y {q0,q2} ∩ F ≠ ∅, así que acepta. Hubo caminos que "murieron" (q1 –a→ ∅): no importa, alcanza con que **uno** llegue.

## AFND-λ y clausura-λ

Un **AFND-λ** admite además **transiciones λ**, que cambian de estado sin consumir entrada:

```
δ ⊆ Q × (A ∪ {λ}) × Q        o        δ : Q × (A ∪ {λ}) → P(Q)
```

Jurado lo define como (Σ, Q, f, q0, F, T), con T una relación aparte para las transiciones λ (p. 48).

La herramienta clave es la **clausura-λ** (apunte; Jurado Def. 4.5): el conjunto de estados alcanzables desde q usando **solo transiciones λ**, incluido el propio q.

```
Clau({q})          = { q' ∈ Q / (q, q') ∈ V* }    V* = cierre reflexivo-transitivo de las λ-transiciones
Clau({q1,…,qn})    = ⋃ Clau({qi})
```

Algoritmo (Jurado Alg. 4.2): arrancar con {q} y agregar los destinos λ de los estados que ya están en el conjunto, hasta que no cambie.

> ✏️ **Probalo.** λ-transiciones: p→q, q→r, r→p, s→r. Calculá Clau(p) y Clau(s).

<details>
<summary>Respuesta</summary>
<p>Clau(p) = {p, q, r} (p→q→r→p: hay un ciclo, pero se para al no agregar nada nuevo).
Clau(s) = {s, r, p, q}.</p>
</details>

## AFND → AFD (construcción de subconjuntos)

**Idea:** el AFD simula al AFND "en paralelo". Cada estado del AFD es el **conjunto** de estados en los que podría estar el AFND.

Construcción del apunte (`Material AF.pdf`):

| AFND | AFD |
|---|---|
| Q | estados ⊆ P(Q) (solo los alcanzables) |
| q0 | {q0} |
| F | { P ⊆ Q / P ∩ F ≠ ∅ } |
| δ | δ'({q1,…,qn}, a) = ⋃ δ(qi, a) |

**Procedimiento práctico** (solo se generan los subconjuntos alcanzables):
1. Arrancar con {q0}.
2. Para cada conjunto nuevo P y cada símbolo a, calcular δ'(P, a) = unión de los destinos con a.
3. Si aparece un conjunto nuevo, agregarlo a la lista. Repetir hasta que no aparezcan más.
4. Son finales los conjuntos que contienen **algún** estado final del AFND.
5. Si aparece ∅, es el **sumidero** del AFD.

**Ejemplo.** El AFND de "termina en ab":

| δ' | a | b |
|---|---|---|
| → {q0} | {q0, q1} | {q0} |
| {q0, q1} | {q0, q1} | {q0, q2} |
| \* {q0, q2} | {q0, q1} | {q0} |

<p align="center"><img src="../img/afd-ab-subc.svg" alt="Grafo afd-ab-subc"></p>

3 estados en lugar de los 2³ = 8 posibles: solo se generan los alcanzables.

## AFND-λ → AFD

Es la misma construcción, pero **aplicando la clausura** en dos lugares (apunte; Jurado p. 52):

| AFND-λ | AFD |
|---|---|
| q0 | **Clau({q0})** |
| F | { P / P ∩ F ≠ ∅ } |
| δ | δ'(P, a) = **Clau**( ⋃_{q ∈ P} δ(q, a) ) |

Es decir: **mover con a y después clausurar**. Como el estado inicial ya está clausurado, cada estado del AFD es un conjunto "cerrado" por λ.

**Ejemplo.** AFND-λ de a\*b\*: q0 –a→ q0, q0 –λ→ q1, q1 –b→ q1, F = {q1}.

<p align="center"><img src="../img/afndl-ab.svg" alt="Grafo afndl-ab"></p>

| δ | a | b | λ |
|---|---|---|---|
| → q0 | {q0} |  | {q1} |
| \* q1 |  | {q1} |  |

- Inicial: Clau(q0) = {q0, q1}. Es **final** porque contiene q1, y eso refleja que λ ∈ a\*b\*.
- δ'({q0,q1}, a) = Clau({q0}) = {q0, q1}.
- δ'({q0,q1}, b) = Clau({q1}) = {q1}.
- δ'({q1}, b) = {q1}; δ'({q1}, a) = ∅ (sumidero).

| δ' | a | b |
|---|---|---|
| → \* {q0,q1} | {q0,q1} | {q1} |
| \* {q1} | ∅ | {q1} |
| ∅ | ∅ | ∅ |

<p align="center"><img src="../img/afd-ab-clau.svg" alt="Grafo afd-ab-clau"></p>

> ✏️ **Probalo.** AFND-λ: A –1→ B, A –λ→ B, B –0→ {A, C}, C –0→ F, C –1→ B, F –λ→ A, F –1→ B. Inicial A, final F. Calculá el estado inicial del AFD y δ'(inicial, 0). *(P2 Ej. 16a)*

<p align="center"><img src="../img/afndl-p216a.svg" alt="Grafo afndl-p216a"></p>

| δ | 0 | 1 | λ |
|---|---|---|---|
| → A |  | {B} | {B} |
| B | {A, C} |  |  |
| C | {F} | {B} |  |
| \* F |  | {B} | {A} |

<details>
<summary>Respuesta</summary>
<p>Inicial: Clau(A) = {A, B}.
δ'({A,B}, 0) = Clau(δ(A,0) ∪ δ(B,0)) = Clau(∅ ∪ {A, C}) = Clau({A}) ∪ Clau({C}) = {A, B} ∪ {C} = <strong>{A, B, C}</strong>.
La construcción completa está en la guía (05-guia-tp.md, Ej. 16).</p>
</details>

## Simulación y complejidad

Jurado §4.8 da los algoritmos de simulación: para un AFD se recorre la cadena con **un** estado actual. Para un AFND se mantiene un **conjunto** S: S = Clau(q0) y, por cada símbolo c, S = Clau(δ(S, c)). Se acepta si S ∩ F ≠ ∅. Simular un AFND sin determinizarlo es exactamente "hacer la construcción de subconjuntos sobre la marcha" para una sola cadena.

El AFD de subconjuntos puede tener hasta **2^|Q|** estados (Jurado p. 52) y **no tiene por qué ser mínimo**: después de determinizar conviene minimizar (U2.5). Es el paso típico de parcial: "AFND-λ → AFD mínimo completamente especificado, paso a paso" (1P 2022, 2023).

## Errores frecuentes

- Olvidar clausurar el **estado inicial** en AFND-λ → se pierden cadenas (sobre todo λ).
- Clausurar antes de mover y no después → el orden correcto es **mover con a y después clausurar** (el conjunto de partida ya está clausurado).
- Marcar como finales solo los conjuntos que son **iguales** a F → son finales los que **intersecan** a F.
- Generar los 2^|Q| subconjuntos → solo hacen falta los alcanzables desde el inicial.
- Olvidar el ∅ cuando piden AFD completamente especificado: ∅ es el sumidero.
- Pensar que el no determinismo agrega poder en AF → no lo agrega (en AP sí, U3.2).

## Puntos clave

- AFND: δ : Q × A → P(Q). Acepta si **algún** camino termina en F.
- AFND-λ: además transiciones λ. Clau(q) = estados alcanzables por λ (incluye q).
- Subconjuntos: inicial Clau(q0); δ'(P, a) = Clau(⋃ δ(q, a)); finales: P ∩ F ≠ ∅.
- AFD ≡ AFND ≡ AFND-λ en poder; el AFD puede tener 2^|Q| estados y hay que minimizarlo después.

---

## Ejercitación

### E1

AFND (sin λ) sobre {0, 1} para las cadenas cuyo **antepenúltimo** símbolo es 1. Determinizalo e indicá cuántos estados tiene el AFD.

<details>
<summary>Respuesta - E1</summary>
<p>AFND: p –0,1→ p, p –1→ q, q –0,1→ r, r –0,1→ s, F = {s}. &quot;Adivina&quot; el 1 que está 3 lugares antes del final.
Al determinizar, cada estado del AFD es {p} ∪ (un subconjunto de {q, r, s}), y los 8 subconjuntos son alcanzables: el AFD recuerda los <strong>últimos 3 símbolos</strong>. Tiene <strong>8 estados</strong> (2³), y son finales los que contienen s (4 de ellos). Es el ejemplo clásico de crecimiento exponencial: con &quot;el n-ésimo desde el final&quot; el AFD mínimo tiene 2ⁿ estados.</p>
<p><strong>AFND:</strong></p>
<p align="center"><img src="../img/afnd-e1.svg" alt="Grafo afnd-e1"></p>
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
<td>→ p</td>
<td>{p}</td>
<td>{p, q}</td>
</tr>
<tr>
<td>q</td>
<td>{r}</td>
<td>{r}</td>
</tr>
<tr>
<td>r</td>
<td>{s}</td>
<td>{s}</td>
</tr>
<tr>
<td>* s</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>AFD de subconjuntos (8 estados):</strong></p>
<p align="center"><img src="../img/afd-e1-8.svg" alt="Grafo afd-e1-8"></p>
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
<td>→ {p}</td>
<td>{p}</td>
<td>{p, q}</td>
</tr>
<tr>
<td>{p, q}</td>
<td>{p, r}</td>
<td>{p, q, r}</td>
</tr>
<tr>
<td>{p, r}</td>
<td>{p, s}</td>
<td>{p, q, s}</td>
</tr>
<tr>
<td>{p, q, r}</td>
<td>{p, r, s}</td>
<td>{p, q, r, s}</td>
</tr>
<tr>
<td>* {p, s}</td>
<td>{p}</td>
<td>{p, q}</td>
</tr>
<tr>
<td>* {p, q, s}</td>
<td>{p, r}</td>
<td>{p, q, r}</td>
</tr>
<tr>
<td>* {p, r, s}</td>
<td>{p, s}</td>
<td>{p, q, s}</td>
</tr>
<tr>
<td>* {p, q, r, s}</td>
<td>{p, r, s}</td>
<td>{p, q, r, s}</td>
</tr>
</tbody>
</table>
</details>

### E2

Dado el AFND (Jurado 4.2): p –0→ {q, s}, p –1→ {q}, q –1→ {q}, s –1→ {p}; finales q y s. Obtené el AFD.

<p align="center"><img src="../img/afnd-e2.svg" alt="Grafo afnd-e2"></p>

| δ | 0 | 1 |
|---|---|---|
| → p | {q, s} | {q} |
| \* q |  | {q} |
| \* s |  | {p} |

<details>
<summary>Respuesta - E2</summary>
<table>
<thead>
<tr>
<th>δ'</th>
<th>0</th>
<th>1</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ {p}</td>
<td>{q,s}</td>
<td>{q}</td>
</tr>
<tr>
<td>* {q,s}</td>
<td>∅</td>
<td>{p,q}</td>
</tr>
<tr>
<td>* {q}</td>
<td>∅</td>
<td>{q}</td>
</tr>
<tr>
<td>* {p,q}</td>
<td>{q,s}</td>
<td>{q}</td>
</tr>
<tr>
<td>∅</td>
<td>∅</td>
<td>∅</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/afd-e2.svg" alt="Grafo afd-e2"></p>
<p>Cálculos: δ'({q,s}, 1) = δ(q,1) ∪ δ(s,1) = {q} ∪ {p} = {p,q}. δ'({p,q}, 0) = {q,s} ∪ ∅ = {q,s}. δ'({p,q}, 1) = {q} ∪ {q} = {q}.
Minimizando (U2.5): {p,q} se comporta igual que {p} en las transiciones, pero es final y {p} no, así que son distinguibles con λ. El AFD ya es mínimo con 5 estados (contando el sumidero).</p>
</details>

### E3

V o F, justificando: "Todo AFND con n estados tiene un AFD equivalente con exactamente 2ⁿ estados".

<details>
<summary>Respuesta - E3</summary>
<p><strong>Falso.</strong> 2ⁿ es una <strong>cota superior</strong>: el AFD tiene <strong>a lo sumo</strong> 2ⁿ estados (los subconjuntos alcanzables). En el ejemplo de &quot;termina en ab&quot; hay 3 estados con n = 3.</p>
</details>

### E4

AFND-λ: Q0 –λ→ {Q1, Q2}; Q1 –0→ Q3; Q2 –0→ Q4; Q3 –λ→ Q7; Q3 –1→ Q5; Q4 –0→ Q4; Q4 –1→ Q6; Q5 –1→ Q5. Finales Q5 y Q6. Calculá el AFD. *(P2 Ej. 16b)*

<p align="center"><img src="../img/afndl-e4.svg" alt="Grafo afndl-e4"></p>

| δ | 0 | 1 | λ |
|---|---|---|---|
| → Q0 |  |  | {Q1, Q2} |
| Q1 | {Q3} |  |  |
| Q2 | {Q4} |  |  |
| Q3 |  | {Q5} | {Q7} |
| Q4 | {Q4} | {Q6} |  |
| Q7 |  |  |  |
| \* Q5 |  | {Q5} |  |
| \* Q6 |  |  |  |

<details>
<summary>Respuesta - E4</summary>
<p>Clausuras: Clau(Q0) = {Q0,Q1,Q2}; Clau(Q3) = {Q3,Q7}; el resto son unitarias.</p>
<table>
<thead>
<tr>
<th>δ'</th>
<th>0</th>
<th>1</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ A = {Q0,Q1,Q2}</td>
<td>B = {Q3,Q4,Q7}</td>
<td>∅</td>
</tr>
<tr>
<td>B = {Q3,Q4,Q7}</td>
<td>C = {Q4}</td>
<td>D = {Q5,Q6}</td>
</tr>
<tr>
<td>C = {Q4}</td>
<td>C</td>
<td>E = {Q6}</td>
</tr>
<tr>
<td>* D = {Q5,Q6}</td>
<td>∅</td>
<td>F = {Q5}</td>
</tr>
<tr>
<td>* E = {Q6}</td>
<td>∅</td>
<td>∅</td>
</tr>
<tr>
<td>* F = {Q5}</td>
<td>∅</td>
<td>F</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/afd-e4.svg" alt="Grafo afd-e4"></p>
<p>Cálculos: δ'(A, 0) = Clau({Q3} ∪ {Q4}) = {Q3,Q7,Q4}. δ'(B, 1) = Clau({Q5} ∪ {Q6}) = {Q5,Q6}. Q7 no tiene transiciones: es un estado sin salida.
Lenguaje: 01⁺ (por Q1→Q3→Q5) ∪ 00*01 = 0⁺1 (por Q2→Q4→Q6). En total: 01⁺ ∪ 0⁺1.</p>
</details>

### E5

¿Por qué en un AFND-λ el estado inicial del AFD es Clau(q0) y no {q0}? Dá un ejemplo donde usar {q0} produzca un error.

<details>
<summary>Respuesta - E5</summary>
<p>Porque antes de leer el primer símbolo el AFND-λ ya puede estar en cualquier estado alcanzable por λ desde q0. Ejemplo: q0 –λ→ q1, con q1 final y sin más transiciones. L = {λ}. Con {q0} como inicial, el AFD no sería final en el inicio y <strong>rechazaría λ</strong>. Con Clau(q0) = {q0, q1}, que interseca F, acepta λ correctamente.</p>
<p align="center"><img src="../img/afndl-e5.svg" alt="Grafo afndl-e5"></p>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
<th>λ</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td></td>
<td></td>
<td>{q1}</td>
</tr>
<tr>
<td>* q1</td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
</details>

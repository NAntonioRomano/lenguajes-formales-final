# U2.7 — Propiedades de los lenguajes regulares

> **Unidad:** U2 Lenguajes regulares · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** Apunte `LR.pdf` (pp. 1–2) · Apunte `Propiedades_LR.pdf` (cap. 4) · Recorte `Varios LR Jurado.pdf` = Jurado §4.11 (pp. 65–69)

## Introducción

Saber que un lenguaje es regular tiene dos consecuencias prácticas. Primero, se pueden **combinar** lenguajes regulares (unir, intersecar, complementar…) y el resultado **sigue siendo regular**: son las **propiedades de cierre**, y vienen con una construcción concreta del autómata o la ER del resultado. Segundo, hay **límites**: lenguajes que ningún AF puede reconocer, y el **lema del bombeo** sirve para demostrarlo. En los exámenes aparece como "obtener el AF/GR de L1 ∩ L2, L1 − L2, L1·L2" y como V/F del tipo "el complemento de L es del mismo tipo que L".

## Propiedades de cierre

Si L1 y L2 son regulares, también lo son (apunte `LR.pdf`):

| Operación | Construcción |
|---|---|
| **Unión** L1 ∪ L2 | ER: α1 \| α2. AF: nuevo inicial con λ a los dos iniciales |
| **Concatenación** L1·L2 | ER: α1α2. AF: λ de cada final de M1 al inicial de M2 (los finales de M1 dejan de ser finales) |
| **Clausura** L\*, L⁺ | ER: α\*, α⁺. AF: λ de los finales al inicial, y aceptar λ en L\* |
| **Complemento** A\* − L | AFD **completamente especificado**: intercambiar F por Q − F |
| **Intersección** L1 ∩ L2 | De Morgan: L1 ∩ L2 = ¬(¬L1 ∪ ¬L2), o el **autómata producto** |
| **Diferencia** L1 − L2 | L1 ∩ ¬L2 |
| **Inverso** Lᴿ | Invertir los lados derechos de la GR: una GLD de L pasa a ser una GLI de Lᴿ |
| **Homomorfismo** h(L) | Reemplazar cada símbolo por su imagen en la ER (`Propiedades_LR.pdf`) |

Además: **todo lenguaje finito es regular** (la ER es la unión de sus palabras), y **no todo subconjunto de un lenguaje regular es regular**: {aⁿbⁿ} ⊆ a\*b\*, y a\*b\* es regular mientras que aⁿbⁿ no lo es (apunte `LR.pdf`, p. 2).

### Complemento: por qué hace falta el AFD completo

Si M = <Q, A, δ, q0, F> es un AFD **completamente especificado**, M' = <Q, A, δ, q0, Q − F> reconoce A\* − L(M): cada cadena termina en exactamente un estado, así que se acepta en M' si y solo si se rechaza en M.

**Trampa:** si M es **incompleto**, las cadenas que se "caen" (sin transición) se rechazan en M **y también en M'**, cuando deberían aceptarse en el complemento. Por eso primero se completa con un sumidero, que pasa a ser **final** en M'. Tampoco funciona con un **AFND**: hay que determinizar antes.

### Intersección: autómata producto

Se simulan los dos AFD **en paralelo**: el estado es el par (p, q) y se acepta si **ambos** aceptan (`Propiedades_LR.pdf`, p. 50).

```
Q = Q1 × Q2      q0 = (q01, q02)      δ((p,q), a) = (δ1(p,a), δ2(q,a))
F = F1 × F2      (para la unión: F = (F1 × Q2) ∪ (Q1 × F2))
```

**Ejemplo.** L1 = |w|ₐ par (estados P, I) y L2 = termina en b (estados x = no, y = sí):

| δ | a | b |
|---|---|---|
| → (P,x) | (I,x) | (P,y) |
| \* (P,y) | (I,x) | (P,y) |
| (I,x) | (P,x) | (I,y) |
| (I,y) | (P,x) | (I,y) |

<p align="center"><img src="../img/lr-prod.svg" alt="Grafo lr-prod"></p>

Final: (P, y), con cantidad par de a's y terminada en b. Cambiando solo el conjunto F del mismo producto se obtienen la unión ((P,·) o (·,y)), la diferencia L1 − L2 = (P, x), etc.

> ✏️ **Probalo.** Con el mismo producto, ¿cuál es el conjunto de finales para L2 − L1?

<details>
<summary>Respuesta</summary>
<p>L2 − L1 = termina en b <strong>y</strong> cantidad <strong>impar</strong> de a's, así que F = {(I, y)}.</p>
</details>

### Operaciones con gramáticas regulares (P2 Ej. 19)

Con G1 = <VT, VN1, S1, P1> y G2 = <VT, VN2, S2, P2>, **VN1 ∩ VN2 = ∅** (siempre renombrar antes):

| Operación | Gramática general (tipo 2) | ¿Es regular? Cómo dejarla regular |
|---|---|---|
| L1 ∪ L2 | S ::= S1 \| S2 | S ::= S1 es redenominación. Para que quede GR: copiar en S las alternativas de S1 y de S2 |
| L1·L2 | S ::= S1S2 | **No** (dos VN). En G1 reemplazar cada A ::= a por A ::= aS2, y cada A ::= λ por las alternativas de S2 |
| L1\* | S ::= S1S \| λ | **No**. Agregar A ::= aS1 por cada A ::= a de G1, y S ::= λ |

La construcción de la columna del medio es la de **U3.1** y vale para cualquier CFG: es la del Final 4/8/25 [(L1 ∪ L2)\*] y del Final 14/7/25 [L1·L2·L3].

**Ejemplo.** G1: S1 ::= aS1 | b (a\*b) y G2: S2 ::= cS2 | c (c⁺). Para L1·L2 en forma regular: S1 ::= aS1 | bS2, S2 ::= cS2 | c, que genera a\*bc⁺ ✓.

## Lema del bombeo

### La idea, sin fórmulas

Un AFD tiene **memoria finita**: solo "sabe" en qué estado está, y tiene n estados. Mirá qué pasa cuando lee una cadena de **n símbolos o más**:

1. Leyendo n símbolos pasa por **n + 1 estados** (contando el inicial).
2. Pero hay solo n estados distintos, así que **alguno se repite**. Es el principio del palomar: n + 1 palomas en n agujeros.
3. Volver a un estado en el que ya estuvo significa que recorrió un **rulo** (un ciclo).
4. Un rulo se puede recorrer **0, 1, 2 o las veces que quieras**: cuando termina de dar la vuelta, el AFD está exactamente en el mismo estado y **no tiene forma de saber cuántas vueltas dio**.

Entonces, si la cadena original se aceptaba, también se aceptan la cadena **sin el rulo** y la cadena **con el rulo repetido**. A eso se le llama "bombear".

<p align="center"><img src="../img/bombeo-ciclo.svg" alt="Camino con un rulo: u lleva hasta p, v es el rulo, w sigue hasta el final"></p>

La cadena queda partida en tres pedazos, z = **u v w**:
- **u**: lo que se lee hasta llegar por primera vez al estado que se repite (p).
- **v**: el rulo, que sale de p y vuelve a p. **No puede ser vacío**, porque algo hay que leer para dar la vuelta.
- **w**: lo que falta para llegar al final.

**Ejemplo concreto.** El AFD de **ab\*c** y la cadena z = abbc:

<p align="center"><img src="../img/bombeo-abc.svg" alt="AFD de ab*c"></p>

El recorrido es q0 –a→ **q1** –b→ **q1** –b→ q1 –c→ q2. q1 se repite enseguida, así que u = a, v = b (el rulo) y w = bc. Bombeando:

| i (vueltas al rulo) | u vⁱ w | ¿∈ ab\*c? |
|---|---|---|
| 0 | a · · bc = abc | ✓ |
| 1 | a · b · bc = abbc | ✓ (la original) |
| 2 | a · bb · bc = abbbc | ✓ |
| 3 | a · bbb · bc = abbbbc | ✓ |

Todas siguen en el lenguaje. **En un lenguaje regular, toda cadena larga tiene un rulo así.**

### ¿Para qué sirve? Para cazar lenguajes que NO son regulares

El lema dice: *"si L es regular, entonces toda cadena larga de L se puede bombear sin salirse de L"*. Dado vuelta (el contrarrecíproco):

> Si encuentro **una** cadena larga de L que **no se puede bombear** sin salirse de L, entonces L **no es regular**.

**Intuición con aⁿbⁿ.** Para aceptar aⁿbⁿ, el autómata tendría que **acordarse de cuántas a leyó** para después pedir la misma cantidad de b. Pero si n es más grande que la cantidad de estados, mientras lee las a **repite un estado**, o sea que da un rulo de a's. Como el AFD no sabe cuántas vueltas dio, aceptaría también la cadena con una vuelta más: más a's que b's. El AFD "se olvida" de lo que contó dentro del rulo. Por eso no existe ningún AFD para aⁿbⁿ.

### El enunciado formal

📘 **Lema 4.1 (Jurado p. 65).** Si L es regular, existe una constante n > 0 tal que **toda** z ∈ L con |z| ≥ n se puede descomponer como z = uvw con:
1. |v| ≥ 1 — *el rulo lee algo.*
2. |uv| ≤ n — *el rulo aparece dentro de los primeros n símbolos* (con n símbolos ya se repitió un estado).
3. ∀ i ≥ 0: uvⁱw ∈ L — *se puede dar cualquier cantidad de vueltas.*

n es, en el fondo, la **cantidad de estados** del AFD. Como no conocés ese AFD (¡estás probando que no existe!), **no sabés cuánto vale n**.

**Uso: solo para demostrar que un lenguaje NO es regular** (por el absurdo). Que un lenguaje cumpla el lema **no** prueba que sea regular.

### Cómo se usa: un juego de 4 jugadas contra un adversario

| Jugada | Quién | Qué hace |
|---|---|---|
| 1 | Adversario | Elige n. **Vos no sabés cuánto vale**: trabajás con "n" como letra. |
| 2 | **Vos** | Elegís una cadena z ∈ L con \|z\| ≥ n, escrita **en función de n** (por ejemplo aⁿbⁿ). |
| 3 | Adversario | Parte z = uvw como quiera, respetando \|uv\| ≤ n y \|v\| ≥ 1. **Tenés que ganarle a todas las particiones posibles.** |
| 4 | **Vos** | Elegís un i (0, 2, 3…) tal que uvⁱw ∉ L. |

Si ganás la jugada 4 **contra cualquier partición**, llegaste a una contradicción: L no es regular.

💡 **El truco está en la jugada 2.** La condición |uv| ≤ n te dice que v está **dentro de los primeros n símbolos**. Si elegís z de forma que los primeros n símbolos sean todos iguales (por ejemplo n a's), entonces **v está hecho solo de a's, sí o sí**, y la jugada 3 deja de importar: el adversario tiene una sola opción en la práctica.

### Ejemplo paso a paso: L = {aᵏbᵏ / k ≥ 0} no es regular (📘 Jurado Ej. 4.13)

**Primero, con un número para verlo.** Supongamos que el adversario elige n = 3 (en la prueba real no lo sabés; esto es solo para entender). Elegimos z = aaabbb. Con |uv| ≤ 3 y |v| ≥ 1, el adversario tiene **6 particiones posibles**, y en **todas** v queda dentro de las a:

| u | v | w | uv²w (i = 2) | ¿∈ L? |
|---|---|---|---|---|
| λ | a | aabbb | aaaabbb | ✗ (4 a, 3 b) |
| λ | aa | abbb | aaaaabbb | ✗ |
| λ | aaa | bbb | aaaaaabbb | ✗ |
| a | a | abbb | aaaabbb | ✗ |
| a | aa | bbb | aaaaabbb | ✗ |
| aa | a | bbb | aaaabbb | ✗ |

Ninguna partición sobrevive: bombear agrega a's sin agregar b's.

**Ahora la prueba de verdad, con n genérico:**
1. Supongamos que L es regular, con constante n.
2. Elegimos **z = aⁿbⁿ** ∈ L, con |z| = 2n ≥ n.
3. Sea cual sea la partición, |uv| ≤ n obliga a que u y v estén **dentro de las primeras n a's**. Entonces v = aʲ con j ≥ 1.
4. Con i = 2: uv²w = aⁿ⁺ʲbⁿ. Tiene **más a's que b's**, así que ∉ L.
5. **Contradicción: L no es regular.** ∎

📘 Jurado analiza también las particiones con v en las b's o entre a's y b's. Usando la condición |uv| ≤ n, el único caso posible es v = aʲ, y la prueba queda más corta.

### Bombear "para abajo" (i = 0)

A veces agregar vueltas **no** saca la cadena del lenguaje, y lo que sirve es **sacar el rulo** (i = 0). Ejemplo: L = {aⁱbʲ / i > j} con z = aⁿ⁺¹bⁿ. Si bombeás con i = 2 agregás a's, y la cadena sigue cumpliendo i > j: no sirve. Con **i = 0** sacás a's y quedan **n + 1 − j ≤ n** a's para n b's: ya no hay más a's que b's, así que ∉ L. La prueba completa está en el E3 de esta ejercitación.

**Regla práctica:** si la condición es "**igual**", casi siempre sirve i = 2. Si es "**mayor que**", probá con i = 0.

### Errores típicos con el bombeo

- **Elegir n vos** ("sea n = 3"). n es del adversario; el ejemplo con números es solo para entender.
- **Elegir vos la partición** ("tomo v = a"). La partición es del adversario: hay que ganar **para todas**.
- **Elegir una z que no depende de n** (por ejemplo z = aabb). Tiene que valer |z| ≥ n para un n que no conocés.
- **Olvidar que i puede ser 0.**
- **Usar el lema para probar que L SÍ es regular.** No sirve: hay lenguajes no regulares que igual se bombean. Para probar que es regular, construí un AF, una ER o una GR.

> ⚠️ **Lenguaje finito ≠ no regular.** L = {aⁿbⁿ / n fijo} o {aⁿbⁿ / n ≤ 1000} es **finito, y entonces regular** (apunte `LR.pdf`). El bombeo no se contradice: basta con tomar la constante mayor que la palabra más larga, y el "∀ z con |z| ≥ n" queda vacío.

> ✏️ **Probalo.** ¿Qué z elegirías para probar que L = {0ⁿ10ⁿ / n ≥ 0} no es regular? ¿Qué i?

<details>
<summary>Respuesta</summary>
<p>z = 0ⁿ10ⁿ. Con |uv| ≤ n, v = 0ʲ (j ≥ 1) está antes del 1. Con i = 0 queda 0ⁿ⁻ʲ10ⁿ, que tiene distinta cantidad de 0's a cada lado del 1, así que ∉ L.</p>
</details>

## Propiedades de decisión

Sobre un AFD M con n estados se pueden decidir algorítmicamente (`Propiedades_LR.pdf` §4.1.4):

| Pregunta | Cómo se decide |
|---|---|
| ¿w ∈ L(M)? | Simular M sobre w |
| ¿L(M) = ∅? | ¿Hay algún estado final alcanzable desde q0? (búsqueda en el grafo) |
| ¿L(M) es infinito? | ¿Hay un **ciclo** en algún camino de q0 a un final? Equivale a: ¿acepta alguna cadena con n ≤ \|w\| < 2n? |
| ¿L(M1) = L(M2)? | Minimizar y comparar, o el método de la unión de Jurado (U2.5) |

## Clasificar un lenguaje

Para "clasificarlo según la jerarquía de Chomsky" (todos los 1.º parciales):
- Si se puede reconocer con un **AF** (memoria acotada: contar módulo n, contar hasta una cota fija, recordar sufijos), es **tipo 3**. Dar el AFD o la GR alcanza para justificar.
- Si requiere **comparar cantidades sin cota** entre dos bloques (aⁿbⁿ, aʳbᑫ con r = q + z…), **no es regular**. Probablemente es **tipo 2** y se reconoce con un AP (U3).
- Atención con las condiciones que **parecen** de conteo pero son acotadas o modulares: m = 2t con t = k % 2 toma solo los valores 0 o 2, y eso es regular.

## Errores frecuentes

- Complementar un AFD incompleto o un AFND intercambiando finales → resultado incorrecto.
- Usar el bombeo para "probar que L es regular" → el lema solo sirve para refutar.
- Elegir una partición uvw concreta en la prueba → la partición la elige el adversario y hay que cubrir todas.
- Concatenar GR con S ::= S1S2 y decir que es GR → no es regular. Hay que "enganchar" S2 en las producciones terminales de G1.
- "Todo subconjunto de un regular es regular" → falso (aⁿbⁿ ⊆ a\*b\*).
- "Un lenguaje infinito no es regular" → a\* es infinito y regular.

## Puntos clave

- Los regulares son cerrados bajo ∪, ·, \*, complemento, ∩, −, inverso y homomorfismo.
- Complemento: AFD completo y F' = Q − F. Intersección: autómata producto con F1 × F2.
- Finito ⇒ regular. Subconjunto de regular ⇏ regular.
- Bombeo: si L es regular, toda z larga se bombea. Se usa por el absurdo para probar que L no es regular.

---

## Ejercitación

### E1

Sean L1 = {0ⁿ1ᵐ / n, m ≥ 0} y L2 = {0ᵏ1²ʲ / k ≥ 0, j ≥ 1}. Dá AF para a) L1 ∩ L2 b) L1 ∪ L2 c) L2·L1 d) L2⁺ *(P2 Ej. 19)*

<details>
<summary>Respuesta - E1</summary>
<p>L1 = 0*1*, L2 = 0*(11)⁺. Observá que <strong>L2 ⊆ L1</strong>.
a) L1 ∩ L2 = L2 = 0*(11)⁺: AFD p –0→ p, p –1→ q, q –1→ r, r –1→ q, F = {r} (más sumidero).
b) L1 ∪ L2 = L1 = 0*1*: AFD s –0→ s, s –1→ t, t –1→ t, F = {s, t}.
c) L2·L1 = 0*(11)⁺0*1*: AFND concatenando con λ del final de L2 al inicial de L1, o directo: AFND p –0→ p, p –1→ q, q –1→ r, r –1→ q, r –λ→ s, s –0→ s, s –1→ t, t –1→ t, F = {s, t}.
d) L2⁺ = (0*(11)⁺)⁺: λ desde r de vuelta a p, F = {r}. Equivale a 0*(11)⁺(0*(11)⁺)*: bloques de 0's y de pares de 1's, terminando en un bloque par de 1's.</p>
<p><strong>a)</strong></p>
<p align="center"><img src="../img/lr-e1a.svg" alt="Grafo lr-e1a"></p>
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
<td>p</td>
<td>q</td>
</tr>
<tr>
<td>q</td>
<td></td>
<td>r</td>
</tr>
<tr>
<td>* r</td>
<td></td>
<td>q</td>
</tr>
</tbody>
</table>
<p><strong>b)</strong></p>
<p align="center"><img src="../img/lr-e1b.svg" alt="Grafo lr-e1b"></p>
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
<td>→ * s</td>
<td>s</td>
<td>t</td>
</tr>
<tr>
<td>* t</td>
<td></td>
<td>t</td>
</tr>
</tbody>
</table>
<p><strong>c)</strong></p>
<p align="center"><img src="../img/lr-e1c.svg" alt="Grafo lr-e1c"></p>
<table>
<thead>
<tr>
<th>δ</th>
<th>0</th>
<th>1</th>
<th>λ</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ p</td>
<td>{p}</td>
<td>{q}</td>
<td></td>
</tr>
<tr>
<td>q</td>
<td></td>
<td>{r}</td>
<td></td>
</tr>
<tr>
<td>r</td>
<td></td>
<td>{q}</td>
<td>{s}</td>
</tr>
<tr>
<td>* s</td>
<td>{s}</td>
<td>{t}</td>
<td></td>
</tr>
<tr>
<td>* t</td>
<td></td>
<td>{t}</td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>d)</strong></p>
<p align="center"><img src="../img/lr-e1d.svg" alt="Grafo lr-e1d"></p>
<table>
<thead>
<tr>
<th>δ</th>
<th>0</th>
<th>1</th>
<th>λ</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ p</td>
<td>{p}</td>
<td>{q}</td>
<td></td>
</tr>
<tr>
<td>q</td>
<td></td>
<td>{r}</td>
<td></td>
</tr>
<tr>
<td>* r</td>
<td></td>
<td>{q}</td>
<td>{p}</td>
</tr>
</tbody>
</table>
</details>

### E2

V o F, justificando: "Si L1 es regular y L2 ⊆ L1, entonces L2 es regular".

<details>
<summary>Respuesta - E2</summary>
<p><strong>Falso.</strong> L1 = a*b* es regular y L2 = {aⁿbⁿ / n ≥ 0} ⊆ L1 no es regular (lema del bombeo).</p>
</details>

### E3

Probá con el lema del bombeo que L = {aⁱbʲ / i > j} no es regular.

<details>
<summary>Respuesta - E3</summary>
<p>Supongamos L regular con constante n. Sea z = aⁿ⁺¹bⁿ ∈ L, con |z| ≥ n. Como |uv| ≤ n, v = aᵏ con k ≥ 1, dentro de las a's.
Tomamos <strong>i = 0</strong> (bombear hacia abajo): uw = aⁿ⁺¹⁻ᵏbⁿ. Como k ≥ 1, la cantidad de a's es n + 1 − k ≤ n, y no es &gt; n, así que uw ∉ L. Contradicción.
(Bombear hacia arriba con i = 2 no sirve: agrega a's y la cadena sigue en L.)</p>
</details>

### E4

Construí el AFD de L = L1 − L2, con L1 = {w ∈ {a,b,c}\* / |w|ₐ par y |w| > 0} y L2 = {w ∈ {a,b,c}\* / en w aparece bb}. *(1P 2024, inciso a)*

<details>
<summary>Respuesta - E4</summary>
<p>L1 − L2 = L1 ∩ ¬L2. Hace falta recordar: paridad de a's (P/I), si ya se leyó algo (para |w| &gt; 0), y el estado de &quot;bb&quot; (n = no termina en b, b1 = termina en una b, X = ya apareció bb).
Estados: 0 = inicial (λ leída), y después (paridad, estado bb). Se rechaza todo lo que pasa por X, que se colapsa en un único sumidero.</p>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
<th>c</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ 0</td>
<td>(I,n)</td>
<td>(P,b1)</td>
<td>(P,n)</td>
</tr>
<tr>
<td>* (P,n)</td>
<td>(I,n)</td>
<td>(P,b1)</td>
<td>(P,n)</td>
</tr>
<tr>
<td>* (P,b1)</td>
<td>(I,n)</td>
<td>X</td>
<td>(P,n)</td>
</tr>
<tr>
<td>(I,n)</td>
<td>(P,n)</td>
<td>(I,b1)</td>
<td>(I,n)</td>
</tr>
<tr>
<td>(I,b1)</td>
<td>(P,n)</td>
<td>X</td>
<td>(I,n)</td>
</tr>
<tr>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/lr-e4.svg" alt="Grafo lr-e4"></p>
<p>Finales: (P, n) y (P, b1), con paridad par, al menos un símbolo y sin bb. El estado 0 no es final porque λ ∉ L1.
Chequeo: c ✓ (P,n). aa ✓. abb ✗ (X). a ✗ (I,n). λ ✗.
<strong>Es tipo 3</strong> (regular): lo reconoce un AFD.</p>
</details>

### E5

V o F, justificando: "El lenguaje {aⁿbⁿ / 1 ≤ n ≤ 5} no es regular porque requiere contar".

<details>
<summary>Respuesta - E5</summary>
<p><strong>Falso.</strong> Es <strong>finito</strong> (5 palabras), y todo lenguaje finito es regular: ab | aabb | aaabbb | a⁴b⁴ | a⁵b⁵. &quot;Contar&quot; hasta una cota fija se hace con finitos estados. Lo que no puede un AF es contar <strong>sin cota</strong>.</p>
</details>

### E6

Dado el AFD de a⁺ (p –a→ q, q –a→ q, p –b→ r, q –b→ r, r –a,b→ r, F = {q}), construí el AFD del complemento. ¿Qué pasaría si lo hicieras sobre el AFD sin el estado r?

<details>
<summary>Respuesta - E6</summary>
<p>Complemento (AFD completo): mismas transiciones, F' = {p, r}. Acepta λ (p) y toda cadena con alguna b (r): exactamente {a,b}* − a⁺ ✓.
Sin r (AFD incompleto: p –a→ q, q –a→ q, F = {q}), intercambiando quedaría F' = {p}. Aceptaría solo λ y <strong>perdería</strong> todas las cadenas con b, que deberían estar en el complemento. Por eso hay que completar antes.</p>
<p><strong>Complemento</strong> (F' = {p, r}):</p>
<p align="center"><img src="../img/lr-e6-comp.svg" alt="Grafo lr-e6-comp"></p>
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
<td>→ * p</td>
<td>q</td>
<td>r</td>
</tr>
<tr>
<td>q</td>
<td>q</td>
<td>r</td>
</tr>
<tr>
<td>* r</td>
<td>r</td>
<td>r</td>
</tr>
</tbody>
</table>
</details>

# U3.3 — Propiedades de los lenguajes independientes del contexto

> **Unidad:** U3 · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** Apunte `Material CFL.pdf` p. 2 · 📘 Jurado §5.6 (pp. 93–94) · Final 14/7/25 (resolución), ej. 2.b.ii

## Introducción

Igual que con los regulares, interesa saber qué operaciones **conservan** la clase y cómo probar que un lenguaje **no** es CF. La gran diferencia con los regulares, que aparece mucho en los V/F del final, es que **los CFL no son cerrados bajo intersección ni complemento**.

## Propiedades de cierre

| Operación | ¿Cerrados? | Construcción / contraejemplo |
|---|---|---|
| Unión | ✅ | S ::= S1 \| S2 |
| Concatenación | ✅ | S ::= S1S2 |
| Clausura \*, ⁺ | ✅ | S ::= S1S \| λ |
| 📘 Sustitución, homomorfismo | ✅ | Reemplazar cada terminal por el axioma de una CFG (Jurado Teo. 5.4) |
| **Intersección** | ❌ | aⁿbⁿcᵐ ∩ aᵐbⁿcⁿ = aⁿbⁿcⁿ |
| **Complemento** | ❌ | Por De Morgan (abajo) |
| **CFL ∩ regular** | ✅ | AP × AFD en paralelo (Jurado Teo. 5.3) |

### Intersección: contraejemplo (Jurado Ej. 5.13)

- L2 = {aⁿbⁿcᵐ / n, m ≥ 0}: CF (S ::= AC, A ::= aAb | λ, C ::= cC | λ)
- L3 = {aᵐbⁿcⁿ / n, m ≥ 0}: CF (simétrico)
- L2 ∩ L3 = {aⁿbⁿcⁿ}: **no** es CF (bombeo, abajo).

### Complemento: por qué no

Si los CFL fueran cerrados bajo complemento, como son cerrados bajo unión:

```
L1 ∩ L2 = ¬( ¬L1 ∪ ¬L2 )   ← sería CF
```

Eso contradice el resultado anterior. Entonces **no** son cerrados bajo complemento.

### "¿El complemento de L1 es del mismo tipo que L1?" (Final 14/7/25)

> Dada una CFG G1, ¿se puede afirmar que el complemento de L1 es del mismo tipo que L1?

**No se puede afirmar.**
- Si L1 resultara regular (una CFG **puede** generar un regular), su complemento es regular: se completa el AFD y se intercambian finales.
- Si L1 es CF no regular, **no hay garantía**: los CFL no son cerrados bajo complemento.
- **Matiz importante:** "no cerrado" quiere decir "no **siempre**". Hay CFL cuyo complemento **sí** es CF: el complemento de aⁿbⁿ sobre {a,b} es CF (las cadenas que no son a\*b\*, unión a\*b\* con n ≠ m). Por eso la respuesta es "no se puede **afirmar**", y no "el complemento nunca es CF".

### CFL ∩ regular

Se simulan **en paralelo** un AP de L y un AFD de R. El estado es (p, q), y la pila es la del AP. Sirve sobre todo para **probar que algo NO es CF**: si L ∩ R no es CF y R es regular, L no es CF.

**Ejemplo (Jurado Ej. 5.14, corregido).** L = {ww / w ∈ {a,b}\*}. Intersecando con la regular a⁺b⁺a⁺b⁺ queda {aⁿbᵐaⁿbᵐ / n, m ≥ 1}, que no es CF (bloques cruzados). Entonces **ww no es CF**. (Jurado escribe ww sobre (0+1)\* y lo interseca con a⁺b⁺a⁺b⁺; los alfabetos tienen que coincidir.)

## Lema del bombeo para CFL (Jurado Lema 5.1)

Si L es CF, existe n > 0 tal que **toda** z ∈ L con |z| ≥ n se puede descomponer como **z = uvwxy** con:
1. |vx| ≥ 1 (se bombea algo)
2. |vwx| ≤ n (la "ventana" bombeada es corta)
3. ∀ i ≥ 0: uvⁱwxⁱy ∈ L

**Idea.** En un árbol de derivación suficientemente alto, algún VN A se **repite** en un camino. El subárbol de A se puede "copiar" dentro de sí mismo: lo que genera el A de arriba a izquierda y derecha del A de abajo son v y x, y se bombean **juntos**.

| | Regulares | CFL |
|---|---|---|
| Partición | uvw | uvwxy |
| Se bombea | v | v y x **a la vez** |
| Restricción | \|uv\| ≤ n (al principio) | \|vwx\| ≤ n (en cualquier lugar) |

**Ejemplo: L = {aⁿbⁿcⁿ / n ≥ 0} no es CF.**
- Supongamos L CF con constante n. Sea z = aⁿbⁿcⁿ ∈ L.
- Como |vwx| ≤ n, la ventana vwx **no puede contener a's y c's a la vez**: entre la última a y la primera c hay n b's.
- Si v o x contienen dos símbolos distintos (por ejemplo, v = ab), al bombear con i = 2 aparece "abab": se rompe el orden, así que ∉ L.
- Si no, v y x tienen un solo tipo de símbolo cada uno, y entre los dos tocan **a lo sumo dos** de los tres bloques. Con i = 2 crecen uno o dos bloques y **al menos uno queda igual**, así que las cantidades dejan de ser iguales: ∉ L.
- **Contradicción: no es CF.**

Igual que en los regulares, el lema **solo sirve para probar que NO es CF**.

## Ubicar un lenguaje en la jerarquía

```
¿Memoria acotada? (contar mod k, hasta una cota, sufijos)  ──sí──►  TIPO 3  (AFD + GR)
        │ no
        ▼
¿Las dependencias se anidan (como paréntesis) y hay a lo sumo una "comparación" activa a la vez?
        │ sí ──►  TIPO 2  (AP + CFG)
        │ no (bloques cruzados aⁿbᵐcⁿdᵐ, tres bloques atados aⁿbⁿcⁿ, ww)
        ▼
TIPO 1 (o menor), U6
```

| Lenguaje | Tipo | Por qué |
|---|---|---|
| a\*b\*, \|w\|ₐ par | 3 | Memoria finita |
| {aⁿbⁿ / n ≤ 100} | 3 | Finito |
| aⁿbⁿ, wwᴿ, w@wᴿ, \|w\|ₐ = \|w\|_b | 2 | Un contador / pila |
| aʳbᑫcᶻdʰ con r = q + z + h (Final 4/8/25) | 2 | Las b, c, d se anidan dentro de las a |
| 1ᵖ2ᑫ3ᶻ con q = p mod 3, z = p div 3 (P. Adic. 5d) | 2 | p mod 3 es acotado, pero p div 3 no |
| aⁿbⁿcⁿ, aⁿbᵐcⁿdᵐ, ww | 1 | Dependencias cruzadas o triples |

## 📘 Problemas de decisión

| Problema | ¿Decidible para CFG? |
|---|---|
| ¿w ∈ L(G)? | ✅ (por ejemplo, el algoritmo CYK) |
| ¿L(G) = ∅? | ✅ (¿S es generador?, U1 simplificación) |
| ¿L(G) es infinito? | ✅ |
| ¿G es ambigua? | ❌ |
| ¿L(G1) = L(G2)? | ❌ |
| ¿L(G) = A\*? | ❌ |

## Errores frecuentes

- "La intersección de dos CFL nunca es CF": falso, a veces lo es (por ejemplo, si uno está incluido en el otro). Lo que falla es la **garantía**.
- Usar el bombeo de regulares (uvw) para un CFL, o al revés.
- En el bombeo para CFL, olvidar el caso en que v o x mezclan símbolos.
- Pensar que "tiene condición de división/módulo" implica que es CF o más: k mod 3 es acotado y regular, pero k div 3 no.

## Puntos clave

- CFL: cerrados bajo ∪, ·, \*; **no** bajo ∩ ni complemento. CFL ∩ regular es CFL.
- Contraejemplo de manual: aⁿbⁿcᵐ ∩ aᵐbⁿcⁿ = aⁿbⁿcⁿ.
- Bombeo CFL: uvwxy, |vx| ≥ 1, |vwx| ≤ n, se bombean v y x juntos.
- "Del mismo tipo" en un V/F: pensar en los dos casos (es regular / no es regular).

---

## Ejercitación

### E1

V o F, justificando: "Si L1 y L2 son CF, L1 ∩ L2 es CF".

<details>
<summary>Respuesta - E1</summary>
<p><strong>Falso.</strong> L1 = {aⁿbⁿcᵐ} y L2 = {aᵐbⁿcⁿ} son CF, y L1 ∩ L2 = {aⁿbⁿcⁿ} no lo es (lema del bombeo para CFL).</p>
</details>

### E2

Mostrá que L = {aⁿbⁿ / n ≥ 0} ∩ {w / |w| es par} es CF sin construir nada nuevo. ¿Qué lenguaje es?

<details>
<summary>Respuesta - E2</summary>
<p>El primero es CF y el segundo es regular ((aa|ab|ba|bb)*). <strong>CFL ∩ regular es CFL.</strong> Además, |aⁿbⁿ| = 2n siempre es par, así que la intersección es aⁿbⁿ.</p>
</details>

### E3

Probá que L = {aⁿbᵐcⁿdᵐ / n, m ≥ 1} no es CF.

<details>
<summary>Respuesta - E3</summary>
<p>Supongamos L CF con constante n. z = aⁿbⁿcⁿdⁿ. Como |vwx| ≤ n, vwx toca a lo sumo <strong>dos bloques consecutivos</strong> (a–b, b–c o c–d). Si v o x mezclan símbolos, al bombear se rompe el orden. Si no, con i = 2 crece algún bloque y <strong>su pareja no</strong>: a crece sin c (la ventana no llega a las c, a distancia &gt; n), o b crece sin d, etc. Contradicción.</p>
</details>

### E4

Clasificá en la jerarquía de Chomsky (lo más restrictivo) y justificá en una línea:
a) {aⁿbᵐ / n + m es par} b) {aⁿbᵐ / n = 2m} c) {aⁿbⁿcⁿ / n ≤ 3} d) {w ∈ {a,b}\* / |w|ₐ = 2|w|_b}

<details>
<summary>Respuesta - E4</summary>
<p>a) <strong>Tipo 3</strong>: solo hay que recordar la paridad de la longitud dentro de a*b*.
b) <strong>Tipo 2</strong>: aaSb | λ. No es regular (bombeo: a²ᵏbᵏ).
c) <strong>Tipo 3</strong>: es finito (4 palabras).
d) <strong>Tipo 2</strong>: AP con contador con signo (a: +1, b: −2). No es regular.</p>
</details>

### E5

¿Es posible afirmar que el complemento de un CFL **nunca** es CF?

<details>
<summary>Respuesta - E5</summary>
<p><strong>No.</strong> &quot;No cerrado bajo complemento&quot; quiere decir que no está <strong>garantizado</strong>. Ejemplos: el complemento de un regular (que también es CF) es regular, y el complemento de aⁿbⁿ en {a,b}* es CF: S ::= (cadenas con &quot;ba&quot;) | aⁿbᵐ con n ≠ m.</p>
</details>

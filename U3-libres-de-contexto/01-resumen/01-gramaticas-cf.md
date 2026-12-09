# U3.1 — Gramáticas independientes del contexto

> **Unidad:** U3 Lenguajes independientes del contexto · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** Apunte `Material CFL.pdf` p. 1 · `CF Jurado.pdf` = Jurado §5.1, §5.3 (pp. 73–80) · 📘 Jurado §5.4.1 (pp. 81–82)

## Introducción

Los lenguajes regulares no pueden "contar sin cota": aⁿbⁿ, los paréntesis balanceados o las expresiones aritméticas anidadas no son regulares. Las **gramáticas independientes del contexto** (CFG, tipo 2) levantan la restricción de la parte derecha y pueden generar **estructuras anidadas**. Son la base de la sintaxis de los lenguajes de programación (U4).

## Definición

Una CFG es G = <VT, VN, S, P> con producciones de la forma (apunte):

```
A ::= α        A ∈ VN,   α ∈ (VN ∪ VT)*
```

- **Un solo no terminal a la izquierda**: A se reemplaza **independientemente del contexto** en el que aparezca (de ahí el nombre, Jurado §5.1).
- La derecha es **cualquier** cadena, incluso λ.
- Los lenguajes que generan son los **CFL** (lenguajes independientes del contexto).

> ⚠️ **Una CFG puede generar un lenguaje regular** (Coloquio 2025, 1b): S ::= AB, A ::= aA | a, B ::= bB | b es una CFG (S ::= AB no es regular) y genera a⁺b⁺, que es regular. Clasificar un **lenguaje** es encontrar el tipo **más restrictivo** de gramática que lo genera, no mirar la gramática que te dieron.

## Diseño de CFG: patrones

La idea clave es que **cada producción recursiva del tipo A ::= xAy genera "x" y "y" en la misma cantidad**, una a cada lado.

| Lenguaje | CFG | Patrón |
|---|---|---|
| aⁿbⁿ, n ≥ 0 | S ::= aSb \| λ | Emparejar desde afuera hacia adentro |
| aⁿbⁿ, n ≥ 1 | S ::= aSb \| ab | Caso base no vacío |
| a²ⁿbⁿ | S ::= aaSb \| λ | Dos a por cada b |
| aⁿbᵐcⁿ⁺ᵐ | S ::= aSc \| B, B ::= bBc \| λ | Las a se emparejan con las c **de afuera**, las b con las **de adentro** |
| aⁿbⁿcᵐdᵐ | S ::= AB, A ::= aAb \| λ, B ::= cBd \| λ | Dos bloques independientes: **concatenar** |
| aⁿbᵐ, n ≠ m | S ::= aSb \| A \| B, A ::= aA \| a, B ::= bB \| b | Emparejar y después forzar sobrante |
| wwᴿ (palíndromos pares) | S ::= aSa \| bSb \| λ | Simétrico |
| \|w\|ₐ = \|w\|_b | S ::= aSbS \| bSaS \| λ | Cada a "se cierra" con una b |
| L1 ∪ L2 | S ::= S1 \| S2 | Unión |

**Regla práctica:** escribí el lenguaje como bloques y uní con flechas qué bloque "cuenta" contra cuál. Si las flechas **se anidan** (no se cruzan), hay CFG. Si **se cruzan** (aⁿbᵐcⁿdᵐ) o hay **tres** bloques atados (aⁿbⁿcⁿ), no es CF (U3.3).

```
aⁿ bᵐ cᵐ dⁿ  →  a ─────────────── d      anidado   ✅ CF
                     b ─────── c
aⁿ bᵐ cⁿ dᵐ  →  a ───────── c             cruzado   ❌ no CF
                     b ──────────── d
```

> ✏️ **Probalo.** Dá una CFG para L = {aⁿbⁿ⁺ᵐcᵐ / n ≥ 0, m > 0}. *(P3 Ej. 1c)*

<details>
<summary>Respuesta</summary>
<p>bⁿ⁺ᵐ = bⁿbᵐ, así que L = (aⁿbⁿ)(bᵐcᵐ): <strong>S ::= AB, A ::= aAb | λ, B ::= bBc | bc</strong>.</p>
</details>

## Derivaciones, árboles y ambigüedad

### Derivación más a la izquierda / derecha

- **⇒lm (leftmost):** en cada paso se reemplaza el **VN más a la izquierda**.
- **⇒rm (rightmost):** en cada paso se reemplaza el **VN más a la derecha**. Es la que reconstruye "al revés" el análisis ascendente (U4).

Ejemplo del apunte con E ::= 0 | 1 | E\*E | E+E | (E):

```
E ⇒lm E+E ⇒lm 0+E ⇒lm 0+E*E ⇒lm 0+1*E ⇒lm 0+1*1
E ⇒rm E+E ⇒rm E+0 ⇒rm E*E+0 ⇒rm E*1+0 ⇒rm 1*1+0
```

### Árbol de derivación (Jurado §5.3)

Raíz = S, nodos internos = VN, hojas = terminales (o λ). Una producción A ::= X1…Xn es un nodo A con hijos X1…Xn. **Cada árbol corresponde a exactamente una derivación lm y a una rm.**

### Ambigüedad

Una gramática es **ambigua** si alguna palabra tiene **dos árboles distintos**, o, lo que es lo mismo, dos derivaciones lm distintas (Jurado §5.3.1).

- **No existe algoritmo** que decida si una CFG es ambigua, ni que elimine la ambigüedad.
- Un lenguaje es **inherentemente ambiguo** si **todas** sus gramáticas lo son. Ejemplo clásico: {aⁱbʲcᵏ / i = j ∨ j = k}.
- Ambigua es la **gramática**, no el lenguaje (salvo en el caso "inherente").

**Ejemplo clásico (Jurado Ej. 5.4).** E ::= E op E | (E) | id | cte. id + cte \* id tiene dos árboles: (id + cte) \* id y id + (cte \* id). La solución es **imponer jerarquía** con un VN por nivel de precedencia (G Exp 1):

```
E ::= E + T | E - T | T          (menor precedencia, asociatividad izquierda)
T ::= T * F | T / F | F
F ::= ( E ) | id | cte           (mayor precedencia)
```

Cuanto más **abajo** en la gramática, **mayor precedencia**. La recursión **por izquierda** (E ::= E + T) da **asociatividad izquierda**.

> ✏️ **Probalo.** ¿Es ambigua S ::= aS | Sa | a? Justificá.

<details>
<summary>Respuesta</summary>
<p><strong>Sí.</strong> aa tiene dos árboles: S ⇒ aS ⇒ aa y S ⇒ Sa ⇒ aa. Genera a⁺, y la versión no ambigua es S ::= aS | a.</p>
</details>

## Operaciones con gramáticas

Dadas G1 = <VT1, VN1, S1, P1> y G2 = <VT2, VN2, S2, P2> con **VN1 ∩ VN2 = ∅** (renombrar si hace falta, porque si no, las producciones se mezclan), y un S **nuevo**:

| Lenguaje | Gramática |
|---|---|
| L1 ∪ L2 | <VT1 ∪ VT2, VN1 ∪ VN2 ∪ {S}, S, P1 ∪ P2 ∪ {S ::= S1 \| S2}> |
| L1 · L2 | … P1 ∪ P2 ∪ {S ::= S1S2} |
| L1\* | … P1 ∪ {S ::= S1S \| λ} |
| L1⁺ | … P1 ∪ {S ::= S1S \| S1} |

**Final 4/8/25, inciso 1: (L1 ∪ L2)\*.** Se componen las dos construcciones:

```
G = < VT1 ∪ VT2 , VN1 ∪ VN2 ∪ {S, U} , S , P1 ∪ P2 ∪ { S ::= U S | λ ,  U ::= S1 | S2 } >
```

O sin el VN auxiliar: S ::= S1S | S2S | λ.

**Final 14/7/25, 2.b.i: L1·L2·L3.** S4 ::= S1S2S3. Los VN tienen que ser **disjuntos de a pares**. La consigna decía VN1 ∩ VN2 ∩ VN3 = ∅, que es más débil: si VN1 y VN2 comparten un símbolo, la construcción falla.

> ⚠️ **¿Por qué hace falta S nuevo en L1\*?** Si se usara S1 ::= S1S1 | λ, agregando producciones al S1 original, S1 podría aparecer en el **medio** de alguna producción de G1 y generar palabras que no están en L1\*.

## 📘 Transformaciones de Jurado (§5.4.1)

Útiles para U4 y para "reescribir una gramática". Son de Jurado; la cátedra no las toma como tema propio.

**Factorizar por la izquierda (prefijos comunes):**
A ::= δα1 | δα2 | β se reemplaza por A ::= δA' | β, A' ::= α1 | α2.

**Eliminar recursividad por izquierda:**
A ::= Aα1 | Aα2 | β1 | β2 se reemplaza por A ::= β1A' | β2A', A' ::= α1A' | α2A' | λ.

Ejemplo (G Exp 1 → G Exp 2): E ::= E + T | T pasa a E ::= TE', E' ::= +TE' | λ.

> ✏️ **Probalo.** Eliminá la recursión por izquierda de L ::= L , id | id.

<details>
<summary>Respuesta</summary>
<p>A = L, α = &quot;, id&quot;, β = id: <strong>L ::= id L', L' ::= , id L' | λ</strong>. Genera id(, id)*.</p>
</details>

## Errores frecuentes

- Clasificar el lenguaje por la gramática dada: una CFG puede generar un regular.
- En aⁿbᵐcⁿ⁺ᵐ emparejar las a con las c **de adentro**. Las flechas se cruzarían: las a van con las c de **afuera**.
- Unir gramáticas sin renombrar VN repetidos.
- Decir "el lenguaje es ambiguo" cuando la que es ambigua es la gramática.
- Olvidar el caso base: S ::= aSb sola genera ∅.

## Puntos clave

- CFG: A ::= α, con un VN a la izquierda y cualquier cosa a la derecha.
- Patrón A ::= xAy para emparejar cantidades. Bloques anidados, CF; cruzados, no.
- Ambigüedad: dos árboles para la misma palabra. Es indecidible. Se resuelve con niveles de precedencia.
- ∪: S ::= S1 | S2. ·: S ::= S1S2. \*: S ::= S1S | λ. Siempre con VN disjuntos y S nuevo.

---

## Ejercitación

### E1

Dá CFG para: a) {aⁿbᵐ / n ≥ 1, m ≥ 1} b) {aⁿbᵐcⁿ⁺ᵐ / n, m ≥ 0} c) {a²ⁿbⁿ / n ≥ 0} *(P3 Ej. 1)*

<details>
<summary>Respuesta - E1</summary>
<p>a) S ::= aS | aB, B ::= bB | b. Es regular: también es GR.
b) S ::= aSc | B, B ::= bBc | λ
c) S ::= aaSb | λ</p>
</details>

### E2

Dá una CFG para L = {aⁿbᵐcᵐdⁿ / n, m ≥ 1} y para L' = {aⁿbⁿcᵐdᵐ / n, m ≥ 1}. ¿Qué diferencia estructural hay?

<details>
<summary>Respuesta - E2</summary>
<p>L: <strong>S ::= aSd | aBd, B ::= bBc | bc</strong>. Hay <strong>anidamiento</strong>: a–d por fuera, b–c por dentro.
L': <strong>S ::= AB, A ::= aAb | ab, B ::= cBd | cd</strong>. Hay <strong>concatenación</strong> de dos bloques independientes.</p>
</details>

### E3

Mostrá que S ::= S + S | S \* S | a es ambigua y dá una gramática equivalente no ambigua donde \* tenga mayor precedencia.

<details>
<summary>Respuesta - E3</summary>
<p>a + a * a: S ⇒ S + S ⇒ a + S ⇒ a + S * S ⇒ a + a * a (la suma en la raíz) y S ⇒ S * S ⇒ S + S * S ⇒ … (el producto en la raíz). Son dos derivaciones lm distintas.
No ambigua: <strong>E ::= E + T | T, T ::= T * F | F, F ::= a</strong>.</p>
</details>

### E4

G1: S1 ::= aS1b | λ y G2: S1 ::= cS1 | c (las dos usan el VN S1). Construí la gramática de (L1 ∪ L2)\*.

<details>
<summary>Respuesta - E4</summary>
<p>Primero se <strong>renombra</strong> el de G2: S2 ::= cS2 | c. Después:
<strong>S ::= S1S | S2S | λ, S1 ::= aS1b | λ, S2 ::= cS2 | c</strong>.
Sin renombrar, S1 ::= aS1b | λ | cS1 | c generaría acb, que no está en (L1 ∪ L2)*.</p>
</details>

### E5

V o F: "Si G es una CFG ambigua, L(G) es inherentemente ambiguo".

<details>
<summary>Respuesta - E5</summary>
<p><strong>Falso.</strong> S ::= aS | Sa | a es ambigua, pero L = a⁺ tiene la gramática no ambigua S ::= aS | a. Inherentemente ambiguo es cuando <strong>todas</strong> sus gramáticas lo son.</p>
</details>

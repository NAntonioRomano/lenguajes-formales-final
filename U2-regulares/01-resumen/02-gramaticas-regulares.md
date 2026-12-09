# U2.2 — Gramáticas regulares

> **Unidad:** U2 Lenguajes regulares · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** Apunte `ER GR.pdf` (p. 2) · Jurado §2.5.4, §3.3–3.4 (pp. 26, 35–37)

## Introducción

Las **gramáticas regulares (GR)** son las de tipo 3 de Chomsky: el formalismo **generador** de los lenguajes regulares. Su forma es tan restringida que cada derivación produce **un terminal por paso** y mantiene **a lo sumo un no terminal**, siempre en el mismo extremo. Por eso una GR se traduce casi directamente a un autómata finito: cada no terminal es un estado y cada producción una transición (U2.6). **Un lenguaje es regular si existe una GR que lo genera.**

## Lineales por derecha y por izquierda

Según el apunte (`ER GR.pdf`, p. 2), con A, B ∈ VN y a ∈ VT:

| Lineal por **derecha** (GLD) | Lineal por **izquierda** (GLI) |
|---|---|
| A ::= a | A ::= a |
| A ::= **aB** | A ::= **Ba** |
| A ::= λ | A ::= λ |

En una GLD la palabra se construye de izquierda a derecha, con el no terminal siempre al final de la forma sentencial (S ⇒ aA ⇒ abB ⇒ abc). En una GLI se construye de derecha a izquierda, con el no terminal siempre al principio.

> ⚠️ **Diferencia cátedra/Jurado sobre λ.** El apunte admite **A ::= λ para cualquier A**. Jurado (§2.5.4, p. 26) solo admite **S ::= λ**, con S el símbolo inicial. Las dos versiones generan la misma clase de lenguajes: una regla B ::= λ se elimina agregando A ::= a por cada A ::= aB. En el examen podés usar A ::= λ, que es lo de la cátedra.

**Propiedad (Jurado p. 36):** GLD y GLI tienen el mismo poder generativo. Para toda GLI existe una GLD equivalente y viceversa, y todo lenguaje regular tiene al menos una de cada.

**Ejemplo (apunte).**
- G1 = <{0,1}, {S,B}, S, {S ::= B1 | 1, B ::= S0}> es GLI y genera L = {1, 101, 10101, …} = 1(01)\*.
- G2 = <{0,1}, {S,B}, S, {S ::= 1B | 1, B ::= 0S}> es GLD y genera el mismo lenguaje.

## ¿Qué no es una gramática regular?

El apunte presenta tres conjuntos de producciones:

```
P1 = {S ::= 1B ,  B ::= 0B | 0}
P2 = {S ::= 10B , B ::= 0B | λ}
P3 = {S ::= 1B ,  B ::= B0 | λ}
```

Solo **P1** es una GR:
- **P2** no lo es porque S ::= 10B tiene **dos terminales** antes del no terminal. Se arregla con un no terminal intermedio: S ::= 1X, X ::= 0B.
- **P3** no lo es porque **mezcla** S ::= 1B (lineal por derecha) con B ::= B0 (lineal por izquierda). Cada regla por separado tiene forma regular, pero la gramática en conjunto no es GLD ni GLI. (Es tipo 2.)

¿Qué lenguaje generan? P1 genera 10⁺ (al menos un 0) y P2 también, 10⁺. **P3 genera 10\***, porque S → 1B → 1 (con B ::= λ) da la palabra 1.

> ⚠️ **Diferencia con el apunte:** el apunte dice que los tres conjuntos generan el mismo lenguaje, pero P3 genera además la palabra 1. P1 y P2 sí son equivalentes.

> ✏️ **Probalo.** ¿Es regular la gramática S ::= aS | bA, A ::= Ab | λ? ¿Y el lenguaje que genera?

<details>
<summary>Respuesta</summary>
<p>La gramática <strong>no</strong> es regular: mezcla S ::= aS (por derecha) con A ::= Ab (por izquierda). El lenguaje sí lo es: genera a*bb* = a*b⁺, y una GLD equivalente es S ::= aS | bA, A ::= bA | λ.</p>
</details>

## Diseño de gramáticas regulares

La idea es la misma que para diseñar un AFD (U2.3): **cada no terminal representa una "situación"** del procesamiento, es decir, lo que hace falta recordar de lo leído hasta ahora. En una GLD:

1. Identificá las situaciones (ej.: "todavía no vi ninguna a", "vi una a", "vi dos a's").
2. Un no terminal por situación, y S es la inicial.
3. Por cada símbolo que se puede leer en la situación A y que lleva a la situación B: **A ::= aB**.
4. Si la situación A es de aceptación: **A ::= λ** (o, sin λ, A ::= a por cada A ::= aB con B de aceptación).

**Ejemplo (P2 Ej. 5b).** Cadenas sobre {a, b} con **no más de 2 a's**. Situaciones: S = 0 a's, A = 1 a, B = 2 a's. Todas son de aceptación.

```
S ::= bS | aA | λ
A ::= bA | aB | λ
B ::= bB | λ
```

Una tercera a no tiene producción, así que esa palabra no se genera. Chequeo: babab → S → bS → baA → babA → babaB → bababB → babab ✓; aaa no se puede generar ✓.

> ✏️ **Probalo.** GR para {ab³a} (P2 Ej. 5a: abⁿa con n = 3).

<details>
<summary>Respuesta</summary>
<p>Es un lenguaje finito con una sola palabra, abbba. Un no terminal por posición:
S ::= aA, A ::= bB, B ::= bC, C ::= bD, D ::= a.</p>
</details>

## Errores frecuentes

- Poner dos terminales en una regla (A ::= abB) y decir que es GR → hay que partirla con no terminales intermedios.
- Mezclar reglas por derecha y por izquierda → la gramática deja de ser regular aunque el lenguaje lo sea.
- Olvidar la regla de aceptación (A ::= λ o A ::= a) → la gramática no genera nada o le faltan palabras.
- Confundir "la gramática es tipo 2" con "el lenguaje es tipo 2" (ver U1.2).

## Puntos clave

- GLD: A ::= aB | a | λ. GLI: A ::= Ba | a | λ. No se mezclan.
- Cátedra: λ para cualquier VN. Jurado: solo S ::= λ.
- GLD y GLI son equivalentes en poder generativo.
- Diseñar una GR es diseñar un AFD con otra notación: VN = estado, regla = transición.

---

## Ejercitación

### E1

El conjunto S ::= A1B, A ::= 0A | λ, B ::= 0B | 1B | λ genera 0\*1(0|1)\*. Derivá 00101 y 1001, y escribí una GR equivalente. *(P2 Ej. 6)*

<details>
<summary>Respuesta - E1</summary>
<p>00101: S → A1B → 0A1B → 00A1B → 001B → 0010B → 00101B → 00101.
1001: S → A1B → 1B → 10B → 100B → 1001B → 1001.
La gramática dada <strong>no es regular</strong> (S ::= A1B tiene dos no terminales). GLD equivalente:</p>
<pre><code>S ::= 0S | 1B
B ::= 0B | 1B | λ
</code></pre>
<p>S lee 0's hasta el primer 1, y B acepta cualquier cosa después.</p>
</details>

### E2

Escribí una GLD y una GLI para el lenguaje de las cadenas sobre {a, b, c} que empiezan con a, terminan con c y en el medio solo tienen b's. *(Jurado §3.4, ej. 3)*

<details>
<summary>Respuesta - E2</summary>
<p>Es ab*c.
GLD: S ::= aA, A ::= bA | c.
GLI: S ::= Ac, A ::= Ab | a.
Chequeo con abbc: GLD S → aA → abA → abbA → abbc ✓. GLI S → Ac → Abc → Abbc → abbc ✓.</p>
</details>

### E3

GR para las cadenas binarias que representan números (sin ceros a la izquierda, salvo el propio 0) divisibles por 2.

<details>
<summary>Respuesta - E3</summary>
<p>Son las que terminan en 0: &quot;0&quot; sola, o empiezan con 1 y terminan en 0.</p>
<pre><code>S ::= 0 | 1A
A ::= 0A | 1A | 0
</code></pre>
<p>Chequeo: 110 → S → 1A → 11A → 110 ✓. 10 ✓. 011 no se genera (no hay ceros a la izquierda) ✓. 11 no se genera (no termina en 0) ✓.</p>
</details>

### E4

V o F, justificando: "Si una gramática tiene todas sus producciones de la forma A ::= aB, A ::= Ba o A ::= a, entonces es regular".

<details>
<summary>Respuesta - E4</summary>
<p><strong>Falso.</strong> Si mezcla A ::= aB y C ::= Ba, no es GLD ni GLI. Contraejemplo: S ::= aA, A ::= Sb | b genera {aⁿbⁿ / n ≥ 1}, que <strong>no es regular</strong> (U2.7). La mezcla de formas puede generar lenguajes no regulares.</p>
</details>

### E5

GR sobre {0, 1} para las cadenas con un número par de 0's y cualquier cantidad de 1's.

<details>
<summary>Respuesta - E5</summary>
<p>Dos situaciones: P = par de 0's (aceptación) e I = impar.</p>
<pre><code>P ::= 1P | 0I | λ
I ::= 1I | 0P
</code></pre>
<p>con P inicial. Chequeo: 1001 → P → 1P → 10I → 100P → 1001P → 1001 ✓. 10 termina en I, que no tiene regla λ, así que no se genera ✓.</p>
</details>

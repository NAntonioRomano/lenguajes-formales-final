# U4.3 — SLR y LR(1)

> **Unidad:** U4 · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** `AS parte 2.pdf` diapos 13–19 · 📘 Jurado §5.4.2 (INIC/SEG, pp. 83–85) y §5.5.1 (LR(1), pp. 89–92) · Material adicional: Alfonseca et al., *Compiladores e intérpretes*, cap. 4.3

## Introducción

**En criollo:** LR(0) reduce **a ciegas**. Apenas ve un lado derecho completo, reduce, sin mirar qué viene en la entrada. Por eso choca cada vez que en un mismo estado hay un ítem completo y algo más: no sabe si reducir o seguir leyendo.

**SLR** (*Simple LR*) agrega una pregunta de sentido común antes de reducir por A → β: **¿el próximo token puede venir después de una A?** Si no puede, reducir llevaría a un error seguro, así que no reduce en esa columna. Ese conjunto de "tokens que pueden venir después de A" es **SIGUIENTE(A)**. Para calcularlo hace falta **PRIMERO**.

**Técnicamente:** SLR usa el **mismo AFD canónico LR(0)** y solo cambia la regla del reduce: Rk va en las columnas de **SIGUIENTE(A)**, no en toda la fila.

> ℹ️ **LR(1) y LALR no entran en el temario de la cátedra.** Las secciones sobre ellos quedan al final como referencia. Lo que se evalúa es: AFD canónico, tabla LR(0), tabla SLR, conflictos y traza.

## PRIMERO (FIRST)

**En criollo:** PRIMERO(α) responde **"¿con qué terminal puede empezar algo que salga de α?"**. Si α puede desaparecer por completo (derivar λ), también se anota λ.

**Técnicamente:** **PRIMERO(α)** = terminales con los que pueden **empezar** las cadenas derivadas de α, más **λ** si α ⇒\* λ.

| Regla | | En criollo |
|---|---|---|
| P1 | Si X es terminal: PRIMERO(X) = {X} | un terminal empieza consigo mismo |
| P2 | Si X → λ: λ ∈ PRIMERO(X) | X puede desaparecer |
| P3 | Si X → Y1Y2…Yk: a ∈ PRIMERO(X) si a ∈ PRIMERO(Yi) y **λ está en todos** los PRIMERO(Y1)…PRIMERO(Yi−1). Si λ está en todos, λ ∈ PRIMERO(X) | miro el primer símbolo; si puede desaparecer, miro también el segundo, y así |

**Ejemplo, aplicando P3 paso a paso.** S → ABc, A → aA | λ, B → bB | λ.
- PRIMERO(A) = {a, λ}: por A → aA empieza con a, y por A → λ puede desaparecer.
- PRIMERO(B) = {b, λ}, por lo mismo.
- PRIMERO(S), con S → ABc:
  - A aporta {a}. Como A puede desaparecer, sigo.
  - B aporta {b}. Como B puede desaparecer, sigo.
  - c aporta {c}, y es terminal, así que corto.
  - Resultado: **{a, b, c}**, sin λ, porque c no desaparece.

## SIGUIENTE (FOLLOW)

**En criollo:** SIGUIENTE(A) responde **"¿qué terminal puede aparecer justo después de una A?"**. Se mira cada lugar donde A aparece en un **lado derecho** y se pregunta qué hay a su derecha:
- **Hay algo después de A:** lo que sigue a A es aquello con lo que empiece eso. Eso es PRIMERO de lo que sigue.
- **A está al final** de la producción X → …A, o lo que sigue puede desaparecer: después de A viene **lo mismo que viene después de X**, porque A cierra a X. Así SIGUIENTE(X) se "hereda" a A.
- **El axioma** puede estar al final de todo: se le pone **$**, el fin de cadena.

**Técnicamente:** **SIGUIENTE(A)** = terminales que pueden aparecer **inmediatamente a la derecha** de A en alguna forma sentencial, más **$** si A puede quedar al final.

| Regla | | En criollo |
|---|---|---|
| S1 | $ ∈ SIGUIENTE(S), con S el axioma | después del axioma viene el fin de cadena |
| S2 | Si A → αBβ: PRIMERO(β) − {λ} ⊆ SIGUIENTE(B) | lo que viene después de B es con lo que empieza β |
| S3 | Si A → αB, o A → αBβ con λ ∈ PRIMERO(β): SIGUIENTE(A) ⊆ SIGUIENTE(B) | si B cierra a A, lo que sigue a A también sigue a B |

S3 se aplica hasta que no cambie nada, porque las inclusiones se encadenan. Una inclusión SIGUIENTE(A) ⊆ SIGUIENTE(A), por ejemplo en A → aA, no aporta nada y se ignora.

> 💡 **Método en dos fases** (como Jurado):
> 1. Recorré **todas** las producciones buscando cada VN en los lados derechos y anotá lo que aportan S1 y S2.
> 2. Anotá las inclusiones de S3 y propagalas hasta que nada cambie.
>
> **λ nunca va en SIGUIENTE.**

**Ejemplo con λ.** S → ABc, A → aA | λ, B → bB | λ.

| VN | Dónde aparece en un lado derecho | Fase 1 (S1/S2) | Fase 2 (S3) | SIGUIENTE |
|---|---|---|---|---|
| S | en ningún lado (axioma) | $ | — | **{$}** |
| A | S → A·Bc: después viene Bc | PRIMERO(Bc) − λ = {b, c} | A → aA·: SIGUIENTE(A) ⊆ SIGUIENTE(A), no aporta | **{b, c}** |
| B | S → AB·c: después viene c | {c} | B → bB·: SIGUIENTE(B) ⊆ SIGUIENTE(B), no aporta | **{c}** |

PRIMERO(Bc) = {b, c} porque B puede desaparecer y entonces empieza con c.

**Ejemplo clásico** (expresiones): E → E + T | T, T → T \* F | F, F → (E) | id.
PRIMERO(E) = PRIMERO(T) = PRIMERO(F) = {(, id}.
SIGUIENTE(E) = {$, +, )} · SIGUIENTE(T) = {$, +, ), \*} · SIGUIENTE(F) = {$, +, ), \*}.

- E toma $ por S1, + por E → E·+T y ) por F → (E·).
- T hereda todo SIGUIENTE(E) por S3, porque T cierra a E en E → E + T y en E → T. Además suma \* por T → T·\*F.
- F hereda todo SIGUIENTE(T) por S3, en T → T \* F y en T → F.

📘 **Jurado** los llama **INIC** (iniciales) y **SEG** (seguidores), y calcula SEG en dos fases: primero "lo que viene después" (situaciones A, B, C) y después las inclusiones (D, E). El resultado es el mismo.

> ✏️ **Probalo.** Calculá SIGUIENTE para S → aABe, A → Abc | b, B → d.

<details>
<summary>Respuesta</summary>
<p>SIGUIENTE(S) = {$}. SIGUIENTE(A): en S → aA·Be, PRIMERO(B) = {d}; en A → A·bc, {b}. Resultado: <strong>{b, d}</strong>. SIGUIENTE(B): en S → aAB·e, <strong>{e}</strong>.</p>
</details>

## Tabla SLR

**En criollo:** se arma igual que la LR(0), pero cada reduce va **solo donde tiene sentido**: en las columnas de los tokens que pueden venir después del VN al que reducís. Las otras celdas de esa fila quedan vacías, o sea error, o libres para un shift. Así desaparecen muchos conflictos.

**Método:**
1. Armar el **AFD canónico LR(0)**, exactamente como en [U4.2](./02-lr0.md).
2. Calcular **PRIMERO** y **SIGUIENTE** de cada VN.
3. Llenar la tabla:
   - **Shifts e Ir_A:** iguales que en LR(0).
   - **Acepta** en [i, $] si Iᵢ contiene S' → S·.
   - **Reduce:** si Iᵢ contiene [A → β·] (producción k), poner **Rk solo en las columnas de SIGUIENTE(A)**.
4. Si alguna celda quedó con dos acciones, **no es SLR**. Hay que indicar la celda y explicar por qué el token está en SIGUIENTE.

> ⚠️ El SIGUIENTE es del VN del **lado izquierdo** de la producción que reducís, no de lo que está a la derecha.

### Ejemplo de la cátedra: S → Ab | A, A → b

(0) S' → S (1) S → Ab (2) S → A (3) A → b

**Paso 1: AFD.** Es el mismo que en [U4.2](./02-lr0.md), donde LR(0) tenía un conflicto en I2:

<p align="center"><img src="../img/slr-ab.svg" alt="AFD de S → Ab | A, A → b"></p>

**Paso 2: SIGUIENTE.**
- SIGUIENTE(S) = {$}, por S1. S no aparece en ningún lado derecho.
- SIGUIENTE(A) = {b, $}: b por S → A·b, y $ por S3 en S → A·, porque A cierra a S.

**Paso 3: tabla, fila por fila.**

| Estado | Ítems relevantes | LR(0) ponía… | SLR pone… |
|---|---|---|---|
| 0 | flechas b → 3, S → 1, A → 2 | S3 en b · Ir_A 1 y 2 | igual |
| 1 | S' → S· | Acepta en $ | igual |
| 2 | S → A·b (shift b → 4) · **S → A·** (R2) | **S4 / R2** en b, R2 en $ | S4 en b · R2 **solo en SIGUIENTE(S) = {$}** |
| 3 | A → b· (R3) | R3 en toda la fila | R3 en SIGUIENTE(A) = {b, $} |
| 4 | S → Ab· (R1) | R1 en toda la fila | R1 en SIGUIENTE(S) = {$} |

| | b | $ | S | A |
|---|---|---|---|---|
| 0 | S3 | | 1 | 2 |
| 1 | | Acepta | | |
| 2 | **S4** | **R2** | | |
| 3 | R3 | R3 | | |
| 4 | | R1 | | |

En el estado 2, R2 va **solo en $** porque b ∉ SIGUIENTE(S). El conflicto LR(0) desaparece: **es SLR**.

En criollo: si en el estado 2 viene una b, no puede ser que la S ya terminó, porque después de S solo viene el fin de cadena. Entonces esa b es la de S → Ab, y hay que desplazarla.

> 📝 La numeración de estados depende del orden en que los generes. Si numerás distinto, cambian los números de Sj e Ir_A, pero no la estructura de la tabla.

### Ejemplo con producciones λ: S → ABc, A → aA | λ, B → bB | λ

Este ejemplo muestra el caso más común en que **LR(0) falla y SLR no**: las producciones λ.

(0) S' → S (1) S → ABc (2) A → aA (3) A → λ (4) B → bB (5) B → λ

**AFD.** Ojo: el ítem de A → λ es **A → ·**, y es **completo desde el principio**, porque no hay nada que leer.

<p align="center"><img src="../img/slr-lambda.svg" alt="AFD de S → ABc, A → aA | λ, B → bB | λ"></p>

En LR(0), los estados resaltados I0, I2, I3 e I5 tienen un ítem completo (A → · o B → ·) **y** un shift (a o b). En LR(0) son todos conflictos S/R, así que **no es LR(0)**.

**SIGUIENTE** (calculado arriba): SIGUIENTE(A) = {b, c}, SIGUIENTE(B) = {c}, SIGUIENTE(S) = {$}.

| Estado | Ítem completo | Va en… | Shift | ¿Choca? |
|---|---|---|---|---|
| 0 | A → · (R3) | b, c | a | no: a ∉ {b, c} |
| 2 | B → · (R5) | c | b | no: b ∉ {c} |
| 3 | A → · (R3) | b, c | a | no |
| 5 | B → · (R5) | c | b | no |
| 6 | A → aA· (R2) | b, c | — | no |
| 7 | S → ABc· (R1) | $ | — | no |
| 8 | B → bB· (R4) | c | — | no |

| | a | b | c | $ | S | A | B |
|---|---|---|---|---|---|---|---|
| 0 | S3 | R3 | R3 | | 1 | 2 | |
| 1 | | | | Acepta | | | |
| 2 | | S5 | R5 | | | | 4 |
| 3 | S3 | R3 | R3 | | | 6 | |
| 4 | | | S7 | | | | |
| 5 | | S5 | R5 | | | | 8 |
| 6 | | R2 | R2 | | | | |
| 7 | | | | R1 | | | |
| 8 | | | R4 | | | | |

**Es SLR.** Traza de "ac":

| Pila | Entrada | Acción |
|---|---|---|
| <code>0</code><br><code>&nbsp;</code> | ac$ | S3 |
| <code>03</code><br><code>&nbsp;a</code> | c$ | R3: A → λ. Desapilo **0** símbolos; Ir_A[3, A] = 6 |
| <code>036</code><br><code>&nbsp;aA</code> | c$ | R2: A → aA. Desapilo 2; Ir_A[0, A] = 2 |
| <code>02</code><br><code>&nbsp;A</code> | c$ | R5: B → λ. Desapilo 0; Ir_A[2, B] = 4 |
| <code>024</code><br><code>&nbsp;AB</code> | c$ | S7 |
| <code>0247</code><br><code>&nbsp;ABc</code> | $ | R1: desapilo 3; Ir_A[0, S] = 1 |
| <code>01</code><br><code>&nbsp;S</code> | $ | **Acepta** |

> 💡 Reducir por una producción λ **no desapila nada**: solo apila el VN y su Ir_A. Es como "inventar" una A vacía en ese punto.

### Cómo detectar conflictos SLR sin armar toda la tabla

**En criollo:** hay conflicto cuando, en un estado, un reduce y otra acción **quieren la misma columna**.

**Técnicamente,** en un estado Iᵢ:
- **S/R:** hay [A → α·] y [B → β·xγ], con **x ∈ SIGUIENTE(A)**.
- **R/R:** hay [A → α·] y [B → β·], con **SIGUIENTE(A) ∩ SIGUIENTE(B) ≠ ∅**.

Para hacerlo rápido: buscá los estados con un ítem completo y, en cada uno, compará su SIGUIENTE con los terminales que están después de un punto y con el SIGUIENTE de los otros ítems completos.

### SLR detecta errores antes que LR(0)

En LR(0), un estado de reducción reduce **con cualquier token**, incluso uno que nunca podría venir. En SLR, esas celdas quedan vacías, así que el error salta **antes de reducir**.

Por ejemplo, con S → (S) | a y la cadena "aa":

| | LR(0) | SLR |
|---|---|---|
| Paso 1 | 0, entrada aa$: S3 | 0, entrada aa$: S3 |
| Paso 2 | 0 a 3, entrada a$: R2 (reduce igual) | 0 a 3, entrada a$: **error**, porque a ∉ SIGUIENTE(S) = {), $} |
| Paso 3 | 0 S 1, entrada a$: **error** | — |

> ✏️ **Probalo.** Con la tabla SLR de E → T + E | T, T → dig, hacé la traza de dig + dig + dig. *(2P 2023)*

<details>
<summary>Respuesta</summary>
<p>SIGUIENTE(E) = {$}, SIGUIENTE(T) = {+, $}. Estados: I0 = {E' → ·E, E → ·T+E, E → ·T, T → ·dig}, I1 = {E' → E·}, I2 = {E → T·+E, E → T·}, I3 = {T → dig·}, I4 = {E → T+·E, E → ·T+E, E → ·T, T → ·dig}, I5 = {E → T+E·}.
</p>
<p align="center"><img src="../img/slr-et.svg" alt="AFD de E → T + E | T, T → dig"></p>
<p>Tabla SLR: 0: dig S3, E 1, T 2 · 1: $ Acepta · 2: + S4, $ R2 · 3: + R3, $ R3 · 4: dig S3, E 5, T 2 · 5: $ R1.</p>
<table>
<thead>
<tr>
<th>Pila</th>
<th>Entrada</th>
<th>Acción</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>0</code><br><code>&nbsp;</code></td>
<td>dig+dig+dig$</td>
<td>S3</td>
</tr>
<tr>
<td><code>0&nbsp;3</code><br><code>&nbsp;&nbsp;dig</code></td>
<td>+dig+dig$</td>
<td>R3, Ir_A[0, T] = 2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;T</code></td>
<td>+dig+dig$</td>
<td>S4</td>
</tr>
<tr>
<td><code>024</code><br><code>&nbsp;T+</code></td>
<td>dig+dig$</td>
<td>S3</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;4&nbsp;3</code><br><code>&nbsp;&nbsp;T&nbsp;+&nbsp;dig</code></td>
<td>+dig$</td>
<td>R3, Ir_A[4, T] = 2</td>
</tr>
<tr>
<td><code>0242</code><br><code>&nbsp;T+T</code></td>
<td>+dig$</td>
<td>S4</td>
</tr>
<tr>
<td><code>02424</code><br><code>&nbsp;T+T+</code></td>
<td>dig$</td>
<td>S3</td>
</tr>
<tr>
<td><code>0&nbsp;2&nbsp;4&nbsp;2&nbsp;4&nbsp;3</code><br><code>&nbsp;&nbsp;T&nbsp;+&nbsp;T&nbsp;+&nbsp;dig</code></td>
<td>$</td>
<td>R3, Ir_A[4, T] = 2</td>
</tr>
<tr>
<td><code>024242</code><br><code>&nbsp;T+T+T</code></td>
<td>$</td>
<td>R2 (E → T), Ir_A[4, E] = 5</td>
</tr>
<tr>
<td><code>024245</code><br><code>&nbsp;T+T+E</code></td>
<td>$</td>
<td>R1 (E → T + E), Ir_A[4, E] = 5</td>
</tr>
<tr>
<td><code>0245</code><br><code>&nbsp;T+E</code></td>
<td>$</td>
<td>R1, Ir_A[0, E] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;E</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p>La traza se hace con <strong>SLR</strong>, porque no es LR(0) (conflicto en [2, +]).</p>
</details>

### Gramática que no es SLR (cátedra)

(1) S → A? (2) S → B! (3) A → a (4) B → a!A

**SIGUIENTE:**
- SIGUIENTE(S) = {$}.
- SIGUIENTE(B) = {!}, por S → B·!.
- SIGUIENTE(A) = {?, !}. La ? viene de S → A·?, y la ! viene de B → a!A·, porque SIGUIENTE(B) ⊆ SIGUIENTE(A).

<p align="center"><img src="../img/slr-no.svg" alt="AFD de la gramática no SLR"></p>

El estado **I4 = Ir_A(I0, a) = {A → a·, B → a·!A}** tiene:
- A → a·, completo: SLR pone R3 en SIGUIENTE(A) = {?, !}.
- B → a·!A, con el punto antes del terminal !: pide S7 en !.

| | ? | ! | a | $ |
|---|---|---|---|---|
| 4 | R3 | **R3 / S7** | | |

Hay un **conflicto S/R en [4, !]**, así que **no es SLR**.

**En criollo, por qué falla:** SIGUIENTE(A) es **global**: junta **todos** los lugares donde aparece A en la gramática. Pero en **este** estado, la A que se reduciría es la de S → A?, que está al principio, así que después solo puede venir ?. La A seguida de ! está en otro lugar (B → a!A), y su ! se coló en el SIGUIENTE. SLR no distingue contextos. Para eso hace falta información **más fina**, y eso es LR(1), que está fuera del temario.

En el examen alcanza con decir: "no es SLR por el conflicto S/R en [4, !], porque ! ∈ SIGUIENTE(A) y además hay shift por ! desde B → a·!A".


## LR(1) *(fuera del temario de la cátedra; referencia)*

> ℹ️ Esta sección y la de LALR se dejan como material de consulta. La cátedra no evalúa la construcción LR(1).

**Ítem LR(1):** [A → α·β, a], un ítem LR(0) más un **símbolo de anticipación** (*lookahead*) a. Quiere decir que, si se completa, se reduce **solo si el próximo token es a**. 📘 Jurado los llama **símbolos directores del LR-item** y escribe [A ::= x·By, w1, w2].

**Clausura LR(1):** si [A → α·Bβ, a] está en el conjunto y B → γ es producción, se agrega **[B → ·γ, b] para cada b ∈ PRIMERO(βa)**.

**Estado inicial:** CLAUSURA({[S' → ·S, $]}). Ir_A igual que en LR(0), conservando el lookahead.

**Tabla:** shifts e Ir_A como siempre. Si [A → β·, a] ∈ Iᵢ, poner **Rk solo en la columna a**.

**Ejemplo:** la gramática no SLR de arriba, en LR(1):

| Estado | Ítems LR(1) |
|---|---|
| I0 | [S' → ·S, $] [S → ·A?, $] [S → ·B!, $] **[A → ·a, ?]** **[B → ·a!A, !]** |
| I4 = Ir_A(I0, a) | **[A → a·, ?]** [B → a·!A, !] |
| I7 = Ir_A(I4, !) | [B → a!·A, !] [A → ·a, !] |
| I9 = Ir_A(I7, a) | [A → a·, !] |

En I0, A → ·a recibe lookahead PRIMERO(?$) = {?}. En I4 se reduce A → a **solo con ?** y con ! se desplaza: **sin conflicto, es LR(1)**. La A de B → a!A tiene lookahead ! en otro estado (I9).

**Costo:** LR(1) genera **muchos más estados**. Para la gramática de expresiones E/T/F hay 12 estados SLR y 22 LR(1).

### LALR (mencionado por la cátedra)

Se construye la colección LR(1) y se **fusionan los estados con el mismo núcleo LR(0)**, uniendo sus lookaheads. Tiene la cantidad de estados de SLR con casi toda la potencia de LR(1). Lo usa **YACC**. Al fusionar pueden aparecer conflictos R/R, pero nunca S/R nuevos.

## Comparación de métodos

| Método | Reduce A → β en… | Tabla | Potencia |
|---|---|---|---|
| LR(0) | toda la fila | chica | la menor |
| SLR | SIGUIENTE(A) | chica (igual que LR(0)) | "casi cualquier estructura práctica" |
| LALR | lookaheads fusionados | chica | la mayoría de las LR(1) |
| LR(1) | lookahead del ítem | **muy grande** | la mayor de las cuatro |

**LR(0) ⊂ SLR ⊂ LALR ⊂ LR(1)** (como clases de gramáticas).
- Toda gramática LR(0) es SLR, toda SLR es LR(1), etc. (Coloquio 2025, 3.a: **"Si una gramática es SLR, será LR(1) también" → Verdadero**.)
- **Ninguna gramática ambigua es LR(k)** (📘 Jurado, problema 5.6): en algún estado habría dos acciones válidas para el mismo lookahead.
- 📘 Todo lenguaje LL(1) es LR(1), y prácticamente todos los lenguajes de programación tienen gramáticas LR(1) (Jurado §5.5).

## ¿Qué hacer si una gramática tiene conflictos? (2P 2022)

1. Probar el método siguiente: LR(0) → SLR → LR(1).
2. Si sigue habiendo conflicto, **reescribir la gramática**: factorizar, cambiar recursividad, eliminar ambigüedad con niveles de precedencia. O, como pide el 2P 2022, **quitar una producción** (aunque cambie el lenguaje) para eliminar el conflicto.

## Errores frecuentes

- En SLR, poner el reduce en SIGUIENTE del **lado derecho** en vez del VN del **lado izquierdo**.
- Olvidar S3 al calcular SIGUIENTE (las inclusiones encadenadas).
- Poner λ en SIGUIENTE: nunca va (sí puede estar en PRIMERO).
- En LR(1), copiar el lookahead del ítem padre en vez de calcular **PRIMERO(βa)**.
- Decir "no es SLR" sin mostrar **la celda** del conflicto y **por qué** el token está en SIGUIENTE.
- Olvidar que **A → ·** (producción λ) es un ítem **completo**: genera un reduce en ese estado.
- Al reducir por una producción λ, desapilar algo: se desapilan **0** símbolos.
- Calcular SIGUIENTE mirando los lados **izquierdos**: se buscan las apariciones del VN en los lados **derechos**.

## Puntos clave

- SLR = mismo AFD y misma tabla que LR(0), pero **Rk (A → β) solo en SIGUIENTE(A)**.
- SIGUIENTE: S1 ($ al axioma), S2 (PRIMERO de lo que sigue), S3 (si B cierra a A, hereda SIGUIENTE(A)).
- Conflicto SLR: S/R si x ∈ SIGUIENTE(A) y hay shift por x; R/R si dos SIGUIENTE se cortan.
- No SLR = SIGUIENTE demasiado grueso. LR(1) = lookahead por ítem, con PRIMERO(βa).
- LR(0) ⊂ SLR ⊂ LALR ⊂ LR(1). Ambigua ⇒ no es LR(k).

---

## Ejercitación

### E1

Calculá PRIMERO y SIGUIENTE de E → E v C | C, C → C ^ L | L, L → ¬L | true | false | (E). *(P4 Ej. 8)*

<details>
<summary>Respuesta - E1</summary>
<p><strong>PRIMERO.</strong> Conviene empezar por el VN &quot;de más abajo&quot;, L, porque los otros dependen de él.</p>
<table>
<thead>
<tr>
<th>Producción</th>
<th>Empieza con</th>
<th>Aporta</th>
</tr>
</thead>
<tbody>
<tr>
<td>L → ¬L</td>
<td>¬</td>
<td>¬</td>
</tr>
<tr>
<td>L → true</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>L → false</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>L → (E)</td>
<td>(</td>
<td>(</td>
</tr>
<tr>
<td>C → C ^ L</td>
<td><strong>C</strong>, él mismo (recursión a izquierda)</td>
<td>nada nuevo</td>
</tr>
<tr>
<td>C → L</td>
<td>L</td>
<td>PRIMERO(L)</td>
</tr>
<tr>
<td>E → E v C</td>
<td><strong>E</strong>, él mismo</td>
<td>nada nuevo</td>
</tr>
<tr>
<td>E → C</td>
<td>C</td>
<td>PRIMERO(C)</td>
</tr>
</tbody>
</table>
<p>PRIMERO(E) = PRIMERO(C) = PRIMERO(L) = <strong>{¬, true, false, (}</strong>.</p>
<p>En C → C ^ L <strong>no</strong> se sigue hacia la ^: solo se avanza al símbolo siguiente si el anterior puede ser λ, y C no puede. Que los tres sean iguales tiene sentido, porque cualquier expresión empieza con un literal, una negación o un paréntesis.</p>
<p><strong>SIGUIENTE.</strong> Se busca <strong>cada aparición</strong> de cada VN en un <strong>lado derecho</strong> y se mira qué tiene a su derecha:</p>
<table>
<thead>
<tr>
<th>#</th>
<th>Producción (VN marcado)</th>
<th>A la derecha</th>
<th>Regla</th>
<th>Aporta</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>E → <strong>E</strong> v C</td>
<td>v</td>
<td>S2</td>
<td>v ∈ SIG(E)</td>
</tr>
<tr>
<td>2</td>
<td>E → E v <strong>C</strong></td>
<td>nada (al final)</td>
<td>S3</td>
<td>SIG(E) ⊆ SIG(C)</td>
</tr>
<tr>
<td>3</td>
<td>E → <strong>C</strong></td>
<td>nada</td>
<td>S3</td>
<td>SIG(E) ⊆ SIG(C)</td>
</tr>
<tr>
<td>4</td>
<td>C → <strong>C</strong> ^ L</td>
<td>^</td>
<td>S2</td>
<td>^ ∈ SIG(C)</td>
</tr>
<tr>
<td>5</td>
<td>C → C ^ <strong>L</strong></td>
<td>nada</td>
<td>S3</td>
<td>SIG(C) ⊆ SIG(L)</td>
</tr>
<tr>
<td>6</td>
<td>C → <strong>L</strong></td>
<td>nada</td>
<td>S3</td>
<td>SIG(C) ⊆ SIG(L)</td>
</tr>
<tr>
<td>7</td>
<td>L → ¬<strong>L</strong></td>
<td>nada</td>
<td>S3</td>
<td>SIG(L) ⊆ SIG(L): no aporta</td>
</tr>
<tr>
<td>8</td>
<td>L → (<strong>E</strong>)</td>
<td>)</td>
<td>S2</td>
<td>) ∈ SIG(E)</td>
</tr>
</tbody>
</table>
<p>Además, <strong>$ ∈ SIG(E)</strong> por S1, porque E es el axioma.</p>
<ul>
<li><strong>Fase 1, lo directo (S1 y S2):</strong> SIG(E) = {$, v, )}, SIG(C) = {^}, SIG(L) = { }.</li>
<li><strong>Fase 2, las herencias (S3), de arriba hacia abajo:</strong>
<ul>
<li>SIG(C) ⊇ SIG(E), así que SIG(C) = <strong>{$, v, ), ^}</strong>.</li>
<li>SIG(L) ⊇ SIG(C), así que SIG(L) = <strong>{$, v, ), ^}</strong>.</li>
</ul>
</li>
<li>Si repasás todo de nuevo, no cambia nada, así que terminaste.</li>
</ul>
<p>SIGUIENTE(E) = <strong>{$, v, )}</strong> · SIGUIENTE(C) = <strong>{$, v, ), ^}</strong> · SIGUIENTE(L) = <strong>{$, v, ), ^}</strong></p>
<p><strong>Intuición:</strong> la gramática tiene niveles: E (el v) contiene C (el ^), y C contiene L.</p>
<ul>
<li><strong>L cierra a C, y C cierra a E.</strong> Cuando termina una E, también terminan la C y la L de su final, así que lo que sigue a E sigue también a C y a L.</li>
<li><strong>Cada nivel suma su operador.</strong> Después de una C puede venir ^, y esa C termina en una L, así que ^ también sigue a L.</li>
</ul>
<p>Se puede chequear con <code>true ^ false v true</code>:</p>
<ul>
<li>Después del primer <code>true</code> (una L) viene ^ ✓.</li>
<li>Después de <code>false</code> (una L que cierra una C) viene v ✓.</li>
<li>Después del último <code>true</code> viene $ ✓.</li>
</ul>
<p><strong>Errores típicos:</strong></p>
<ul>
<li>Poner ¬ en SIG(L) por L → ¬L: la ¬ está <strong>antes</strong> de la L.</li>
<li>Olvidarse la ), que viene de L → (<strong>E</strong>), una producción de L. Hay que mirar las apariciones de E en <strong>todos</strong> los lados derechos.</li>
<li>Seguir hacia la v o la ^ al calcular PRIMERO en las producciones con recursión a izquierda.</li>
<li>Hacer las herencias al revés: es SIG(E) ⊆ SIG(C), y por eso SIG(E) <strong>no</strong> tiene ^.</li>
</ul>
</details>

### E2

S → A | xB, A → aAb | B, B → x. ¿Es LR(0)? ¿Es SLR? *(P4 Ej. 6b)*

<details>
<summary>Respuesta - E2</summary>
<p>I0 = {S' → ·S, S → ·A, S → ·xB, A → ·aAb, A → ·B, B → ·x}. Ir_A(I0, x) = <strong>I3 = {S → x·B, B → x·, B → ·x}</strong>: ítem completo B → x· y shift por x, así que hay <strong>conflicto S/R en [3, x]</strong>. <strong>No es LR(0).</strong>
SLR: SIGUIENTE(B) = SIGUIENTE(S) ∪ SIGUIENTE(A) = {$, b}. R5 (B → x) va solo en $ y b, y x queda para el shift. <strong>Sí es SLR.</strong></p>
</details>

### E3

V o F, justificando: "Una gramática ambigua puede ser SLR si se usa el símbolo de anticipación".

<details>
<summary>Respuesta - E3</summary>
<p><strong>Falso.</strong> Si G es ambigua, alguna palabra tiene dos derivaciones rm. En algún punto del análisis hay dos acciones correctas con el mismo contenido de pila y el mismo lookahead, y eso es un conflicto en cualquier tabla LR(k). Ejemplo: E → E + E | id con id + id + id.</p>
</details>

### E4

¿Por qué la gramática S → A? | B!, A → a, B → a!A no es SLR pero sí LR(1)? Respondé en dos líneas.

<details>
<summary>Respuesta - E4</summary>
<p>SLR usa SIGUIENTE(A) = {?, !}, que mezcla los dos contextos de A, y entonces en el estado {A → a·, B → a·!A} reduce también con !, chocando con el shift. LR(1) sabe que en <strong>ese</strong> estado la A va seguida de ? (lookahead del ítem) y reduce solo con ?.</p>
</details>

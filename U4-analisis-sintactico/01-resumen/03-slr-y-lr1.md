# U4.3 — SLR y LR(1)

> **Unidad:** U4 · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** `AS parte 2.pdf` diapos 13–19 · 📘 Jurado §5.4.2 (INIC/SEG, pp. 83–85) y §5.5.1 (LR(1), pp. 89–92) · Material adicional: Alfonseca et al., *Compiladores e intérpretes*, cap. 4.3

## Introducción

LR(0) reduce "a ciegas", y por eso muchas gramáticas razonables tienen conflictos. **SLR** agrega una idea simple: **reducir A → β solo si el próximo token puede venir después de A**, es decir, si está en SIGUIENTE(A). Cuando eso tampoco alcanza, **LR(1)** lleva el símbolo de anticipación **dentro de cada ítem**.

## PRIMERO (FIRST)

**PRIMERO(α)** = terminales con los que pueden **empezar** las cadenas derivadas de α, más **λ** si α ⇒\* λ.

| Regla | |
|---|---|
| P1 | Si X es terminal: PRIMERO(X) = {X} |
| P2 | Si X → λ: λ ∈ PRIMERO(X) |
| P3 | Si X → Y1Y2…Yk: a ∈ PRIMERO(X) si a ∈ PRIMERO(Yi) y **λ está en todos** los PRIMERO(Y1)…PRIMERO(Yi−1). Si λ está en todos, λ ∈ PRIMERO(X) |

## SIGUIENTE (FOLLOW)

**SIGUIENTE(A)** = terminales que pueden aparecer **inmediatamente a la derecha** de A en alguna forma sentencial, más **$** si A puede quedar al final.

| Regla | |
|---|---|
| S1 | $ ∈ SIGUIENTE(S), con S el axioma |
| S2 | Si A → αBβ: PRIMERO(β) − {λ} ⊆ SIGUIENTE(B) |
| S3 | Si A → αB, o A → αBβ con λ ∈ PRIMERO(β): SIGUIENTE(A) ⊆ SIGUIENTE(B) |

S3 se aplica hasta que no cambie nada, porque las inclusiones se encadenan.

**Ejemplo con λ.** S → ABc, A → aA | λ, B → bB | λ.
- PRIMERO(A) = {a, λ}, PRIMERO(B) = {b, λ}, PRIMERO(S) = {a, b, c} (A y B pueden desaparecer y queda c).
- SIGUIENTE(S) = {$}.
- SIGUIENTE(A): por S2 en S → A·Bc, PRIMERO(Bc) = {b, c}. Además, en A → aA, por S3 SIGUIENTE(A) ⊆ SIGUIENTE(A). Resultado: **{b, c}**.
- SIGUIENTE(B): por S2 en S → AB·c, {c}; en B → bB, S3. Resultado: **{c}**.

**Ejemplo clásico** (expresiones): E → E + T | T, T → T \* F | F, F → (E) | id.
PRIMERO(E) = PRIMERO(T) = PRIMERO(F) = {(, id}.
SIGUIENTE(E) = {$, +, )} · SIGUIENTE(T) = {$, +, ), \*} · SIGUIENTE(F) = {$, +, ), \*}.

📘 **Jurado** los llama **INIC** (iniciales) y **SEG** (seguidores), y calcula SEG en dos fases: primero "lo que viene después" (situaciones A, B, C) y después las inclusiones (D, E). El resultado es el mismo.

> ✏️ **Probalo.** Calculá SIGUIENTE para S → aABe, A → Abc | b, B → d.

<details>
<summary>Respuesta</summary>
<p>SIGUIENTE(S) = {$}. SIGUIENTE(A): en S → aA·Be, PRIMERO(B) = {d}; en A → A·bc, {b}. Resultado: <strong>{b, d}</strong>. SIGUIENTE(B): en S → aAB·e, <strong>{e}</strong>.</p>
</details>

## Tabla SLR

**Igual que LR(0)** (mismo AFD canónico, mismos shifts e Ir_A), **salvo los reduce**:

> Si Iᵢ contiene [A → β·] (producción k), poner **Rk solo en las columnas de SIGUIENTE(A)**.

**Ejemplo de la cátedra:** (1) S → Ab (2) S → A (3) A → b.
SIGUIENTE(S) = {$}, SIGUIENTE(A) = {b, $}.

| | b | $ | S | A |
|---|---|---|---|---|
| 0 | S4 | | 1 | 2 |
| 1 | | Acepta | | |
| 2 | **S3** | **R2** | | |
| 3 | | R1 | | |
| 4 | R3 | R3 | | |

En el estado 2 (S → A·b, S → A·), R2 va **solo en $** porque b ∉ SIGUIENTE(S). El conflicto LR(0) desaparece: **es SLR**.

**SLR detecta errores antes que LR(0)**, porque las celdas vacías aparecen también en los estados de reducción.

> ✏️ **Probalo.** Con la tabla SLR de E → T + E | T, T → dig, hacé la traza de dig + dig + dig. *(2P 2023)*

<details>
<summary>Respuesta</summary>
<p>SIGUIENTE(E) = {$}, SIGUIENTE(T) = {+, $}. Estados: I0 = {E' → ·E, E → ·T+E, E → ·T, T → ·dig}, I1 = {E' → E·}, I2 = {E → T·+E, E → T·}, I3 = {T → dig·}, I4 = {E → T+·E, E → ·T+E, E → ·T, T → ·dig}, I5 = {E → T+E·}.
Tabla SLR: 0: dig S3, E 1, T 2 · 1: $ Acepta · 2: + S4, $ R2 · 3: + R3, $ R3 · 4: dig S3, E 5, T 2 · 5: $ R1.</p>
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
<td>0</td>
<td>dig+dig+dig$</td>
<td>S3</td>
</tr>
<tr>
<td>0 dig 3</td>
<td>+dig+dig$</td>
<td>R3, Ir_A[0, T] = 2</td>
</tr>
<tr>
<td>0 T 2</td>
<td>+dig+dig$</td>
<td>S4</td>
</tr>
<tr>
<td>0 T 2 + 4</td>
<td>dig+dig$</td>
<td>S3</td>
</tr>
<tr>
<td>0 T 2 + 4 dig 3</td>
<td>+dig$</td>
<td>R3, Ir_A[4, T] = 2</td>
</tr>
<tr>
<td>0 T 2 + 4 T 2</td>
<td>+dig$</td>
<td>S4</td>
</tr>
<tr>
<td>0 T 2 + 4 T 2 + 4</td>
<td>dig$</td>
<td>S3</td>
</tr>
<tr>
<td>… dig 3</td>
<td>$</td>
<td>R3, Ir_A[4, T] = 2</td>
</tr>
<tr>
<td>0 T 2 + 4 T 2 + 4 T 2</td>
<td>$</td>
<td>R2 (E → T), Ir_A[4, E] = 5</td>
</tr>
<tr>
<td>0 T 2 + 4 T 2 + 4 E 5</td>
<td>$</td>
<td>R1 (E → T + E), Ir_A[4, E] = 5</td>
</tr>
<tr>
<td>0 T 2 + 4 E 5</td>
<td>$</td>
<td>R1, Ir_A[0, E] = 1</td>
</tr>
<tr>
<td>0 E 1</td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p>La traza se hace con <strong>SLR</strong>, porque no es LR(0) (conflicto en [2, +]).</p>
</details>

### Gramática que no es SLR (cátedra)

(1) S → A? (2) S → B! (3) A → a (4) B → a!A

SIGUIENTE(A) = {?, !} (la ! viene de B → a!A, porque SIGUIENTE(B) ⊆ SIGUIENTE(A)).
El estado Ir_A(I0, a) = {A → a·, B → a·!A}: SLR pone R3 en ? y en !, pero también hay shift por !, así que hay **conflicto S/R en !**.

El problema es que SIGUIENTE(A) es **global**: mezcla todos los contextos donde aparece A. En **este** estado, después de A solo puede venir ? (la A de S → A?). La A que va seguida de ! está en otro lugar. Hace falta información **más fina**: eso es LR(1).

## LR(1)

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

## Puntos clave

- SIGUIENTE(A) decide dónde se reduce en SLR. Mismo AFD que LR(0).
- No SLR = SIGUIENTE demasiado grueso. LR(1) = lookahead por ítem, con PRIMERO(βa).
- LR(0) ⊂ SLR ⊂ LALR ⊂ LR(1). Ambigua ⇒ no es LR(k).

---

## Ejercitación

### E1

Calculá PRIMERO y SIGUIENTE de E → E v C | C, C → C ^ L | L, L → ¬L | true | false | (E). *(P4 Ej. 8)*

<details>
<summary>Respuesta - E1</summary>
<p>PRIMERO(E) = PRIMERO(C) = PRIMERO(L) = {¬, true, false, (}.
SIGUIENTE(E) = {$, v, )}. SIGUIENTE(C) = SIGUIENTE(E) ∪ {^} = {$, v, ), ^}. SIGUIENTE(L) = SIGUIENTE(C) = {$, v, ), ^}.</p>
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

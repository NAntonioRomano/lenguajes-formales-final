# U5.1 — Gramáticas de atributos

> **Unidad:** U5 Análisis semántico · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** `Analisis Semantico.pdf` diapos 1–9 · 📘 Jurado Tema 6 (pp. 97–104) · Material adicional: Alfonseca et al., *Compiladores e intérpretes*, cap. 5.2

## Introducción

Una CFG no puede expresar condiciones como "|a| = |b| = |c|" (aⁿbⁿcⁿ no es CF) ni "la variable está declarada y su tipo coincide". Las **gramáticas de atributos** le agregan a una CFG **información** (atributos) en cada nodo del árbol y **reglas** para calcularla y verificarla. Así se especifica la **semántica estática**: lo que tiene que cumplir un programa sintácticamente correcto para tener sentido.

📘 Jurado: GA = {G, AS, FS}, con G una CFG, AS los atributos semánticos asociados a los símbolos y FS las funciones semánticas asociadas a las producciones.

## Conceptos

| Concepto | Definición (cátedra) |
|---|---|
| **Atributo** | Cualquier propiedad de una construcción del lenguaje: tipo de una variable, valor de una expresión… |
| **Fijación** | Calcular el atributo y asociarlo a la construcción |
| **Tiempo de fijación** | **Estático** (antes de ejecutar: compilación) o **dinámico** (durante la ejecución). Al compilador le interesan los estáticos |
| X.a | Valor del atributo a en el nodo X del árbol |

Los **atributos** se asocian a los **símbolos** y las **reglas semánticas** a las **producciones**.

## Sintetizados y heredados

| | **Sintetizado** | **Heredado** |
|---|---|---|
| Se calcula con | atributos de los **hijos** | atributos del **padre** y/o **hermanos** |
| Dirección en el árbol | ⬆ de abajo hacia arriba | ⬇ de arriba hacia abajo |
| Notación cátedra (diapos) | **X.a << expresión** | **expresión >> X.a** |
| Notación cátedra (gramática de tipos) | 𝒯e ← B | 𝒜c → 𝒜e |
| 📘 Jurado | X.a↑ | X.a↓ |
| ¿En terminales? | **Sí** (valores léxicos que da el analizador léxico) | **No** |
| ¿En la raíz? | Sí | **No tiene de dónde calcularse**: la raíz no tiene padre ni hermanos (se inicializa por convención) |

**Condiciones semánticas:** se escriben **¡condición!**. Si alguna condición del árbol es falsa, la cadena **se rechaza** aunque sea sintácticamente válida.

## Ejemplos de la cátedra

**Ejemplo 1: valor de un número (sintetizado).**

| Regla gramatical | Regla semántica |
|---|---|
| N1 → N2 D | N1.val << N2.val \* 10 + D.val |
| N → D | N.val << D.val |
| D → 0 … 9 | D.val << 0 … 9 |

Árbol de 352: N(352) → N(35) D(2); N(35) → N(3) D(5); N(3) → D(3). Los valores **suben**: 3 → 3·10 + 5 = 35 → 35·10 + 2 = 352.

**Ejemplo 2: valor de una expresión (sintetizado)**, con E/T/F: E1.val << E2.val + T.val, T1.val << T2.val \* F.val, F.val << numero.lex (valor léxico del terminal).

**Ejemplo 3: aⁿbⁿcⁿ, todo sintetizado.**

| Regla gramatical | Regla semántica |
|---|---|
| S → ABC | **¡A.lg = B.lg = C.lg!** |
| A → a / A1 → A2 a | A.lg << 1 / A1.lg << A2.lg + 1 |
| B → b / B1 → B2 b | B.lg << 1 / B1.lg << B2.lg + 1 |
| C → λ / C1 → C2 c | C.lg << 0 / C1.lg << C2.lg + 1 |

Cada bloque **cuenta** hacia arriba y la raíz **compara**.

> ⚠️ C → λ permite que C genere 0 c, pero como A y B generan al menos una letra, la condición A.lg = B.lg = C.lg obliga a C.lg ≥ 1. El lenguaje que se acepta es aⁿbⁿcⁿ con n ≥ 1.

**Ejemplo 4: aⁿbⁿcⁿ, A sintetizado; B y C heredados.**

| Regla gramatical | Regla semántica |
|---|---|
| S → ABC | { A.lg >> B.lg ; A.lg >> C.lg } |
| A → a / A1 → A2 a | A.lg << 1 / A1.lg << A2.lg + 1 |
| B → b | **¡B.lg = 1!** |
| B1 → B2 b | B1.lg − 1 >> B2.lg |
| C → λ | **¡C.lg = 0!** |
| C1 → C2 c | C1.lg − 1 >> C2.lg |

Ahora A **cuenta** (sube), S le **pasa** el valor a B y a C (heredado), y cada uno **descuenta** al bajar. La comparación se hace en las **hojas**: al llegar al caso base, el contador tiene que haber llegado justo a 1 (B) o a 0 (C).

> ✏️ **Probalo.** Con el Ejemplo 4, decorá el árbol de aabbc. ¿Dónde falla?

<details>
<summary>Respuesta</summary>
<p>A(lg = 2) ⬆ (A → Aa, A → a). S pasa 2 a B y a C.
B(2) → B(1) b → la base B → b verifica ¡B.lg = 1! ✓.
C(2) → C(1) c → C → λ verifica ¡C.lg = 0!, pero C.lg = 1: <strong>falla</strong>. aabbc se rechaza (falta una c).</p>
</details>

## Diseñar atributos: receta

1. **¿Qué hay que saber al final?** (una cantidad, un valor, un tipo, un booleano). Eso define el atributo.
2. **¿Dónde se puede comparar?**
   - Con **sintetizados**, la información sube y se compara **en el nodo donde se juntan** (normalmente la raíz o el padre común).
   - Con **heredados**, la información baja y se compara **en las hojas** o en los casos base.
3. Escribir **una regla por producción** para cada atributo que corresponda.
4. Poner las **condiciones ¡…!** donde se juntan los datos.
5. Para cada atributo, decir si es **sintetizado o heredado** y **su tipo** (entero, booleano, conjunto…): los parciales lo piden siempre.

**¿Gramática regular (lineal por derecha) con atributos?** Como la recursión va "hacia la derecha", la información de lo que ya se leyó tiene que **bajar**: se usan **heredados** que acumulan y se verifica en las producciones finales (A ::= λ o A ::= a). Ver 2P 2022 en tipo examen.

## 📘 Gramáticas S-atribuidas y L-atribuidas (Jurado §6.3)

- **S-atribuida:** **solo sintetizados.** Se evalúa durante un análisis **ascendente (LR)**: cada vez que se reduce A → β, ya están los atributos de β y se calcula el de A (así trabaja YACC).
- **L-atribuida:** sintetizados **y** heredados, pero el heredado de Xᵢ en A → X1…Xn solo puede depender de (1) los **heredados de A** y (2) **cualquier atributo de X1…Xᵢ₋₁** (los hermanos de la **izquierda**). Se evalúa con un recorrido en **preorden, de izquierda a derecha**:

```
Visitar(N):
  para cada hijo H de N, de izquierda a derecha:
     evaluar los heredados de H
     Visitar(H)
  evaluar los sintetizados de N
```

**Ejemplo (Jurado 6.4): declaraciones de C.**
D ::= T {L.tipoh = T.tipo} L · T ::= INT {T.tipo = 0} · T ::= REAL {T.tipo = 1} · L ::= L , ID · L ::= ID, propagando tipoh hacia abajo y llamando a añadir_tabla(ID.nombre, ID.tipoh).
En `int a, b, c`, T sintetiza el tipo, se lo **hereda** a la lista, y cada ID lo registra en la tabla de símbolos.

## ¿Todo se puede hacer solo con heredados? (Final 14/7/25, 1.c)

> V o F: "Todo problema que puede resolverse con atributos sintetizados podría resolverse con atributos heredados".

**Falso.** Contraejemplo: S → ABC, A → aA | a, B → bB | b, C → cC | c, aceptando solo |a| = |b| = |c|. Se resuelve con 3 sintetizados (Ejemplo 3), o con 1 sintetizado y 2 heredados (Ejemplo 4), pero **no solo con heredados**: los heredados bajan desde la raíz, y la raíz no tiene de dónde sacar cuántas a hay. Esa información está en las hojas y **tiene que subir** al menos una vez. Hace falta **al menos un sintetizado**. En el examen se pide hacer el árbol con las dos resoluciones.

## Errores frecuentes

- Poner un heredado en la raíz o en un terminal.
- Escribir reglas que "suben" información con >> (heredado) o que "bajan" con << (sintetizado).
- Olvidar las reglas para **todas** las producciones (incluida la λ, que necesita valores base o una condición).
- No indicar tipo y clase (sintetizado/heredado) de cada atributo.
- Con heredados, olvidarse de **verificar en las hojas**: si no hay condición en el caso base, no se rechaza nada.

## Puntos clave

- Atributos en símbolos, reglas en producciones, condiciones ¡…!.
- Sintetizado ⬆ (hijos), << · Heredado ⬇ (padre/hermanos), >>.
- Terminales: solo sintetizados (léxicos). Raíz: sin heredados.
- S-atribuida = solo sintetizados (LR). L-atribuida = heredados de padre o hermanos izquierdos.

---

## Ejercitación

### E1

Gramática S ::= ND, N ::= ND | D, D ::= 0 | … | 9. Agregá atributos para contar los dígitos pares y decorá el árbol de 405218. *(P5 Ej. 1)*

<details>
<summary>Respuesta - E1</summary>
<p>Atributo <strong>p</strong> (entero, <strong>sintetizado</strong>) en S, N y D.
D ::= 0 | 2 | 4 | 6 | 8: D.p &lt;&lt; 1 · D ::= 1 | 3 | 5 | 7 | 9: D.p &lt;&lt; 0
N ::= D: N.p &lt;&lt; D.p · N1 ::= N2 D: N1.p &lt;&lt; N2.p + D.p · S ::= N D: S.p &lt;&lt; N.p + D.p</p>
<pre><code>S (p=4)
├── N (p=3)  [40521]
│   ├── N (p=3)  [4052]
│   │   ├── N (p=2)  [405]
│   │   │   ├── N (p=2)  [40]
│   │   │   │   ├── N (p=1)  [4]
│   │   │   │   │   └── D (p=1) ── 4
│   │   │   │   └── D (p=1) ── 0
│   │   │   └── D (p=0) ── 5
│   │   └── D (p=1) ── 2
│   └── D (p=0) ── 1
└── D (p=1) ── 8
</code></pre>
<p>Desarrollo completo: N(4) p = 1 → N(40) p = 1 + 1 = 2 → N(405) p = 2 + 0 = 2 → N(4052) p = 3 → N(40521) p = 3 → S p = 3 + 1 = <strong>4</strong> (los pares son 4, 0, 2 y 8).</p>
</details>

### E2

V o F *(Coloquio 2025, 1.c)*: "Un atributo heredado puede ser analizado en cualquier nodo VN del árbol de derivación".

<details>
<summary>Respuesta - E2</summary>
<p><strong>Falso</strong> (la respuesta que esperaba la cátedra). La <strong>raíz</strong> no puede tener un atributo heredado calculado, porque no tiene padre ni hermanos de donde tomarlo. Como mucho se inicializa por convención (por ejemplo, el ambiente vacío ∅ en la gramática de tipos).</p>
</details>

### E3

Gramática S ::= B, B ::= 0B | 1B | 0 | 1. Dá atributos que calculen el valor decimal del binario. *(P5 Ej. 3)*

<details>
<summary>Pista</summary>
<p>La recursión es <strong>por derecha</strong>: el primer dígito que se lee es el más significativo. O se sintetiza también la longitud, o se hereda un acumulador.</p>
</details>

<details>
<summary>Respuesta - E3</summary>
<p><strong>Opción 1 (solo sintetizados):</strong> B.val y B.lg (enteros, sintetizados).
B ::= d B': B.val &lt;&lt; d · 2^(B'.lg) + B'.val; B.lg &lt;&lt; B'.lg + 1
B ::= d: B.val &lt;&lt; d; B.lg &lt;&lt; 1 · S ::= B: S.val &lt;&lt; B.val
Para 101: B(1) = 1, lg 1 → B(01): val = 0·2 + 1 = 1, lg 2 → B(101): val = 1·4 + 1 = <strong>5</strong>.</p>
<p><strong>Opción 2 (heredado + sintetizado):</strong> acumulador <strong>ac</strong> (heredado) y <strong>val</strong> (sintetizado).
S ::= B: 0 &gt;&gt; B.ac; S.val &lt;&lt; B.val
B ::= d B': 2·B.ac + d &gt;&gt; B'.ac; B.val &lt;&lt; B'.val
B ::= d: B.val &lt;&lt; 2·B.ac + d
Para 101: ac = 0 → 2·0 + 1 = 1 → 2·1 + 0 = 2 → hoja: 2·2 + 1 = <strong>5</strong>.</p>
</details>

### E4

Gramática S ::= ND#D, N ::= ND | D, D ::= 0…9. Con sintetizados **y** heredados, verificá que el dígito posterior a # aparezca antes del #. Ejemplos: 321#2 ✓, 577#6 ✗. *(P5 Ej. 6)*

<details>
<summary>Respuesta - E4</summary>
<p>Atributos: <strong>D.v</strong> (entero, sintetizado, léxico) · <strong>N.obj</strong> (entero, <strong>heredado</strong>: el dígito buscado) · <strong>N.esta</strong> (booleano, <strong>sintetizado</strong>).
S ::= N D1 # D2: D2.v &gt;&gt; N.obj; ¡N.esta ∨ D1.v = D2.v!
N1 ::= N2 D: N1.obj &gt;&gt; N2.obj; N1.esta &lt;&lt; N2.esta ∨ (D.v = N1.obj)
N ::= D: N.esta &lt;&lt; (D.v = N.obj)
321#2: N = 32 recibe obj = 2; N(3): esta = (3 = 2) = F; N(32): F ∨ (2 = 2) = <strong>V</strong>; la condición en S se cumple ✓. En 577#6, ningún dígito es 6, así que la condición falla ✗.</p>
</details>

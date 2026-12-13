# U4.1 — Compilador y análisis ascendente shift-reduce

> **Unidad:** U4 Análisis sintáctico · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** `AS parte1.pdf` (24 diapos) · `PV.pdf` · 📘 Jurado §5.5 (pp. 87–89)

## Introducción

Un compilador traduce un programa fuente a otro lenguaje. Las unidades anteriores dan las herramientas de cada etapa: **ER/AF** para el análisis **léxico** y **CFG/AP** para el **sintáctico**. Esta unidad estudia el **analizador sintáctico ascendente**, que arma el árbol de derivación **desde las hojas hasta la raíz** usando una pila. Es, en definitiva, un AP determinista guiado por una tabla.

## Etapas de un compilador

| Fase | Etapa | Qué hace | Herramienta |
|---|---|---|---|
| **Análisis** | Léxico | Verifica que las palabras estén bien escritas y las agrupa en **tokens** (palabra reservada, id, constante…). **Crea la tabla de símbolos.** | ER, AF |
| | Sintáctico | Verifica que los tokens formen **frases gramaticales válidas**; construye el **árbol sintáctico**; completa la tabla de símbolos (dimensión, atributos) | CFG, AP (LR) |
| | Semántico | Usa el árbol y la tabla de símbolos para verificar la **consistencia semántica**: **verificación estática de tipos** | Gramáticas de atributos (U5) |
| **Síntesis** | Código intermedio → optimización → código final | | |

**Funciones que no son etapas** (apunte, "Comentarios adicionales"):
- **Tabla de símbolos:** guarda identificadores, tipo, ámbito y, para subprogramas, cantidad y tipo de argumentos. **Todas** las etapas la leen y la escriben.
- **Manejador de errores:** trata cada error para **seguir compilando**. Los errores estáticos se informan con mensajes significativos. Para algunos errores de **ejecución** el compilador genera código extra de verificación (desde detener el programa hasta excepciones).
- **Pasadas:** cada recorrido completo del programa (o de su representación intermedia). **Una pasada** compila rápido pero genera código menos eficiente (Pascal y C lo permiten). Los compiladores que optimizan hacen **varias** pasadas.

> ✏️ **Probalo.** ¿En qué etapa se detecta cada error? a) `int 3x = 5;` b) `x = (a + b;` c) `int x = "hola";`

<details>
<summary>Respuesta</summary>
<p>a) <strong>Léxico</strong>: 3x no es un token válido (un id no puede empezar con dígito).
b) <strong>Sintáctico</strong>: los tokens son válidos, pero el paréntesis no cierra.
c) <strong>Semántico</strong>: la frase es sintácticamente correcta, pero los tipos no coinciden.</p>
</details>

## Tipos de analizadores sintácticos

- **Descendentes (top-down):** construyen el árbol desde la raíz y siguen una derivación **más a la izquierda**. 📘 Jurado §5.4: LL(1). No los toma la cátedra.
- **Ascendentes (bottom-up):** construyen el árbol desde las hojas y reconstruyen una derivación **más a la derecha en orden inverso**. Los de la cátedra son los de **precedencia de operadores** y los **LR(k)**: L = lectura de izquierda a derecha, R = derivación rightmost, k = símbolos de preanálisis (0 o 1).

## Definiciones clave

| Concepto | Definición (apunte) |
|---|---|
| **Reducción** | El **inverso** de un paso de derivación: reemplazar un lado derecho por su lado izquierdo |
| **Forma sentencial** | Cadena de terminales y VN que se obtiene desde S por derivaciones |
| **Forma sentencial derecha** | Forma sentencial de una derivación **rm** |
| **Pivote** (*handle*) | Subcadena que coincide con un lado derecho **y** cuya reducción es un paso inverso de la derivación **rm**. **No toda subcadena que coincide es pivote.** Si la gramática es ambigua, el pivote puede no ser único |
| **Prefijo viable** | Prefijo de una forma sentencial derecha que **puede aparecer en la pila** de un analizador shift-reduce (no se extiende más allá del pivote) |

### Ejemplo de la cátedra: pivote vs candidato

S ::= aABe, A ::= Abc | b, B ::= d. Cadena: **abbcde**.

**Reducción mal hecha** (reducir siempre lo primero que coincide):
abbcde → aAbcde → a**AA**cde → aAAcBe → atascado. En el 2.º paso, b **no era el pivote**.

**Reducción correcta** (sigue la rm al revés):

| Forma sentencial derecha | Pivote | Reducción |
|---|---|---|
| abbcde | b (el 1.º) | A → b |
| aAbcde | Abc | A → Abc |
| aAde | d | B → d |
| aABe | aABe | S → aABe |
| S | | |

Leída de abajo hacia arriba: S ⇒rm aABe ⇒rm aAde ⇒rm aAbcde ⇒rm abbcde.
En aAbcde, la b suelta coincide con A → b pero **no** es pivote: reducirla lleva a aAAcde, que no es forma sentencial derecha.

## Algoritmo shift-reduce (desplazamiento-reducción)

Una **pila** (con $ en el fondo) y la **entrada** (terminada en $). En cada paso:
- **Shift (desplazar):** pasar el siguiente token de la entrada a la pila.
- **Reduce (reducir):** si en el **tope** de la pila está el pivote β y A → β, reemplazar β por A.
- **Aceptar:** la pila tiene $S y la entrada solo $.
- **Error:** no hay acción posible.

| Pila | Entrada | Acción |
|---|---|---|
| $ | abbcde$ | shift |
| $a | bbcde$ | shift |
| $ab | bcde$ | reduce A → b |
| $aA | bcde$ | shift |
| $aAb | cde$ | **shift** (conflicto: ¿reducir A → b?) |
| $aAbc | de$ | reduce A → Abc |
| $aA | de$ | shift |
| $aAd | e$ | reduce B → d |
| $aAB | e$ | shift |
| $aABe | $ | reduce S → aABe |
| $S | $ | **aceptar** |

**Observaciones:**
- El **pivote siempre aparece en el tope** de la pila, nunca "enterrado". Por eso alcanza con una pila.
- El contenido de la pila es **siempre un prefijo viable**. "abb" **no** es prefijo viable: ninguna forma sentencial derecha empieza con abb con el pivote al final o antes (apunte, PV).
- En $aAb con c en la entrada hay **conflicto shift/reduce**: la b coincide con A → b, pero hay que desplazar. Decidirlo es justamente lo que hacen las tablas LR.

### Conflictos

- **Shift/Reduce (S/R):** con la pila y el próximo token no se puede decidir si desplazar o reducir.
- **Reduce/Reduce (R/R):** no se sabe **por qué producción** reducir.

Si aparecen conflictos que el método no puede resolver, la gramática **no es** de ese tipo (LR(0), SLR…).

> ✏️ **Probalo.** V o F *(Coloquio 2025, 3.c)*: "En el análisis LR de una cadena válida que será aceptada, en la pila en todo momento hay un prefijo viable".

<details>
<summary>Respuesta</summary>
<p><strong>Verdadero.</strong> Es la definición de prefijo viable: lo que puede aparecer en la pila de un analizador shift-reduce durante el análisis de una cadena válida. Si en algún momento la pila deja de contener un prefijo viable, la entrada no es válida y el LR detecta el error (detección temprana, apunte PV).</p>
</details>

## Analizador LR: programa + tabla

El analizador LR tiene un **programa** fijo (igual para todas las gramáticas) y una **tabla** que depende de la gramática. La tabla se puede generar automáticamente (por ejemplo, con **YACC**, que además detecta ambigüedades).

**Tabla de análisis:**
- Filas: **estados**.
- **ACCIÓN** (una columna por terminal y por $): **Sj** = shift y pasar al estado j; **Rk** = reducir por la producción k; **Acepta**; vacío = **error**.
- **Ir_A** (una columna por VN): estado al que se pasa después de reducir.

📘 Jurado escribe **Di** (desplazamiento) en lugar de Si y pone las columnas de VN dentro de la misma tabla de acciones.

### Algoritmo (con pila de estados)

1. Pila = [0]. 📝 En la traza, la cátedra escribe la pila en **dos renglones**: arriba los estados y abajo los símbolos, corridos un lugar. Por ejemplo, `0223` sobre ` ((a`: el estado de más a la derecha (3) es la fila que se consulta.
2. Con s = tope y a = próximo token, mirar ACCIÓN[s, a]:
   - **Sj:** apilar a (abajo) y j (arriba); avanzar en la entrada.
   - **Rk (A → β):** desapilar |β| símbolos (con sus estados); con s' = nuevo tope, apilar A e Ir_A[s', A]. **No se consume entrada.**
   - **Acepta:** fin, cadena válida. **Vacío:** error.

### Ejemplo: S → (S) | a, cadena ((a))

| ACCIÓN / Ir_A | ( | a | ) | $ | S |
|---|---|---|---|---|---|
| 0 | S2 | S3 | | | 1 |
| 1 | | | | Acepta | |
| 2 | S2 | S3 | | | 4 |
| 3 | R2 | R2 | R2 | R2 | |
| 4 | | | S5 | | |
| 5 | R1 | R1 | R1 | R1 | |

Producciones: (0) S' → S, (1) S → (S), (2) S → a.

| Pila | Entrada | Acción |
|---|---|---|
| <code>0</code><br><code>&nbsp;</code> | ((a))$ | S2 |
| <code>02</code><br><code>&nbsp;(</code> | (a))$ | S2 |
| <code>022</code><br><code>&nbsp;((</code> | a))$ | S3 |
| <code>0223</code><br><code>&nbsp;((a</code> | ))$ | R2: S → a. Desapilo 1 símbolo; Ir_A[2, S] = 4 |
| <code>0224</code><br><code>&nbsp;((S</code> | ))$ | S5 |
| <code>02245</code><br><code>&nbsp;((S)</code> | )$ | R1: S → (S). Desapilo 3; Ir_A[2, S] = 4 |
| <code>024</code><br><code>&nbsp;(S</code> | )$ | S5 |
| <code>0245</code><br><code>&nbsp;(S)</code> | $ | R1. Desapilo 3; Ir_A[0, S] = 1 |
| <code>01</code><br><code>&nbsp;S</code> | $ | **Acepta** |


## ¿De dónde sale la tabla? Método paso a paso

La tabla de arriba no se inventa: sale de un **autómata** construido a partir de la gramática. El método completo tiene tres pasos:

1. Aumentar la gramática.
2. Armar el autómata de ítems (AFD canónico).
3. Leer la tabla del autómata.

### La idea, en criollo

El analizador mira la pila y tiene que decidir: **¿ya tengo arriba un lado derecho completo para reducir, o tengo que seguir leyendo?** Para decidir rápido, lleva la cuenta de **"por dónde voy"** en cada producción que podría estar armando.

- **Ítem = "por dónde voy" en una producción.** Se escribe la producción con un **punto**: lo que está a la izquierda del punto ya lo vi, y lo que está a la derecha todavía lo espero. S → (·S) quiere decir "ya vi el paréntesis que abre; ahora espero una S y después el que cierra".
- **Estado = todas las producciones en las que podría estar en este momento**, cada una con su punto. El analizador no sabe todavía cuál de ellas es la buena, así que las sigue todas en paralelo, como un AFND convertido a AFD.
- **Clausura = "si espero una S, también estoy al principio de cada forma de armar una S".** Si tengo un punto justo antes de un no terminal, agrego todas sus producciones con el punto al principio.
- **Transición = "si ahora veo X, ¿dónde quedo?".** De las producciones del estado que esperaban X, avanzo el punto un lugar, y descarto las que no esperaban X. Después vuelvo a hacer clausura.
- **Punto al final = "ya vi el lado derecho entero: puedo reducir".**

Leer la tabla del autómata es directo:

| Lo que ves en el autómata | Lo que va en la tabla |
|---|---|
| Flecha con un **terminal** | **shift** (Sj) |
| Flecha con un **no terminal** | **Ir_A** (el número de estado) |
| Estado con un ítem con el **punto al final** | **reduce** (Rk) |
| Estado con **S' → S·** | **Acepta** en la columna $ |

### Notación técnica

- **Gramática aumentada:** se agrega la producción (0) **S' → S**. Así hay un único ítem de aceptación, S' → S·.
- **Ítem LR(0):** A → α·β, donde A → αβ es una producción. A → αβ· es un **ítem completo**.
- **CLAUSURA(I):** contiene todos los ítems de I. Además, si A → α·Bβ ∈ CLAUSURA(I) y B → γ es una producción, entonces B → ·γ ∈ CLAUSURA(I). Se repite hasta que no se agregue nada.
- **Ir_A(I, X)** = CLAUSURA({A → αX·β / A → α·Xβ ∈ I}), con X ∈ VT ∪ VN.
- **Estado inicial:** I0 = CLAUSURA({S' → ·S}). Después se aplica Ir_A a cada estado con cada símbolo que aparezca después de un punto. Si sale un conjunto nuevo, es un estado nuevo; si ya existía, la flecha va al existente. Se termina cuando no aparecen estados nuevos.

### Ejemplo: armar el autómata de S → (S) | a

**Paso 0: aumentar y numerar.** (0) S' → S (1) S → (S) (2) S → a

**Paso 1: estado inicial.**

- Arranco con S' → ·S: "espero una S".
- Hay un punto antes de S, así que hago clausura y agrego las dos formas de armar una S: S → ·(S) y S → ·a.
- En esos ítems el punto queda antes de **terminales** ( y a, así que la clausura no agrega nada más.

I0 = CLAUSURA({S' → ·S}) = {S' → ·S, S → ·(S), S → ·a}

<p align="center"><img src="../img/sr-paso1.svg" alt="Paso 1: estado I0"></p>

**Paso 2: transiciones de I0.** Los símbolos que aparecen después de un punto en I0 son **S**, **(** y **a**. Pruebo cada uno:

| Transición | Avanzo el punto en… | Clausura agrega | Resultado |
|---|---|---|---|
| Ir_A(I0, S) | S' → ·S ⇒ S' → S· | nada (el punto está al final) | **I1** = {S' → S·} (nuevo) |
| Ir_A(I0, ( ) | S → ·(S) ⇒ S → (·S) | punto antes de S: S → ·(S), S → ·a | **I2** = {S → (·S), S → ·(S), S → ·a} (nuevo) |
| Ir_A(I0, a) | S → ·a ⇒ S → a· | nada | **I3** = {S → a·} (nuevo) |

<p align="center"><img src="../img/sr-paso2.svg" alt="Paso 2: transiciones de I0"></p>

**Paso 3: transiciones de los estados nuevos.**

- I1 e I3 no tienen nada después del punto, así que no tienen transiciones.
- I2 tiene **S**, **(** y **a** después del punto:

| Transición | Avanzo el punto en… | Clausura agrega | Resultado |
|---|---|---|---|
| Ir_A(I2, S) | S → (·S) ⇒ S → (S·) | nada (el punto está antes de un terminal) | **I4** = {S → (S·)} (nuevo) |
| Ir_A(I2, ( ) | S → ·(S) ⇒ S → (·S) | S → ·(S), S → ·a | igual a **I2**: es un lazo |
| Ir_A(I2, a) | S → ·a ⇒ S → a· | nada | igual a **I3**: ya existe |

**Paso 4:** Ir_A(I4, ) ) = {S → (S)·} = **I5**, que es nuevo. I5 no tiene nada después del punto. No aparecen más estados, así que **terminé: 6 estados, de I0 a I5.**

<p align="center"><img src="../img/sr-paso3.svg" alt="Paso 3 y 4: AFD canónico completo"></p>

> 💡 **Cómo darte cuenta de que un estado "ya existe":** compará el **conjunto de ítems** completo, después de la clausura, no solo el ítem que avanzaste. Ir_A(I2, ( ) da exactamente los mismos tres ítems que I2, así que es I2.

### Ejemplo: del autómata a la tabla, fila por fila

Recorro cada estado y miro sus flechas salientes y sus ítems completos:

| Estado | En el autómata… | En la tabla |
|---|---|---|
| I0 | ( → I2, a → I3 (terminales) · S → I1 (VN) | S2 en (, S3 en a · **1** en Ir_A[0, S] |
| I1 | contiene S' → S· | **Acepta** en $ |
| I2 | ( → I2, a → I3 · S → I4 | S2 en (, S3 en a · **4** en Ir_A[2, S] |
| I3 | ítem completo S → a·, que es la producción **2** | **R2 en toda la fila** |
| I4 | ) → I5 | S5 en ) |
| I5 | ítem completo S → (S)·, que es la producción **1** | **R1 en toda la fila** |

El resultado es exactamente la tabla del ejemplo de arriba.

> ⚠️ En **LR(0)** el reduce va en **toda la fila**, porque no mira el próximo token. En **SLR** va solo en las columnas de SIGUIENTE(A) (ver [U4.3](./03-slr-y-lr1.md)). Si una celda queda con dos acciones, hay un **conflicto** (ver [U4.2](./02-lr0.md)).

### Por qué la pila guarda estados

El estado en el tope **resume toda la pila**: es el estado al que llega el autómata leyendo la pila desde el fondo. Así no hay que volver a recorrer la pila después de cada paso.

**Al reducir** por A → β, se sacan |β| símbolos. El estado que queda descubierto es donde estaba el autómata **antes** de leer β, y desde ahí se sigue la flecha con **A**. Eso es Ir_A.

En la traza de ((a)): R2 en el estado 3 saca la a, deja al descubierto el estado 2, e Ir_A[2, S] = 4 es justamente la flecha I2 –S→ I4 del grafo.

> ✏️ **Probalo.** Armá el AFD canónico y la tabla LR(0) de S → aS | b. Después hacé la traza de aab.

<details>
<summary>Respuesta</summary>
<p>(0) S' → S (1) S → aS (2) S → b</p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>Ítems</th>
<th>Transiciones</th>
</tr>
</thead>
<tbody>
<tr>
<td>I0</td>
<td>S' → ·S · S → ·aS · S → ·b</td>
<td>S → I1, a → I2, b → I3</td>
</tr>
<tr>
<td>I1</td>
<td>S' → S·</td>
<td>(acepta con $)</td>
</tr>
<tr>
<td>I2</td>
<td>S → a·S · S → ·aS · S → ·b</td>
<td>S → I4, a → I2, b → I3</td>
</tr>
<tr>
<td>I3</td>
<td>S → b·</td>
<td></td>
</tr>
<tr>
<td>I4</td>
<td>S → aS·</td>
<td></td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/sr-probalo.svg" alt="AFD canónico de S → aS | b"></p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>a</th>
<th>b</th>
<th>$</th>
<th>S</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td>S2</td>
<td>S3</td>
<td></td>
<td>1</td>
</tr>
<tr>
<td>1</td>
<td></td>
<td></td>
<td>Acepta</td>
<td></td>
</tr>
<tr>
<td>2</td>
<td>S2</td>
<td>S3</td>
<td></td>
<td>4</td>
</tr>
<tr>
<td>3</td>
<td>R2</td>
<td>R2</td>
<td>R2</td>
<td></td>
</tr>
<tr>
<td>4</td>
<td>R1</td>
<td>R1</td>
<td>R1</td>
<td></td>
</tr>
</tbody>
</table>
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
<td>aab$</td>
<td>S2</td>
</tr>
<tr>
<td><code>02</code><br><code>&nbsp;a</code></td>
<td>ab$</td>
<td>S2</td>
</tr>
<tr>
<td><code>022</code><br><code>&nbsp;aa</code></td>
<td>b$</td>
<td>S3</td>
</tr>
<tr>
<td><code>0223</code><br><code>&nbsp;aab</code></td>
<td>$</td>
<td>R2: saco 1, queda 2; Ir_A[2, S] = 4</td>
</tr>
<tr>
<td><code>0224</code><br><code>&nbsp;aaS</code></td>
<td>$</td>
<td>R1: saco 2 (a, S), queda 2; Ir_A[2, S] = 4</td>
</tr>
<tr>
<td><code>024</code><br><code>&nbsp;aS</code></td>
<td>$</td>
<td>R1: saco 2, queda 0; Ir_A[0, S] = 1</td>
</tr>
<tr>
<td><code>01</code><br><code>&nbsp;S</code></td>
<td>$</td>
<td><strong>Acepta</strong></td>
</tr>
</tbody>
</table>
<p>No hay conflictos: ningún estado con un ítem completo tiene otro ítem. Es <strong>LR(0)</strong>.</p>
</details>

## Errores frecuentes

- Confundir "coincide con un lado derecho" con "es pivote".
- En una reducción, desapilar |β| **estados** pero olvidarse de consultar Ir_A con el estado que **quedó** en el tope.
- Avanzar la entrada al reducir: solo se avanza al desplazar.
- Al armar el autómata, olvidar la **clausura** después de avanzar el punto, o crear un estado "nuevo" que en realidad ya existía (comparar el conjunto completo de ítems).
- Pensar que la tabla de símbolos o el manejo de errores son etapas: son **funciones** transversales.

## Puntos clave

- Léxico (ER/AF, tokens, crea la TS) → sintáctico (CFG, árbol) → semántico (tipos) → síntesis.
- Ascendente = rm al revés. Pivote = lo que hay que reducir, siempre en el tope.
- Prefijo viable = lo que puede estar en la pila. El conjunto de prefijos viables es **regular** y lo reconoce un AFD (U4.2).
- Conflictos S/R y R/R. Tabla ACCIÓN (S, R, Acepta) + Ir_A.

---

## Ejercitación

### E1

Con S ::= aAcBe, A ::= Ab | b, B ::= Bd | d, hacé la secuencia de formas sentenciales derechas y pivotes para abbcde. *(P4 Ej. 2, variante)*

<details>
<summary>Respuesta - E1</summary>
<table>
<thead>
<tr>
<th>Forma sentencial</th>
<th>Pivote</th>
<th>Reducción</th>
</tr>
</thead>
<tbody>
<tr>
<td>abbcde</td>
<td>b (1.º)</td>
<td>A → b</td>
</tr>
<tr>
<td>aAbcde</td>
<td>Ab</td>
<td>A → Ab</td>
</tr>
<tr>
<td>aAcde</td>
<td>d</td>
<td>B → d</td>
</tr>
<tr>
<td>aAcBe</td>
<td>aAcBe</td>
<td>S → aAcBe</td>
</tr>
<tr>
<td>S</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
</details>

### E2

V o F *(Final 14/7/25, 1.a)*: "Un AFD canónico que surge de aplicar algún método shift-reduce puede representarse mediante una ER".

<details>
<summary>Respuesta - E2</summary>
<p><strong>Verdadero.</strong> Es un <strong>AFD</strong> (el reconocedor de prefijos viables), y todo lenguaje aceptado por un AFD es regular, así que tiene una ER (Kleene, U2.6). Dicho de otra forma: el conjunto de prefijos viables de una CFG es un lenguaje regular.</p>
</details>

### E3

Con la tabla de S → (S) | a de arriba, hacé la traza de "(a" y decí dónde se detecta el error.

<details>
<summary>Respuesta - E3</summary>
<p>0 | (a$ | S2 → 0(2 | a$ | S3 → 0(2a3 | $ | R2, Ir_A[2,S] = 4 → 0(2S4 | $ | ACCIÓN[4, $] vacía: <strong>error</strong>. Faltaba &quot;)&quot;.</p>
</details>

### E4

¿Por qué en un analizador shift-reduce el pivote nunca queda "enterrado" en la pila?

<details>
<summary>Respuesta - E4</summary>
<p>Porque el análisis reconstruye una derivación <strong>más a la derecha</strong> al revés: en cada forma sentencial derecha, todo lo que está a la derecha del pivote son <strong>terminales</strong> que todavía no se leyeron. Entonces, cuando el pivote está completo, está en el tope, y lo que falta está en la entrada.</p>
</details>

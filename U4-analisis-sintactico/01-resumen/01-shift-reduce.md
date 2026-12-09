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

1. Pila = [0].
2. Con s = tope y a = próximo token, mirar ACCIÓN[s, a]:
   - **Sj:** apilar a y j; avanzar en la entrada.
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
| 0 | ((a))$ | S2 |
| 0 ( 2 | (a))$ | S2 |
| 0 ( 2 ( 2 | a))$ | S3 |
| 0 ( 2 ( 2 a 3 | ))$ | R2: S → a. Desapilo 1 símbolo; Ir_A[2, S] = 4 |
| 0 ( 2 ( 2 S 4 | ))$ | S5 |
| 0 ( 2 ( 2 S 4 ) 5 | )$ | R1: S → (S). Desapilo 3; Ir_A[2, S] = 4 |
| 0 ( 2 S 4 | )$ | S5 |
| 0 ( 2 S 4 ) 5 | $ | R1. Desapilo 3; Ir_A[0, S] = 1 |
| 0 S 1 | $ | **Acepta** |

## Errores frecuentes

- Confundir "coincide con un lado derecho" con "es pivote".
- En una reducción, desapilar |β| **estados** pero olvidarse de consultar Ir_A con el estado que **quedó** en el tope.
- Avanzar la entrada al reducir: solo se avanza al desplazar.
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

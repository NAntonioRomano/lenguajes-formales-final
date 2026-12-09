# Fichas — U4 Análisis sintáctico

> Tapá la respuesta e intentá responder de memoria. Marcá las que fallaste y repetilas al día siguiente.

## Compilador

**1.** Etapas de la fase de análisis y qué herramienta formal usa cada una

<details>
<summary>Respuesta</summary>
<p>Léxico (ER/AF: tokens, crea la tabla de símbolos), sintáctico (CFG/AP: árbol sintáctico), semántico (atributos: verificación estática de tipos).</p>
</details>

**2.** ¿La tabla de símbolos es una etapa?

<details>
<summary>Respuesta</summary>
<p><strong>No</strong>, es una <strong>función</strong>: guarda identificadores, tipo, ámbito y argumentos, y la leen y escriben todas las etapas. Lo mismo vale para el manejador de errores.</p>
</details>

**3.** ¿Qué es una pasada? Ventaja de una sola pasada

<details>
<summary>Respuesta</summary>
<p>Un procesamiento completo del programa (o de su representación intermedia). Una pasada compila rápido pero genera código menos eficiente; los optimizadores usan varias.</p>
</details>

## Shift-reduce

**4.** ¿Qué es un pivote?

<details>
<summary>Respuesta</summary>
<p>Una subcadena que coincide con un lado derecho <strong>y</strong> cuya reducción es un paso inverso de la derivación <strong>más a la derecha</strong>. No toda coincidencia es pivote.</p>
</details>

**5.** ¿Qué es un prefijo viable?

<details>
<summary>Respuesta</summary>
<p>Un prefijo de una forma sentencial derecha que puede aparecer en la pila de un analizador shift-reduce (no va más allá del pivote).</p>
</details>

**6.** Acciones de un analizador shift-reduce

<details>
<summary>Respuesta</summary>
<p>Desplazar (shift), reducir (reduce), aceptar y error.</p>
</details>

**7.** Tipos de conflicto

<details>
<summary>Respuesta</summary>
<p><strong>S/R</strong>: no se sabe si desplazar o reducir. <strong>R/R</strong>: no se sabe por qué producción reducir.</p>
</details>

**8.** ¿Qué significa LR(k)?

<details>
<summary>Respuesta</summary>
<p>L: lectura de izquierda a derecha. R: reconstruye la derivación <strong>rightmost</strong> (al revés). k: símbolos de preanálisis.</p>
</details>

## LR(0)

**9.** ¿Qué es un ítem LR(0)?

<details>
<summary>Respuesta</summary>
<p>Una producción con un punto en la parte derecha; lo de la izquierda del punto ya se reconoció. A → λ da el ítem A → ·.</p>
</details>

**10.** ¿Para qué se aumenta la gramática?

<details>
<summary>Respuesta</summary>
<p>Con S' → S se sabe cuándo <strong>aceptar</strong>: con S' → S· y $ en la entrada.</p>
</details>

**11.** Definición de CLAUSURA(I)

<details>
<summary>Respuesta</summary>
<p>Incluye I, y si A → α·Bβ está y B → γ es producción, agrega B → ·γ, hasta que no cambie.</p>
</details>

**12.** Definición de Ir_A(I, X)

<details>
<summary>Respuesta</summary>
<p>Clausura de {A → αX·β / A → α·Xβ ∈ I}. Son las transiciones del AFD canónico.</p>
</details>

**13.** ¿Qué reconoce el AFD canónico?

<details>
<summary>Respuesta</summary>
<p>Los <strong>prefijos viables</strong> de la gramática, que forman un lenguaje regular.</p>
</details>

**14.** ¿Dónde va el reduce en una tabla LR(0)?

<details>
<summary>Respuesta</summary>
<p>En <strong>toda la fila</strong> del estado con el ítem completo.</p>
</details>

**15.** ¿Cuándo una gramática es LR(0)?

<details>
<summary>Respuesta</summary>
<p>Cuando ningún estado con un ítem completo contiene otro ítem (no hay celdas con dos acciones).</p>
</details>

## SLR y LR(1)

**16.** Diferencia entre la tabla SLR y la LR(0)

<details>
<summary>Respuesta</summary>
<p>Mismo AFD; en SLR, el reduce por A → β va <strong>solo en las columnas de SIGUIENTE(A)</strong>.</p>
</details>

**17.** Reglas de SIGUIENTE

<details>
<summary>Respuesta</summary>
<p>$ ∈ SIG(S). Si A → αBβ: PRIMERO(β) − {λ} ⊆ SIG(B). Si A → αB, o β ⇒* λ: SIG(A) ⊆ SIG(B).</p>
</details>

**18.** ¿Por qué una gramática puede no ser SLR?

<details>
<summary>Respuesta</summary>
<p>SIGUIENTE(A) es <strong>global</strong>: mezcla todos los contextos de A y puede pedir un reduce donde, en ese estado, ese token nunca sigue a A.</p>
</details>

**19.** ¿Qué es un ítem LR(1)?

<details>
<summary>Respuesta</summary>
<p>[A → α·β, a]: un ítem LR(0) más un <strong>lookahead</strong> a. Se reduce solo si el próximo token es a.</p>
</details>

**20.** ¿Cómo se calcula el lookahead en la clausura LR(1)?

<details>
<summary>Respuesta</summary>
<p>Para [A → α·Bβ, a], se agregan [B → ·γ, b] con b ∈ PRIMERO(βa).</p>
</details>

**21.** Jerarquía de métodos LR

<details>
<summary>Respuesta</summary>
<p>LR(0) ⊂ SLR ⊂ LALR ⊂ LR(1). LR(1) es el más potente, con las tablas más grandes. LALR fusiona estados LR(1) con el mismo núcleo (YACC).</p>
</details>

**22.** ¿Puede una gramática ambigua ser LR(1)?

<details>
<summary>Respuesta</summary>
<p><strong>No.</strong> Ninguna gramática ambigua es LR(k).</p>
</details>

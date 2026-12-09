# Fichas — U5 Análisis semántico

> Tapá la respuesta e intentá responder de memoria. Marcá las que fallaste y repetilas al día siguiente.

## Gramáticas de atributos

**1.** ¿Para qué sirve una gramática de atributos? (📘 definición de Jurado)

<details>
<summary>Respuesta</summary>
<p>Para especificar la <strong>semántica estática</strong> que una CFG no puede expresar (tipos, declaraciones, conteos como aⁿbⁿcⁿ). 📘 GA = {G, AS, FS}: G es una CFG, AS son los atributos de los símbolos y FS las funciones semánticas de las producciones.</p>
</details>

**2.** Atributo, fijación y tiempo de fijación

<details>
<summary>Respuesta</summary>
<p>Atributo: una propiedad de una construcción (tipo, valor…). Fijación: calcularlo y asociarlo. Tiempo de fijación: <strong>estático</strong> (compilación) o <strong>dinámico</strong> (ejecución).</p>
</details>

**3.** ¿A qué se asocian los atributos y a qué las reglas semánticas?

<details>
<summary>Respuesta</summary>
<p>Los atributos a los <strong>símbolos</strong>; las reglas a las <strong>producciones</strong>.</p>
</details>

**4.** Sintetizado vs heredado

<details>
<summary>Respuesta</summary>
<p>Sintetizado: se calcula con los <strong>hijos</strong> (sube ⬆, X.a &lt;&lt; …, Jurado ↑). Heredado: con el <strong>padre y/o hermanos</strong> (baja ⬇, … &gt;&gt; X.a, Jurado ↓).</p>
</details>

**5.** ¿Los terminales tienen atributos heredados?

<details>
<summary>Respuesta</summary>
<p><strong>No</strong>, solo sintetizados: los valores léxicos que da el analizador léxico.</p>
</details>

**6.** ¿La raíz puede tener un heredado calculado?

<details>
<summary>Respuesta</summary>
<p><strong>No</strong>: no tiene padre ni hermanos. Como mucho se inicializa por convención (∅ → 𝒜c).</p>
</details>

**7.** ¿Se puede resolver todo solo con heredados?

<details>
<summary>Respuesta</summary>
<p><strong>No</strong>. La información de las hojas tiene que subir al menos una vez: con aⁿbⁿcⁿ hace falta al menos un sintetizado (A.n) para pasarle el conteo a B y C.</p>
</details>

**8.** aⁿbⁿcⁿ con 1 sintetizado + 2 heredados

<details>
<summary>Respuesta</summary>
<p>A.n ⬆ cuenta; S → ABC: A.n &gt;&gt; B.r, A.n &gt;&gt; C.r; B → bB': B.r − 1 &gt;&gt; B'.r; B → b: ¡B.r = 1! (C ídem). La verificación se hace en las <strong>hojas</strong>.</p>
</details>

**9.** 📘 Gramática S-atribuida

<details>
<summary>Respuesta</summary>
<p><strong>Solo sintetizados.</strong> Se evalúa durante el análisis <strong>ascendente (LR)</strong>: al reducir, ya están los atributos de los hijos (YACC).</p>
</details>

**10.** 📘 Gramática L-atribuida

<details>
<summary>Respuesta</summary>
<p>Sintetizados y heredados, pero el heredado de Xᵢ en A → X1…Xn depende solo de los <strong>heredados de A</strong> y de atributos de <strong>X1…Xᵢ₋₁</strong> (hermanos izquierdos). Se evalúa en preorden, de izquierda a derecha.</p>
</details>

**11.** Atributos en una gramática regular (lineal por derecha)

<details>
<summary>Respuesta</summary>
<p>Lo leído tiene que <strong>bajar</strong>: heredados acumuladores (n, m, k…) inicializados en la raíz, y las condiciones en las producciones <strong>finales</strong> (A ::= λ).</p>
</details>

**12.** ¿Qué hay que indicar siempre de cada atributo en un parcial?

<details>
<summary>Respuesta</summary>
<p>Si es <strong>sintetizado o heredado</strong> y su <strong>tipo</strong> (entero, booleano…).</p>
</details>

## Tipos

**13.** Tipo de datos y sistema de tipos

<details>
<summary>Respuesta</summary>
<p>Tipo: conjunto de valores <strong>con operaciones</strong>. Sistema de tipos: reglas que asignan una <strong>expresión de tipo</strong> a cada parte del programa.</p>
</details>

**14.** Inferencia vs verificación de tipos

<details>
<summary>Respuesta</summary>
<p>Inferencia: calcular y mantener la información de tipos. Verificación: usarla para asegurar que cada parte tiene sentido.</p>
</details>

**15.** Lenguaje fuertemente tipado

<details>
<summary>Respuesta</summary>
<p>El compilador <strong>garantiza</strong> que los programas que acepta se ejecutan sin errores de tipo.</p>
</details>

**16.** Equivalencia estructural vs por nombre

<details>
<summary>Respuesta</summary>
<p>Estructural: el mismo tipo básico o <strong>el mismo constructor</strong> aplicado a tipos equivalentes. Por nombre: el mismo nombre de tipo (más restrictiva; Pascal, y C para struct). Un struct y un array <strong>no</strong> son estructuralmente equivalentes.</p>
</details>

**17.** Sobrecarga vs coerción vs conversión explícita

<details>
<summary>Respuesta</summary>
<p>Sobrecarga: el mismo operador con significados distintos según los tipos. Coerción: conversión <strong>automática</strong> que hace el compilador. Explícita: un cast que escribe el programador.</p>
</details>

## Gramática de tipos de la cátedra

**18.** Los cuatro atributos

<details>
<summary>Respuesta</summary>
<p>𝒩 nombre, ℳ modo (V/K), 𝒯 tipo (B/Z/R), 𝒜 ambiente. 𝒜 es <strong>heredado</strong>; 𝒯 es <strong>sintetizado</strong>.</p>
</details>

**19.** ext y bus

<details>
<summary>Respuesta</summary>
<p>ext(𝒜, N, T, M) agrega una declaración. bus(N, 𝒜) devuelve &lt;T, M&gt; de la declaración <strong>más reciente</strong> con ese nombre; bus(N, ∅) = ⊥ (no declarada).</p>
</details>

**20.** Condiciones de i := e

<details>
<summary>Respuesta</summary>
<p>¡𝒯e ⊆ 𝒯i! (con Z ⊆ R) y ¡ℳi = V! (no se puede asignar a una constante).</p>
</details>

**21.** Tipo de e' + e'' y de e' ≤ e''

<details>
<summary>Respuesta</summary>
<p>+: los dos ∈ {Z, R} y el resultado es sup{𝒯e', 𝒯e''}. ≤: los dos ∈ {Z, R} y el resultado es <strong>B</strong>.</p>
</details>

**22.** ¿Por qué {var X: real; X := X − 1} falla con la gramática original?

<details>
<summary>Respuesta</summary>
<p>Solo existe el <strong>− unario</strong>: &quot;X − 1&quot; no es derivable (error sintáctico). Por eso la P5 Ej. 8a pide agregar el − binario.</p>
</details>

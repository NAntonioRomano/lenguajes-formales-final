# U5.2 — Comprobación de tipos y la gramática de tipos de la cátedra

> **Unidad:** U5 · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** `Analisis Semantico.pdf` diapos 10–18 · `Lenguaje con Atributos.pdf` (gramática para la verificación estática de tipos) · 📘 Jurado §6.1 (semántica estática y dinámica)

## Introducción

La aplicación principal de las gramáticas de atributos en un compilador es la **verificación estática de tipos**: comprobar, sin ejecutar, que cada operación se aplica a operandos de tipos adecuados y que cada variable se usa según se declaró. La cátedra entrega una gramática de atributos completa para un lenguaje chico, y la **Práctica 5 Ej. 7 y 8 se resuelven con ella**.

## Conceptos de tipos

| Concepto | Definición |
|---|---|
| **Tipo de datos** | Conjunto de valores **con operaciones** sobre ellos (entero = subconjunto de ℤ con +, \*, …) |
| **Sistema de tipos** | Colección de reglas lógicas que asignan una **expresión de tipo** a cada componente del programa |
| **Inferencia de tipos** | Calcular y mantener la información de tipos |
| **Verificación de tipos** | Usarla para asegurar que cada parte del programa tiene sentido según las reglas |
| **Tipos simples** | Predefinidos, sin estructura interna (int, double, boolean, char) |
| **Constructores de tipo** | array, record, struct… Funciones que toman tipos y devuelven **tipos estructurados** |
| **Definición de tipo** | Ponerle nombre a una expresión de tipo (typedef, type) |
| **Fuertemente tipado** | El compilador **garantiza** que los programas que acepta se ejecutan sin errores de tipo |

La información de tipos puede ser **estática, dinámica o una combinación**. La estática sirve además para saber **cuánta memoria** asignar y cómo acceder a ella.

📘 Jurado distingue **semántica estática** (condiciones para que el programa tenga sentido, como los tipos) y **semántica dinámica** (qué código generar: dirección de la variable, evaluar, almacenar).

### Equivalencia de tipos

¿Cuándo dos expresiones de tipo son "el mismo tipo"?

- **Estructural:** son del mismo tipo básico o se formaron aplicando **el mismo constructor** a tipos equivalentes (C la usa para la mayoría de los tipos).
- **Por nombre:** son el mismo tipo simple o **tienen el mismo nombre de tipo**. Es **más restrictiva** (Pascal; C para struct).

> ✏️ **Probalo.** V o F *(Final 14/7/25, 1.b)*: "La equivalencia de tipos estructural permite que en C a un struct se le asigne un arreglo y viceversa, pues ambos tienen la misma estructura interna".

<details>
<summary>Respuesta</summary>
<p><strong>Falso.</strong> La equivalencia estructural compara la forma de construcción, pero un <strong>struct</strong> y un <strong>arreglo</strong> se construyen con <strong>constructores distintos</strong> (struct vs array), así que no tienen la misma estructura aunque ocupen los mismos bytes. Además, C usa equivalencia <strong>por nombre</strong> para los struct.</p>
</details>

### Sobrecarga y coerción

- **Sobrecarga:** el mismo nombre de operador (o función) para **operaciones distintas**. 2 + 3 es la suma entera y 2.1 + 3.0 la de punto flotante (otra instrucción de máquina). Se resuelve mirando los tipos de los operandos.
- **Expresiones de tipo mixto** (2.1 + 3): hay que hallar un **tipo común** compatible y convertir los valores antes de operar. 3 pasa a real y el resultado es real.
  - **Conversión explícita:** la escribe el programador (un cast).
  - **Coerción:** la conversión **automática** que inserta el verificador de tipos.

## La gramática de tipos de la cátedra

### Atributos

| Símbolo | Significado | Valores |
|---|---|---|
| 𝒩 | **nombre** (sarta) | 'X', 'CONT', … |
| ℳ | **modo de uso** | **V** (variable), **K** (constante) |
| 𝒯 | **tipo** | **B** (booleano), **Z** (entero), **R** (real) |
| 𝒜 | **ambiente**: relaciona cada nombre declarado con su tipo y su modo | ∅ = ambiente vacío |

**Orden parcial de tipos:** B ⊆ B, Z ⊆ Z, **Z ⊆ R**, R ⊆ R. "T ⊆ T'" significa que un valor de tipo T se puede usar donde se espera T' (un entero se puede asignar a un real, **no al revés**). sup{T, T'} es el menor tipo que contiene a los dos: sup{Z, R} = R.

**Operaciones del ambiente:**
- **ext(𝒜, N, T, M)** devuelve un ambiente nuevo, 𝒜 extendido con el nombre N de tipo T y modo M.
- **bus(N, 𝒜)** devuelve el <tipo, modo> de N: bus(N, ∅) = ⊥ (**error: no declarado**) y bus(N, ext(𝒜, N', T, M)) = (N = N') → <T, M>, bus(N, 𝒜).
- Busca **desde la declaración más reciente**: si hay una variable interna con el mismo nombre, **tapa** a la externa (alcance de bloque).

### Notación

- **𝒜c → 𝒜e**: el ambiente **se hereda** de c a e (heredado ⬇).
- **𝒯e ← B**: el tipo de e **se sintetiza** (⬆).
- **¡…!**: condición.

### Producciones (resumen)

| Producción | Ambiente (⬇) | Condición | Tipo (⬆) |
|---|---|---|---|
| p ::= c | ∅ → 𝒜c | | |
| c ::= write e | 𝒜c → 𝒜e | | |
| c ::= while e do c' | 𝒜c → 𝒜e → 𝒜c' | ¡𝒯e = B! | |
| c ::= read i | 𝒜c → 𝒜i | ¡ℳi = V! | |
| c ::= i := e | 𝒜c → 𝒜i → 𝒜e | **¡𝒯e ⊆ 𝒯i! ¡ℳi = V!** | |
| c ::= {s} | 𝒜c → 𝒜s | | |
| c ::= {var i : t; s} | **ext(𝒜c, 𝒩i, 𝒯t, V) → 𝒜s** | | |
| c ::= {const i = e; s} | **ext(𝒜c, 𝒩i, 𝒯e, K) → 𝒜s**, 𝒜c → 𝒜e | | |
| s ::= c \| s' ; c | 𝒜s → 𝒜s' → 𝒜c | | |
| e ::= true \| false | | | 𝒯e ← B |
| e ::= n | | | 𝒯e ← Z |
| e ::= n.n' | | | 𝒯e ← R |
| e ::= i | 𝒜e → 𝒜i | | 𝒯e ← 𝒯i |
| e ::= (e') | 𝒜e → 𝒜e' | | 𝒯e ← 𝒯e' |
| e ::= −e' | 𝒜e → 𝒜e' | ¡𝒯e' ∈ {Z, R}! | 𝒯e ← 𝒯e' |
| e ::= e' & e'' | 𝒜e → 𝒜e' → 𝒜e'' | ¡𝒯e' = 𝒯e'' = B! | 𝒯e ← B |
| e ::= e' ≤ e'' | 𝒜e → 𝒜e' → 𝒜e'' | ¡𝒯e', 𝒯e'' ∈ {Z, R}! | 𝒯e ← B |
| e ::= e' + e'' | 𝒜e → 𝒜e' → 𝒜e'' | ¡𝒯e', 𝒯e'' ∈ {Z, R}! | 𝒯e ← sup{𝒯e', 𝒯e''} |
| e ::= e' ? e'' : e''' | 𝒜e → 𝒜e' → 𝒜e'' → 𝒜e''' | ¡𝒯e' = B! ¡𝒯e'' ⊆ 𝒯e''' ∨ 𝒯e''' ⊆ 𝒯e''! | 𝒯e ← sup{𝒯e'', 𝒯e'''} |
| i ::= m | | ¡𝒩m ∉ palabras reservadas! | 𝒩i ← 𝒩m; **<𝒯i, ℳi> ← bus(𝒩i, 𝒜i)** |
| t ::= boolean \| integer \| real | | | 𝒯t ← B \| Z \| R |

**Observaciones:**
- Es una gramática **ambigua** (lo dice el título): e ::= e' + e'' no tiene precedencia. No importa para los tipos, pero sí para un analizador LR.
- **Solo hay − unario**: "X − 1" **no se puede derivar**. Por eso la Práctica 5, Ej. 8a pide agregar el − binario.
- **Una sola declaración por bloque**: {var i : t; s}. Para declarar dos variables se anidan bloques.
- **i := e exige ℳi = V**: no se puede asignar a una constante.
- 𝒜 es **heredado** (baja con los alcances) y 𝒯 es **sintetizado** (sube desde las hojas).

### Cómo analizar un programa (P5 Ej. 7)

1. Armá el árbol a grandes rasgos (bloques y comandos).
2. **Bajá el ambiente**: en cada {var …} o {const …} el ambiente se extiende.
3. En cada expresión, **subí el tipo** desde las hojas aplicando las reglas.
4. Verificá cada condición ¡…!. La primera que falla es el error.

**Ejemplo a) {var X: integer; X := 0}**
- 𝒜 del bloque interior: ext(∅, 'X', Z, V).
- X := 0: <𝒯i, ℳi> = bus('X', 𝒜) = <Z, V>; 𝒯e = Z (n).
- ¡Z ⊆ Z! ✓ ¡ℳi = V! ✓ → **correcto**.

> ✏️ **Probalo.** Analizá {var X: boolean; X := X + 2}.

<details>
<summary>Respuesta</summary>
<p>𝒜 = ext(∅, 'X', B, V). En X + 2: 𝒯e' = 𝒯X = B y 𝒯e'' = Z. La condición de +, ¡𝒯e', 𝒯e'' ∈ {Z, R}!, falla porque B ∉ {Z, R}. <strong>Error de tipos</strong>: no se puede sumar un booleano.</p>
</details>

## Errores frecuentes

- Pensar que Z ⊆ R permite asignar un real a un entero: es al revés (R ⊄ Z).
- Olvidar que bus encuentra la declaración **más interna**.
- No verificar el **modo** (asignar a un const).
- Aceptar sintácticamente cosas que la gramática no tiene (− binario, varias declaraciones en un bloque).
- Confundir **coerción** (automática) con **conversión explícita**.

## Puntos clave

- Tipo = valores + operaciones. Estructural vs por nombre. Sobrecarga vs coerción.
- Gramática de la cátedra: 𝒜 heredado (ambiente con ext/bus), 𝒯 sintetizado, ℳ = V/K.
- Z ⊆ R, sup para mezclar. Asignación: ¡𝒯e ⊆ 𝒯i! y ¡ℳi = V!.

---

## Ejercitación

### E1

Analizá con la gramática de la cátedra: {var X: integer; {var Y : real; Y := X ≤ 20}} *(P5 Ej. 7f)*

<details>
<summary>Respuesta - E1</summary>
<p>𝒜 interior = ext(ext(∅, X, Z, V), Y, R, V). X ≤ 20: 𝒯X = Z, 𝒯20 = Z, los dos ∈ {Z, R} ✓, así que 𝒯e ← <strong>B</strong>. Asignación Y := e: ¡B ⊆ R! <strong>falla</strong> (un booleano no se puede asignar a un real). <strong>Error de tipos.</strong></p>
</details>

### E2

¿Qué devuelve bus('Z', 𝒜) en {var X: integer; {var Y : real; X := Z}}? ¿Qué error es? *(P5 Ej. 7d)*

<details>
<summary>Respuesta - E2</summary>
<p>𝒜 = ext(ext(∅, 'X', Z, V), 'Y', R, V). bus('Z', 𝒜): 'Z' ≠ 'Y' → bus('Z', ext(∅, 'X', Z, V)): 'Z' ≠ 'X' → bus('Z', ∅) = <strong>⊥</strong>. <strong>Error: identificador no declarado.</strong> Ojo: 'Z' acá es un <strong>nombre</strong> de variable, no el tipo entero Z.</p>
</details>

### E3

Extendé la gramática con c ::= if e then c' else c''.

<details>
<summary>Respuesta - E3</summary>
<p>c ::= if e then c' else c'' 𝒜c → 𝒜e → 𝒜c' → 𝒜c'' ¡𝒯e = B!
Se agregan if, then y else a las palabras reservadas (la condición de i ::= m). Si también se agrega if…then sin else, la gramática hereda la ambigüedad del <strong>else colgante</strong>.</p>
</details>

### E4

V o F: "La coerción es una conversión de tipos que escribe explícitamente el programador".

<details>
<summary>Respuesta - E4</summary>
<p><strong>Falso.</strong> La coerción es la conversión <strong>automática</strong> que inserta el verificador de tipos (por ejemplo, 3 → 3.0 en 2.1 + 3). La que escribe el programador es la conversión <strong>explícita</strong> (un cast).</p>
</details>

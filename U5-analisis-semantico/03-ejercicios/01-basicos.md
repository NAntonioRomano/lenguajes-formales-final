# Ejercicios básicos — U5 Análisis semántico

> **Dificultad:** básica · clasificar atributos y evaluar árboles chicos.

---

## Ejercicio 1.1

**Tipo:** clasificar

En cada regla, ¿el atributo calculado es sintetizado o heredado?
a) E1 → E2 + T: E1.val << E2.val + T.val
b) D ::= T L: T.tipo >> L.tipoh
c) B1 → B2 b: B1.lg − 1 >> B2.lg
d) 𝒜c → 𝒜e en c ::= write e

<details>
<summary>Solución - Ejercicio 1.1</summary>
<p>a) <strong>Sintetizado</strong> (el padre se calcula con los hijos).
b) <strong>Heredado</strong> (L recibe información de su hermano izquierdo T).
c) <strong>Heredado</strong> (el hijo B2 recibe del padre B1).
d) <strong>Heredado</strong> (el ambiente baja del comando a la expresión).</p>
</details>

---

## Ejercicio 1.2

**Tipo:** evaluar

Con E1 → E2 + T, E → T, T1 → T2 \* F, T → F, F → num (todos .val sintetizados), decorá el árbol de 2 + 3 \* 4.

<details>
<summary>Solución - Ejercicio 1.2</summary>
<pre><code>E (14)
├── E (2) ── T (2) ── F (2) ── 2
├── +
└── T (12)
    ├── T (3) ── F (3) ── 3
    ├── *
    └── F (4) ── 4
</code></pre>
<p>Como la gramática respeta la precedencia, el * queda <strong>más abajo</strong> y se evalúa primero: 2 + 12 = <strong>14</strong>.</p>
</details>

---

## Ejercicio 1.3

**Tipo:** V/F

a) Los terminales pueden tener atributos heredados.
b) Un atributo sintetizado se puede calcular con atributos de un hermano.
c) Una gramática S-atribuida solo tiene atributos sintetizados.

<details>
<summary>Solución - Ejercicio 1.3</summary>
<p>a) <strong>F.</strong> Los terminales solo tienen sintetizados (valores léxicos que da el analizador léxico).
b) <strong>F.</strong> El sintetizado se calcula con los <strong>hijos</strong>. Con hermanos o padre es heredado.
c) <strong>V</strong> (📘 Jurado §6.3.1). Se evalúa directamente en un análisis ascendente.</p>
</details>

---

## Ejercicio 1.4

**Tipo:** tipos

Con Z ⊆ R y sup, ¿qué tipo tiene cada expresión y es válida? a) 3 + 2.5 b) true & (1 ≤ 2) c) −true d) (1 ≤ 2) ? 3 : 4.0

<details>
<summary>Solución - Ejercicio 1.4</summary>
<p>a) sup{Z, R} = <strong>R</strong> ✓
b) 1 ≤ 2 es B; B &amp; B = <strong>B</strong> ✓
c) ¡𝒯e' ∈ {Z, R}! falla con B: <strong>error</strong>
d) Condición B ✓; Z ⊆ R ✓, así que el tipo es sup{Z, R} = <strong>R</strong></p>
</details>

# U6.2 — Lenguajes tipo 0 y tipo 1: la jerarquía completa

> **Unidad:** U6 · **Nivel:** medio-exhaustivo · **Modo:** teoría (con V/F)
> **Fuentes:** `Material MT.pdf` · 📘 Jurado Tema 8 (pp. 123–127) y §9.1 (funciones calculables)

## Introducción

Para cerrar la jerarquía de Chomsky faltan los dos niveles de arriba. La cátedra dice de las gramáticas sin restricciones: **"no son de interés"** (en la práctica se trabaja con la MT). Igual hay que saber definiciones, inclusiones y qué autómata corresponde a cada tipo.

## Gramáticas tipo 0 (sin restricciones)

📘 Producciones **u ::= v** con u ∈ Σ⁺ (con **al menos un no terminal**) y v ∈ Σ\*. La parte izquierda puede tener varios símbolos y la derecha puede ser **más corta** (incluso λ): son **compresoras**, y las derivaciones pueden "achicar" la forma sentencial.
Equivalentes a las gramáticas **con estructura de frase**: xAy ::= xvy con v ∈ Σ\* (v puede ser λ).

📘 Ejemplo 8.1, L = {a^(2^i)}: S ::= ACaB, Ca ::= aaC, CB ::= DB | E, aD ::= Da, AD ::= AC, aE ::= Ea, AE ::= λ. C recorre la cadena **duplicando** cada a; D vuelve; E borra los marcadores.

Lenguajes generados: **recursivamente enumerables (RE)**, reconocidos por **MT**.

## Lenguajes RE vs recursivos

| | **Recursivamente enumerable** | **Recursivo** |
|---|---|---|
| Hay una MT que… | **acepta** las w ∈ L (para en F); con w ∉ L puede **no parar** | **para siempre**: acepta si w ∈ L y rechaza si no |
| Pertenencia | semidecidible | **decidible** |
| Generación por MT | en algún orden | en **orden creciente de longitud** |
| Función asociada (📘 §9.1) | dominio de una función **parcialmente calculable** | función característica **calculable** |

Recursivos ⊂ RE (inclusión **estricta**).

**📘 Teorema 8.1**
1. L recursivo ⟺ L y su complemento L̄ son RE (se corren las dos MT "en paralelo" y alguna para).
2. L recursivo ⟺ L̄ recursivo (se intercambian las salidas).
3. L1, L2 recursivos ⟹ L1 ∪ L2 recursivo.
4. L1, L2 RE ⟹ L1 ∪ L2 RE (pero la MT puede no parar si w ∉ L1 ∪ L2).

**Consecuencia:** si L es RE pero **no** recursivo, L̄ **no es RE**.

## Problema de la parada

📘 Dada una MT y un dato, **no existe ningún algoritmo** (ninguna MT H) que decida si la máquina **se detendrá o no**. Es **indecidible**. Idea: las MT se pueden **enumerar** (cada una es una cadena finita, como la numeración de Gödel), y si existiera H se podría construir una máquina que hace lo contrario de lo que H predice sobre sí misma: una contradicción (diagonalización).
Por eso, ante una MT que todavía no paró, **no se puede saber** si rechaza o le falta tiempo.

## Gramáticas tipo 1 (sensibles al contexto)

📘 **xAy ::= xvy** con A ∈ ΣN, x, y ∈ Σ\*, **v ∈ Σ⁺**: A se reemplaza por algo **no vacío**, solo **en el contexto** x_y. Se permite **S ::= λ** si λ ∈ L. **No hay producciones compresoras** (|lado derecho| ≥ |lado izquierdo|). Por eso las formas sentenciales nunca se achican y la pertenencia es **decidible**: todo lenguaje tipo 1 es **recursivo**.

**Autómata:** el **Autómata Linealmente Acotado (ALA)** es una MT cuya cinta está **acotada por los dos lados** con marcadores especiales (< y >). La cabeza no puede pasarlos, así que solo usa el espacio de la entrada.
Ejemplos típicos: **aⁿbⁿcⁿ**, {ww}, {a^(n²)}. Son tipo 1 y no CF.

## La jerarquía completa

| Tipo | Gramática | Producciones | Autómata | Lenguajes |
|---|---|---|---|---|
| **0** | sin restricciones | u ::= v, u con un VN | **MT** | recursivamente enumerables |
| **1** | sensible al contexto | xAy ::= xvy, v ≠ λ (+ S ::= λ) | **ALA** | sensibles al contexto |
| **2** | libre de contexto | A ::= v | **AP** (no determinista) | libres de contexto |
| **3** | regular | A ::= aB \| a (+ S ::= λ) | **AF** | regulares |

**L3 ⊂ L2 ⊂ L1 ⊂ Recursivos ⊂ L0 ⊂ todos los lenguajes**, con todas las inclusiones **estrictas**:
- a\* ∈ L3; aⁿbⁿ ∈ L2 − L3; aⁿbⁿcⁿ ∈ L1 − L2.
- Hay recursivos que no son tipo 1, y RE que no son recursivos (el lenguaje de la parada).
- **Hay lenguajes que no son ni RE**: las MT son numerables y los lenguajes sobre A no (2^(A\*) es no numerable).

**Diferencias de potencia por la memoria:** el AF no tiene memoria; el AP tiene una **pila** (solo ve el tope); el ALA tiene una cinta del **tamaño de la entrada**; la MT tiene una cinta **infinita**.

### ¿Hay lema del bombeo para tipo 1 y tipo 0?

**No, al menos no en la materia.** El bombeo funciona en U2 y U3 porque la memoria tiene una "forma" que obliga a repetir algo:
- en un **AF**, los estados son finitos, así que se repite un estado y aparece un rulo (U2.7);
- en una **CFG**, los no terminales son finitos y el árbol crece, así que se repite un no terminal (U3.3).

Una MT no tiene esa limitación: la cinta es **infinita** y la puede leer y escribir en cualquier orden, así que no hay nada que se vea obligada a repetir. Por eso, para mostrar que un lenguaje **no es** recursivo o **no es** RE, se usan otras herramientas:
- **Diagonalización**, como en el problema de la parada.
- **Reducción**: "si pudiera decidir L, podría decidir la parada".
- **Cardinalidad**: hay lenguajes que no son RE porque hay más lenguajes que MT.

Para ubicar un lenguaje en la jerarquía, el bombeo te lleva hasta acá: "no es tipo 3" (bombeo de U2) y "no es tipo 2" (bombeo de U3). Para mostrar que **es** tipo 1 o tipo 0, se construye la MT (o el ALA, o la gramática).

## Errores frecuentes

- Decir "todo lenguaje es reconocido por alguna MT": **no**, hay lenguajes no RE.
- Confundir RE con recursivo: RE solo garantiza que **para cuando w ∈ L**.
- Creer que tipo 1 admite producciones que achican: solo S ::= λ.
- Pensar que la tesis de Church-Turing es un teorema.

## Puntos clave

- Tipo 0 ↔ MT ↔ RE; tipo 1 ↔ ALA (cinta acotada) ↔ sensibles al contexto (recursivos).
- Recursivo ⟺ L y L̄ son RE. Problema de la parada: indecidible.
- Inclusiones estrictas: L3 ⊂ L2 ⊂ L1 ⊂ Rec ⊂ RE ⊂ P(A\*).

---

## Ejercitación

### E1

V o F: "Si L es recursivamente enumerable, su complemento también lo es".

<details>
<summary>Respuesta - E1</summary>
<p><strong>Falso.</strong> Si L y L̄ fueran RE, L sería recursivo (📘 Teorema 8.1.1). Contraejemplo: el lenguaje de la parada (pares &lt;M, w&gt; con M que para sobre w) es RE (se simula M y se acepta si para), pero su complemento no es RE.</p>
</details>

### E2

¿Por qué la pertenencia a un lenguaje tipo 1 es decidible y a uno tipo 0 no?

<details>
<summary>Respuesta - E2</summary>
<p>En tipo 1 <strong>no hay producciones compresoras</strong>: para derivar w solo hacen falta formas sentenciales de longitud ≤ |w|, que son <strong>finitas</strong>, y se pueden probar todas. En tipo 0 las formas pueden crecer y después achicarse, así que no hay cota y la búsqueda puede no terminar.</p>
</details>

### E3

Clasificá en el tipo más restrictivo: a) {aⁿbᵐ / n, m ≥ 0} b) {aⁿbⁿ} c) {aⁿbⁿcⁿ} d) {a^(n²)} e) {<M, w> / M para con w}

<details>
<summary>Respuesta - E3</summary>
<p>a) <strong>Tipo 3</strong> (a*b*). b) <strong>Tipo 2</strong> (un AP alcanza, un AF no). c) <strong>Tipo 1</strong> (no CF: lema de bombeo). d) <strong>Tipo 1</strong> (no CF; un ALA puede verificar que la longitud es un cuadrado). e) <strong>Tipo 0</strong>, RE <strong>no recursivo</strong> (problema de la parada).</p>
</details>

### E4

V o F: "Toda MT no determinista se puede simular con una MT determinista".

<details>
<summary>Respuesta - E4</summary>
<p><strong>Verdadero.</strong> El no determinismo <strong>no</strong> agrega potencia a la MT: la determinista explora las ramas por niveles (en anchura). Contraste: en los AP el no determinismo <strong>sí</strong> agrega potencia (APD ⊂ AP).</p>
</details>

# U6.1 — Máquinas de Turing

> **Unidad:** U6 Lenguajes sin restricciones · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** `Material MT.pdf` · `Practica 6 Máquinas de Turing.pdf` · 📘 Jurado Tema 7 (pp. 105–121) · Todas las MT de este archivo se verificaron por simulación sobre todas las cadenas cortas.

## Introducción

La **Máquina de Turing** (Turing, 1936–37) es un modelo de **cualquier** cómputo: un autómata finito que, en lugar de una pila, maneja una **cinta infinita** sobre la que puede **leer, escribir y moverse en los dos sentidos**. Reconoce los lenguajes **tipo 0** (recursivamente enumerables) y **calcula funciones**. Es el tope de la jerarquía de Chomsky y, por la tesis de Church-Turing, la definición formal de "algoritmo".

📘 **Contexto histórico (Jurado §7.1):** paradoja de Russell → sistema formal de Russell-Whitehead → Hilbert y el *Entscheidungsproblem* (¿hay un procedimiento para decidir si cualquier problema tiene solución?) → Gödel (1931, incompletitud) → Turing diseña su máquina como modelo de "procedimiento efectivo" y muestra que **hay problemas que ninguna MT resuelve**. En paralelo trabajaron Post, Church y Kleene.

## Funcionamiento

- Un **control finito** (estados).
- Una **cinta** dividida en celdas, infinita; inicialmente tiene la cadena de entrada y el resto **blancos** (□, en la cátedra b̸).
- Una **cabeza** que, salvo que se indique otra cosa, empieza sobre el **primer símbolo de la izquierda** de la entrada.
- Cada movimiento, según (estado, símbolo leído): **cambia de estado**, **escribe** un símbolo (puede ser el mismo) y **mueve** la cabeza **L** (izquierda), **R** (derecha) o **H** (no se mueve y **termina el análisis**).

## Definición formal (cátedra)

**MT = < Q, A, Γ, q0, F, δ >**

| | |
|---|---|
| Q | conjunto finito de estados |
| A | alfabeto de entrada |
| Γ | alfabeto de la cinta, **A ⊂ Γ**, con **□ ∈ Γ, □ ∉ A** |
| q0 ∈ Q | estado inicial |
| F ⊆ Q | estados de aceptación |
| δ : Q × Γ → Q × Γ × {R, L, H} | función de transición (**determinista**, puede ser **parcial**) |

📘 Jurado escribe MT = {Q, Σ, Γ, f, q0, b, F} con f : Q × Γ → Q × Γ × {I, D} (I = izquierda, D = derecha, y en algunos ejemplos P = parado).

**Descripción instantánea (DI):** (α, q, β): α es lo que está a la izquierda de la cabeza, q el estado y β lo que empieza **bajo** la cabeza (el primer símbolo de β es el que se lee).

**Movimientos (⊢)**, con δ(q, c) = (q', h, M):

| M | Antes | Después |
|---|---|---|
| **R** | (α b, q, c μ) | (α b h, q', μ) |
| **L** | (α b, q, c μ) | (α, q', b h μ) |
| **H** | (α b, q, c μ) | (α b, q', h μ) — **fin del análisis** |

**Lenguaje aceptado:** L(MT) = { α ∈ A\* / (λ, q0, α) ⊢\* (γ, q', μ), q' ∈ F }. Se acepta si se **llega a un estado final**; si la máquina se **traba** (no hay transición) en un estado no final, rechaza. También puede **no parar nunca** (ver U6.2).

**Dos usos:**
- **Reconocedora:** decide si w ∈ L (termina en qf o no).
- **Calculadora (transductora):** deja en la cinta el resultado de una función. Ahí lo que importa es **el contenido final de la cinta**.

> ⚠️ **Convenciones de la cátedra** (Práctica 6): si no se dice otra cosa, la cabeza arranca en el **extremo izquierdo** y la **sarta original no debe destruirse**. Si la consigna dice que se puede destruir, se puede. En los parciales: **cota máxima de estados** y "el resultado al final de la sarta, separado por @/\*".

## Primer ejemplo: paridad (📘 Jurado Ej. 7.2 = P6 Ej. 2)

Agrega al final un 0 si la cantidad de 1 es par y un 1 si es impar. q0 = "llevo una cantidad par", q1 = "impar".

| δ | 0 | 1 | □ |
|---|---|---|---|
| → q0 | q0, 0, R | q1, 1, R | qf, 0, L |
| q1 | q1, 0, R | q0, 1, R | qf, 1, L |

F = {qf} · 3 estados (con qf) · □ = blanco

**Cómo leer los grafos de MT:** cada renglón de un arco es **x / y, M** = "leo x, escribo y y me muevo M". Siempre se escriben las tres cosas, aunque el símbolo no cambie: **a / a, R** quiere decir "leo a, la dejo como está y me muevo a la derecha". Si un arco tiene varios renglones, son transiciones distintas (una por símbolo leído) que van al mismo estado.

<p align="center"><img src="../img/mt-paridad.svg" alt="Grafo mt-paridad"></p>

DI para 101:

```
(λ, q0, 101)
⊢ (1, q1, 01)
⊢ (10, q1, 1)
⊢ (101, q0, □)
⊢ (10, qf, 10)
```
4 movimientos · estado final: qf (acepta)

> ✏️ **Probalo.** 📘 Jurado Ej. 7.1 (complemento binario): δ(q0, 0) = (q0, 1, R), δ(q0, 1) = (q0, 0, R), δ(q0, □) = (q1, □, L), F = {q1}. ¿Qué queda en la cinta con 0110? Escribí las DI.

<p align="center"><img src="../img/mt-complemento.svg" alt="Grafo mt-complemento"></p>

| δ | 0 | 1 | □ |
|---|---|---|---|
| → q0 | q0, 1, R | q0, 0, R | q1, □, L |

F = {q1} · □ = blanco

<details>
<summary>Respuesta</summary>
<p>(λ, q0, 0110) ⊢ (1, q0, 110) ⊢ (10, q0, 10) ⊢ (100, q0, 0) ⊢ (1001, q0, □) ⊢ (100, q1, 1). Queda <strong>1001</strong> (cada bit invertido) y se acepta en q1.</p>
</details>

## Un AF es una MT que solo va a la derecha

Todo AFD se convierte en MT: δ_MT(q, a) = (δ(q, a), a, R) (lee sin cambiar nada) y, para cada q ∈ F, δ_MT(q, □) = (qf, □, H). Así se resuelve P6 Ej. 1.
Ejemplo, palabras sobre {a, b} **sin aaa** (P2 Ej. 11a):

| δ | a | b | □ |
|---|---|---|---|
| → q0 | q1, a, R | q0, b, R | qf, □, H |
| q1 | q2, a, R | q0, b, R | qf, □, H |
| q2 |  | q0, b, R | qf, □, H |

F = {qf} · 4 estados (con qf) · □ = blanco

<p align="center"><img src="../img/mt-noaaa.svg" alt="Grafo mt-noaaa"></p>

## Técnicas de construcción

1. **Marcar símbolos** (Jurado §7.4.3, "símbolos de chequeo"): cambiar el símbolo procesado por otro (a → A, 0 → X) para no contarlo dos veces. Si la sarta no se puede destruir, al final hay que **restaurar** (A → a).
2. **Ir y volver:** después de marcar, volver al extremo izquierdo (hasta el □) y arrancar de nuevo. Con un estado que "vuelve" y, en el □, hace R.
3. **Memoria en el estado** (📘 §7.4.1, almacenamiento en el control finito): para recordar un dato finito (el símbolo que se está copiando, un acarreo, un resto mod 3) se usa **un estado por valor**. Ejemplo: copiar → q3 = "llevo un 0", q4 = "llevo un 1".
4. **Primero verificar el formato** con una pasada de AF (por ejemplo, que sea a\*b\*c\*) y después contar. Así cada fase es simple.
5. **Escribir el resultado al final:** ir hasta el □ de la derecha, escribir el separador (\*, @) y después ir agregando el resultado.
6. **Subrutinas** (📘 §7.5): encadenar máquinas, M1 → M2, uniendo el estado final de M1 con el inicial de M2. Jurado multiplica unarios usando COPIAR como subrutina.

> ⚠️ **H termina la máquina.** No lo uses como "quedarse quieto y seguir": la transición con H es la **última**.

### Ejemplo completo: aⁿbⁿcⁿ, n ≥ 1, sin destruir la sarta (P6 Ej. 3a)

Idea: (1) q0–q3 verifican el formato a⁺b⁺c⁺ (un AF que avanza); (2) q4 vuelve; (3) q5–q8 marcan **a → A, b → B, c → C** de a una por vuelta; (4) cuando q5 encuentra B (no quedan a), q9 verifica que no queden b ni c sin marcar; (5) q10 restaura y acepta.

| δ | a | b | c | A | B | C | □ |
|---|---|---|---|---|---|---|---|
| → q0 | q1, a, R |  |  |  |  |  |  |
| q1 | q1, a, R | q2, b, R |  |  |  |  |  |
| q2 |  | q2, b, R | q3, c, R |  |  |  |  |
| q3 |  |  | q3, c, R |  |  |  | q4, □, L |
| q4 | q4, a, L | q4, b, L | q4, c, L |  |  |  | q5, □, R |
| q5 | q6, A, R |  |  | q5, A, R | q9, B, R |  |  |
| q6 | q6, a, R | q7, B, R |  |  | q6, B, R |  |  |
| q7 |  | q7, b, R | q8, C, L |  |  | q7, C, R |  |
| q8 | q8, a, L | q8, b, L | q8, c, L | q8, A, L | q8, B, L | q8, C, L | q5, □, R |
| q9 |  |  |  |  | q9, B, R | q9, C, R | q10, □, L |
| q10 |  |  |  | q10, a, L | q10, b, L | q10, c, L | qf, □, R |

F = {qf} · 12 estados (con qf) · □ = blanco

<p align="center"><img src="../img/mt-anbncn.svg" alt="Grafo mt-anbncn"></p>

> ✏️ **Probalo.** ¿Qué pasa con aabbc? ¿En qué estado se traba?

<details>
<summary>Respuesta</summary>
<p>El formato es correcto. 1.ª vuelta: AaBbC. 2.ª vuelta: q5 marca la 2.ª a, q6 marca la 2.ª b → q7 busca una c sin marcar, saltea C y llega al □: <strong>no hay transición q7, □</strong> → rechaza.</p>
</details>

## 📘 Variantes de la MT (todas equivalentes al modelo básico)

| Variante | Idea | ¿Más potencia? |
|---|---|---|
| Alfabeto binario Γ = {0, 1, □} | Codificar cada símbolo con n bits (2ⁿ⁻¹ < \|Γ\| ≤ 2ⁿ); cada transición se descompone en varias | No |
| Cinta limitada en un sentido | Plegar la cinta: celdas 0, 1, −1, 2, −2…; ≈ 6 veces más estados | No |
| Una sola operación por transición | Separar escribir / mover / cambiar de estado con estados intermedios | No |
| Memoria en el control finito | Estados [q, dato] | No |
| Pistas múltiples | Cada celda es una k-upla (útil para sumar binarios en 3 pistas) | No |
| Multicinta | k cintas con k cabezas; se simula con 2k pistas (contenido + marca de la cabeza) | No |
| No determinista | | No (se simula probando todas las ramas) |

Que todas sean equivalentes es uno de los argumentos a favor de la tesis de Church-Turing.

## 📘 MT universal y tesis de Church-Turing

- **MT universal (§7.6):** una MT que recibe en la cinta la **codificación de otra MT M** (sus transiciones como "registros" etiqueta-dato) más su entrada, y **simula** a M. Es el concepto de computadora con programa almacenado. Está formada por una MT que **localiza** la transición y otra que **copia** el dato.
- **MT generadora (§7.7):** con una cinta de salida escribe las palabras del lenguaje separadas por un símbolo. Si L es infinito, **no para nunca**. Para los **recursivos** puede generarlas en **orden creciente de longitud**.
- **Tesis de Church-Turing (§7.8):** "todo procedimiento algorítmico puede ser ejecutado por una MT". **No se demuestra** (algoritmo no tiene definición formal), pero se acepta porque: (1) nunca apareció un algoritmo que una MT no pueda ejecutar; (2) todas las mejoras a la MT resultaron equivalentes; (3) todos los otros modelos de cómputo (λ-cálculo, funciones recursivas, Post) son equivalentes.

## Errores frecuentes

- Moverse al marcar y "pisar" el blanco: si marcás el **último** símbolo y movés R, el estado siguiente lee □. Pensá a dónde queda la cabeza.
- Olvidarse de **restaurar** la sarta cuando no se puede destruir.
- Usar H en el medio de la máquina.
- Exceder la **cota de estados** del parcial: contá qf.
- No verificar el **formato** (aceptar abcabc como aⁿbⁿcⁿ, por ejemplo).
- Confundir "rechaza" (se traba en un estado no final) con "no para" (loop infinito).

## Puntos clave

- MT = <Q, A, Γ, q0, F, δ>, δ : Q × Γ → Q × Γ × {R, L, H}; DI (α, q, β).
- Acepta al llegar a F; puede rechazar trabándose o **no parar**.
- Técnicas: marcar, ir y volver, memoria en estados, verificar formato, separador + resultado al final, restaurar.
- Variantes = misma potencia. Church-Turing: MT = algoritmo.

---

## Ejercitación

### E1

Escribí las DI de la MT de paridad con la entrada 11. ¿Qué queda en la cinta?

<details>
<summary>Respuesta - E1</summary>
<pre><code>(λ, q0, 11)
⊢ (1, q1, 1)
⊢ (11, q0, □)
⊢ (1, qf, 10)
</code></pre>
<p>3 movimientos · estado final: qf (acepta)</p>
<p>Queda <strong>110</strong> (dos 1, par → se agrega un 0).</p>
</details>

### E2

V o F: "Una MT puede rechazar una cadena sin detenerse nunca".

<details>
<summary>Respuesta - E2</summary>
<p><strong>Verdadero.</strong> La MT tiene tres comportamientos posibles: para en un estado final (acepta), se traba en un estado no final (rechaza), o <strong>entra en un ciclo infinito</strong>. En ese último caso la cadena no es aceptada, pero no se sabe de antemano si va a parar (problema de la parada, U6.2).</p>
</details>

### E3

Diseñá una MT que reemplace cada a por b y cada b por a en una cadena sobre {a, b} y termine con la cabeza al principio.

<details>
<summary>Respuesta - E3</summary>
<p>q0: a → (q0, b, R); b → (q0, a, R); □ → (q1, □, L).
q1: a, b → (q1, =, L); □ → (qf, □, R).
Es como el complemento binario de Jurado, más una pasada de vuelta.</p>
<p align="center"><img src="../img/mt-e3.svg" alt="Grafo mt-e3"></p>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
<th>□</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ q0</td>
<td>q0, b, R</td>
<td>q0, a, R</td>
<td>q1, □, L</td>
</tr>
<tr>
<td>q1</td>
<td>q1, a, L</td>
<td>q1, b, L</td>
<td>qf, □, R</td>
</tr>
</tbody>
</table>
<p><em>F = {qf} · □ = blanco</em></p>
</details>

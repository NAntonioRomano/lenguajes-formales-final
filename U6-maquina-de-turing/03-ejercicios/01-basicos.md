# Ejercicios básicos — U6 Máquinas de Turing

> **Dificultad:** básica · leer una MT, escribir DI, definiciones.

---

## Ejercicio 1.1

**Tipo:** DI

Con la MT de sucesor binario (q0: 0, 1 → R; □ → q1, □, L · q1: 1 → q1, 0, L; 0 → qf, 1, H; □ → qf, 1, H), escribí las DI para 011.

<details>
<summary>Solución - Ejercicio 1.1</summary>
<pre><code>(λ, q0, 011)
⊢ (0, q0, 11)
⊢ (01, q0, 1)
⊢ (011, q0, □)
⊢ (01, q1, 1)
⊢ (0, q1, 10)
⊢ (λ, q1, 000)
⊢ (λ, qf, 100)
</code></pre>
<p>7 movimientos · estado final: qf (acepta)</p>
<p>Resultado <strong>100</strong> (3 + 1 = 4).</p>
</details>

---

## Ejercicio 1.2

**Tipo:** definición

Completá: MT = <Q, A, Γ, q0, F, δ> con δ : ____ → ____. ¿Qué relación hay entre A y Γ? ¿Dónde está el blanco?

<details>
<summary>Solución - Ejercicio 1.2</summary>
<p>δ : Q × Γ → Q × Γ × {R, L, H}. <strong>A ⊂ Γ</strong>; el blanco □ ∈ Γ pero □ ∉ A (no puede ser parte de la entrada).</p>
</details>

---

## Ejercicio 1.3

**Tipo:** V/F

a) La MT puede escribir sobre la cinta, el AP no. b) Toda MT para con cualquier entrada. c) Un AFD se puede ver como una MT que solo se mueve a la derecha y no escribe nada nuevo.

<details>
<summary>Solución - Ejercicio 1.3</summary>
<p>a) <strong>V</strong> en el sentido de la cinta: el AP no tiene cinta de escritura (su memoria es la pila, con acceso solo al tope); la MT lee y escribe en cualquier celda.
b) <strong>F</strong>: puede entrar en un loop infinito (problema de la parada).
c) <strong>V</strong>: δ_MT(q, a) = (δ(q, a), a, R), y □ → qf en los estados finales.</p>
</details>

---

## Ejercicio 1.4

**Tipo:** leer una MT

¿Qué hace esta MT? q0: 1 → (q0, 1, R); □ → (q1, 1, H). Entrada en unario.

<details>
<summary>Solución - Ejercicio 1.4</summary>
<p>Va al final y agrega un 1: calcula el <strong>sucesor en unario</strong> (n → n + 1). Termina con H en q1 (que tiene que estar en F).</p>
</details>

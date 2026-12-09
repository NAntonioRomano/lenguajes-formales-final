# Ejercicios avanzados — U6 Máquinas de Turing

> **Dificultad:** avanzada · subrutinas, cota de estados, varias fases.

---

## Ejercicio 3.1

**Tipo:** cota de estados

Triple de un decimal con ≤ 6 estados, arrancando a la derecha *(P6 Ej. 6)*. ¿Por qué alcanzan 3 estados "de trabajo"?

<details>
<summary>Solución - Ejercicio 3.1</summary>
<p>Porque el <strong>acarreo</strong> de multiplicar por 3 es como máximo 2 (3·9 + 2 = 29): los estados q0, q1 y q2 guardan el acarreo. Tabla completa en la <a href="05-guia-tp.md#ejercicio-6">guía resuelta, Ej. 6</a>. En general, para multiplicar por k el acarreo máximo es k − 1, así que hacen falta k estados de acarreo.</p>
</details>

---

## Ejercicio 3.2

**Tipo:** subrutinas (📘 Jurado §7.5)

Explicá cómo armar una MT que calcule f(x) = 2x² (unario) encadenando máquinas.

<details>
<summary>Solución - Ejercicio 3.2</summary>
<p>M1 calcula x² (como P6 Ej. 7d), M2 calcula 2x (duplicar, 📘 Ej. 7.3). Se <strong>encadenan</strong>: el estado final de M1 pasa al inicial de M2 sin cambiar nada: δ(qf₁, s) = (q0₂, s, …) para todo s ∈ Γ (Jurado usa el movimiento P, &quot;parado&quot;). Si M2 solo tiene que correr cuando M1 termina sobre cierto símbolo, se agrega la transición solo para ese símbolo (simulación de un <strong>if</strong>).</p>
</details>

---

## Ejercicio 3.3

**Tipo:** diseño completo

MT de a lo sumo 12 estados que, sobre {a, b}, acepte las cadenas con **la misma cantidad de a que de b** (en cualquier orden) sin modificarlas si se aceptan.

<details>
<summary>Solución - Ejercicio 3.3</summary>
<p>Es el 2P 2023 con &quot;1 a por 1 b&quot; en lugar de &quot;1 por 2&quot;:</p>
<ul>
<li>q0 busca una a → X (L) / q1 vuelve / q2 busca una b → Y (L) / q3 vuelve → q0.</li>
<li>q0 llega a □ → q4 verifica hacia la izquierda que no quede ninguna b sin marcar → q5 restaura → qf.</li>
</ul>
<p>7 estados. Es la tabla del <a href="04-tipo-examen.md#ejercicio-41">Ej. 4.1</a> sin q3/q4 (el segundo 1).</p>
</details>

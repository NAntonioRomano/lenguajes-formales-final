# Ejercicios básicos — U2 Lenguajes regulares

> **Dificultad:** básica · aplicar una definición o un procedimiento a un caso chico.

---

## Ejercicio 1.1

**Tipo:** traza

AFD sobre {0,1}: q0 –0→ q0, q0 –1→ q1, q1 –0→ q2, q1 –1→ q0, q2 –0→ q1, q2 –1→ q2, F = {q0}. Calculá δ\*(q0, 1101) y δ\*(q0, 110). ¿Qué lenguaje reconoce?

<p align="center"><img src="../img/ej2-b11.svg" alt="Grafo ej2-b11"></p>

| δ | 0 | 1 |
|---|---|---|
| → \* q0 | q0 | q1 |
| q1 | q2 | q0 |
| q2 | q1 | q2 |


<details>
<summary>Pista</summary>
<p>Mirá la transición como &quot;resto&quot;: δ(r, c) = (2r + c) mod 3.</p>
</details>

<details>
<summary>Solución - Ejercicio 1.1</summary>
<p>1101: q0 –1→ q1 –1→ q0 –0→ q0 –1→ q1. Termina en q1 ∉ F: rechaza (1101 = 13, y 13 mod 3 = 1).
110: q0 –1→ q1 –1→ q0 –0→ q0 ∈ F: acepta (110 = 6).
Reconoce los <strong>binarios múltiplos de 3</strong> (con λ y ceros a la izquierda).</p>
</details>

---

## Ejercicio 1.2

**Tipo:** completar

Completá el AFD (A = {a, b}): p –a→ q, q –b→ p, F = {p}. ¿Cambia el lenguaje? ¿Qué lenguaje es?

<details>
<summary>Solución - Ejercicio 1.2</summary>
<p>Se agrega el sumidero s: p –b→ s, q –a→ s, s –a,b→ s. <strong>No cambia el lenguaje</strong>: (ab)*.</p>
<p align="center"><img src="../img/ej2-b12.svg" alt="Grafo ej2-b12"></p>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ * p</td>
<td>q</td>
<td>s</td>
</tr>
<tr>
<td>q</td>
<td>s</td>
<td>p</td>
</tr>
<tr>
<td>s</td>
<td>s</td>
<td>s</td>
</tr>
</tbody>
</table>
</details>

---

## Ejercicio 1.3

**Tipo:** GR → AF

Dibujá (en tabla) el AF de la GR S ::= aS | bA, A ::= bA | a. ¿Es AFD?

<details>
<summary>Solución - Ejercicio 1.3</summary>
<table>
<thead>
<tr>
<th>δ</th>
<th>a</th>
<th>b</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ S</td>
<td>{S}</td>
<td>{A}</td>
</tr>
<tr>
<td>A</td>
<td>{Z}</td>
<td>{A}</td>
</tr>
<tr>
<td>* Z</td>
<td>∅</td>
<td>∅</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-01-l48.svg" alt="Grafo"></p>
<p><strong>Es determinista</strong> (a lo sumo un destino por símbolo); le falta el sumidero para ser completo. L = a*b⁺a.</p>
</details>

---

## Ejercicio 1.4

**Tipo:** clausura

Con las transiciones λ: 1 → 2, 2 → 3, 3 → 1, 4 → 2, calculá Clau(1), Clau(4) y Clau({1,4}).

<details>
<summary>Solución - Ejercicio 1.4</summary>
<p>Clau(1) = {1, 2, 3}. Clau(4) = {4, 2, 3, 1}. Clau({1,4}) = {1, 2, 3, 4}.</p>
</details>

---

## Ejercicio 1.5

**Tipo:** V/F

a) (a|b)\* = (a\*b\*)\* b) a\*b\* = (ab)\* c) (a\*)⁺ = a\*

<details>
<summary>Solución - Ejercicio 1.5</summary>
<p>a) <strong>V</strong> (regla 9 de Jurado).
b) <strong>F</strong>: aab ∈ a*b* y aab ∉ (ab)*.
c) <strong>V</strong>: (a*)⁺ = a*(a*)* = a*a* = a* (incluye λ porque a* la incluye).</p>
</details>

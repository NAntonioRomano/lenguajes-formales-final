# Ejercicios intermedios — U2 Lenguajes regulares

> **Dificultad:** intermedia · procedimientos completos de varios pasos.

---

## Ejercicio 2.1

**Tipo:** AFND-λ → AFD mínimo

AFND-λ sobre {a, b}: 0 –λ→ 1, 0 –λ→ 3, 1 –a→ 2, 2 –b→ 1, 3 –b→ 4, 4 –a→ 3, F = {1, 3}. Obtené el AFD mínimo completamente especificado y la ER.

<details>
<summary>Solución - Ejercicio 2.1</summary>
<p>Clau(0) = {0, 1, 3} (final). Clau del resto: unitarias.</p>
<table>
<thead>
<tr>
<th>AFD</th>
<th>conjunto</th>
<th>a</th>
<th>b</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ * D0</td>
<td>{0,1,3}</td>
<td>D1 = {2}</td>
<td>D2 = {4}</td>
</tr>
<tr>
<td>D1</td>
<td>{2}</td>
<td>∅</td>
<td>D3 = {1}</td>
</tr>
<tr>
<td>D2</td>
<td>{4}</td>
<td>D4 = {3}</td>
<td>∅</td>
</tr>
<tr>
<td>* D3</td>
<td>{1}</td>
<td>D1</td>
<td>∅</td>
</tr>
<tr>
<td>* D4</td>
<td>{3}</td>
<td>∅</td>
<td>D2</td>
</tr>
<tr>
<td>∅</td>
<td></td>
<td>∅</td>
<td>∅</td>
</tr>
</tbody>
</table>
<p>Particiones: Π₀ = {{D0,D3,D4}, {D1,D2,∅}}. Con a: D0 → D1, D3 → D1, D4 → ∅ (bloques: D1 y ∅ están en el mismo bloque). Con b: D0 → D2, D3 → ∅, D4 → D2. Por ahora no se separan. En el bloque no final: con a, D1 → ∅ y D2 → D4 (final), así que D2 se separa; con b, D1 → D3 (final) y ∅ → ∅, así que D1 se separa. Π₁ = {{D0,D3,D4}, {D1}, {D2}, {∅}}. Ahora con a: D0 → D1, D3 → D1, D4 → ∅, así que D4 se separa; con b: D0 → D2, D3 → ∅, así que D3 se separa. Π₂: todos distintos. <strong>Ya era mínimo</strong> (6 estados).
ER: <strong>(ab)* | (ba)*</strong>. Las dos ramas son (ab)* y (ba)*, y λ está en ambas.</p>
</details>

---

## Ejercicio 2.2

**Tipo:** AF → ER

Obtené la ER del AFD: q0 –a→ q1, q0 –b→ q0, q1 –a→ q1, q1 –b→ q2, q2 –a→ q1, q2 –b→ q0, F = {q2}.

<details>
<summary>Solución - Ejercicio 2.2</summary>
<p>Ecuaciones (Xᵢ = cadenas de qᵢ a un final):
X0 = bX0 | aX1
X1 = aX1 | bX2
X2 = aX1 | bX0 | λ
Arden en X1: X1 = a*bX2. Sustituyo: X2 = aa*bX2 | bX0 | λ = a⁺bX2 | bX0 | λ, y por Arden X2 = (a⁺b)*(bX0 | λ).
X0 = bX0 | aa*b(a⁺b)*(bX0 | λ) = (b | a⁺b(a⁺b)*b)X0 | a⁺b(a⁺b)*.
Por Arden: <strong>X0 = (b | (a⁺b)⁺b)*(a⁺b)⁺</strong>.
Es el lenguaje de las cadenas que <strong>terminan en ab</strong> (el AFD recuerda el sufijo). Una ER más simple y equivalente: <strong>(a|b)*ab</strong>.</p>
</details>

---

## Ejercicio 2.3

**Tipo:** producto

AFD para L1 ∩ L2 con L1 = "la longitud es par" y L2 = "contiene al menos una b", sobre {a, b}.

<details>
<summary>Solución - Ejercicio 2.3</summary>
<p>Estados (paridad, ¿vi b?): (P,n), (I,n), (P,s), (I,s). Inicial (P,n). Final (P,s).</p>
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
<td>→ (P,n)</td>
<td>(I,n)</td>
<td>(I,s)</td>
</tr>
<tr>
<td>(I,n)</td>
<td>(P,n)</td>
<td>(P,s)</td>
</tr>
<tr>
<td>* (P,s)</td>
<td>(I,s)</td>
<td>(I,s)</td>
</tr>
<tr>
<td>(I,s)</td>
<td>(P,s)</td>
<td>(P,s)</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/ej-02-l99.svg" alt="Grafo"></p>
<p>Chequeo: ab ✓, ba ✓, aa ✗, b ✗.</p>
</details>

---

## Ejercicio 2.4

**Tipo:** minimización

Minimizá: A –0→ B, A –1→ C; B –0→ A, B –1→ D; C –0→ E, C –1→ F; D –0→ E, D –1→ F; E –0→ E, E –1→ F; F –0→ F, F –1→ F. F = {C, D, E}.

<p align="center"><img src="../img/ej2-i24q.svg" alt="Grafo ej2-i24q"></p>

| δ | 0 | 1 |
|---|---|---|
| → A | B | C |
| B | A | D |
| \* C | E | F |
| \* D | E | F |
| \* E | E | F |
| F | F | F |


<details>
<summary>Solución - Ejercicio 2.4</summary>
<p>Π₀ = {{C,D,E}, {A,B,F}}.</p>
<ul>
<li>{C,D,E}: con 0, C → E, D → E, E → E (todos finales); con 1 todos → F. No se parte.</li>
<li>{A,B,F}: con 1, A → C (F), B → D (F), F → F (no F). <strong>F se separa.</strong> Con 0, A → B y B → A.
Π₁ = {{C,D,E}, {A,B}, {F}}. {A,B}: con 0 se mandan entre sí, con 1 van a {C,D,E}. Estable.
<strong>Mínimo:</strong> [AB] –0→ [AB], [AB] –1→ [CDE], [CDE] –0→ [CDE], [CDE] –1→ [F], [F] –0,1→ [F]. Final [CDE].
L = 0*10*: exactamente un 1.</li>
</ul>
<p align="center"><img src="../img/ej2-i24.svg" alt="Grafo ej2-i24"></p>
<table>
<thead>
<tr>
<th>δ</th>
<th>0</th>
<th>1</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ [AB]</td>
<td>[AB]</td>
<td>[CDE]</td>
</tr>
<tr>
<td>* [CDE]</td>
<td>[CDE]</td>
<td>[F]</td>
</tr>
<tr>
<td>[F]</td>
<td>[F]</td>
<td>[F]</td>
</tr>
</tbody>
</table>
</details>

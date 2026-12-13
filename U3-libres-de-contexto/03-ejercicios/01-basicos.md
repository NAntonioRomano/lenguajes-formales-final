# Ejercicios básicos — U3 Lenguajes independientes del contexto

> **Dificultad:** básica · aplicar definiciones a casos chicos.
> **Pila:** arranca **vacía**; todo AP empieza con ini –λ, λ/z0→ (carga del fondo). Está en los grafos y cuadros; en las listas de δ(...) del texto se omite.

---

## Ejercicio 1.1

**Tipo:** derivaciones

Con S ::= AB, A ::= aA | a, B ::= bB | b, dá la derivación más a la izquierda y la más a la derecha de aabb, y el árbol. ¿Qué tipo de lenguaje genera?

<details>
<summary>Solución - Ejercicio 1.1</summary>
<p>lm: S ⇒ AB ⇒ aAB ⇒ aaB ⇒ aabB ⇒ aabb
rm: S ⇒ AB ⇒ AbB ⇒ Abb ⇒ aAbb ⇒ aabb</p>
<pre><code>        S
      /   \
     A     B
    / \   / \
   a   A b   B
       |     |
       a     b
</code></pre>
<p>Genera <strong>a⁺b⁺, que es regular (tipo 3)</strong>, aunque la gramática sea CF (Coloquio 2025, 1b).</p>
</details>

---

## Ejercicio 1.2

**Tipo:** traza

AP para aⁿbⁿ: δ(q0,a,z0) = (q1,Az0), δ(q1,a,A) = (q1,AA), δ(q1,b,A) = (q2,λ), δ(q2,b,A) = (q2,λ), δ(q2,λ,z0) = (q3,z0), F = {q0, q3}. Hacé la secuencia de DI para aaabbb y para aabbb.

<details>
<summary>Solución - Ejercicio 1.2</summary>
<p>aaabbb: (ini,aaabbb,λ) ⊢ (q0,aaabbb,z0) ⊢ (q1,aabbb,Az0) ⊢ (q1,abbb,AAz0) ⊢ (q1,bbb,AAAz0) ⊢ (q2,bb,AAz0) ⊢ (q2,b,Az0) ⊢ (q2,λ,z0) ⊢ (q3,λ,z0). <strong>Acepta.</strong>
aabbb: … ⊢ (q2,b,z0) ⊢ (q3,b,z0). Queda una b sin leer y no hay transición: <strong>rechaza.</strong></p>
</details>

---

## Ejercicio 1.3

**Tipo:** diseño de CFG

Dá CFG para: a) aⁿb³ⁿ, n ≥ 0 b) aⁿcbⁿ, n ≥ 1 c) {aⁿbᵐ / m ≥ n}

<details>
<summary>Solución - Ejercicio 1.3</summary>
<p>a) S ::= aSbbb | λ
b) S ::= aSb | acb
c) S ::= aSb | Sb | λ. Se puede escribir sin ambigüedad: S ::= aSb | B, B ::= bB | λ.</p>
</details>

---

## Ejercicio 1.4

**Tipo:** determinismo

¿Es determinista? δ(q,a,z0) = (q,Az0), δ(q,a,A) = (q,AA), δ(q,b,A) = (p,λ), δ(q,λ,A) = (r,A).

<details>
<summary>Solución - Ejercicio 1.4</summary>
<p><strong>No.</strong> En el estado q con A en el tope están definidas δ(q, λ, A) <strong>y</strong> δ(q, a, A) (y δ(q, b, A)): el AP puede elegir entre moverse sin leer o leer.</p>
<p align="center"><img src="../img/ej3-b14.svg" alt="Grafo ej3-b14"></p>
<table>
<thead>
<tr>
<th>Estado</th>
<th>Lee</th>
<th>Tope</th>
<th>Apila</th>
<th>Va a</th>
</tr>
</thead>
<tbody>
<tr>
<td>→ ini</td>
<td>λ</td>
<td>λ</td>
<td>z0</td>
<td>q</td>
</tr>
<tr>
<td>q</td>
<td>a</td>
<td>z0</td>
<td>Az0</td>
<td>q</td>
</tr>
<tr>
<td>q</td>
<td>a</td>
<td>A</td>
<td>AA</td>
<td>q</td>
</tr>
<tr>
<td>q</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>p</td>
</tr>
<tr>
<td>q</td>
<td>λ</td>
<td>A</td>
<td>A</td>
<td>r</td>
</tr>
</tbody>
</table>
<p><em>F = {∅} · modo T</em></p>
</details>

---

## Ejercicio 1.5

**Tipo:** operaciones

G1: S1 ::= aS1 | b y G2: T ::= cTd | λ. Escribí la gramática completa (4-upla) de L1·L2.

<details>
<summary>Solución - Ejercicio 1.5</summary>
<p>G = &lt; {a, b, c, d}, {S, S1, T}, S, {S ::= S1T, S1 ::= aS1 | b, T ::= cTd | λ} &gt;. L = a*b·cⁿdⁿ.</p>
</details>

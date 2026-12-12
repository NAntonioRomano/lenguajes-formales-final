# U2.5 — Minimización de AFD

> **Unidad:** U2 Lenguajes regulares · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** Apunte `Material AF.pdf` (pp. 2–3) · Apunte `Minimización AFD.PDF` (Alfonseca-UPC cap. 5) · Jurado §4.5 (pp. 43–47) · `Propiedades_LR.pdf` §4.2

## Introducción

Determinizar un AFND o construir un AFD "a mano" suele dar más estados de los necesarios. **Minimizar** es construir otro AFD que reconozca **el mismo lenguaje con el menor número posible de estados**. La idea (apunte): *eliminar un estado siempre que ya exista otro que realiza la misma función*. Dos estados "realizan la misma función" cuando, desde cualquiera de los dos, **toda palabra produce el mismo resultado** (aceptar o rechazar). Esos estados se llaman **indistinguibles** y se funden en uno. El resultado, el **AFD mínimo**, es **único** salvo el nombre de los estados, y eso da un método para decidir si dos AF o dos ER son equivalentes.

## Estados indistinguibles

Sea M = <Q, A, δ, q0, F> un AFD. Dos estados p, q son **indistinguibles** (equivalentes), p ≡ q, si (apunte; Jurado p. 43):

```
p ≡ q   ⇔   ∀ x ∈ A* :  ( δ*(p, x) ∈ F  ⇔  δ*(q, x) ∈ F )
```

Son **distinguibles** (p ≢ q) si existe **alguna** cadena x que lleva a uno a aceptación y al otro no. Esa x se llama **cadena distinguidora**.

Tres detalles de la definición que suelen tomar:
1. Es **∀ x ∈ A\***: todas las **cadenas**, no solo los símbolos.
2. Incluye **x = λ**: un estado final y uno no final siempre son distinguibles (λ los separa).
3. Compara **pertenencia a F**, no igualdad de estados: p y q pueden ir a estados **distintos** y aun así ser indistinguibles, si esos estados también lo son.

**Final 4/8/25, consigna 4:** *"En un AFD, dos estados Q1 y Q2 son indistinguibles si se verifica que δ\*(Q1,a) = δ\*(Q2,a), ∀a ∈ A"* → **Falso**, por tres motivos:
- **No es necesario:** p y q pueden ir con a a estados **distintos pero equivalentes**. Ejemplo: AFD de a\* con p –a→ q, q –a→ p y F = {p, q}. Se cumple p ≡ q (los dos aceptan todo), pero δ(p, a) = q ≠ p = δ(q, a).
- **No es suficiente:** si p ∈ F y q ∉ F con las mismas transiciones, son distinguibles con x = λ.
- Habla de **símbolos** (a ∈ A) en vez de **cadenas** (x ∈ A\*) y de **igualdad de estados** en vez de **pertenencia a F**.

El AFD de a\* del primer punto: p ≡ q aunque δ(p, a) ≠ δ(q, a).

<p align="center"><img src="../img/min-astar.svg" alt="Grafo min-astar"></p>

La definición correcta es la de arriba.

La indistinguibilidad es una **relación de equivalencia** (reflexiva, simétrica, transitiva), así que parte Q en **clases**. Cada clase será un estado del AFD mínimo.

## Algoritmo de particiones (≡ₖ)

Probar "∀ x" directamente es imposible: hay infinitas cadenas. El algoritmo trabaja por **longitud de cadena**: p ≡ₖ q si ninguna cadena de longitud ≤ k los distingue. El apunte lo define así:

```
q ≡0 q'    ⇔  (q ∈ F y q' ∈ F)  o  (q ∉ F y q' ∉ F)
q ≡k+1 q'  ⇔  q ≡k q'  y  ∀ a ∈ A:  δ(q, a) ≡k δ(q', a)
```

**Algoritmo** (apunte; Jurado Alg. 4.1):
1. **Previo:** eliminar los estados **inalcanzables** y **completar** el AFD con un sumidero si es parcial.
2. **Π₀ = {Q − F, F}**: separar finales de no finales.
3. **Πₖ₊₁ a partir de Πₖ:** dentro de cada bloque, dos estados quedan juntos solo si, **para cada símbolo**, van a estados del **mismo bloque** de Πₖ. Si no, el bloque se parte.
4. Si Πₖ₊₁ = Πₖ, terminar. Cada bloque es un estado del AFD mínimo.

Como cada paso solo puede partir bloques y hay |Q| estados, el algoritmo termina en a lo sumo |Q| − 2 refinamientos.

**Ejemplo (Jurado Ej. 4.3, p. 44).** AFD de (a|b)\*abb, con F = {E}:

| δ | a | b |
|---|---|---|
| → A | B | C |
| B | B | D |
| C | B | C |
| D | B | E |
| \* E | B | C |

<p align="center"><img src="../img/min-jurado.svg" alt="Grafo min-jurado"></p>

- **Π₀** = { {E}, {A, B, C, D} }
- Bloque {A,B,C,D}: con a todos van a B (mismo bloque). Con b: A→C, B→D, C→C (todos en el bloque grande), pero D→E (bloque {E}). **D se separa.**
  **Π₁** = { {E}, {A, B, C}, {D} }
- Bloque {A,B,C}: con a todos van a B. Con b: A→C y C→C (en {A,B,C}), pero B→D (en {D}). **B se separa.**
  **Π₂** = { {E}, {A, C}, {B}, {D} }
- Bloque {A,C}: con a los dos van a B y con b los dos van a C (bloque {A,C}). **No se parte.** Π₃ = Π₂, fin.

**AFD mínimo** (4 estados, [AC] inicial):

| δ | a | b |
|---|---|---|
| → [AC] | [B] | [AC] |
| [B] | [B] | [D] |
| [D] | [B] | [E] |
| \* [E] | [B] | [AC] |

<p align="center"><img src="../img/min-jurado-min.svg" alt="Grafo min-jurado-min"></p>

Las cadenas distinguidoras confirman las separaciones: D vs A con x = b (δ(D,b) = E ∈ F, δ(A,b) = C ∉ F); B vs A con x = bb.

## Autómata cociente

Formalmente, el AFD mínimo es el **autómata cociente** M/≡ (apunte `Minimización AFD.PDF`):

```
Q'  = { [q] / q ∈ Q }          (clases de equivalencia)
q0' = [q0]
F'  = { [q] / q ∈ F }
δ'([q], a) = [ δ(q, a) ]
```

δ' está **bien definida**: si p ≡ q, entonces δ(p, a) ≡ δ(q, a) para todo a. Si no fuera así, una cadena ax distinguiría p de q.

## Unicidad y equivalencia de autómatas

Para cada lenguaje regular, el AFD mínimo (completo y sin inalcanzables) es **único salvo renombre de estados**. Esto da un método para decidir si dos AFD (o ER, o GR) son equivalentes:

**Método de Jurado (p. 46):** unir los dos AFD en uno solo (estados disjuntos; el autómata no es conexo) y aplicar el algoritmo de particiones. **Son equivalentes si y solo si los dos estados iniciales quedan en el mismo bloque.**

Alternativa: minimizar los dos por separado y comprobar que los mínimos son iguales salvo nombres.

> 📘 **Myhill-Nerode (Jurado §4.11.2).** Un lenguaje L es regular si y solo si la relación x R_L y ⇔ (∀z: xz ∈ L ⇔ yz ∈ L) tiene **finitas clases**. El AFD mínimo tiene **un estado por clase**. Para aⁿbⁿ las clases [a], [aa], [aaa], … son todas distintas (aⁱ y aʲ los distingue z = bⁱ): hay infinitas, así que no es regular.

> ✏️ **Probalo.** En un AFD completo, p ∈ F, q ∉ F, y δ(p, a) = δ(q, a) para todo a ∈ A. ¿Son indistinguibles?

<details>
<summary>Respuesta</summary>
<p><strong>No.</strong> La cadena λ los distingue: δ*(p, λ) = p ∈ F y δ*(q, λ) = q ∉ F. Ya están separados en Π₀.</p>
</details>

## Errores frecuentes

- Minimizar sin eliminar inalcanzables → el resultado no es mínimo (un inalcanzable puede quedar como bloque aparte).
- Minimizar un AFD incompleto sin sumidero → los estados con transición "faltante" deben compararse contra el sumidero; si no lo agregás, la partición puede salir mal.
- Separar estados porque van a estados **distintos** → hay que mirar si van al mismo **bloque**.
- Comparar con la partición nueva mientras se la construye → cada paso compara contra la partición **anterior** Πₖ.
- Minimizar un AFND directamente → el algoritmo es para **AFD**: primero determinizar.
- Dar la definición de indistinguibles con símbolos o con igualdad de estados (Final 4/8/25).

## Puntos clave

- p ≡ q ⇔ ∀x ∈ A\*: δ\*(p,x) ∈ F ⇔ δ\*(q,x) ∈ F. Incluye x = λ.
- Algoritmo: sacar inalcanzables, completar, Π₀ = {Q−F, F}, refinar por bloques destino hasta que se estabilice.
- El AFD mínimo es único: sirve para probar equivalencias.
- Minimizar (fundir equivalentes) ≠ simplificar (sacar muertos/inaccesibles), según Jurado.

---

## Ejercitación

### E1

Minimizá (Jurado 4.1): q0 –a→ q1, q0 –b→ q2; q1 –a→ q3, q1 –b→ q2; q2 –a→ q4, q2 –b→ q1; q3 –a→ q4, q3 –b→ q3; q4 –a→ q3, q4 –b→ q4. F = {q3, q4}.

<p align="center"><img src="../img/min-e1.svg" alt="Grafo min-e1"></p>

| δ | a | b |
|---|---|---|
| → q0 | q1 | q2 |
| q1 | q3 | q2 |
| q2 | q4 | q1 |
| \* q3 | q4 | q3 |
| \* q4 | q3 | q4 |

<details>
<summary>Respuesta - E1</summary>
<ul>
<li>Π₀ = { {q3,q4}, {q0,q1,q2} }</li>
<li>{q3,q4}: con a q3→q4 y q4→q3 (mismo bloque), con b q3→q3 y q4→q4. No se parte.</li>
<li>{q0,q1,q2}: con a, q0→q1 (no final) pero q1→q3 y q2→q4 (finales). <strong>q0 se separa.</strong> Con b todos van a {q0,q1,q2}.</li>
<li>Π₁ = { {q3,q4}, {q1,q2}, {q0} }</li>
<li>{q1,q2}: con a q1→q3, q2→q4 (mismo bloque). Con b q1→q2, q2→q1 (mismo bloque). No se parte. <strong>Π₂ = Π₁.</strong></li>
</ul>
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
<td>→ [q0]</td>
<td>[q1q2]</td>
<td>[q1q2]</td>
</tr>
<tr>
<td>[q1q2]</td>
<td>[q3q4]</td>
<td>[q1q2]</td>
</tr>
<tr>
<td>* [q3q4]</td>
<td>[q3q4]</td>
<td>[q3q4]</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/min-e1-min.svg" alt="Grafo min-e1-min"></p>
<p>Ojo: el primer símbolo, sea a o b, lleva a [q1q2]. Desde ahí las b no cambian nada y la primera a lleva a [q3q4], que es final y absorbe todo. Acepta las cadenas que tienen <strong>alguna a después del primer símbolo</strong>: <strong>(a|b)b*a(a|b)*</strong>. Chequeo: ba ✓ (q0 –b→ q2 –a→ q4), aa ✓, ab ✗, a ✗.</p>
</details>

### E2

Dado el AFD (P2 Ej. 11a, "no contiene aaa") con estados q0, q1, q2 (finales) y q3 (sumidero), ¿es mínimo? Justificá con cadenas distinguidoras.

<details>
<summary>Respuesta - E2</summary>
<p align="center"><img src="../img/afd-noaaa.svg" alt="Grafo afd-noaaa"></p>
<p><strong>Sí, es mínimo.</strong> Hace falta que cada par sea distinguible:</p>
<ul>
<li>q3 vs los otros: λ (q3 ∉ F, los demás ∈ F).</li>
<li>q2 vs q0: &quot;a&quot; (q2 –a→ q3 ✗, q0 –a→ q1 ✓).</li>
<li>q2 vs q1: &quot;a&quot; (q2 → q3 ✗, q1 → q2 ✓).</li>
<li>q1 vs q0: &quot;aa&quot; (q1 → q2 → q3 ✗; q0 → q1 → q2 ✓).
4 clases distintas: no se puede reducir.</li>
</ul>
</details>

### E3

V o F, justificando: "Si dos estados de un AFD van, con cada símbolo, a estados indistinguibles, entonces son indistinguibles".

<details>
<summary>Respuesta - E3</summary>
<p><strong>Falso.</strong> Falta que tengan la misma condición de aceptación. Contraejemplo: p final y q no final, ambos con todas sus transiciones al mismo estado r. Van a estados iguales (indistinguibles), pero λ los distingue. Lo correcto: p ≡ q ⇔ (p ∈ F ⇔ q ∈ F) <strong>y</strong> δ(p,a) ≡ δ(q,a) para todo a.</p>
</details>

### E4

Usá el método de Jurado para decidir si son equivalentes:
M1: p –a→ q, p –b→ p; q –a→ q, q –b→ p. F1 = {q}.
M2: u –a→ v, u –b→ w; v –a→ v, v –b→ w; w –a→ v, w –b→ w. F2 = {v}.

<p align="center"><img src="../img/min-e4-m1.svg" alt="Grafo min-e4-m1"></p>

| δ | a | b |
|---|---|---|
| → p | q | p |
| \* q | q | p |

<p align="center"><img src="../img/min-e4-m2.svg" alt="Grafo min-e4-m2"></p>

| δ | a | b |
|---|---|---|
| → u | v | w |
| \* v | v | w |
| w | v | w |

<details>
<summary>Respuesta - E4</summary>
<p>Unión: Π₀ = { {q, v}, {p, u, w} }.</p>
<ul>
<li>{q,v}: con a, q→q y v→v (bloque {q,v}); con b, q→p y v→w (bloque {p,u,w}). No se parte.</li>
<li>{p,u,w}: con a todos van a {q,v} (p→q, u→v, w→v); con b todos van a {p,u,w}. No se parte.
Estable. <strong>p y u (iniciales) están en el mismo bloque, así que M1 ≡ M2.</strong> Ambos aceptan las cadenas que terminan en a. El mínimo tiene 2 estados.</li>
</ul>
<p align="center"><img src="../img/min-e4-min.svg" alt="Grafo min-e4-min"></p>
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
<td>→ [p,u,w]</td>
<td>[q,v]</td>
<td>[p,u,w]</td>
</tr>
<tr>
<td>* [q,v]</td>
<td>[q,v]</td>
<td>[p,u,w]</td>
</tr>
</tbody>
</table>
</details>

### E5

¿Cuántos estados tiene el AFD mínimo de L = {w ∈ {a,b}\* / |w| mod 4 = 0}? Justificá con Myhill-Nerode o con cadenas distinguidoras.

<details>
<summary>Respuesta - E5</summary>
<p><strong>4 estados</strong> (restos 0, 1, 2, 3 de la longitud), y son necesarios: λ, a, aa, aaa están en clases distintas. Por ejemplo aⁱ y aʲ (0 ≤ i &lt; j ≤ 3) se distinguen con z = a^(4−j): aʲz tiene longitud 4 ∈ L y aⁱz tiene longitud 4 − (j − i), que no es múltiplo de 4. Con 4 clases, 4 estados mínimo. No hace falta sumidero: ninguna transición falta.</p>
<p align="center"><img src="../img/min-e5.svg" alt="Grafo min-e5"></p>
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
<td>→ * r0</td>
<td>r1</td>
<td>r1</td>
</tr>
<tr>
<td>r1</td>
<td>r2</td>
<td>r2</td>
</tr>
<tr>
<td>r2</td>
<td>r3</td>
<td>r3</td>
</tr>
<tr>
<td>r3</td>
<td>r0</td>
<td>r0</td>
</tr>
</tbody>
</table>
</details>

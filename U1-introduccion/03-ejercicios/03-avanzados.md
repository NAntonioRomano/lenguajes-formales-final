# Ejercicios avanzados — U1 Introducción

> **Dificultad:** avanzada · combinan definiciones con justificación formal

---

## Ejercicio 3.1

**Tipo:** desarrollo

Sean L₁ = {a}\* y L₂ = {b}\*. ¿Es (L₁ ∪ L₂)\* = (L₁L₂)\*? ¿Y (L₁ ∪ L₂)\* = L₁\*L₂\*? Justificá con contraejemplos o demostración.

<details>
<summary>Solución - Ejercicio 3.1</summary>
<p>L₁ ∪ L₂ contiene a y b, así que (L₁ ∪ L₂)* = {a,b}*.
<strong>(L₁L₂)* = {a,b}*: sí.</strong> (⊆) es obvio. (⊇) Toda palabra de {a,b}* es una concatenación de símbolos sueltos, y cada a = a·λ ∈ L₁L₂ y cada b = λ·b ∈ L₁L₂. Entonces cada símbolo es una palabra de L₁L₂ y la concatenación está en (L₁L₂)*.
<strong>L₁*L₂* = a*b* ≠ {a,b}*:</strong> ba ∈ {a,b}* pero ba ∉ a*b*.</p>
</details>

---

## Ejercicio 3.2

**Tipo:** desarrollo

Diseñá una gramática para L = {w ∈ {a,b}\* / |w|ₐ = |w|_b} y argumentá por qué genera **exactamente** L (inclusión en ambos sentidos).

<details>
<summary>Pista</summary>
<p>Toda palabra no vacía de L se descompone según su primer símbolo y el primer punto donde la cuenta vuelve a cero.</p>
</details>

<details>
<summary>Solución - Ejercicio 3.2</summary>
<p>G: S ::= aSbS | bSaS | λ.
<strong>L(G) ⊆ L:</strong> cada regla agrega igual cantidad de a's y b's (0 o 1 de cada), así que por inducción en la derivación toda cadena generada está balanceada.
<strong>L ⊆ L(G):</strong> por inducción en |w|. λ se genera. Si w ∈ L, w ≠ λ y w empieza con a, sea d(prefijo) = #a − #b. d arranca en 1 después de la primera a y termina en 0. Sea u·b el prefijo más corto (después de la primera a) donde d vuelve a 0: w = a·u·b·v, con u balanceada (está entre la a y su b) y v balanceada (el total es 0). Por hipótesis inductiva, S →* u y S →* v, así que S → aSbS →* aubv = w. El caso de una b inicial es simétrico.
Chequeo: abba = a(λ)b(ba) con S → bSaS → ba ✓.</p>
</details>

---

## Ejercicio 3.3

**Tipo:** V/F justificado

"Si G es una gramática tipo 2 y L(G) es infinito, entonces G tiene una producción de la forma A ::= xAy."

<details>
<summary>Solución - Ejercicio 3.3</summary>
<p><strong>Falso.</strong> Jurado (Teo. 2.1) asegura que la gramática es <em>recursiva</em> (A →⁺ xAy), pero la recursión puede ser indirecta. Contraejemplo: S ::= aT | λ, T ::= bS genera (ab)*, que es infinito, y no tiene ninguna producción A ::= xAy. Lo que sí vale es que existe una <strong>derivación</strong> recursiva S → aT → abS.</p>
</details>

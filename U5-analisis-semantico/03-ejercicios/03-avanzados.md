# Ejercicios avanzados — U5 Análisis semántico

> **Dificultad:** avanzada · L-atribución, tablas de símbolos, condiciones complejas.

---

## Ejercicio 3.1

**Tipo:** L-atribuida (📘 Jurado Ej. 6.4)

D ::= T L, T ::= int | real, L ::= L , id | id. Diseñá atributos que registren cada id con su tipo en la tabla de símbolos. ¿Es L-atribuida? Decorá int a, b.

<details>
<summary>Solución - Ejercicio 3.1</summary>
<p><strong>T.tipo</strong> (sintetizado): T ::= int ⇒ T.tipo &lt;&lt; entero; T ::= real ⇒ T.tipo &lt;&lt; real.
<strong>L.th</strong> (heredado): D ::= T L ⇒ T.tipo &gt;&gt; L.th
L1 ::= L2 , id ⇒ L1.th &gt;&gt; L2.th; añadir_tabla(id.nombre, L1.th)
L ::= id ⇒ añadir_tabla(id.nombre, L.th)
<strong>Es L-atribuida</strong>: el único heredado (L.th) depende del hermano <strong>izquierdo</strong> T y del padre.
int a, b: T(entero) → L(th = entero) → L(th = entero) → id a: añadir(a, entero); después id b: añadir(b, entero).</p>
</details>

---

## Ejercicio 3.2

**Tipo:** condición sobre todo el árbol

Con S ::= A, A ::= aA | bA | λ, aceptar solo las cadenas donde **toda** a esté seguida inmediatamente por una b.

<details>
<summary>Solución - Ejercicio 3.2</summary>
<p>Con sintetizados, desde la derecha: <strong>A.ok</strong> (booleano) y <strong>A.pb</strong> (&quot;empieza con b&quot;, booleano).
A ::= aA': A.ok &lt;&lt; A'.ok ∧ A'.pb; A.pb &lt;&lt; falso
A ::= bA': A.ok &lt;&lt; A'.ok; A.pb &lt;&lt; verdadero
A ::= λ: A.ok &lt;&lt; verdadero; A.pb &lt;&lt; falso
S ::= A: ¡A.ok!
abab ✓; aab: la 1.ª a va seguida de otra a (pb = falso) ✗; ba: la a está al final (λ tiene pb = falso) ✗.
(El lenguaje es regular, (b | ab)*, así que no harían falta atributos, pero sirve para practicar condiciones booleanas.)</p>
</details>

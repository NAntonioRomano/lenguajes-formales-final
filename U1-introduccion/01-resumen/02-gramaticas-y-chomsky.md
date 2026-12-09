# U1.2 — Gramáticas formales y jerarquía de Chomsky

> **Unidad:** U1 Introducción a los lenguajes formales · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** Apunte `Generalidades.pdf` (pp. 2, 6–7) · Jurado §2.4–2.6 (pp. 19–29) · *Adicional:* Alfonseca et al. §1.9–1.12 (pp. 11–25)

## Introducción

Un lenguaje infinito no se puede listar. Hace falta una descripción **finita** que lo genere, y eso es una **gramática**: un conjunto finito de reglas de reescritura que, partiendo de un símbolo inicial, produce exactamente las palabras del lenguaje. Chomsky clasificó las gramáticas según la forma de sus reglas y obtuvo una jerarquía de cuatro niveles que estructura toda la materia. A cada nivel le corresponde una máquina que reconoce sus lenguajes.

## Producción, derivación y forma sentencial

Una **producción** (regla de reescritura, regla de derivación) es un par ordenado (x, y) de palabras, que se escribe **x ::= y**: x es la parte izquierda e y la derecha (Jurado Def. 2.1, p. 19). Una producción es **compresora** si |y| < |x| (Jurado Def. 2.2). Este concepto 📘 de Jurado sirve para separar los tipos 0 y 1.

**Derivación directa.** v → w si existen z, u y una producción x ::= y tales que v = zxu y w = zyu: se reemplaza **una** ocurrencia de la parte izquierda por la derecha, sin tocar el contexto (Jurado Def. 2.3).

**Derivación.** v →\* w si se llega de v a w en cero o más derivaciones directas (→⁺ si es en una o más).

Una **forma sentencial** es cualquier α ∈ (VN ∪ VT)\* con S →\* α. Puede tener no terminales. Una **sentencia** es una forma sentencial formada solo por terminales.

## Gramática formal

Una **gramática** es una cuádrupla

```
G = < VT, VN, S, P >
  VT  conjunto finito de símbolos terminales
  VN  conjunto finito de símbolos no terminales (variables)
  S ∈ VN  símbolo inicial (distinguido)
  P   conjunto finito de producciones x ::= y,  x ∈ V*·VN·V*, y ∈ V*
con VT ∩ VN = ∅  y  V = VN ∪ VT
```

> ⚠️ **Orden de la cuádrupla.** La diapo de cátedra escribe `<VN, VT, S, P>`, las prácticas `<VT, VN, S, P>`, algunos finales `<S, VT, VN, P>` y Jurado `{ΣT, ΣN, S, P}`. El orden no importa siempre que nombres los cuatro componentes y cumplas VT ∩ VN = ∅ y S ∈ VN.

**Notación BNF** (Backus): `::=` separa izquierda y derecha, y `|` agrupa alternativas con la misma parte izquierda (S ::= aS | b). Convención: mayúsculas para no terminales y minúsculas para terminales.

**Lenguaje generado.** L(G) = { ω ∈ VT\* / S →\* ω }: solo las cadenas **de terminales** derivables desde S.

**Gramáticas equivalentes.** G ≡ G' si y solo si L(G) = L(G'). Para eso tienen que tener el mismo VT (Jurado Def. 2.8). Es una relación entre **gramáticas**: no existen "lenguajes equivalentes", los lenguajes son iguales o distintos (Coloquio 2025).

**Ejemplo (Generalidades p. 7).**
G1 = <{0,1}, {S,B}, S, {S ::= 1B, B ::= 00 | λ}>
G2 = <{0,1}, {S,B}, S, {S ::= 1B | 1, B ::= 00}>
Ambas generan {1, 100}, así que G1 ≡ G2.

> ✏️ **Probalo.** G = <{a,b,c,0,1}, {S}, S, {S ::= a|b|c|Sa|Sb|Sc|S0|S1}>. ¿Pertenecen a L(G) las cadenas a0c01, 0a y 11? *(P1 Ej. 7)*

<details>
<summary>Respuesta</summary>
<p>L(G) son las cadenas que <strong>empiezan con letra</strong> y siguen con letras o dígitos (como los identificadores). La gramática es lineal por izquierda: la primera producción aplicada &quot;al fondo&quot; es S ::= a|b|c.</p>
<ul>
<li>a0c01 ∈ L(G): S → S1 → S01 → Sc01 → S0c01 → a0c01.</li>
<li>0a ∉ L(G) y 11 ∉ L(G): empiezan con dígito.</li>
</ul>
</details>

### Recursividad

Una gramática es **recursiva** si existe A →⁺ xAy. Es *recursiva por izquierda* si x = λ y *por derecha* si y = λ (Jurado Def. 2.7). 📘 **Teorema 2.1 (Jurado p. 24):** *un lenguaje es infinito si y solo si existe una gramática recursiva que lo genera.* Sirve para justificar V/F del tipo "si la gramática no tiene producciones recursivas, el lenguaje es finito". Ojo: la recursión puede ser indirecta (A → aB, B → bA).

## Jerarquía de Chomsky

Chomsky clasificó las gramáticas en cuatro grupos según la **forma de sus producciones**. Cada grupo contiene al siguiente: G3 ⊂ G2 ⊂ G1 ⊂ G0 (con el detalle de λ que se ve abajo). Un **lenguaje es de tipo k** si existe *alguna* gramática de tipo k que lo genere. Al clasificar un lenguaje se da el tipo **más restrictivo** posible.

| Tipo | Nombre | Forma de las producciones (Jurado §2.5) | Lenguajes | Máquina reconocedora |
|---|---|---|---|---|
| **0** | Sin restricciones (recursivamente enumerables) | xAy ::= v, con A ∈ VN, x, y, v ∈ V\*. Equivalentes a las de **estructura de frase** xAy ::= xvy | Recursivamente enumerables | **Máquina de Turing** |
| **1** | Sensibles (dependientes) al contexto | xAy ::= xvy, con v ∈ V⁺ (**no compresoras**: \|der\| ≥ \|izq\|) | Sensibles al contexto (CSL) | **Autómata linealmente acotado** |
| **2** | Independientes (libres) del contexto | A ::= v, con A ∈ VN, v ∈ V\* | Independientes del contexto (CFL) | **Autómata de pila** |
| **3** | Regulares | Lineal por derecha: A ::= aB \| a, o lineal por izquierda: A ::= Ba \| a. Además S ::= λ | Regulares (LR) | **Autómata finito** |

La complejidad (potencia generativa) **crece hacia el tipo 0**. La diapo de cátedra lo indica con una flecha de "−" (tipo 3) a "+" (tipo 0).

Algunas precisiones que suelen tomar:

- **Por qué "independiente del contexto".** En el tipo 2, A se reemplaza por v **sin importar qué la rodea**. En el tipo 1, A → v solo vale en el contexto x_y. El tipo 2 es suficiente para la sintaxis de los lenguajes de programación, y el tipo 1 "no es de interés en la construcción de traductores" (Generalidades p. 2).
- **λ en el tipo 1.** Como no se permiten reglas compresoras, A ::= λ está prohibida. Se admite solo S ::= λ (con S fuera de las partes derechas) para que el lenguaje pueda contener λ. Por eso, estrictamente, una CFG con A ::= λ no es de tipo 1 aunque genere un CFL. Se resuelve porque toda CFG puede llevarse a una equivalente sin reglas λ salvo S ::= λ (ver Simplificación).
- **Las dos formas del tipo 3 no se mezclan.** Una gramática con A ::= aB y C ::= Ba a la vez **no es regular**, aunque cada producción por separado tenga forma regular. Se elige una sola de las dos formas.
- **Clasificar la gramática no es clasificar el lenguaje.** S ::= aSb | ab es tipo 2 y genera aⁿbⁿ, que no es regular, así que el lenguaje es tipo 2. Pero S ::= AB, A ::= aA | a, B ::= bB | b también es tipo 2 y genera a⁺b⁺, que **es regular** (tipo 3). Una CFG puede generar un lenguaje regular (Coloquio 2025, 1b).

> ✏️ **Probalo.** Clasificá cada gramática (tipo más restrictivo que cumple) y describí L(G):
> a) S ::= A | λ, A ::= aAb | ab
> b) S ::= A | λ, A ::= aA | Ab | a | b *(Jurado 2.4)*

<details>
<summary>Respuesta</summary>
<p>a) Es tipo 2: A ::= aAb tiene dos terminales y un no terminal en el medio, así que no es tipo 3. L = {aⁿbⁿ / n ≥ 0}.
b) Es tipo 2: mezcla A ::= aA (lineal por derecha) con A ::= Ab (lineal por izquierda), y eso no es tipo 3. A agrega a's por izquierda y b's por derecha y termina con una a o una b en el medio, así que genera a*(a|b)b* = a*b* − {λ}. Con S ::= λ, L = a*b*. <strong>El lenguaje es regular (tipo 3)</strong> aunque esta gramática no lo sea.</p>
</details>

## Árboles de derivación

A toda derivación de una gramática **tipo 2 o 3** le corresponde un **árbol de derivación** (árbol sintáctico, parse tree):

- La **raíz** es el símbolo inicial S.
- Cada aplicación de A ::= X₁…Xₙ cuelga de A n hijos X₁, …, Xₙ, en orden. Si la regla es A ::= λ, A tiene un único hijo λ.
- Los nodos internos son no terminales y las hojas son terminales (o λ).
- Las hojas leídas de izquierda a derecha forman la forma sentencial (o la sentencia) derivada.

Varias derivaciones distintas pueden tener **el mismo árbol**: difieren solo en el *orden* en que se expanden los no terminales. Para quitar esa libertad se usan la derivación **más a la izquierda** (siempre se expande el VN de más a la izquierda) y **más a la derecha** (ver U3.1). Cada árbol corresponde a **exactamente una** derivación más a la izquierda y a una más a la derecha.

**Ejemplo (P1 Ej. 9a).** S ::= bA, A ::= aA | a. La cadena baaa:

```
        S
       / \
      b   A
         / \
        a   A
           / \
          a   A
              |
              a
```

En cambio aab no se puede generar: toda cadena de L(G) = ba⁺ empieza con b.

## Ambigüedad

Una gramática es **ambigua** si existe **al menos una** sentencia con **dos o más árboles de derivación distintos** (equivalentemente, dos derivaciones más a la izquierda distintas). Que una cadena tenga varias derivaciones **no** la hace ambigua si todas tienen el mismo árbol (Generalidades p. 7).

Un lenguaje es **inherentemente ambiguo** si **toda** gramática que lo genera es ambigua. Ejemplo clásico: {aⁱbʲcᵏ / i = j ∨ j = k}. Las cadenas aⁿbⁿcⁿ se pueden generar "por la rama i = j" o "por la rama j = k".

La ambigüedad es una propiedad de la **gramática**, no del lenguaje (salvo el caso inherente). Se suele poder eliminar reescribiendo la gramática: por ejemplo, E ::= E+E | E\*E | id es ambigua, pero E ::= E+T | T, T ::= T\*F | F, F ::= id genera lo mismo, no es ambigua y además fija precedencia y asociatividad. Jurado §5.3.1 (p. 78) aclara que no existe un algoritmo general para decidir si una gramática es ambigua.

**Ejemplo (P1 Ej. 10a).** S ::= SS | a | aS | λ. La cadena a tiene dos árboles: S → a, y S → aS → aλ. Son estructuralmente distintos, así que la gramática es ambigua. (También S → SS → aS → a…)

> ✏️ **Probalo.** S ::= aS | aSbS | λ *(P1 Ej. 10b)*. Encontrá dos árboles distintos para aab.

<details>
<summary>Respuesta</summary>
<p>Árbol 1: S → aS, y ese S → aSbS con los dos S → λ: a(a λ b λ) = aab.
Árbol 2: S → aSbS, con el primer S → aS → aλ y el segundo S → λ: a(aλ)bλ = aab.
En el árbol 1 la b se empareja con la segunda a, y en el árbol 2 con la primera. Son árboles distintos, así que la gramática es ambigua (es la del &quot;dangling else&quot;: a = if, b = else).</p>
</details>

## 📘 Simplificación de gramáticas

Jurado §2.6 (pp. 26–29) define los elementos "indeseables" de una CFG y cómo sacarlos sin cambiar el lenguaje. No está en el apunte de cátedra, pero sale del libro y aparece en la práctica de Jurado (problema 2.6).

| Concepto | Definición | Cómo se elimina |
|---|---|---|
| **Regla innecesaria** | A ::= A | Se borra |
| **Símbolo inaccesible** | VN que no aparece en ninguna forma sentencial derivable de S | Algoritmo 2.1: arrancar con los VN de las partes derechas de S e ir agregando los que aparecen en partes derechas de símbolos accesibles; el resto son inaccesibles |
| **Símbolo no generativo** | VN del que no se deriva ninguna cadena de terminales | Algoritmo 2.2: arrancar con los VN que tienen una regla A ::= α, α ∈ VT\*, e ir agregando los que tienen una regla con solo terminales y generativos |
| **Regla de redenominación** | A ::= B (un VN a un VN) | Si B ::= x \| y, se reemplaza A ::= B por A ::= x \| y |
| **Regla no generativa** | A ::= λ (A ≠ S) | Por cada B ::= xAy se agrega B ::= xy, y se borra A ::= λ. S ::= λ **no se puede eliminar** si λ ∈ L |

Una gramática es **limpia** si no tiene reglas innecesarias, ni símbolos inaccesibles, ni no generativos. Está **bien formada** si además no tiene reglas de redenominación ni reglas no generativas.

**Orden recomendado:** primero eliminar los **no generativos** y después los **inaccesibles**. Al borrar un no generativo pueden aparecer símbolos nuevos inaccesibles; al revés no pasa.

**Ejemplo (Jurado problema 2.6.1).** S ::= Aa | Ca | a, B ::= Aa | Ca | a, C ::= Bb, D ::= Ca, E ::= Cb.
- Generativos: S y B (tienen ::= a), después C (C ::= Bb), después D y E. **A es no generativo** (no tiene ninguna regla). Se borran las reglas que usan A: S ::= Ca | a, B ::= Ca | a.
- Accesibles desde S: C, después B (por C ::= Bb). **D y E son inaccesibles**.
- Gramática limpia: S ::= Ca | a, B ::= Ca | a, C ::= Bb.

## Errores frecuentes

- "Dos lenguajes son equivalentes si los genera la misma gramática" → falso dos veces: no existen lenguajes equivalentes, y una gramática genera un único lenguaje. Lo que existe son **gramáticas** equivalentes, cuando L(G) = L(G').
- "Si la gramática es tipo 2, el lenguaje es tipo 2" → la gramática da una **cota**: el lenguaje es *a lo sumo* tipo 2 y puede ser regular.
- "Una cadena con dos derivaciones distintas prueba ambigüedad" → hacen falta dos **árboles** distintos (o dos derivaciones más a la izquierda).
- "A ::= aB y A ::= Ba juntas forman una gramática regular" → no: hay que elegir lineal por derecha **o** por izquierda.
- "L(G) incluye las formas sentenciales" → L(G) tiene solo cadenas de **terminales**.

## Puntos clave

- G = <VT, VN, S, P>: los 4 componentes, VT ∩ VN = ∅, S ∈ VN.
- L(G) = {ω ∈ VT\* / S →\* ω}. G ≡ G' ⇔ L(G) = L(G').
- Chomsky: tipo 0 (MT) ⊃ tipo 1 (ALA) ⊃ tipo 2 (AP) ⊃ tipo 3 (AF). Un lenguaje es del tipo más restrictivo de alguna gramática que lo genere.
- Un lenguaje es infinito ⇔ lo genera una gramática recursiva (Jurado Teo. 2.1).
- Ambigua = una sentencia con 2 árboles. Inherentemente ambiguo = toda gramática del lenguaje es ambigua.

## Para profundizar (fuera de temario)

- Alfonseca et al. §1.12 (pp. 23–25): gramáticas limpias y bien formadas con más ejemplos.
- Alfonseca et al. §1.13 (pp. 25–30): lenguajes naturales vs artificiales.

---

## Ejercitación

### E1

Escribí gramáticas para: A = cadenas de bits que no comienzan con 1; B = cadenas de bits que comienzan y terminan con 1. Clasificalas. *(P1 Ej. 8)*

<details>
<summary>Respuesta - E1</summary>
<p>&quot;No comienzan con 1&quot; incluye λ y las que empiezan con 0.
GA = &lt;{0,1}, {S, R}, S, {S ::= λ | 0R | 0, R ::= 0R | 1R | 0 | 1}&gt;. Es tipo 3 (lineal por derecha, con S ::= λ y S sin aparecer a la derecha).</p>
<p>&quot;Comienzan y terminan con 1&quot;: con la cadena 1 incluida (empieza y termina con el mismo 1).
GB = &lt;{0,1}, {S, R}, S, {S ::= 1 | 1R, R ::= 0R | 1R | 1}&gt;. Es tipo 3.
Chequeo: 1001 se obtiene por S → 1R → 10R → 100R → 1001 ✓; 10 no se puede generar porque R solo termina con 1 ✓.</p>
</details>

### E2

¿Son equivalentes las gramáticas {S ::= aSb | ab | λ} y {S ::= aAb | ab, A ::= aAb | λ}? Justificá. *(P1 Ej. 11)*

<details>
<summary>Respuesta - E2</summary>
<p><strong>No son equivalentes.</strong></p>
<ul>
<li>G1: S genera aⁿbⁿ con n ≥ 0 (con S ::= λ, n = 0). L(G1) = {aⁿbⁿ / n ≥ 0}.</li>
<li>G2: A genera aⁿbⁿ con n ≥ 0, así que S ::= aAb genera aⁿ⁺¹bⁿ⁺¹ con n ≥ 0, y S ::= ab agrega ab (que ya estaba). L(G2) = {aⁿbⁿ / n ≥ 1}.</li>
<li>λ ∈ L(G1) pero λ ∉ L(G2), así que L(G1) ≠ L(G2). Hay que mostrar una cadena concreta que esté en uno y no en el otro.</li>
</ul>
</details>

### E3

V o F, justificando: "Si una gramática no tiene ninguna producción de la forma A ::= xAy, el lenguaje que genera es finito".

<details>
<summary>Respuesta - E3</summary>
<p><strong>Falso.</strong> La recursividad puede ser <strong>indirecta</strong>: S ::= aA | a, A ::= bS no tiene ninguna producción A ::= xAy, pero S → aA → abS genera (ab)*a, que es infinito. Por el Teorema 2.1 de Jurado, el lenguaje es infinito si y solo si la gramática es <em>recursiva</em> (A →⁺ xAy), no hace falta que la <em>producción</em> sea recursiva.</p>
</details>

### E4

Mostrá que G = <{a,b,c}, {S,A,B}, S, {S ::= λ | aAc, A ::= aA | Ac | B, B ::= b | Bb}> es ambigua. ¿Qué lenguaje genera? *(P1 Ej. 10c)*

<details>
<summary>Respuesta - E4</summary>
<p>B genera b⁺. A genera a*·b⁺·c* (agrega a's por izquierda y c's por derecha, <strong>en cualquier orden</strong>). S genera λ y a·a*b⁺c*·c = a⁺b⁺c⁺.
L(G) = {λ} ∪ {aⁱbʲcᵏ / i, j, k ≥ 1}.</p>
<p>Ambigüedad con aabcc: S → aAc. Desde A hay que generar abc:</p>
<ul>
<li>Árbol 1: A → aA → aAc → aBc → abc (primero la a, después la c).</li>
<li>Árbol 2: A → Ac → aAc → aBc → abc (primero la c, después la a).
Los árboles son distintos (en uno el hijo de la raíz-A es &quot;a A&quot;, en el otro &quot;A c&quot;), así que la gramática es ambigua.</li>
</ul>
</details>

### E5

Obtené una gramática limpia y bien formada equivalente a: S ::= zPzQz, P ::= xPx | Q, Q ::= yPy | λ. *(Jurado 2.6.2)*

<details>
<summary>Respuesta - E5</summary>
<ol>
<li><strong>Limpieza.</strong> Todos son generativos (Q ::= λ, P ::= Q, S usa P y Q). Todos son accesibles. No hay reglas A ::= A.</li>
<li><strong>Eliminar la redenominación P ::= Q:</strong> se reemplaza por las reglas de Q: P ::= xPx | yPy | λ.</li>
<li><strong>Eliminar las reglas λ.</strong> Ahora P ::= λ y Q ::= λ. Por cada aparición de P o Q en una parte derecha se agrega la versión sin ella:
<ul>
<li>S ::= zPzQz | zzQz | zPzz | zzz</li>
<li>P ::= xPx | xx | yPy | yy</li>
<li>Q ::= yPy | yy</li>
</ul>
</li>
<li>Resultado: no hay A ::= λ (λ ∉ L, así que no hace falta S ::= λ) ni A ::= B.</li>
</ol>
<p>Chequeo: zzz se obtenía antes con P → Q → λ, Q → λ, y ahora sale con S ::= zzz ✓.</p>
</details>

### E6

Clasificá según Chomsky el lenguaje L = {aⁿbⁿ / 0 ≤ n ≤ 1000}. ¿Qué gramática darías?

<details>
<summary>Respuesta - E6</summary>
<p><strong>Es tipo 3 (regular): es finito</strong>, y todo lenguaje finito es regular (U2.7). Una ER es la unión de sus 1001 palabras, λ | ab | aabb | …
No conviene una gramática tipo 2 como S ::= aSb (además generaría n &gt; 1000). Una GR posible &quot;cuenta&quot; con no terminales: S ::= λ | aA₁, A₁ ::= b | aA₂, A₂ ::= bB₁ | aA₃, … Hace falta un VN por cada cantidad de a's leídas y de b's pendientes. Es tediosa pero finita.
<strong>Trampa típica:</strong> aⁿbⁿ con n <strong>acotado</strong> es regular; con n sin cota no lo es.</p>
</details>

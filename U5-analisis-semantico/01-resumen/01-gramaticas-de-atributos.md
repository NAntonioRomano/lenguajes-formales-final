# U5.1 — Gramáticas de atributos

> **Unidad:** U5 Análisis semántico · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** `Analisis Semantico.pdf` diapos 1–9 · 📘 Jurado Tema 6 (pp. 97–104) · Material adicional: Alfonseca et al., *Compiladores e intérpretes*, cap. 5.2

## Introducción

Una CFG no puede expresar condiciones como "|a| = |b| = |c|" (aⁿbⁿcⁿ no es CF) ni "la variable está declarada y su tipo coincide". Las **gramáticas de atributos** le agregan a una CFG **información** (atributos) en cada nodo del árbol y **reglas** para calcularla y verificarla. Así se especifica la **semántica estática**: lo que tiene que cumplir un programa sintácticamente correcto para tener sentido.

📘 Jurado: GA = {G, AS, FS}, con G una CFG, AS los atributos semánticos asociados a los símbolos y FS las funciones semánticas asociadas a las producciones.

## Conceptos

| Concepto | Definición (cátedra) |
|---|---|
| **Atributo** | Cualquier propiedad de una construcción del lenguaje: tipo de una variable, valor de una expresión… |
| **Fijación** | Calcular el atributo y asociarlo a la construcción |
| **Tiempo de fijación** | **Estático** (antes de ejecutar: compilación) o **dinámico** (durante la ejecución). Al compilador le interesan los estáticos |
| X.a | Valor del atributo a en el nodo X del árbol |

Los **atributos** se asocian a los **símbolos** y las **reglas semánticas** a las **producciones**.

## Sintetizados y heredados

| | **Sintetizado** | **Heredado** |
|---|---|---|
| Se calcula con | atributos de los **hijos** | atributos del **padre** y/o **hermanos** |
| Dirección en el árbol | ⬆ de abajo hacia arriba | ⬇ de arriba hacia abajo |
| Notación cátedra (diapos) | **X.a << expresión** | **expresión >> X.a** |
| Notación cátedra (gramática de tipos) | 𝒯e ← B | 𝒜c → 𝒜e |
| 📘 Jurado | X.a↑ | X.a↓ |
| ¿En terminales? | **Sí** (valores léxicos que da el analizador léxico) | **No** |
| ¿En la raíz? | Sí | **No tiene de dónde calcularse**: la raíz no tiene padre ni hermanos (se inicializa por convención) |

**Condiciones semánticas:** se escriben **¡condición!**. Si alguna condición del árbol es falsa, la cadena **se rechaza** aunque sea sintácticamente válida.

## Ejemplos de la cátedra

> 📝 **Cómo leer los árboles:** el **símbolo** va en el recuadro y sus **atributos al costado**, en azul. ↑ = sintetizado (sube desde los hijos) y ↓ = heredado (baja desde el padre o los hermanos). Las condiciones ¡…! van en **verde** si se cumplen ✓ y en **rojo** si fallan ✗.

### Ejemplo 1: valor de un número (sintetizado)

| Atributo | En | Clase | Tipo | Significado |
|---|---|---|---|---|
| val | N, D | sintetizado | entero | valor numérico de lo que genera el nodo |

| Regla gramatical | Regla semántica |
|---|---|
| N1 → N2 D | N1.val << N2.val \* 10 + D.val |
| N → D | N.val << D.val |
| D → 0 … 9 | D.val << 0 … 9 (el dígito) |

**Árbol de 352.** Los valores **suben**: 3, después 3·10 + 5 = 35, después 35·10 + 2 = 352.

<p align="center"><img src="../img/u5-ej1-352.svg" alt="Árbol decorado de 352"></p>

### Ejemplo 2: valor de una expresión (sintetizado)

| Atributo | En | Clase | Tipo | Significado |
|---|---|---|---|---|
| val | E, T, F | sintetizado | entero | valor de la subexpresión |
| lex | numero | sintetizado (léxico) | entero | valor que entrega el analizador léxico |

| Regla gramatical | Regla semántica |
|---|---|
| E1 → E2 + T | E1.val << E2.val + T.val |
| E → T | E.val << T.val |
| T1 → T2 \* F | T1.val << T2.val \* F.val |
| T → F | T.val << F.val |
| F → (E) | F.val << E.val |
| F → numero | F.val << numero.lex |

El árbol de 2 + 3 \* 4 está en los ejercicios básicos (1.2).

### Ejemplo 3: aⁿbⁿcⁿ, todo sintetizado

| Atributo | En | Clase | Tipo | Significado |
|---|---|---|---|---|
| lg | A, B, C | sintetizado | entero | cantidad de letras que genera el nodo |

| Regla gramatical | Regla semántica |
|---|---|
| S → ABC | **¡A.lg = B.lg = C.lg!** |
| A → a | A.lg << 1 |
| A1 → A2 a | A1.lg << A2.lg + 1 |
| B → b | B.lg << 1 |
| B1 → B2 b | B1.lg << B2.lg + 1 |
| C → λ | C.lg << 0 |
| C1 → C2 c | C1.lg << C2.lg + 1 |

Cada bloque **cuenta** hacia arriba y la raíz **compara**. Árbol de aabbcc:

<p align="center"><img src="../img/u5-ej3-aabbcc.svg" alt="Árbol decorado de aabbcc, todo sintetizado"></p>

> ⚠️ C → λ permite que C genere 0 c, pero como A y B generan al menos una letra, la condición A.lg = B.lg = C.lg obliga a C.lg ≥ 1. El lenguaje que se acepta es aⁿbⁿcⁿ con n ≥ 1.

### Ejemplo 4: aⁿbⁿcⁿ, A sintetizado; B y C heredados

| Atributo | En | Clase | Tipo | Significado |
|---|---|---|---|---|
| A.lg | A | **sintetizado** | entero | cantidad de a (cuenta hacia arriba) |
| B.lg | B | **heredado** | entero | cuántas b **faltan** generar (descuenta hacia abajo) |
| C.lg | C | **heredado** | entero | cuántas c **faltan** generar |

| Regla gramatical | Regla semántica |
|---|---|
| S → ABC | A.lg >> B.lg<br>A.lg >> C.lg |
| A → a | A.lg << 1 |
| A1 → A2 a | A1.lg << A2.lg + 1 |
| B → b | **¡B.lg = 1!** |
| B1 → B2 b | B1.lg − 1 >> B2.lg |
| C → λ | **¡C.lg = 0!** |
| C1 → C2 c | C1.lg − 1 >> C2.lg |

Ahora A **cuenta** (sube), S le **pasa** el valor a B y a C (heredado), y cada uno **descuenta** al bajar. La comparación se hace en las **hojas**: al llegar al caso base, el contador tiene que haber llegado justo a 1 (B) o a 0 (C).

Árbol de aabbcc:

<p align="center"><img src="../img/u5-ej4-aabbcc.svg" alt="Árbol decorado de aabbcc, con heredados"></p>

> ✏️ **Probalo.** Con el Ejemplo 4, decorá el árbol de aabbc. ¿Dónde falla?

<details>
<summary>Respuesta</summary>
<ul>
<li>A sintetiza lg = 2, y S se lo pasa a B y a C.</li>
<li><strong>B:</strong> baja 2 → 1, y la hoja B → b verifica ¡B.lg = 1! ✓.</li>
<li><strong>C:</strong> baja 2 → 1, pero hay una sola c, así que C → λ llega con lg = 1 y ¡C.lg = 0! <strong>falla</strong>. aabbc se rechaza (falta una c).</li>
</ul>
<p align="center"><img src="../img/u5-ej4-aabbc.svg" alt="Árbol decorado de aabbc: falla en C"></p>
</details>

## Diseñar atributos: receta

1. **¿Qué hay que saber al final?** (una cantidad, un valor, un tipo, un booleano). Eso define el atributo.
2. **¿Dónde se puede comparar?**
   - Con **sintetizados**, la información sube y se compara **en el nodo donde se juntan** (normalmente la raíz o el padre común).
   - Con **heredados**, la información baja y se compara **en las hojas** o en los casos base.
3. Escribir **una regla por producción** para cada atributo que corresponda.
4. Poner las **condiciones ¡…!** donde se juntan los datos.
5. Para cada atributo, decir si es **sintetizado o heredado** y **su tipo** (entero, booleano, conjunto…): los parciales lo piden siempre. Lo más claro es un cuadro *Atributo | En | Clase | Tipo | Significado*.
6. Presentar las reglas en un cuadro *Regla gramatical | Regla semántica*, **una fila por producción**. Si una producción tiene varias reglas, van una debajo de la otra en la misma celda.
7. Para la traza, dibujar el **árbol** y escribir los atributos **al costado** de cada nodo, con ↑ o ↓, y las condiciones en el nodo donde se evalúan.

**¿Gramática regular (lineal por derecha) con atributos?** Como la recursión va "hacia la derecha", la información de lo que ya se leyó tiene que **bajar**: se usan **heredados** que acumulan y se verifica en las producciones finales (A ::= λ o A ::= a). Ver 2P 2022 en tipo examen.

## 📘 Gramáticas S-atribuidas y L-atribuidas (Jurado §6.3)

- **S-atribuida:** **solo sintetizados.** Se evalúa durante un análisis **ascendente (LR)**: cada vez que se reduce A → β, ya están los atributos de β y se calcula el de A (así trabaja YACC).
- **L-atribuida:** sintetizados **y** heredados, pero el heredado de Xᵢ en A → X1…Xn solo puede depender de (1) los **heredados de A** y (2) **cualquier atributo de X1…Xᵢ₋₁** (los hermanos de la **izquierda**). Se evalúa con un recorrido en **preorden, de izquierda a derecha**:

```
Visitar(N):
  para cada hijo H de N, de izquierda a derecha:
     evaluar los heredados de H
     Visitar(H)
  evaluar los sintetizados de N
```

**Ejemplo (Jurado 6.4): declaraciones de C.**

| Atributo | En | Clase | Tipo | Significado |
|---|---|---|---|---|
| tipo | T | sintetizado | tipo (0 = int, 1 = real) | el tipo declarado |
| tipoh | L | **heredado** | tipo | el tipo que reciben todos los identificadores de la lista |
| nombre | ID | sintetizado (léxico) | cadena | nombre del identificador |

| Regla gramatical | Regla semántica |
|---|---|
| D ::= T L | L.tipoh = T.tipo |
| T ::= INT | T.tipo = 0 |
| T ::= REAL | T.tipo = 1 |
| L1 ::= L2 , ID | L2.tipoh = L1.tipoh<br>añadir_tabla(ID.nombre, L1.tipoh) |
| L ::= ID | añadir_tabla(ID.nombre, L.tipoh) |

En `int a, b, c`, T sintetiza el tipo y se lo **hereda** a la lista. Cada ID lo registra en la tabla de símbolos:

<p align="center"><img src="../img/u5-jurado-intabc.svg" alt="Árbol decorado de int a, b, c"></p>

## ¿Todo se puede hacer solo con heredados? (Final 14/7/25, 1.c)

> V o F: "Todo problema que puede resolverse con atributos sintetizados podría resolverse con atributos heredados".

**Falso.** Contraejemplo: S → ABC, A → aA | a, B → bB | b, C → cC | c, aceptando solo |a| = |b| = |c|. Se resuelve con 3 sintetizados (Ejemplo 3), o con 1 sintetizado y 2 heredados (Ejemplo 4), pero **no solo con heredados**: los heredados bajan desde la raíz, y la raíz no tiene de dónde sacar cuántas a hay. Esa información está en las hojas y **tiene que subir** al menos una vez. Hace falta **al menos un sintetizado**. En el examen se pide hacer el árbol con las dos resoluciones.

## Errores frecuentes

- Poner un heredado en la raíz o en un terminal.
- Escribir reglas que "suben" información con >> (heredado) o que "bajan" con << (sintetizado).
- Olvidar las reglas para **todas** las producciones (incluida la λ, que necesita valores base o una condición).
- No indicar tipo y clase (sintetizado/heredado) de cada atributo.
- Con heredados, olvidarse de **verificar en las hojas**: si no hay condición en el caso base, no se rechaza nada.

## Puntos clave

- Atributos en símbolos, reglas en producciones, condiciones ¡…!.
- Sintetizado ⬆ (hijos), << · Heredado ⬇ (padre/hermanos), >>.
- Terminales: solo sintetizados (léxicos). Raíz: sin heredados.
- S-atribuida = solo sintetizados (LR). L-atribuida = heredados de padre o hermanos izquierdos.

---

## Ejercitación

### E1

Gramática S ::= ND, N ::= ND | D, D ::= 0 | … | 9. Agregá atributos para contar los dígitos pares y decorá el árbol de 405218. *(P5 Ej. 1)*

<details>
<summary>Respuesta - E1</summary>
<table>
<thead>
<tr>
<th>Atributo</th>
<th>En</th>
<th>Clase</th>
<th>Tipo</th>
<th>Significado</th>
</tr>
</thead>
<tbody>
<tr>
<td>p</td>
<td>S, N, D</td>
<td>sintetizado</td>
<td>entero</td>
<td>cantidad de dígitos pares que genera el nodo</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr>
<th>Regla gramatical</th>
<th>Regla semántica</th>
</tr>
</thead>
<tbody>
<tr>
<td>D ::= 0 | 2 | 4 | 6 | 8</td>
<td>D.p &lt;&lt; 1</td>
</tr>
<tr>
<td>D ::= 1 | 3 | 5 | 7 | 9</td>
<td>D.p &lt;&lt; 0</td>
</tr>
<tr>
<td>N ::= D</td>
<td>N.p &lt;&lt; D.p</td>
</tr>
<tr>
<td>N1 ::= N2 D</td>
<td>N1.p &lt;&lt; N2.p + D.p</td>
</tr>
<tr>
<td>S ::= N D</td>
<td>S.p &lt;&lt; N.p + D.p</td>
</tr>
</tbody>
</table>
<p><strong>Árbol de 405218.</strong> Los conteos suben: 1, 2, 2, 3, 3, y en S, 3 + 1 = <strong>4</strong>. Los pares son 4, 0, 2 y 8.</p>
<p align="center"><img src="../img/u5-e1-405218.svg" alt="Árbol decorado de 405218"></p>
</details>

### E2

V o F *(Coloquio 2025, 1.c)*: "Un atributo heredado puede ser analizado en cualquier nodo VN del árbol de derivación".

<details>
<summary>Respuesta - E2</summary>
<p><strong>Falso</strong> (la respuesta que esperaba la cátedra). La <strong>raíz</strong> no puede tener un atributo heredado calculado, porque no tiene padre ni hermanos de donde tomarlo. Como mucho se inicializa por convención (por ejemplo, el ambiente vacío ∅ en la gramática de tipos).</p>
</details>

### E3

Gramática S ::= B, B ::= 0B | 1B | 0 | 1. Dá atributos que calculen el valor decimal del binario. *(P5 Ej. 3)*

<details>
<summary>Pista</summary>
<p>La recursión es <strong>por derecha</strong>: el primer dígito que se lee es el más significativo. O se sintetiza también la longitud, o se hereda un acumulador.</p>
</details>

<details>
<summary>Respuesta - E3</summary>
<p><strong>Opción 1: solo sintetizados.</strong> Como el primer dígito es el más significativo, hace falta saber cuántos dígitos hay debajo.</p>
<table>
<thead>
<tr>
<th>Atributo</th>
<th>En</th>
<th>Clase</th>
<th>Tipo</th>
<th>Significado</th>
</tr>
</thead>
<tbody>
<tr>
<td>val</td>
<td>S, B</td>
<td>sintetizado</td>
<td>entero</td>
<td>valor decimal de lo que genera el nodo</td>
</tr>
<tr>
<td>lg</td>
<td>B</td>
<td>sintetizado</td>
<td>entero</td>
<td>cantidad de dígitos que genera el nodo</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr>
<th>Regla gramatical</th>
<th>Regla semántica</th>
</tr>
</thead>
<tbody>
<tr>
<td>S ::= B</td>
<td>S.val &lt;&lt; B.val</td>
</tr>
<tr>
<td>B ::= d B' (d = 0 o 1)</td>
<td>B.val &lt;&lt; d · 2^(B'.lg) + B'.val<br>B.lg &lt;&lt; B'.lg + 1</td>
</tr>
<tr>
<td>B ::= d</td>
<td>B.val &lt;&lt; d<br>B.lg &lt;&lt; 1</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/u5-e3-101-sint.svg" alt="101 con sintetizados"></p>
<p><strong>Opción 2: heredado acumulador + sintetizado.</strong> El valor se va armando al <strong>bajar</strong> (multiplicar por 2 y sumar el dígito) y en la hoja se sube el resultado.</p>
<table>
<thead>
<tr>
<th>Atributo</th>
<th>En</th>
<th>Clase</th>
<th>Tipo</th>
<th>Significado</th>
</tr>
</thead>
<tbody>
<tr>
<td>ac</td>
<td>B</td>
<td><strong>heredado</strong></td>
<td>entero</td>
<td>valor de los dígitos leídos <strong>antes</strong> (a la izquierda)</td>
</tr>
<tr>
<td>val</td>
<td>S, B</td>
<td>sintetizado</td>
<td>entero</td>
<td>valor final, que sube desde la hoja</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr>
<th>Regla gramatical</th>
<th>Regla semántica</th>
</tr>
</thead>
<tbody>
<tr>
<td>S ::= B</td>
<td>0 &gt;&gt; B.ac<br>S.val &lt;&lt; B.val</td>
</tr>
<tr>
<td>B ::= d B'</td>
<td>2 · B.ac + d &gt;&gt; B'.ac<br>B.val &lt;&lt; B'.val</td>
</tr>
<tr>
<td>B ::= d</td>
<td>B.val &lt;&lt; 2 · B.ac + d</td>
</tr>
</tbody>
</table>
<p align="center"><img src="../img/u5-e3-101-her.svg" alt="101 con heredado acumulador"></p>
<p>En los dos casos, 101 = <strong>5</strong>.</p>
</details>

### E4

Gramática S ::= ND#D, N ::= ND | D, D ::= 0…9. Con sintetizados **y** heredados, verificá que el dígito posterior a # aparezca antes del #. Ejemplos: 321#2 ✓, 577#6 ✗. *(P5 Ej. 6)*

<details>
<summary>Respuesta - E4</summary>
<table>
<thead>
<tr>
<th>Atributo</th>
<th>En</th>
<th>Clase</th>
<th>Tipo</th>
<th>Significado</th>
</tr>
</thead>
<tbody>
<tr>
<td>v</td>
<td>D</td>
<td>sintetizado (léxico)</td>
<td>entero</td>
<td>el dígito</td>
</tr>
<tr>
<td>obj</td>
<td>N</td>
<td><strong>heredado</strong></td>
<td>entero</td>
<td>el dígito que se busca (el de después del #)</td>
</tr>
<tr>
<td>esta</td>
<td>N</td>
<td><strong>sintetizado</strong></td>
<td>booleano</td>
<td>¿aparece obj en lo que genera N?</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr>
<th>Regla gramatical</th>
<th>Regla semántica</th>
</tr>
</thead>
<tbody>
<tr>
<td>S ::= N D1 # D2</td>
<td>D2.v &gt;&gt; N.obj<br><strong>¡N.esta ∨ D1.v = D2.v!</strong></td>
</tr>
<tr>
<td>N1 ::= N2 D</td>
<td>N1.obj &gt;&gt; N2.obj<br>N1.esta &lt;&lt; N2.esta ∨ (D.v = N1.obj)</td>
</tr>
<tr>
<td>N ::= D</td>
<td>N.esta &lt;&lt; (D.v = N.obj)</td>
</tr>
</tbody>
</table>
<p>D1 queda fuera de N, por eso se lo compara aparte en la condición de S.</p>
<p><strong>321#2:</strong> el 2 baja como obj, N(3) da F, N(32) da F ∨ (2 = 2) = <strong>V</strong>, y la condición se cumple ✓.</p>
<p align="center"><img src="../img/u5-e4-321-2.svg" alt="Árbol de 321#2"></p>
<p><strong>577#6:</strong> ningún dígito es 6, así que la condición falla ✗.</p>
<p align="center"><img src="../img/u5-e4-577-6.svg" alt="Árbol de 577#6"></p>
</details>

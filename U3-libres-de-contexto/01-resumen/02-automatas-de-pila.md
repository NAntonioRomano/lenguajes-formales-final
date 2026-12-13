# U3.2 — Autómatas de pila

> **Unidad:** U3 · **Nivel:** medio-exhaustivo · **Modo:** teoría + práctica
> **Fuentes:** Apunte `Material CFL.pdf` pp. 1–2 · `CF Jurado.pdf` = Jurado §5.2 (pp. 74–77)

## Introducción

Un AF tiene memoria finita (sus estados), por eso no puede contar sin cota. Un **autómata de pila (AP)** es un AF con una **pila** de memoria ilimitada, pero con acceso **solo al tope**. Esto alcanza para emparejar estructuras anidadas (apilar al abrir, desapilar al cerrar), y los AP reconocen **exactamente** los CFL.

## Definición (notación de la cátedra)

```
AP = < AE , AP , z0 , Q , q0 , F , δ >
δ : Q × AE' × AP' → Q × AP*        AE' = AE ∪ {λ},  AP' = AP ∪ {λ}
```

| Componente | Significado |
|---|---|
| AE | alfabeto de entrada |
| AP | alfabeto de pila |
| z0 (o #) ∈ AP | símbolo de fondo de pila: "pila vacía" |
| Q, q0, F | estados, inicial y finales (F puede ser vacío) |

Una transición **δ(q, a, z) = (q', ω)** se dibuja como un arco q → q' con la etiqueta **a, z / ω**: "en q, leyendo a con z en el tope, paso a q', **saco z** y **apilo ω**". **El primer símbolo de ω queda en el tope.**

| Etiqueta | Efecto en la pila |
|---|---|
| a, z / Az | apila A arriba de z (push) |
| a, A / λ | desapila A (pop) |
| a, z / z | no cambia (solo consulta el tope) |
| λ, z / … | movimiento sin leer entrada |
| a, λ / A | apila A sin mirar el tope (AP' incluye λ) |

📘 **Jurado** escribe AP = {Q, Σ, f, Γ, q0, z0, F} con f: Q × (Σ ∪ λ) × Γ → **P**(Q × Γ\*): en su definición el AP es **no determinista** de entrada, y en cada movimiento **siempre** se saca el tope.

## Descripción instantánea y movimiento

**DI** = "foto" del AP: **(q, α, β)**, con q el estado actual, α lo que **falta leer** y β el contenido de la pila (tope a la izquierda).

**Movimiento** ⊢: (q, aα, zγ) ⊢ (q', α, ωγ) si δ(q, a, z) = (q', ω). ⊢\* es cero o más movimientos.

## Modos de aceptación

| Modo | L(AP) = { α ∈ AE\* / … } |
|---|---|
| **T** (estado final) | (ini, α, λ) ⊢ (q0, α, z0) ⊢\* (q, λ, γ), con **q ∈ F** (la pila no importa) |
| **N** (pila vacía) | (ini, α, λ) ⊢ (q0, α, z0) ⊢\* (q, λ, **z0**) (el estado no importa) |

- En los dos modos hay que **consumir toda la entrada**.
- 📘 Jurado define el modo N con la pila **realmente vacía**, (p, λ, λ), sacando también z0. La cátedra considera "vacía" la pila con solo z0. Si te piden "modo N", **aclará cuál usás**.
- Los dos modos son **equivalentes**: todo CFL tiene un AP en modo T y otro en modo N.

> ⚠️ **Convención de la cátedra: la pila arranca vacía.** z0 no está "de regalo": el primer movimiento de todo AP es **cargarlo** con una transición λ, λ / z0 desde un estado inicial de carga. En este material ese estado se llama **ini** (ini –λ, λ/z0→ q0), así el resto de los estados conserva su nombre. Todos los grafos y cuadros lo incluyen, y las trazas arrancan en (ini, α, λ) ⊢ (q0, α, z0). El apunte escribe la DI inicial directamente como (q0, α, z0): es lo mismo, salteando la carga. En la Práctica 3 (Ej. 3) el fondo se carga con λ, λ/#.
>
> En el examen, **no te olvides de la transición de carga**. Si la pila arranca vacía y ninguna transición apila el fondo, las que piden z0 en el tope nunca se pueden aplicar.

## Determinismo

Un AP es **determinista (APD)** si en toda situación hay **a lo sumo un** movimiento posible:
1. Para cada (q, a, z) hay a lo sumo una transición.
2. Si hay una transición λ en (q, λ, z), no hay ninguna (q, a, z) con a ∈ AE (si no, no se sabe si leer o no).

**Diferencia clave con los AF:** los APND son **más potentes** que los APD. wwᴿ es CF, pero ningún APD lo reconoce, porque no se sabe dónde está la mitad (Jurado Ej. 5.3). En cambio w@wᴿ, con la mitad marcada, sí tiene APD (Jurado Ej. 5.2, P3 Ej. 4). Los lenguajes que reconocen los APD son los **CFL deterministas**, que son los que interesan para los compiladores (U4).

## Diseño de AP: patrones

> Cada patrón tiene su **grafo** y su **cuadro**. En el cuadro, "Apila" es lo que reemplaza al tope (el primer símbolo queda arriba) y λ en "Tope" significa "sin mirar el tope". Todos fueron verificados por simulación con todas las cadenas cortas.

**1. Contador (aⁿbⁿ, n ≥ 0; Jurado Ej. 5.1).** Apilar una A por cada a y desapilar una por cada b. Aceptar cuando vuelve z0.

<p align="center"><img src="../img/ap-anbn.svg" alt="Grafo ap-anbn"></p>

| Estado | Lee | Tope | Apila | Va a |
|---|---|---|---|---|
| → ini | λ | λ | z0 | q0 \* |
| q0 | a | z0 | Az0 | q1 |
| q1 | a | A | AA | q1 |
| q1 | b | A | λ | q2 |
| q2 | b | A | λ | q2 |
| q2 | λ | z0 | z0 | q3 \* |

F = {q0, q3} · modo T · determinista

**Traza de aabb:** (ini, aabb, λ) ⊢ (q0, aabb, z0) ⊢ (q1, abb, Az0) ⊢ (q1, bb, AAz0) ⊢ (q2, b, Az0) ⊢ (q2, λ, z0) ⊢ (q3, λ, z0) ✓ (modo T).
**aab:** termina en (q2, λ, Az0) y no hay movimiento con A en el tope, así que rechaza.

**2. Proporciones.** Hay dos formas de que "una b valga dos a": que cada b **desapile dos**, o que cada dos a se **apile una sola** A.

**2a. a²ⁿbⁿ desapilando doble.** Una A por cada a. Cada b desapila una A y un **movimiento λ** desapila la segunda. El estado intermedio q2 es clave: si los dos desapilados fueran bucles del **mismo** estado (b, A/λ y λ, A/λ), con A en el tope habría dos opciones y el AP sería **no determinista**. Con q2, que solo tiene la transición λ, queda determinista.

<p align="center"><img src="../img/ap-a2nbn.svg" alt="Grafo ap-a2nbn"></p>

| Estado | Lee | Tope | Apila | Va a |
|---|---|---|---|---|
| → ini | λ | λ | z0 | q0 \* |
| q0 | a | z0 | Az0 | q1 |
| q1 | a | A | AA | q1 |
| q1 | b | A | λ | q2 |
| q2 | λ | A | λ | q3 |
| q3 | b | A | λ | q2 |
| q3 | λ | z0 | z0 | qf \* |

F = {q0, qf} · modo T · determinista

**2b. a²ⁿbⁿ apilando una A cada dos a.** B marca "llevo una a impar". Con a: si el tope es A (par) apilo B; si es B, la cambio por A. Solo se puede pasar a las b con **A en el tope**, lo que garantiza que la cantidad de a sea par. El estado inicial p0 aparte permite aceptar λ sin romper el determinismo: un λ, z0 / z0 en q0 chocaría con a, z0 / Bz0.

<p align="center"><img src="../img/ap-a2nbn-par.svg" alt="Grafo ap-a2nbn-par"></p>

| Estado | Lee | Tope | Apila | Va a |
|---|---|---|---|---|
| → ini | λ | λ | z0 | p0 \* |
| p0 | a | z0 | Bz0 | q0 |
| q0 | a | B | A | q0 |
| q0 | a | A | BA | q0 |
| q0 | b | A | λ | q1 |
| q1 | b | A | λ | q1 |
| q1 | λ | z0 | z0 | qf \* |

F = {p0, qf} · modo T · determinista

**2c. aⁿb²ⁿ: por cada a apilar dos.** Es el caso simétrico: cada a apila AA y cada b desapila una.

<p align="center"><img src="../img/ap-anb2n.svg" alt="Grafo ap-anb2n"></p>

| Estado | Lee | Tope | Apila | Va a |
|---|---|---|---|---|
| → ini | λ | λ | z0 | q0 \* |
| q0 | a | z0 | AAz0 | q1 |
| q1 | a | A | AAA | q1 |
| q1 | b | A | λ | q2 |
| q2 | b | A | λ | q2 |
| q2 | λ | z0 | z0 | qf \* |

F = {q0, qf} · modo T · determinista

**3. Cotas: aⁿbᵐ con 1 < m ≤ 2n.** Apilar AA por cada a y desapilar uno por b. Se acepta en modo T **sin exigir** pila vacía (m ≤ 2n: pueden sobrar A). q2 → q3 asegura m ≥ 2.

<p align="center"><img src="../img/ap-cotas.svg" alt="Grafo ap-cotas"></p>

| Estado | Lee | Tope | Apila | Va a |
|---|---|---|---|---|
| → ini | λ | λ | z0 | q0 |
| q0 | a | z0 | AAz0 | q1 |
| q1 | a | A | AAA | q1 |
| q1 | b | A | λ | q2 |
| q2 | b | A | λ | q3 \* |
| q3 | b | A | λ | q3 \* |

F = {q3} · modo T · determinista

**4. Marca de fondo: aⁿbᵐ con n ≠ m, determinista (P3 Ej. 2d).** Para saber "cuándo llegué a 0" sin mirar z0, el **primer** símbolo apilado es especial (X) y los demás son A. Al desapilar X se sabe que el contador quedó en 0.
- q1 y q2 son finales porque queda algo apilado: n > m.
- q3 significa n = m hasta ahora, así que **no** es final. Una b más lleva a q4 (n < m), que sí es final. El caso n = 0, m > 0 va directo de q0 a q4.

<p align="center"><img src="../img/ap-distintos.svg" alt="Grafo ap-distintos"></p>

| Estado | Lee | Tope | Apila | Va a |
|---|---|---|---|---|
| → ini | λ | λ | z0 | q0 |
| q0 | a | z0 | Xz0 | q1 \* |
| q0 | b | z0 | z0 | q4 \* |
| q1 | a | X | AX | q1 \* |
| q1 | a | A | AA | q1 \* |
| q1 | b | A | λ | q2 \* |
| q1 | b | X | λ | q3 |
| q2 | b | A | λ | q2 \* |
| q2 | b | X | λ | q3 |
| q3 | b | z0 | z0 | q4 \* |
| q4 | b | z0 | z0 | q4 \* |

F = {q1, q2, q4} · modo T · determinista

**5. Contador con signo (|w|ₐ = |w|_b).** Si el tope es A (sobran a's): con a apilo y con b desapilo. Si el tope es B, al revés. Combinado con la **marca de fondo** (X = fondo de las a, Y = fondo de las b) queda **determinista**: al desapilar X o Y se vuelve a q0, el único final ("balanceado").

<p align="center"><img src="../img/ap-signo.svg" alt="Grafo ap-signo"></p>

| Estado | Lee | Tope | Apila | Va a |
|---|---|---|---|---|
| → ini | λ | λ | z0 | q0 \* |
| q0 | a | z0 | Xz0 | q1 |
| q0 | b | z0 | Yz0 | q1 |
| q1 | a | X | AX | q1 |
| q1 | a | A | AA | q1 |
| q1 | b | A | λ | q1 |
| q1 | b | X | λ | q0 \* |
| q1 | b | Y | BY | q1 |
| q1 | b | B | BB | q1 |
| q1 | a | B | λ | q1 |
| q1 | a | Y | λ | q0 \* |

F = {q0} · modo T · determinista

**Cómo pensarlo: la cadena se parte en bloques.** Cada vez que el contador vuelve a 0, termina un **bloque**, y cada bloque es una vuelta del ciclo **q0 → q1 → q0**, que se repite tantas veces como haga falta:
- **q0** = balanceado: el contador está en 0 y en la pila solo queda z0.
- El **primer símbolo** del bloque fija el signo: con a apila X (sobran a's), con b apila Y (sobran b's).
- **Dentro del bloque** la pila sube y baja, pero el signo no cambia: para cambiarlo habría que pasar por 0, y pasar por 0 es justamente cerrar el bloque.
- **Desapilar la marca** (X o Y) vuelve el contador a 0 y el AP a q0: el bloque se cerró.
- Como q0 es final, se acepta si la cadena termina justo al cerrar un bloque. Con cero bloques se acepta λ.

**Traza de aabbba = aabb · ba:**

```
(ini, aabbba, λ)
⊢ (q0, aabbba, z0)     carga z0
⊢ (q1, abbba, Xz0)     a: abre el bloque 1 (sobran a's)
⊢ (q1, bbba, AXz0)
⊢ (q1, bba, Xz0)
⊢ (q0, ba, z0)         b desapila X: cierra el bloque 1
⊢ (q1, a, Yz0)         b: abre el bloque 2 (sobran b's)
⊢ (q0, λ, z0) ✓        a desapila Y: cierra el bloque 2
```

Es la misma descomposición que hace la gramática **S ::= aSbS | bSaS | λ** (U3.1): **aSb** es el primer bloque, cerrado por la b que lo balancea, y la S final genera el resto de los bloques. El AP y la gramática cortan la cadena en los mismos puntos: donde el contador vuelve a 0.

**6. No determinismo para "o": aⁿbᵐ con m = n o m = 2n (P3 Ej. 2h).** Al empezar, con λ se "adivina" la rama: q1 apila una A por cada a (m = n) y q3 apila AA (m = 2n). Final 4/8/25, inciso 5: el mismo patrón. Es **no determinista** (q0 tiene dos λ), y no hay forma de evitarlo, porque recién al final se sabe cuál de las dos condiciones vale.

<p align="center"><img src="../img/ap-o.svg" alt="Grafo ap-o"></p>

| Estado | Lee | Tope | Apila | Va a |
|---|---|---|---|---|
| → ini | λ | λ | z0 | q0 |
| q0 | λ | λ | λ | q1 |
| q0 | λ | λ | λ | q3 |
| q1 | a | λ | A | q1 |
| q1 | b | A | λ | q2 |
| q2 | b | A | λ | q2 |
| q1 | λ | z0 | z0 | qf \* |
| q2 | λ | z0 | z0 | qf \* |
| q3 | a | λ | AA | q3 |
| q3 | b | A | λ | q4 |
| q4 | b | A | λ | q4 |
| q4 | λ | z0 | z0 | qf \* |

F = {qf} · modo T

> ✏️ **Probalo.** Diseñá un APD (modo T) para L = {w@wᴿ / w ∈ {a,b}⁺}. *(P3 Ej. 4)*

<details>
<summary>Respuesta</summary>
<p>AP = &lt;{a,b,@}, {A,B,z0}, z0, {q0,q1,q2,q3}, q0, {q3}, δ&gt;. q0 obliga a que w ≠ λ. Es determinista: en q2, λ solo se aplica con z0 en el tope, y a o b solo con A o B.</p>
<p align="center"><img src="../img/ap-wcwr.svg" alt="Grafo ap-wcwr"></p>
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
<td>q0</td>
</tr>
<tr>
<td>q0</td>
<td>a</td>
<td>z0</td>
<td>Az0</td>
<td>q1</td>
</tr>
<tr>
<td>q0</td>
<td>b</td>
<td>z0</td>
<td>Bz0</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>a</td>
<td>λ</td>
<td>A</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>b</td>
<td>λ</td>
<td>B</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>@</td>
<td>λ</td>
<td>λ</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>a</td>
<td>A</td>
<td>λ</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>b</td>
<td>B</td>
<td>λ</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>q3 *</td>
</tr>
</tbody>
</table>
<p><em>F = {q3} · modo T · determinista</em></p>
</details>

## De CFG a AP (construcción de la cátedra)

**Todo CFL es reconocido por un AP** (apunte). Dada G, el AP **simula derivaciones más a la izquierda** en la pila. Tiene tres estados más el de carga (ini):

| Transición | Para qué |
|---|---|
| ini → q0 con **λ, λ / z0** | Carga del fondo de pila |
| q0 → q1 con **λ, λ / S** | Ingreso: apilar el axioma |
| q1 → q1 con **λ, X / W** por cada producción X ::= W | Expandir: reemplazar el VN del tope por un lado derecho |
| q1 → q1 con **a, a / λ** por cada a ∈ AE | Comparar: el terminal del tope coincide con la entrada |
| q1 → q2 con **λ, z0 / λ** | Salida: la pila quedó vacía; q2 final |

**Ejemplo.** S ::= aSb | ab:
ini –λ,λ/z0→ q0; q0 –λ,λ/S→ q1; en q1: λ,S/aSb · λ,S/ab · a,a/λ · b,b/λ; q1 –λ,z0/λ→ q2.

<p align="center"><img src="../img/ap-cfg-ejemplo.svg" alt="Grafo ap-cfg-ejemplo"></p>

| Estado | Lee | Tope | Apila | Va a |
|---|---|---|---|---|
| → ini | λ | λ | z0 | q0 |
| q0 | λ | λ | S | q1 |
| q1 | λ | S | aSb | q1 |
| q1 | λ | S | ab | q1 |
| q1 | a | a | λ | q1 |
| q1 | b | b | λ | q1 |
| q1 | λ | z0 | λ | q2 \* |

F = {q2} · modo T

Traza de aabb: (ini, aabb, λ) ⊢ (q0, aabb, z0) ⊢ (q1, aabb, Sz0) ⊢ (q1, aabb, aSbz0) ⊢ (q1, abb, Sbz0) ⊢ (q1, abb, abbz0) ⊢ (q1, bb, bbz0) ⊢ (q1, b, bz0) ⊢ (q1, λ, z0) ⊢ (q2, λ, λ) ✓.
El AP es **no determinista**: con S en el tope hay dos expansiones, y "adivina" la correcta. Por eso, para un analizador sintáctico real se necesitan gramáticas especiales (U4).

## AP para un lenguaje regular (Final 4/8/25, inciso 2)

> *¿Qué característica distintiva tiene un AP que reconoce un lenguaje tipo 3?*

- **No necesita usar la pila.** Todas sus transiciones pueden ser de la forma a, z0 / z0: la pila queda siempre con z0 y la "memoria" está toda en los estados, como en un AF. Cualquier AF se convierte así en AP.
- Por lo tanto puede ser **determinista** (todo regular tiene AFD), aceptar en modo T, y la cantidad de información que recuerda es **acotada**.
- Matiz: un AP que reconoce un regular **puede** usar la pila (nada lo prohíbe), pero **siempre existe uno equivalente** que no la usa. Si el lenguaje necesita la pila de verdad (contar sin cota), no es tipo 3.

## Errores frecuentes

- Olvidar que el tope está **a la izquierda** de ω: apilar A sobre z0 es Az0, no z0A.
- Aceptar sin haber consumido toda la entrada.
- Usar λ, z0/z0 → final en un estado que **también** tiene transiciones con z0 leyendo un símbolo: eso es no determinismo.
- Diseñar un AP para un regular usando la pila "por las dudas": es correcto, pero en el final preguntan justamente que no hace falta.
- Mezclar los modos: en modo N el conjunto F no se usa.

## Puntos clave

- AP = AF + pila. δ(q, a, z) = (q', ω): lee a, saca z, apila ω (tope = primer símbolo).
- DI (q, α, β). Modo T: estado final. Modo N: pila (con z0) vacía. Son equivalentes.
- APND > APD (wwᴿ). w@wᴿ sí es determinista.
- CFG → AP: λ,λ/z0 (carga); λ,λ/S; λ,X/W; a,a/λ; λ,z0/λ.
- La pila arranca **vacía**: primero se carga z0 con λ, λ/z0.
- AP para tipo 3: no necesita la pila.

---

## Ejercitación

### E1

Diseñá un AP para L = {aⁿbᵐaᵐbⁿ / n, m > 0} e indicá si es determinista. *(P3 Ej. 2a)*

<details>
<summary>Respuesta - E1</summary>
<p>Apilar A por cada a, B por cada b; desapilar B por cada a del segundo bloque y A por cada b final.
<strong>Determinista</strong>: en cada (estado, tope) hay una sola opción. La λ de q4 solo se aplica con z0, y la b solo con A.</p>
<p align="center"><img src="../img/ap-e1.svg" alt="Grafo ap-e1"></p>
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
<td>q0</td>
</tr>
<tr>
<td>q0</td>
<td>a</td>
<td>z0</td>
<td>Az0</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>a</td>
<td>A</td>
<td>AA</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>b</td>
<td>A</td>
<td>BA</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>b</td>
<td>B</td>
<td>BB</td>
<td>q2</td>
</tr>
<tr>
<td>q2</td>
<td>a</td>
<td>B</td>
<td>λ</td>
<td>q3</td>
</tr>
<tr>
<td>q3</td>
<td>a</td>
<td>B</td>
<td>λ</td>
<td>q3</td>
</tr>
<tr>
<td>q3</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>q4</td>
</tr>
<tr>
<td>q4</td>
<td>b</td>
<td>A</td>
<td>λ</td>
<td>q4</td>
</tr>
<tr>
<td>q4</td>
<td>λ</td>
<td>z0</td>
<td>z0</td>
<td>f *</td>
</tr>
</tbody>
</table>
<p><em>F = {f} · modo T · determinista</em></p>
</details>

### E2

Hacé la traza del AP del patrón 1 (aⁿbⁿ) para "abab". ¿Dónde se traba?

<details>
<summary>Respuesta - E2</summary>
<p>(ini, abab, λ) ⊢ (q0, abab, z0) ⊢ (q1, bab, Az0) ⊢ (q2, ab, z0). En q2 no hay transición con a, y desde q2 con z0 solo existe λ: ⊢ (q3, ab, z0), pero en q3 no hay más movimientos y quedó entrada sin leer. <strong>Rechaza.</strong></p>
</details>

### E3

Indicá qué lenguaje reconoce el AP: 1 –λ,λ/#→ 2; 2 –0,λ/a→ 2; 2 –1,a/λ→ 3; 3 –1,λ/λ→ 4; 4 –1,a/λ→ 3; 4 –λ,#/λ→ 5 (final). Reconocé 001111, 00011, 011, 110, λ. *(P3 Ej. 3)*

<p align="center"><img src="../img/ap-e3.svg" alt="Grafo ap-e3"></p>

| Estado | Lee | Tope | Apila | Va a |
|---|---|---|---|---|
| → 1 | λ | λ | # | 2 |
| 2 | 0 | λ | a | 2 |
| 2 | 1 | a | λ | 3 |
| 3 | 1 | λ | λ | 4 |
| 4 | 1 | a | λ | 3 |
| 4 | λ | # | λ | 5 \* |

F = {5} · modo T

<details>
<summary>Respuesta - E3</summary>
<p>En 2 apila una a por cada 0. El primer 1 desapila una a (→ 3). Después los 1 van <strong>de a pares</strong>: 3 → 4 sin desapilar, 4 → 3 desapilando. Para salir hay que estar en 4 con # en el tope.
Contando: el 1.º 1 desapila, y cada uno de los otros n − 1 a se desapila con un par de 1; el último 1 lleva de 3 a 4. Total de 1: 1 + 2(n − 1) + 1 = 2n. <strong>L = {0ⁿ1²ⁿ / n ≥ 1}</strong>.</p>
<ul>
<li>001111: (1,001111,λ) ⊢ (2,001111,#) ⊢ (2,01111,a#) ⊢ (2,1111,aa#) ⊢ (3,111,a#) ⊢ (4,11,a#) ⊢ (3,1,#) ⊢ (4,λ,#) ⊢ (5,λ,λ) ✓</li>
<li>00011: … (3,1,aa#) ⊢ (4,λ,aa#). Con a en el tope no puede salir: ✗</li>
<li>011: (2,011,#) ⊢ (2,11,a#) ⊢ (3,1,#) ⊢ (4,λ,#) ⊢ (5,λ,λ) ✓</li>
<li>110: en 2, con 1 hace falta a en el tope y hay #: ✗</li>
<li>λ: (2,λ,#) y de 2 no se sale sin leer: ✗</li>
</ul>
</details>

### E4

Construí el AP de la cátedra para S ::= aSa | bSb | c y hacé la traza de abcba.

<details>
<summary>Respuesta - E4</summary>
<p align="center"><img src="../img/ap-e4.svg" alt="Grafo ap-e4"></p>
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
<td>q0</td>
</tr>
<tr>
<td>q0</td>
<td>λ</td>
<td>λ</td>
<td>S</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>λ</td>
<td>S</td>
<td>aSa</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>λ</td>
<td>S</td>
<td>bSb</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>λ</td>
<td>S</td>
<td>c</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>a</td>
<td>a</td>
<td>λ</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>b</td>
<td>b</td>
<td>λ</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>c</td>
<td>c</td>
<td>λ</td>
<td>q1</td>
</tr>
<tr>
<td>q1</td>
<td>λ</td>
<td>z0</td>
<td>λ</td>
<td>q2 *</td>
</tr>
</tbody>
</table>
<p><em>F = {q2} · modo T</em></p>
<p>(ini,abcba,λ) ⊢ (q0,abcba,z0) ⊢ (q1,abcba,Sz0) ⊢ (q1,abcba,aSaz0) ⊢ (q1,bcba,Saz0) ⊢ (q1,bcba,bSbaz0) ⊢ (q1,cba,Sbaz0) ⊢ (q1,cba,cbaz0) ⊢ (q1,ba,baz0) ⊢ (q1,a,az0) ⊢ (q1,λ,z0) ⊢ (q2,λ,λ) ✓</p>
</details>

### E5

V o F: "Si un lenguaje es reconocido por un AP no determinista, también es reconocido por un AP determinista".

<details>
<summary>Respuesta - E5</summary>
<p><strong>Falso.</strong> A diferencia de los AF, el no determinismo <strong>agrega potencia</strong> en los AP. {wwᴿ / w ∈ {a,b}*} solo tiene AP no deterministas: hay que adivinar la mitad.</p>
</details>

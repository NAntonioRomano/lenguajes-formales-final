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
| **T** (estado final) | (q0, α, z0) ⊢\* (q, λ, γ), con **q ∈ F** (la pila no importa) |
| **N** (pila vacía) | (q0, α, z0) ⊢\* (q, λ, **z0**) (el estado no importa) |

- En los dos modos hay que **consumir toda la entrada**.
- 📘 Jurado define el modo N con la pila **realmente vacía**, (p, λ, λ), sacando también z0. La cátedra considera "vacía" la pila con solo z0. Si te piden "modo N", **aclará cuál usás**.
- Los dos modos son **equivalentes**: todo CFL tiene un AP en modo T y otro en modo N.

## Determinismo

Un AP es **determinista (APD)** si en toda situación hay **a lo sumo un** movimiento posible:
1. Para cada (q, a, z) hay a lo sumo una transición.
2. Si hay una transición λ en (q, λ, z), no hay ninguna (q, a, z) con a ∈ AE (si no, no se sabe si leer o no).

**Diferencia clave con los AF:** los APND son **más potentes** que los APD. wwᴿ es CF, pero ningún APD lo reconoce, porque no se sabe dónde está la mitad (Jurado Ej. 5.3). En cambio w@wᴿ, con la mitad marcada, sí tiene APD (Jurado Ej. 5.2, P3 Ej. 4). Los lenguajes que reconocen los APD son los **CFL deterministas**, que son los que interesan para los compiladores (U4).

## Diseño de AP: patrones

**1. Contador (aⁿbⁿ, Jurado Ej. 5.1).** Apilar por cada a y desapilar por cada b. Aceptar cuando vuelve z0.

```mermaid
flowchart LR
    inicio([inicio]) --> q0(((q0)))
    q0 -- "a, z0 / A z0" --> q1((q1))
    q1 -- "a, A / AA" --> q1
    q1 -- "b, A / λ" --> q2((q2))
    q2 -- "b, A / λ" --> q2
    q2 -- "λ, z0 / z0" --> q3(((q3)))
```

**Traza de aabb:** (q0, aabb, z0) ⊢ (q1, abb, Az0) ⊢ (q1, bb, AAz0) ⊢ (q2, b, Az0) ⊢ (q2, λ, z0) ⊢ (q3, λ, z0) ✓ (modo T).
**aab:** termina en (q2, λ, Az0) y no hay movimiento con A en el tope, así que rechaza.

**2. Proporciones.** a²ⁿbⁿ: por cada b desapilar **dos** (b, A/λ y después λ, A/λ). aⁿb²ⁿ: por cada a apilar **dos** (a, z/AAz).

**3. Cotas (1 < m ≤ 2n).** aⁿbᵐ: apilar AA por cada a y desapilar uno por b. Aceptar en modo T **sin exigir** pila vacía (m ≤ 2n), con un estado que asegure m ≥ 2.

**4. Marca de fondo.** Para saber "cuándo llegué a 0" sin mirar z0, el **primer** símbolo apilado es especial (X) y los demás son A. Al desapilar X se sabe que el contador quedó en 0. Sirve para hacer **deterministas** lenguajes como aⁿbᵐ con n ≠ m (P3 Ej. 2d).

**5. Contador con signo (|w|ₐ = |w|_b).** Si el tope es A (sobran a's): con a apilo, con b desapilo. Si el tope es B, al revés. Con z0 en el tope, apilo lo que venga.

**6. No determinismo para "o".** aⁿbᵐ con m = n **o** m = 2n: con λ se "adivina" la rama al empezar (P3 Ej. 2h). Final 4/8/25, inciso 5: el mismo patrón.

> ✏️ **Probalo.** Diseñá un APD (modo T) para L = {w@wᴿ / w ∈ {a,b}⁺}. *(P3 Ej. 4)*

<details>
<summary>Respuesta</summary>
<p>AP = &lt;{a,b,@}, {A,B,z0}, z0, {q0,q1,q2,q3}, q0, {q3}, δ&gt;:
δ(q0,a,z0) = (q1,Az0), δ(q0,b,z0) = (q1,Bz0); δ(q1,a,λ) = (q1,A), δ(q1,b,λ) = (q1,B); δ(q1,@,λ) = (q2,λ); δ(q2,a,A) = (q2,λ), δ(q2,b,B) = (q2,λ); δ(q2,λ,z0) = (q3,z0).
q0 obliga a que w ≠ λ. Es determinista: en q2, λ solo se aplica con z0 en el tope, y a o b solo con A o B.</p>
</details>

## De CFG a AP (construcción de la cátedra)

**Todo CFL es reconocido por un AP** (apunte). Dada G, el AP **simula derivaciones más a la izquierda** en la pila. Tiene tres estados:

| Transición | Para qué |
|---|---|
| q0 → q1 con **λ, λ / S** | Ingreso: apilar el axioma |
| q1 → q1 con **λ, X / W** por cada producción X ::= W | Expandir: reemplazar el VN del tope por un lado derecho |
| q1 → q1 con **a, a / λ** por cada a ∈ AE | Comparar: el terminal del tope coincide con la entrada |
| q1 → q2 con **λ, z0 / λ** | Salida: la pila quedó vacía; q2 final |

**Ejemplo.** S ::= aSb | ab:
q0 –λ,λ/S→ q1; en q1: λ,S/aSb · λ,S/ab · a,a/λ · b,b/λ; q1 –λ,z0/λ→ q2.
Traza de aabb: (q0, aabb, z0) ⊢ (q1, aabb, Sz0) ⊢ (q1, aabb, aSbz0) ⊢ (q1, abb, Sbz0) ⊢ (q1, abb, abbz0) ⊢ (q1, bb, bbz0) ⊢ (q1, b, bz0) ⊢ (q1, λ, z0) ⊢ (q2, λ, λ) ✓.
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
- CFG → AP: λ,λ/S; λ,X/W; a,a/λ; λ,z0/λ.
- AP para tipo 3: no necesita la pila.

---

## Ejercitación

### E1

Diseñá un AP para L = {aⁿbᵐaᵐbⁿ / n, m > 0} e indicá si es determinista. *(P3 Ej. 2a)*

<details>
<summary>Respuesta - E1</summary>
<p>Apilar A por cada a, B por cada b; desapilar B por cada a del segundo bloque y A por cada b final.
δ(q0,a,z0) = (q1,Az0) · δ(q1,a,A) = (q1,AA) · δ(q1,b,A) = (q2,BA) · δ(q2,b,B) = (q2,BB) · δ(q2,a,B) = (q3,λ) · δ(q3,a,B) = (q3,λ) · δ(q3,b,A) = (q4,λ) · δ(q4,b,A) = (q4,λ) · δ(q4,λ,z0) = (f,z0). F = {f}.
<strong>Determinista</strong>: en cada (estado, tope) hay una sola opción. La λ de q4 solo se aplica con z0, y la b solo con A.</p>
</details>

### E2

Hacé la traza del AP del patrón 1 (aⁿbⁿ) para "abab". ¿Dónde se traba?

<details>
<summary>Respuesta - E2</summary>
<p>(q0, abab, z0) ⊢ (q1, bab, Az0) ⊢ (q2, ab, z0). En q2 no hay transición con a, y desde q2 con z0 solo existe λ: ⊢ (q3, ab, z0), pero en q3 no hay más movimientos y quedó entrada sin leer. <strong>Rechaza.</strong></p>
</details>

### E3

Indicá qué lenguaje reconoce el AP: 1 –λ,λ/#→ 2; 2 –0,λ/a→ 2; 2 –1,a/λ→ 3; 3 –1,λ/λ→ 4; 4 –1,a/λ→ 3; 4 –λ,#/λ→ 5 (final). Reconocé 001111, 00011, 011, 110, λ. *(P3 Ej. 3)*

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
<p>q0 –λ,λ/S→ q1; en q1: λ,S/aSa · λ,S/bSb · λ,S/c · a,a/λ · b,b/λ · c,c/λ; q1 –λ,z0/λ→ q2.
(q0,abcba,z0) ⊢ (q1,abcba,Sz0) ⊢ (q1,abcba,aSaz0) ⊢ (q1,bcba,Saz0) ⊢ (q1,bcba,bSbaz0) ⊢ (q1,cba,Sbaz0) ⊢ (q1,cba,cbaz0) ⊢ (q1,ba,baz0) ⊢ (q1,a,az0) ⊢ (q1,λ,z0) ⊢ (q2,λ,λ) ✓</p>
</details>

### E5

V o F: "Si un lenguaje es reconocido por un AP no determinista, también es reconocido por un AP determinista".

<details>
<summary>Respuesta - E5</summary>
<p><strong>Falso.</strong> A diferencia de los AF, el no determinismo <strong>agrega potencia</strong> en los AP. {wwᴿ / w ∈ {a,b}*} solo tiene AP no deterministas: hay que adivinar la mitad.</p>
</details>

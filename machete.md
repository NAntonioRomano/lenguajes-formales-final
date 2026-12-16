# Machete — Lenguajes Formales (final)

> Última lectura antes del examen. Sin explicaciones largas: para eso están los resúmenes. 📘 = Jurado. Notación completa y plantillas de respuesta: [metalenguaje-y-formalismos.md](metalenguaje-y-formalismos.md).

## Notación de cátedra (usala en el examen)

| Objeto | Notación |
|---|---|
| Gramática | G = <VT, VN, S, P> (nombrar los 4), producciones con **::=** |
| AF | M = <Q, A, δ, q0, F> |
| AP | <AE, AP, z0, Q, q0, F, δ>, δ(q, a, z) = (q', ω), tope a la **izquierda** de ω |
| MT | <Q, A, Γ, q0, F, δ>, δ : Q × Γ → Q × Γ × {R, L, H}, DI (α, q, β) |
| Atributos | X.a << … sintetizado · … >> X.a heredado · ¡cond! |

## Jerarquía de Chomsky

| Tipo | Producciones | Reconoce | Ejemplo "frontera" |
|---|---|---|---|
| 3 regular | A ::= aB \| a (cátedra: también A ::= λ) — **todas** del mismo lado | AF (AFD ≡ AFND ≡ AFND-λ) | a\*b\* |
| 2 libre de contexto | A ::= α | AP (no determinista; APD ⊂ AP) | aⁿbⁿ, wwᴿ |
| 1 sensible al contexto | xAy ::= xvy, v ≠ λ (+ S ::= λ) | ALA (MT con cinta acotada) | aⁿbⁿcⁿ, ww |
| 0 sin restricciones | u ::= v, u con un VN | MT | parada (RE no recursivo) |

L3 ⊂ L2 ⊂ L1 ⊂ Recursivos ⊂ L0 ⊂ todos. **Gramática ≠ lenguaje:** el tipo del lenguaje es el de la gramática **más restrictiva** que lo genera.

## Autómatas: siglas, tuplas y diferencias

**En criollo:** un autómata lee la palabra y al final dice sí o no. Lo que cambia entre uno y otro es **cuánta memoria tiene** y **si puede elegir** entre varios caminos.

| Sigla | Nombre | Tupla | δ | Memoria | Reconoce |
|---|---|---|---|---|---|
| **AFD** | Autómata finito determinista | < Q, A, δ, q0, F > | Q × A → Q (un destino) | Solo el estado | Regulares (T3) |
| **AFND** | Autómata finito no determinista | < Q, A, δ, q0, F > | Q × A → P(Q) (conjunto, puede ser ∅) | Solo el estado | Regulares (T3) |
| **AFND-λ** | AFND con transiciones λ | < Q, A, δ, q0, F > | Q × (A ∪ {λ}) → P(Q) | Solo el estado | Regulares (T3) |
| **APD** | Autómata de pila determinista | < AE, AP, z0, Q, q0, F, δ > | A lo sumo un movimiento por configuración | Estado + pila | CFL deterministas (⊂ T2) |
| **AP** | Autómata de pila (no determinista) | < AE, AP, z0, Q, q0, F, δ > | Q × (AE ∪ {λ}) × (AP ∪ {λ}) → P(Q × AP\*) | Estado + pila | CFL (T2) |
| **ALA** | Autómata linealmente acotado | < Q, A, Γ, q0, F, δ > | Como la MT, sin salir de la entrada | Estado + cinta acotada | Sensibles al contexto (T1) |
| **MT** | Máquina de Turing | < Q, A, Γ, q0, F, δ > | Q × Γ → Q × Γ × {R, L, H} | Estado + cinta infinita (lee y escribe) | Recursivamente enumerables (T0) |

| Modelo | Lenguaje aceptado |
|---|---|
| AFD | L(M) = { ω ∈ A\* / δ\*(q0, ω) ∈ F } |
| AFND, AFND-λ | L(M) = { ω ∈ A\* / δ\*(q0, ω) ∩ F ≠ ∅ } |
| AP modo T | { α ∈ AE\* / (q0, α, z0) ⊢\* (q, λ, γ), q ∈ F } |
| AP modo N | { α ∈ AE\* / (q0, α, z0) ⊢\* (q, λ, z0) } |
| MT | { α ∈ A\* / (λ, q0, α) ⊢\* (γ, q', μ), q' ∈ F } |

**Las tres diferencias que se preguntan:**
1. **AFD ≡ AFND ≡ AFND-λ en poder.** El no determinismo en los AF da comodidad, no poder: subconjuntos (hasta 2^|Q| estados).
2. **APD ⊊ AP.** Acá el no determinismo **sí** suma: ωω⁻¹ y los lenguajes con "ó" necesitan un AP no determinista. En la MT, determinista ≡ no determinista.
3. **Cada salto de memoria sube un tipo:** solo estado → contar módulo n (T3). Pila → una cosa contra otra, aⁿbⁿ (T2). Cinta reescribible → todo contra todo, aⁿbⁿcⁿ (T1/T0).

**En el examen:** tupla **completa** con cada componente enumerado (Q = {…}, F = {…}, δ en tabla o grafo), y decir si es determinista, si es completamente especificado (AF) y el modo de aceptación (AP).

## Procedimientos

### Lenguaje → autómata + gramática "acordes"
1. **Clasificar:** ¿alcanza memoria finita? → regular (AFD + GR). ¿Un contador o pila que se compara una vez (aⁿbⁿ, anidado)? → CF (AP + CFG). ¿Dos comparaciones cruzadas (aⁿbⁿcⁿ)? → no CF.
2. **"ó"** entre condiciones → unión: S ::= S1 | S2, y en el AP una λ al inicio que elige la rama (no determinista).
3. **Bloques** aᵖbᑫcʳ con q = p + r: anidar (a(…)c) o concatenar ((aᵖbᵖ)(bʳcʳ)), según el orden.
4. **Verificar** con 2 cadenas que entran y 2 que no.

### AF
- **AFND(-λ) → AFD:** subconjuntos con λ-clausura; final si contiene un final.
- **Minimizar:** ver el paso a paso desde AFND-λ abajo. Estados indistinguibles: ∀x, δ\*(p, x) ∈ F ⟺ δ\*(q, x) ∈ F (**con cadenas x**, no con símbolos).
- **Complemento:** AFD **completo**, intercambiar F por Q − F.
- **∩, −:** producto de AFD (pares de estados).
- **AF → GR:** p –a→ q da p ::= aq; si q ∈ F, p ::= a (o q ::= λ en la cátedra).
- **Estado que no participa** = inalcanzable **o** muerto.

### Minimización partiendo de un AFND-λ (paso a paso)

**En criollo:** primero se saca el no determinismo (cada estado del AFD es "el conjunto de estados donde podría estar el AFND"). Después se juntan los estados que se comportan igual: dos estados son lo mismo si, para cualquier palabra que leas desde ahí, los dos aceptan o los dos rechazan.

**Algoritmo** (M = < Q, A, δ, q0, F > AFND-λ):

1. **λ-clausura de cada estado.** clau({q}) = estados alcanzables desde q usando **solo** λ (incluye a q). clau({q1, …, qn}) = ⋃ clau({qi}).
2. **Estado inicial del AFD:** clau({q0}).
3. **Transiciones del AFD (subconjuntos).** Para cada conjunto P ya obtenido y cada a ∈ A: δ'(P, a) = clau( ⋃_{q ∈ P} δ(q, a) ). Primero se lee a, **después** se aplica la clausura. Solo se agregan los conjuntos que van apareciendo, así que no quedan inaccesibles.
4. **Finales del AFD:** F' = { P / P ∩ F ≠ ∅ } (el conjunto contiene algún final).
5. **Sacar inaccesibles** (si el AFD vino dado y no construido por el paso 3): eliminar q si ∄x ∈ A\* / δ\*(q0, x) = q.
6. **Completar:** si δ' es parcial (algún δ'(P, a) = ∅), el ∅ pasa a ser un estado **trampa** T con δ'(T, a) = T ∀a. Hace falta para que la partición compare bien.
7. **Partición inicial:** Π0 = { F', Q' − F' } (≡₀: mismo "es final / no es final").
8. **Refinar:** p ≡ₖ₊₁ q ⇔ p ≡ₖ q ∧ ∀a ∈ A: δ'(p, a) y δ'(q, a) están en el **mismo bloque** de Πₖ. Cada bloque de Πₖ se parte según a qué bloques van sus estados con cada símbolo.
9. **Parar** cuando Πₖ₊₁ = Πₖ. Ese es ≡.
10. **AFD mínimo:** un estado por bloque. Inicial: el bloque que contiene a q0'. Finales: los bloques con estados de F'. δ([p], a) = [δ'(p, a)] (está bien definido porque todos los del bloque van al mismo bloque).

**Ejemplo** (L = L(a\*ba\*): exactamente una b). AFND-λ:

<p align="center"><img src="img/mach-min-afnd.svg" alt="AFND-λ"></p>

| δ | a | b | λ |
|---|---|---|---|
| → q0 | {q0} | | {q1} |
| q1 | | {q2, q4} | |
| q2 | | | {q3} |
| \* q3 | {q3} | | |
| \* q4 | {q4} | | |

**Pasos 1–4 (subconjuntos):**

| Conjunto | Cálculo con a | Cálculo con b | ¿Final? |
|---|---|---|---|
| A = clau({q0}) = {q0, q1} | clau({q0}) = {q0, q1} = A | clau({q2, q4}) = {q2, q3, q4} = B | No |
| B = {q2, q3, q4} | clau({q3, q4}) = {q3, q4} = C | ∅ | Sí (q3, q4 ∈ F) |
| C = {q3, q4} | clau({q3, q4}) = C | ∅ | Sí |

**Paso 6 (completar):** ∅ → T trampa.

| δ' | a | b |
|---|---|---|
| → A | A | B |
| \* B | C | T |
| \* C | C | T |
| T | T | T |

<p align="center"><img src="img/mach-min-afd.svg" alt="AFD de subconjuntos completado"></p>

**Pasos 7–9 (partición):**

| Partición | Bloques | Cómo se obtuvo |
|---|---|---|
| Π0 | {A, T} · {B, C} | No finales · finales |
| Π1 | {A} · {T} · {B, C} | Con b: A → B (finales), T → T (no finales): se separan. B y C: con a van a C (finales), con b van a T (no finales): siguen juntos |
| Π2 | {A} · {T} · {B, C} | Igual a Π1 ⇒ fin |

**Paso 10:** X = [B] = [C]. AFD mínimo, con 3 estados (2 si se permite parcialmente especificado, sin T):

| δ | a | b |
|---|---|---|
| → A | A | X |
| \* X | X | T |
| T | T | T |

<p align="center"><img src="img/mach-min-min.svg" alt="AFD mínimo"></p>

✅ Los tres autómatas verificados por fuerza bruta contra a\*ba\* (hasta longitud 8).

**Errores típicos:** aplicar la clausura **antes** de leer y no después · olvidar la clausura del estado inicial · no completar con la trampa antes de partir · partir con **símbolos sueltos** en vez de comparar **bloques** · decir que el mínimo es "único" sin "salvo isomorfismo".

### AP
- **La pila arranca vacía:** primer movimiento ini –λ, λ/z0→ q0 (carga del fondo). ¡No olvidarlo en el examen!
- **CFG → AP (un estado):** λ,λ/z0 (carga) · λ,λ/S · λ,X/W (por cada X ::= W) · a,a/λ · λ,z0/λ.
- Técnicas: apilar 1 o 2 por símbolo (k = 2n) · marcador de fondo para no necesitar λ (APD) · λ para elegir la rama en las uniones.
- **Modo T** = estado final. **Modo N** = pila "vacía" (cátedra: solo z0; 📘: realmente vacía). Equivalentes en poder. Cuidado: en modo N cualquier estado acepta.
- **APD:** a lo sumo un movimiento por configuración; λ no compite con una lectura con el mismo (q, z).

### Gramáticas CF: operaciones (S nuevo, VN disjuntos)
| Operación | Producciones nuevas |
|---|---|
| L1 ∪ L2 | S ::= S1 \| S2 |
| L1 · L2 | S ::= S1 S2 |
| L1\* | S ::= S1 S \| λ |
| L1⁺ | S ::= S1 S \| S1 |
| (L1 ∪ L2)\* | S ::= S1 S \| S2 S \| λ |
| Lᴿ | invertir cada lado derecho |
| **GR** L1\* | A ::= aS1 por cada A ::= a, S ::= (alternativas de S1) \| λ |

**Cierre:** Regulares: ∪ · \* ∩ complemento − reverso (todo). **CFL: ∪ · \* reverso sí; ∩ y complemento NO** (aⁿbⁿcᵐ ∩ aᵐbⁿcⁿ). CFL ∩ regular = CFL.

### Lema de bombeo
- **Regular:** ∃n ∀z (|z| ≥ n) ∃ z = uvw, |uv| ≤ n, |v| ≥ 1, ∀i uvⁱw ∈ L. Para refutar: elegir z (aⁿbⁿ), cualquier división de v cae en las a → bombear rompe.
- **CF:** z = uvwxy, |vwx| ≤ n, |vx| ≥ 1, ∀i uvⁱwxⁱy ∈ L. Con aⁿbⁿcⁿ: vwx toca a lo sumo 2 bloques.
- Sirve para probar que **no** es regular/CF; nunca para probar que sí.

### LR (U4)
1. Aumentar: S' → S. Ítems con punto.
2. **CLAUSURA:** si el punto está antes de B, agregar B → ·γ (repetir). **Ir_A(I, X):** mover el punto sobre X y clausurar.
3. AFD canónico (prefijos viables): estados = conjuntos de ítems.
4. Tabla: A → α·aβ ⇒ **desplazar**; A → α· ⇒ **reducir**: **LR(0)** en toda la fila / **SLR** solo en SIGUIENTE(A) / **LR(1)** solo en el lookahead del ítem. S' → S· ⇒ aceptar con $. Ir_A sobre VN ⇒ columna GOTO.
5. Conflicto D/R o R/R ⇒ no es de esa clase. **Ambigua ⇒ no es LR(k).**
6. **Traza:** pila | entrada | acción.
- **PRIMERO:** P1 terminal · P2 λ · P3 Y1…Yk mientras haya λ. **SIGUIENTE:** S1 $ ∈ SIG(S) · S2 PRIM(β) − λ ⊆ SIG(B) · S3 SIG(A) ⊆ SIG(B) si B está al final (o β ⇒\* λ).
- LR(0) ⊂ SLR ⊂ LALR ⊂ LR(1). LALR = juntar los estados LR(1) con el mismo núcleo.
- La pila **siempre** contiene un prefijo viable.

### Atributos (U5)
- **Sintetizado** ⬆ desde los hijos; **heredado** ⬇ desde el padre o los hermanos. Terminales: solo sintetizados. Raíz: sin heredado (se inicializa).
- **Indicar siempre:** clase (S/H) + tipo (entero, booleano…).
- GR (lineal por derecha) ⇒ heredados acumuladores y ¡cond! en las producciones finales. CFG por bloques ⇒ sintetizados que cuentan y ¡cond! en la raíz.
- Hace falta **al menos un sintetizado** para llevar información de las hojas hacia arriba.
- 📘 S-atribuida = solo sintetizados (LR). L-atribuida = heredados del padre o de los hermanos **izquierdos**.
- **Tipos (cátedra):** 𝒜 ambiente (H), 𝒯 tipo (S), ℳ = V/K. Asignación ¡𝒯e ⊆ 𝒯i! ¡ℳi = V!; Z ⊆ R; + da sup; ≤ da B; bus(N, ∅) = ⊥.
- Equivalencia **estructural** (mismo constructor) vs **por nombre** (más restrictiva; C para struct). **Coerción** = implícita; cast = explícita.

### MT (U6)
- Técnicas: **marcar** (a → A), **ir y volver** hasta □, **memoria en el estado** (símbolo, acarreo, resto), verificar el formato primero, separador + resultado al final, **restaurar**.
- **H termina.** Contar qf en la cota de estados.
- Cantidad típica de estados: buscar/marcar/volver por cada tipo de símbolo + verificar + restaurar + qf.
- Variantes (multicinta, no determinista, etc.) = mismo poder. Church-Turing: no se demuestra.
- RE: para si w ∈ L. Recursivo: para siempre. L recursivo ⟺ L y L̄ RE. Parada: indecidible.

## Trampas típicas de V/F

- "Lenguajes equivalentes" → no existe: dos lenguajes son **iguales** o no; equivalentes son los **autómatas/gramáticas**.
- AF sin **bucles** ⇒ lenguaje finito (**F**: puede tener **ciclos** entre varios estados, como q0 –a→ q1 –b→ q0; L es infinito ⟺ hay un ciclo en un camino de q0 a F). Lenguaje finito ⇒ regular (V). Gramática que genera un finito ⇒ regular (F).
- AFND-λ más poderoso que AFD (F). AP no determinista más poderoso que APD (V).
- Ambigua ⇒ inherentemente ambiguo (F).
- L1 ⊆ L2 regular ⇒ L1 regular (F).
- Complemento de CF es CF (F en general). Complemento de regular es regular (V).
- SLR ⇒ LR(1) (V). SLR ⇒ LR(0) (F).
- ¿Existe L finito no vacío con L = L² = L³? Sí: **{λ}**.
- Heredado en la raíz (F). Solo con heredados se resuelve todo (F).
- Struct ≡ array por estructura (F).

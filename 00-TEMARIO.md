# Temario — Lenguajes Formales (final)

> Roadmap de lo visto en clase. Armado **solo** con material de cátedra (apuntes de cátedra, recortes de Jurado que reparte la cátedra, prácticas y exámenes). Jurado se usa después para desarrollar cada tema; el libro de compiladores (Alfonseca et al.) solo como material adicional.
> **Fuentes:** `Plan de Trabajo LF 2026_1erC.pdf`, `Generalidades.pdf`, `Introd Libro Jurado.pdf`, `Material AF.pdf`, `ER GR.pdf`, `LR.pdf`, `Minimización AFD.PDF`, `Propiedades_LR.pdf`, `AF Jurado 2.pdf`, `Varios LR Jurado.pdf`, `Material CFL.pdf`, `CF Jurado.pdf`, `AS parte1.pdf`, `AS parte 2.pdf`, `PV.pdf`, `Analisis Semantico.pdf`, `Lenguaje con Atributos.pdf`, `Material MT.pdf`, Prácticas 1–6 + Adicional, exámenes 2022–2026.
> **Fecha:** 2026-12-09 · **Final:** 2026-12-17 · **Estado:** borrador (pendiente de revisión)

## Panorama

La materia recorre la **jerarquía de Chomsky** de abajo hacia arriba: para cada tipo de lenguaje hay un formalismo que lo **genera** (gramática, expresión regular) y una máquina que lo **reconoce** (AF, AP, MT). U1 da el vocabulario (palabras, lenguajes, gramáticas); U2 y U3 son el núcleo práctico (construir autómatas y gramáticas para lenguajes dados, convertir entre formalismos, minimizar, saber qué operaciones conservan el tipo); U4 y U5 aplican las CFG a la construcción de compiladores (parsing LR y gramáticas de atributos); U6 cierra con la Máquina de Turing y los lenguajes tipo 0/1. Al terminar hay que poder: **clasificar** un lenguaje, **construir** el reconocedor y la gramática adecuados a su tipo, **justificar** propiedades con ejemplos o contraejemplos, **armar** el autómata de prefijos viables y la tabla LR(0)/SLR con su traza, **atribuir** una gramática y **diseñar** una MT.

## Mapa de la materia

```
U1 Palabras, lenguajes, gramáticas, Chomsky
 └─► U2 Lenguajes regulares (tipo 3)
       ER ⇄ AF (AFD, AFND, AFND-λ) ⇄ GR · minimización · propiedades
       └─► U3 Lenguajes independientes del contexto (tipo 2)
             CFG ⇄ AP · ambigüedad · propiedades
             ├─► U4 Análisis sintáctico ascendente (LR(0), SLR, LR(1))
             │     └─► U5 Gramáticas de atributos y sistemas de tipos
             └─► U6 Máquinas de Turing, lenguajes tipo 1 y 0
```

## Qué toma el final

Análisis de los exámenes de `docs/Examenes/` y de los finales 2013–2024. Todos están resueltos en [`finales/`](finales/README.md); la notación, en [metalenguaje-y-formalismos.md](metalenguaje-y-formalismos.md).

**Formato del final (modelo: Final 4/8/25).** Entre 3 y 5 consignas que combinan **teoría** (V/F *justificado y/o ejemplificado*, "señalar la afirmación falsa/verdadera y justificar", "¿qué característica tiene…?"), **autómatas** y **gramáticas**. Las consignas de teoría suelen ser trampas sobre definiciones precisas.

| Examen | Consignas | Unidades |
|---|---|---|
| Finales 2013, 2015, 2023, 2024, manuscrito | Ver [finales/](finales/README.md): complemento mínimo, lexicográficas, modo T → N, GR + atributos para aⁿbᵐcⁿ, L(G) formal, trampa / inaccesible, (L1 ∪ L2)\*, CFG que genera un regular, bucles vs ciclos, ER | U1–U3, U5, U6 |
| **Final 4/8/25** | (1) gramática para (L1 ∪ L2)* a partir de dos CFG · (2) qué distingue a un AP que reconoce un lenguaje tipo 3 · (3) V/F: estados que no participan ⇒ inalcanzables · (4) V/F: definición (mal dada) de estados indistinguibles · (5) autómata + gramática para L = aʳbᑫcᶻdʰ con condición r = q+z+h ó r = 2z+1 | U1, U2, U3 |
| Final 14/7/25 | V/F: AFD canónico de shift-reduce ⇄ ER · equivalencia estructural de tipos en C · sintetizados vs heredados · ¿existe L finito no vacío con L = L² = L³? · gramática para L1·L2·L3 · ¿el complemento de L1 (CFG) es del mismo tipo? | U1–U5 |
| Coloquio 2025 | V/F: AF sin bucles ⇒ LR finito · CFG genera LR o CFL · atributo heredado en la raíz · "lenguajes equivalentes" (no existe: son iguales o no) · SLR ⇒ LR(1) · la pila siempre contiene un prefijo viable | U1–U5 |
| 1.º parciales 2022–2025 | Para un L dado: AFD (acorde al tipo) + gramática (acorde al tipo) + clasificar en Chomsky · ¿es mínimo? / ¿completamente especificado? · AFND-λ → AFD mínimo completamente especificado + ER · operaciones (L1 − L2, L1·L2, ∩) · lenguajes con conteo (div, mod, %) | U2, U3 |
| 2.º parciales 2022–2026 | AFD canónico de prefijos viables + tabla LR(0)/SLR + conflictos + traza (o reescribir la gramática para que sea SLR) · gramática (regular o no) + atributos para una condición, indicar sintetizado/heredado + árbol decorado · MT con cota de estados (contar, comparar, informar resultado al final de la sarta) | U4, U5, U6 |

**Temas que más se repiten:** construcción AFD + gramática para lenguajes con condiciones de conteo; clasificación según Chomsky; operaciones con gramáticas y propiedades de cierre (unión, concatenación, clausura, intersección, complemento); minimización e indistinguibilidad; AP (determinismo, modos de aceptación); prefijos viables y tablas LR; atributos sintetizados/heredados.

**Notación de cátedra a respetar:**
- Gramática: `G = <VT, VN, S, P>` (en prácticas y finales; la diapo de U1 usa `<VN, VT, S, P>` y algunos finales `<S, VT, VN, P>`: el orden no importa, sí nombrar los cuatro). Producciones con `::=`.
- AF: `M = <Q, A, δ, q0, F>`; AP: `<AE, AP, z0, Q, q0, F, δ>` con transiciones `entrada, tope / apilar`; MT: `<Q, A, Γ, q0, F, δ>` con movimientos `R, L, H`.
- Atributos: `<<` asigna sintetizado, `>>` pasa heredado, `¡ condición !` verifica.

---

## U1 — Introducción a los lenguajes formales

### [x] 1. Palabras, lenguajes y operaciones

- **Qué hay que saber:** definir alfabeto, palabra, λ, lenguaje universal A*, lenguaje; operar con palabras (concatenación, potencia, trasposición) y con lenguajes (unión, concatenación, potencia, clausuras + y *, trasposición), con sus propiedades; distinguir ∅ de {λ}.
- **Subtemas:**
  - [x] Contexto histórico (Hilbert, Gödel, Turing, Shannon, Chomsky)
  - [x] Alfabeto, palabra, longitud, λ, A*
  - [x] Operaciones con palabras y propiedades
  - [x] Lenguajes: ∅ vs {λ}, operaciones y propiedades, L⁰, L⁺, L*
- **Fuentes de cátedra:** `Generalidades.pdf` pp. 1–5 · `Introd Libro Jurado.pdf` (Jurado §2.1–2.3)
- **Se desarrolla en:** [`U1-introduccion/01-resumen/01-palabras-y-lenguajes.md`](./U1-introduccion/01-resumen/01-palabras-y-lenguajes.md)
- **Ejercicios de la guía:** P1 Ej. 1–6 · *Prerrequisito de:* todo

### [x] 2. Gramáticas formales y jerarquía de Chomsky

- **Qué hay que saber:** definición de gramática y sus 4 componentes, derivación directa y en varios pasos, forma sentencial, L(G), gramáticas equivalentes; clasificar gramáticas y lenguajes en tipos 0–3 con su máquina; árbol de derivación; ambigüedad y lenguaje inherentemente ambiguo.
- **Subtemas:**
  - [x] Gramática G = <VT, VN, S, P>, derivación, forma sentencial, L(G)
  - [x] Gramáticas equivalentes (y por qué no existen "lenguajes equivalentes")
  - [x] Jerarquía de Chomsky: tipos de gramática ↔ lenguajes ↔ máquinas
  - [x] Árboles de derivación
  - [x] Ambigüedad
  - [x] Simplificación de gramáticas (Jurado §2.6)
- **Fuentes de cátedra:** `Generalidades.pdf` pp. 2, 6–7 · `Introd Libro Jurado.pdf` (Jurado §2.4)
- **Se desarrolla en:** [`U1-introduccion/01-resumen/02-gramaticas-y-chomsky.md`](./U1-introduccion/01-resumen/02-gramaticas-y-chomsky.md)
- **Ejercicios de la guía:** P1 Ej. 7–11

---

## U2 — Lenguajes regulares

### [x] 1. Expresiones regulares

- **Qué hay que saber:** definición recursiva, lenguaje que describe cada ER, notación extendida (`+`, `[x]`, potencias), álgebra para simplificar y comprobar equivalencias.
- **Subtemas:** [x] definición y lenguaje asociado · [x] notación extendida · [x] álgebra / simplificación · [x] equivalencia de ER
- **Fuentes de cátedra:** `ER GR.pdf` p. 1
- **Se desarrolla en:** [`U2-regulares/01-resumen/01-expresiones-regulares.md`](./U2-regulares/01-resumen/01-expresiones-regulares.md)
- **Ejercicios de la guía:** P2 Ej. 1–4

### [x] 2. Gramáticas regulares

- **Qué hay que saber:** formas lineal izquierda / derecha, reconocer si un conjunto de producciones es GR, escribir GR para un lenguaje, pasar de izquierda a derecha.
- **Subtemas:** [x] lineales por izquierda y por derecha · [x] qué no es GR (P2/P3 de la diapo) · [x] diseño de GR
- **Fuentes de cátedra:** `ER GR.pdf` p. 2
- **Se desarrolla en:** [`U2-regulares/01-resumen/02-gramaticas-regulares.md`](./U2-regulares/01-resumen/02-gramaticas-regulares.md)
- **Ejercicios de la guía:** P2 Ej. 5–7

### [x] 3. Autómatas finitos deterministas

- **Qué hay que saber:** M = <Q, A, δ, q0, F>, δ*, L(M), AF equivalentes; representación (diagrama, tabla); completamente vs parcialmente especificado, estado sumidero; estados inalcanzables; diseño de AFD para lenguajes con condiciones.
- **Subtemas:** [x] definición y δ* · [x] representación · [x] completamente especificado / sumidero · [x] inalcanzables vs no útiles · [x] diseño de AFD (técnicas: conteo módulo n, subcadena, combinación de condiciones)
- **Fuentes de cátedra:** `Material AF.pdf` p. 1 · `AF Jurado 2.pdf` (Jurado §4.1–4.4)
- **Se desarrolla en:** [`U2-regulares/01-resumen/03-afd.md`](./U2-regulares/01-resumen/03-afd.md)
- **Ejercicios de la guía:** P2 Ej. 8, 11 · Adicional Ej. 1a, 2c

### [x] 4. AFND, AFND-λ y determinización

- **Qué hay que saber:** definiciones, lenguaje aceptado, clausura-λ, construcción por subconjuntos AFND → AFD y AFND-λ → AFD.
- **Subtemas:** [x] AFND · [x] AFND-λ y clausura · [x] AFND → AFD · [x] AFND-λ → AFD
- **Fuentes de cátedra:** `Material AF.pdf` pp. 1–2 · `AF Jurado 2.pdf` (Jurado §4.6–4.9)
- **Se desarrolla en:** [`U2-regulares/01-resumen/04-afnd-y-determinizacion.md`](./U2-regulares/01-resumen/04-afnd-y-determinizacion.md)
- **Ejercicios de la guía:** P2 Ej. 13–16

### [x] 5. Minimización de AFD

- **Qué hay que saber:** estados indistinguibles (definición exacta), relaciones ≡k, algoritmo de particiones, autómata cociente, unicidad del mínimo, eliminar inalcanzables antes.
- **Subtemas:** [x] indistinguibilidad · [x] algoritmo de particiones · [x] autómata cociente · [x] equivalencia de AF vía mínimo
- **Fuentes de cátedra:** `Material AF.pdf` pp. 2–3 · `Minimización AFD.PDF` · `AF Jurado 2.pdf` (Jurado §4.5)
- **Se desarrolla en:** [`U2-regulares/01-resumen/05-minimizacion.md`](./U2-regulares/01-resumen/05-minimizacion.md)
- **Ejercicios de la guía:** P2 Ej. 13, 14, 17 · Adicional Ej. 1b

### [x] 6. Equivalencia ER ⇄ AF ⇄ GR

- **Qué hay que saber:** ER → AF por construcción de autómatas; AF → GR (sin transiciones λ) y GR → AF; GR → ER por sistema de ecuaciones/sustitución; AF → ER.
- **Subtemas:** [x] ER → AF · [x] AF ⇄ GR · [x] GR → ER (sustitución, regla de Arden) · [x] AF → ER
- **Fuentes de cátedra:** `LR.pdf` p. 1 · `Varios LR Jurado.pdf` (Jurado §4.10)
- **Se desarrolla en:** [`U2-regulares/01-resumen/06-equivalencias-er-af-gr.md`](./U2-regulares/01-resumen/06-equivalencias-er-af-gr.md)
- **Ejercicios de la guía:** P2 Ej. 9, 10, 12, 18 · Adicional Ej. 1c, 2, 3

### [x] 7. Propiedades de los lenguajes regulares

- **Qué hay que saber:** cierre bajo unión, concatenación, clausura, complemento (AFD completo), intersección (De Morgan / producto), diferencia, inverso; todo lenguaje finito es regular; no todo subconjunto de un LR es regular; lema del bombeo para probar no regularidad; propiedades de decisión.
- **Subtemas:** [x] propiedades de cierre con construcción · [x] complemento e intersección (autómata producto) · [x] lenguajes finitos · [x] lema del bombeo · [x] propiedades de decisión
- **Fuentes de cátedra:** `LR.pdf` pp. 1–2 · `Propiedades_LR.pdf` · `Varios LR Jurado.pdf` (Jurado §4.11)
- **Se desarrolla en:** [`U2-regulares/01-resumen/07-propiedades-lr.md`](./U2-regulares/01-resumen/07-propiedades-lr.md)
- **Ejercicios de la guía:** P2 Ej. 19 · Adicional Ej. 3, 6

---

## U3 — Lenguajes independientes del contexto

### [x] 1. Gramáticas independientes del contexto

- **Qué hay que saber:** forma de las producciones, diseño de CFG para lenguajes con conteo (aⁿbⁿ, aⁿbᵐcⁿ⁺ᵐ, uniones), derivación más a la izquierda / derecha, árbol, ambigüedad; **construir gramáticas para L1 ∪ L2, L1·L2, L1*** a partir de G1, G2 (con VN disjuntos).
- **Subtemas:** [x] definición · [x] diseño de CFG · [x] derivaciones lm / rm · [x] árboles y ambigüedad · [x] operaciones con gramáticas (∪, ·, *)
- **Fuentes de cátedra:** `Material CFL.pdf` p. 1 · `CF Jurado.pdf` (Jurado §5.1, 5.3)
- **Se desarrolla en:** [`U3-libres-de-contexto/01-resumen/01-gramaticas-cf.md`](./U3-libres-de-contexto/01-resumen/01-gramaticas-cf.md)
- **Ejercicios de la guía:** P3 Ej. 1, 6

### [x] 2. Autómatas de pila

- **Qué hay que saber:** definición, descripción instantánea, movimiento, aceptación por estado final (modo T) y por pila vacía (modo N); AP determinista vs no determinista; diseño de AP; construcción CFG → AP de la cátedra; AP que reconoce un lenguaje tipo 3.
- **Subtemas:** [x] definición · [x] DI y movimientos · [x] modos de aceptación · [x] determinismo · [x] diseño de AP · [x] CFG → AP · [x] AP para lenguajes regulares
- **Fuentes de cátedra:** `Material CFL.pdf` pp. 1–2 · `CF Jurado.pdf` (Jurado §5.2)
- **Se desarrolla en:** [`U3-libres-de-contexto/01-resumen/02-automatas-de-pila.md`](./U3-libres-de-contexto/01-resumen/02-automatas-de-pila.md)
- **Ejercicios de la guía:** P3 Ej. 2–5

### [x] 3. Propiedades de los CFL

- **Qué hay que saber:** cierre bajo unión, concatenación, clausura; **no** cierre bajo intersección ni complemento (contraejemplo aⁿbⁿcᵐ ∩ aᵐbⁿcⁿ); intersección CFL ∩ LR es CFL; lema del bombeo para CFL; ubicar un lenguaje en la jerarquía.
- **Subtemas:** [x] cierre · [x] no cierre con contraejemplo · [x] bombeo para CFL · [x] clasificar lenguajes
- **Fuentes de cátedra:** `Material CFL.pdf` p. 2 · Jurado §5.6
- **Se desarrolla en:** [`U3-libres-de-contexto/01-resumen/03-propiedades-cfl.md`](./U3-libres-de-contexto/01-resumen/03-propiedades-cfl.md)
- **Ejercicios de la guía:** Práctica Adicional Ej. 5

---

## U4 — Análisis sintáctico

### [x] 1. Compilador y análisis ascendente shift-reduce

- **Qué hay que saber:** etapas de un compilador (léxico, sintáctico, semántico; síntesis), tabla de símbolos, manejo de errores, pasadas; reducción, forma sentencial derecha, **pivote**, shift-reduce con pila, **prefijo viable**, item válido, conflictos S/R y R/R.
- **Subtemas:** [x] etapas del compilador · [x] reducciones y pivote · [x] algoritmo shift-reduce · [x] prefijos viables · [x] conflictos · [x] traza con tabla dada
- **Fuentes de cátedra:** `AS parte1.pdf` · `PV.pdf`
- **Se desarrolla en:** [`U4-analisis-sintactico/01-resumen/01-shift-reduce.md`](./U4-analisis-sintactico/01-resumen/01-shift-reduce.md)
- **Ejercicios de la guía:** P4 Ej. 1–3

### [x] 2. LR(0): items, AFD canónico y tabla

- **Qué hay que saber:** item LR(0), gramática aumentada, CLAUSURA, Ir_A, AFD reconocedor de prefijos viables, armado de la tabla ACCIÓN / Ir_A, algoritmo y traza, cuándo una gramática es LR(0).
- **Subtemas:** [x] items · [x] clausura e Ir_A · [x] AFD canónico · [x] tabla LR(0) · [x] traza · [x] conflictos LR(0)
- **Fuentes de cátedra:** `AS parte 2.pdf` · Jurado §5.5
- **Se desarrolla en:** [`U4-analisis-sintactico/01-resumen/02-lr0.md`](./U4-analisis-sintactico/01-resumen/02-lr0.md)
- **Ejercicios de la guía:** P4 Ej. 4–6

### [x] 3. SLR y LR(1)

- **Qué hay que saber:** PRIMERO y SIGUIENTE, tabla SLR (reducir solo en SIGUIENTE), gramática no SLR, items LR(1) con símbolo de anticipación, comparación LR(0) ⊂ SLR ⊂ LALR ⊂ LR(1); reescribir una gramática para eliminar conflictos.
- **Subtemas:** [x] PRIMERO · [x] SIGUIENTE · [x] tabla SLR · [x] gramática no SLR · [x] LR(1) · [x] comparación de métodos
- **Fuentes de cátedra:** `AS parte 2.pdf` · `Plan de Trabajo` (LR(1)) · Jurado §5.5.1
- **Se desarrolla en:** [`U4-analisis-sintactico/01-resumen/03-slr-y-lr1.md`](./U4-analisis-sintactico/01-resumen/03-slr-y-lr1.md)
- **Ejercicios de la guía:** P4 Ej. 7–9

---

## U5 — Análisis semántico

### [x] 1. Gramáticas de atributos

- **Qué hay que saber:** atributo, fijación y tiempo de fijación (estático/dinámico), reglas semánticas, sintetizados vs heredados (terminales solo sintetizados, heredado no en la raíz), notación `<<` / `>>` / `¡ !`, árbol decorado; resolver el mismo problema con distinto tipo de atributos; S-atribuidas y L-atribuidas.
- **Subtemas:** [x] atributos y fijación · [x] sintetizados · [x] heredados · [x] notación de cátedra y árbol decorado · [x] aⁿbⁿcⁿ con atributos (ejemplos 3 y 4) · [x] S- y L-atribuidas
- **Fuentes de cátedra:** `Analisis Semantico.pdf` pp. 1–9 · Jurado §6
- **Se desarrolla en:** [`U5-analisis-semantico/01-resumen/01-gramaticas-de-atributos.md`](./U5-analisis-semantico/01-resumen/01-gramaticas-de-atributos.md)
- **Ejercicios de la guía:** P5 Ej. 1–6

### [x] 2. Comprobación y sistemas de tipos

- **Qué hay que saber:** sistema de tipos, inferencia vs verificación, fuertemente tipado, tipos simples y estructurados, constructores, **equivalencia estructural vs por nombre**, sobrecarga, coerción vs conversión explícita; usar la gramática de cátedra (ambientes `ext` / `bus`, modos V/K, orden B, Z ≤ R) para verificar programas.
- **Subtemas:** [x] tipos y comprobación · [x] equivalencia de tipos · [x] sobrecarga y coerción · [x] gramática de cátedra para verificación estática
- **Fuentes de cátedra:** `Analisis Semantico.pdf` pp. 10–18 · `Lenguaje con Atributos.pdf`
- **Se desarrolla en:** [`U5-analisis-semantico/01-resumen/02-sistemas-de-tipos.md`](./U5-analisis-semantico/01-resumen/02-sistemas-de-tipos.md)
- **Ejercicios de la guía:** P5 Ej. 7–8

---

## U6 — Lenguajes sin restricciones y Máquina de Turing

### [x] 1. Máquinas de Turing

- **Qué hay que saber:** funcionamiento, definición, DI y movimientos L/R/H, lenguaje aceptado; MT reconocedora y MT calculadora; técnicas de construcción (marcar símbolos, ir y volver, contar en unario, copiar); variantes (Jurado §7.3–7.4); tesis de Church-Turing.
- **Subtemas:** [x] definición y funcionamiento · [x] DI y movimientos · [x] MT reconocedoras · [x] MT calculadoras · [x] técnicas de construcción · [x] variantes y Church-Turing
- **Fuentes de cátedra:** `Material MT.pdf` · Jurado §7
- **Se desarrolla en:** [`U6-maquina-de-turing/01-resumen/01-maquinas-de-turing.md`](./U6-maquina-de-turing/01-resumen/01-maquinas-de-turing.md)
- **Ejercicios de la guía:** P6 Ej. 1–7

### [x] 2. Lenguajes tipo 1 y tipo 0

- **Qué hay que saber:** gramáticas sin restricciones y sensibles al contexto, autómata linealmente acotado, lenguajes recursivamente enumerables, problema de la parada; cerrar la jerarquía completa.
- **Subtemas:** [x] gramáticas tipo 0 · [x] gramáticas tipo 1 y ALA · [x] problema de la parada · [x] jerarquía completa
- **Fuentes de cátedra:** `Material MT.pdf` · `Generalidades.pdf` p. 2 · Jurado §8
- **Se desarrolla en:** [`U6-maquina-de-turing/01-resumen/02-lenguajes-tipo-0-y-1.md`](./U6-maquina-de-turing/01-resumen/02-lenguajes-tipo-0-y-1.md)

---

## Temas que aparecen solo de pasada

- Myhill-Nerode (Jurado §4.11.2) — se menciona dentro de U2.5 / U2.7.
- Reconocimiento descendente / LL(1) (Jurado §5.4) — fuera del plan; nota breve en U4.3.
- LALR — solo se compara en U4.3.
- Computabilidad y complejidad (Jurado §9–10) — fuera de temario.

## Verificación final

| Tema | Resumen | Subtemas cubiertos | Observaciones |
|---|---|---|---|
| U1.1 Palabras y lenguajes | `U1/01-resumen/01` | 4/4 | Contexto histórico + operaciones con ejemplos; L = L² = L³ (Final 14/7/25) |
| U1.2 Gramáticas y Chomsky | `U1/01-resumen/02` | 6/6 | Gramática vs lenguaje; simplificación (📘 §2.6) |
| U2.1 Expresiones regulares | `U2/01-resumen/01` | 4/4 | |
| U2.2 Gramáticas regulares | `U2/01-resumen/02` | 3/3 | Diferencia cátedra/Jurado sobre λ |
| U2.3 AFD | `U2/01-resumen/03` | 5/5 | Inalcanzable vs muerto (Final 4/8/25) |
| U2.4 AFND y determinización | `U2/01-resumen/04` | 4/4 | |
| U2.5 Minimización | `U2/01-resumen/05` | 4/4 | Definición de indistinguibles (Final 4/8/25) |
| U2.6 ER ⇄ AF ⇄ GR | `U2/01-resumen/06` | 4/4 | Arden |
| U2.7 Propiedades LR | `U2/01-resumen/07` | 5/5 | Bombeo, cierre, decisión |
| U3.1 CFG | `U3/01-resumen/01` | 5/5 | (L1 ∪ L2)\*, L1·L2·L3 |
| U3.2 AP | `U3/01-resumen/02` | 7/7 | Modo N cátedra vs Jurado |
| U3.3 Propiedades CFL | `U3/01-resumen/03` | 4/4 | |
| U4.1 Shift-reduce | `U4/01-resumen/01` | 6/6 | |
| U4.2 LR(0) | `U4/01-resumen/02` | 6/6 | Numeración de estados como la cátedra |
| U4.3 SLR y LR(1) | `U4/01-resumen/03` | 6/6 | LALR solo comparativo |
| U5.1 Gramáticas de atributos | `U5/01-resumen/01` | 6/6 | S/L-atribuidas de 📘 |
| U5.2 Tipos | `U5/01-resumen/02` | 4/4 | Gramática de tipos de la cátedra completa |
| U6.1 Máquinas de Turing | `U6/01-resumen/01` | 6/6 | MT verificadas por simulación |
| U6.2 Tipo 0 y 1 | `U6/01-resumen/02` | 4/4 | 📘 Teorema 8.1 y problema de la parada |

- **Guías de TP resueltas:** P1–P6 (todas las consignas; P6 Ej. 1c–f con la regla general AFD → MT sobre los AFD ya resueltos en P2).
- **Exámenes reales resueltos:** Final 4/8/25, Final 14/7/25, Coloquio 2025, 1.º parciales, 2.º parciales 2022 y 2023 (el 2026 solo tiene fotos de una resolución, sin la consigna).
- **Faltantes:** —
- **Desarrollado fuera de temario:** variantes de la MT, MT universal y Church-Turing (📘 §7.3–7.8), funciones calculables (📘 §9.1, solo como contexto de RE/recursivo).

# Lenguajes Formales — Preparación del final (17/12/2026)

> Material generado a partir de `docs/` (teoría de la cátedra, prácticas, exámenes) + 📘 Jurado, *Teoría de autómatas y lenguajes formales* (libro de la cátedra). El libro de Alfonseca et al. (*Compiladores e intérpretes*) aparece solo como material adicional.

## Cómo está organizado

```
final/
├── 00-README.md          ← este archivo
├── 00-TEMARIO.md         ← temario completo + análisis de lo que toma el final
├── machete.md            ← última lectura antes del examen
├── metalenguaje-y-formalismos.md  ← cómo escribir cada respuesta (notación, definiciones formales, plantillas)
├── U1-introduccion/  …  U6-maquina-de-turing/
│   ├── 01-resumen/       teoría con ejemplos y ✏️ "Probalo" (respuesta oculta)
│   ├── 02-fichas/        preguntas de memoria con respuesta oculta
│   └── 03-ejercicios/
│       ├── 01-basicos · 02-intermedios · 03-avanzados
│       ├── 04-tipo-examen   ← consignas REALES de finales y parciales
│       ├── 05-guia-tp       ← práctica de la cátedra resuelta
│       └── 00-soluciones    ← todas las soluciones juntas
├── finales/             8 finales reales resueltos (2013 → 2025) para comparar respuestas
└── simulacros/           3 finales completos en el formato del 4/8/25
```

**Convenciones:** 📘 = contenido específico de Jurado (la cátedra a veces lo pregunta) · ⚠️ = trampa / diferencia de notación · ✅ = construcción verificada por computadora (fuerza bruta sobre todas las cadenas cortas). Todos los AF, AP, gramáticas, tablas LR y MT de los ejercicios se verificaron así.

**Typora:** las respuestas están en bloques plegables `<details>`: hacé clic en "Respuesta"/"Solución" para abrirlas.

## Fuentes

| Unidad | Cátedra (`docs/`) | 📘 Jurado | Práctica |
|---|---|---|---|
| U1 Introducción | Unidad 1 | Temas 1–2 | P1 |
| U2 Regulares | Unidad 2 (ER, GR, AF, minimización, LR) | Temas 3–4 | P2 |
| U3 Libres de contexto | Unidad 3 (CFG, AP) | Temas 2.6, 5 | P3 |
| U4 Análisis sintáctico | Unidad 4 (shift-reduce, LR(0), SLR, LR(1)) | Tema 5.5–5.6 | P4 |
| U5 Análisis semántico | `Analisis Semantico.pdf`, `Lenguaje con Atributos.pdf` | Tema 6 | P5 |
| U6 Máquina de Turing | `Material MT.pdf` | Temas 7–8 | P6 |

## Orden de estudio por unidad

temario → resumen (hacé los ✏️ Probalo **sin mirar**) → fichas → básicos → guía de TP → intermedios → **tipo examen** → avanzados (si sobra tiempo) → machete.

## Qué pesa en el final

> **Se valora el metalenguaje.** Los finales 2023–2024 lo dicen en el encabezado, y la nota es el puntaje menos 2. Antes de los simulacros leé [metalenguaje-y-formalismos.md](metalenguaje-y-formalismos.md) y resolvé los [finales reales](finales/README.md).

El modelo es el **Final 4/8/25**: 3–5 consignas que mezclan **teoría** (V/F justificado, "¿qué característica tiene…?"), **autómata** y **gramática** para un lenguaje con conteo (con "ó"), y una **operación con gramáticas**. El grueso es **U1–U3**. U4–U5 aparecen como V/F (Final 14/7/25, Coloquio). Detalle en [00-TEMARIO.md → Qué toma el final](00-TEMARIO.md#qué-toma-el-final).

## Plan de estudio (jue 10/12 → jue 17/12)

| Día | Foco | Material | Meta del día |
|---|---|---|---|
| **Jue 10/12** | U1 + U2 (ER, GR, AFD) | U1 completo · U2 resúmenes 01–03 · fichas U1 | Definiciones exactas, gramática vs lenguaje, diseñar AFD con conteo |
| **Vie 11/12** | U2 (AFND, minimización, equivalencias, propiedades) | U2 resúmenes 04–07 · guía P2 · **tipo examen U2** | Minimizar sin dudar; cierre de regulares; bombeo |
| **Sáb 12/12** | U3 (CFG, AP, propiedades CFL) | U3 resúmenes · guía P3 · fichas U2 | AP para conteos y "ó"; operaciones con CFG |
| **Dom 13/12** | U3 tipo examen + **Simulacro 1** | U3 04-tipo-examen + 06 · simulacro 1 cronometrado (120 min) | Corregir con la autoevaluación y anotar los temas flojos |
| **Lun 14/12** | U4 (LR) | U4 resúmenes · guía P4 (Ej. 1, 3, 6) · tipo examen U4 · fichas U3 | Armar el AFD canónico + la tabla SLR + la traza |
| **Mar 15/12** | U5 + U6 + **Simulacro 2** | U5 y U6 resúmenes + tipo examen · fichas U4–U6 · simulacro 2 | V/F de atributos y tipos; MT básicas; jerarquía completa |
| **Mié 16/12** | Repaso + **Simulacro 3** | simulacro 3 · todas las fichas que marcaste como falladas · machete | Llegar sin dudas en los V/F trampa |
| **Jue 17/12** | Examen | **machete.md** (solo eso) | — |

**Si te atrasás:** recortá U4–U6 a resúmenes + fichas + V/F de los tipo examen. **No** recortes U2–U3 ni los simulacros.

## Índice rápido

- [Temario](00-TEMARIO.md) · [Machete](machete.md)
- Simulacros: [1](simulacros/simulacro-1.md) · [2](simulacros/simulacro-2.md) · [3](simulacros/simulacro-3.md)
- U1: [resumen 1](U1-introduccion/01-resumen/01-palabras-y-lenguajes.md) · [resumen 2](U1-introduccion/01-resumen/02-gramaticas-y-chomsky.md) · [fichas](U1-introduccion/02-fichas/fichas.md) · [tipo examen](U1-introduccion/03-ejercicios/04-tipo-examen.md) · [P1](U1-introduccion/03-ejercicios/05-guia-tp.md)
- U2: [ER](U2-regulares/01-resumen/01-expresiones-regulares.md) · [GR](U2-regulares/01-resumen/02-gramaticas-regulares.md) · [AFD](U2-regulares/01-resumen/03-afd.md) · [AFND](U2-regulares/01-resumen/04-afnd-y-determinizacion.md) · [minimización](U2-regulares/01-resumen/05-minimizacion.md) · [equivalencias](U2-regulares/01-resumen/06-equivalencias-er-af-gr.md) · [propiedades](U2-regulares/01-resumen/07-propiedades-lr.md) · [fichas](U2-regulares/02-fichas/fichas.md) · [tipo examen](U2-regulares/03-ejercicios/04-tipo-examen.md) · [P2](U2-regulares/03-ejercicios/05-guia-tp.md)
- U3: [CFG](U3-libres-de-contexto/01-resumen/01-gramaticas-cf.md) · [AP](U3-libres-de-contexto/01-resumen/02-automatas-de-pila.md) · [propiedades](U3-libres-de-contexto/01-resumen/03-propiedades-cfl.md) · [fichas](U3-libres-de-contexto/02-fichas/fichas.md) · [tipo examen](U3-libres-de-contexto/03-ejercicios/04-tipo-examen.md) · [P3](U3-libres-de-contexto/03-ejercicios/05-guia-tp.md)
- U4: [shift-reduce](U4-analisis-sintactico/01-resumen/01-shift-reduce.md) · [LR(0)](U4-analisis-sintactico/01-resumen/02-lr0.md) · [SLR/LR(1)](U4-analisis-sintactico/01-resumen/03-slr-y-lr1.md) · [fichas](U4-analisis-sintactico/02-fichas/fichas.md) · [tipo examen](U4-analisis-sintactico/03-ejercicios/04-tipo-examen.md) · [P4](U4-analisis-sintactico/03-ejercicios/05-guia-tp.md)
- U5: [atributos](U5-analisis-semantico/01-resumen/01-gramaticas-de-atributos.md) · [tipos](U5-analisis-semantico/01-resumen/02-sistemas-de-tipos.md) · [fichas](U5-analisis-semantico/02-fichas/fichas.md) · [tipo examen](U5-analisis-semantico/03-ejercicios/04-tipo-examen.md) · [P5](U5-analisis-semantico/03-ejercicios/05-guia-tp.md)
- U6: [MT](U6-maquina-de-turing/01-resumen/01-maquinas-de-turing.md) · [tipo 0/1](U6-maquina-de-turing/01-resumen/02-lenguajes-tipo-0-y-1.md) · [fichas](U6-maquina-de-turing/02-fichas/fichas.md) · [tipo examen](U6-maquina-de-turing/03-ejercicios/04-tipo-examen.md) · [P6](U6-maquina-de-turing/03-ejercicios/05-guia-tp.md)

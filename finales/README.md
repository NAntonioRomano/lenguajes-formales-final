# Finales resueltos

> Todos los finales disponibles, resueltos con el nivel de formalismo que pide la cátedra (*"se valorará el correcto uso del metalenguaje y los formalismos"*). Antes de leerlos: [metalenguaje-y-formalismos.md](../metalenguaje-y-formalismos.md).
> Cómo usarlos: resolvé el examen en papel con tiempo (≈ 120 min), después abrí cada `<details>` y compará. Todas las construcciones (AP, gramáticas, AFD, atributos) están ✅ verificadas por computadora.

## Exámenes

| Examen | Fuente | Consignas | Unidades |
|---|---|---|---|
| [29/07/2013](2013-07-29.md) | `Downloads` (.docx + .txt) | ¿CFG puede generar un regular? · gramática de L⁺ · CFG → AP · complemento mínimo · lexicográficas · modo T → N · GR de a\*b\*c⁺ + atributos para aⁿbᵐcⁿ | U1, U2, U3, U5 |
| [12/2015](2015-12.md) | `Downloads` (.doc) | Cierre por ∩ según tipo · (L1·L2) ∩ L1 · ambigüedad y semántica · complemento mínimo · lexicográficas · modo T → N · decidir λ ∈ L, CFL, L = ∅ · movimientos de la MT | U1, U2, U3, U5, U6 |
| [21/12/2023](2023-12-21.md) | Foto del examen | V/F: finito ∩ ⇒ regular, ER e infinitos, heredado en la raíz · L(G) formal · AF: trampa e inaccesible · (L1 ∪ L2)\* | U1, U2, U3, U5 |
| [20/02/2024](2024-02-20.md) | Foto del examen | V/F: CFG/GR y regulares, AF sin bucles, álgebra de ER, complemento mínimo · GR de a\*b\*c\* + atributos para aⁿbᵐcⁿ | U1, U2, U5 |
| [Sin fecha (manuscrito)](sin-fecha-manuscrito.md) | Foto de las consignas | L(G) y forma de producciones tipo 3/2/1 · análisis semántico vs CFG · sin inaccesibles ≠ mínimo · AFD vs AFND · AP + CFG para aⁿbᵖaᵖbᵏ con "ó" · atributos para p mod 3 | U1, U2, U3, U5 |
| [14/07/2025](2025-07-14.md) | `docs/` (con resolución) | V/F: AFD canónico y ER, equivalencia estructural, sintetizados vs heredados · L = L² = L³ · L1·L2·L3 · complemento de un CFL | U1, U3, U4, U5 |
| [04/08/2025](2025-08-04.md) | `docs/` | (L1 ∪ L2)\* · AP para tipo 3 · no útil vs inalcanzable · definición de indistinguibles · AP + CFG para aʳbᑫcᶻdʰ con "ó" | U2, U3 |
| [Coloquio 2025](coloquio-2025.md) | `docs/` (con respuestas esperadas) | V/F: AF sin bucles, CFG y CFL, heredado en cualquier nodo · "lenguajes equivalentes" · SLR ⇒ LR(1), prefijos viables | U1, U2, U4, U5 |

Los [simulacros](../simulacros/) siguen el formato del 04/08/2025 y también están resueltos.

## Consignas que se repiten

La cátedra recicla preguntas casi textuales. Si sabés estas, tenés buena parte del examen:

| Consigna | Aparece en |
|---|---|
| Dado un AFD que reconoce L, ¿siempre se puede construir el AFD mínimo del complemento? | 2013 (2.a), 2015 (3.a), 2024 (1.e) |
| Producciones / reglas lexicográficas: cómo se eliminan y para qué | 2013 (2.b), 2015 (3.b) |
| ¿AP en modo T → modo N siempre? | 2013 (2.c), 2015 (3.c) |
| GR de a\*b\*c⁺ / a\*b\*c\* + atributos para aⁿbᵐcⁿ | 2013 (3), 2024 (2) |
| Gramática para (L1 ∪ L2)\* | 2023 (4), 04/08/2025 (1) |
| Definir formalmente L(G) | 2023 (2), manuscrito (1.i) |
| Una CFG puede generar un lenguaje regular | 2013 (1.a), 2024 (1.a), Coloquio (1.b) |
| Heredados y la raíz del árbol | 2023 (1.c), Coloquio (1.c) |
| AF sin bucles ⇒ ¿finito? | 2024 (1.c), Coloquio (1.a) |
| Estados inaccesibles / trampa / no útiles / mínimo | 2023 (3), manuscrito (2.b), 04/08/2025 (3, 4) |
| Autómata + gramática para un lenguaje con conteo y "ó" | manuscrito (4), 04/08/2025 (5) |
| Operaciones de cierre (∩, complemento, concatenación) en CFL | 2015 (1), 14/07/2025 (2.b) |

## Qué cambia entre épocas

- **2013–2015:** más preguntas de **desarrollo** ("¿cómo se eliminan…?", "explicar formalmente…", "dar las condiciones conceptuales…"). Aparece la MT.
- **2023–2024:** formato V/F con *"de no hacerlo el puntaje será 0"* y el aviso explícito sobre **metalenguaje y formalismos**. La nota es el puntaje menos 2.
- **2025:** mezcla de V/F de U4–U5 con construcción de AP + CFG. Es el formato de los simulacros.

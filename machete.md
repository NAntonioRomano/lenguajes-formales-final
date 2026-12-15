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

## Procedimientos

### Lenguaje → autómata + gramática "acordes"
1. **Clasificar:** ¿alcanza memoria finita? → regular (AFD + GR). ¿Un contador o pila que se compara una vez (aⁿbⁿ, anidado)? → CF (AP + CFG). ¿Dos comparaciones cruzadas (aⁿbⁿcⁿ)? → no CF.
2. **"ó"** entre condiciones → unión: S ::= S1 | S2, y en el AP una λ al inicio que elige la rama (no determinista).
3. **Bloques** aᵖbᑫcʳ con q = p + r: anidar (a(…)c) o concatenar ((aᵖbᵖ)(bʳcʳ)), según el orden.
4. **Verificar** con 2 cadenas que entran y 2 que no.

### AF
- **AFND(-λ) → AFD:** subconjuntos con λ-clausura; final si contiene un final.
- **Minimizar:** sacar inalcanzables, completar con sumidero, partición {F, Q − F}, refinar hasta que no cambie. Estados indistinguibles: ∀x, δ\*(p, x) ∈ F ⟺ δ\*(q, x) ∈ F (**con cadenas x**, no con símbolos).
- **Complemento:** AFD **completo**, intercambiar F por Q − F.
- **∩, −:** producto de AFD (pares de estados).
- **AF → GR:** p –a→ q da p ::= aq; si q ∈ F, p ::= a (o q ::= λ en la cátedra).
- **Estado que no participa** = inalcanzable **o** muerto.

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

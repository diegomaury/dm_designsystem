# Registro de decisiones extraído — antes de la limpieza
**Fecha de extracción:** 2026-09-10 · **Origen:** `ui_kits/version2/index.html` y `uploads/index.html` del proyecto de assets (`019dd0ff…`)
**Por qué existe este archivo:** esos dos archivos son el único registro de dos cosas que el sistema no documenta en ningún otro lado. Se archivan (no se borran), pero su contenido decisional se extrae aquí para que no dependa de que alguien abra 2,535 líneas de HTML muerto.

---

## D-V1 · Retiro de la excepción del Azul Medianoche (review 2026-07-09)

**Evidencia literal** — `ui_kits/version2/index.html:63-67`:

```css
--ember:  #FF5C39;
--ember-cta: #BF452B; /* ember oscurecido: cumple AA 4.5:1 con texto blanco en botones */
/* Re-alias a ember (review 2026-07-09) — la excepción azul del 2026-07-02 queda retirada */
--accent-secondary:      var(--ember);
--accent-secondary-text: var(--ember);
```

Qué dice la decisión:

1. La excepción del 2026-07-02 que introdujo el Azul Medianoche (`#2F6FE0` / `#457FE3`) **se retiró el 2026-07-09**. `--accent-secondary` y `--accent-secondary-text` quedaron re-aliasados a `var(--ember)`: un solo acento.
2. Para resolver el contraste del texto sobre el acento se introdujo un **segundo naranja** `--ember-cta: #BF452B`, justificado como "ember oscurecido: cumple AA 4.5:1 con texto blanco en botones".

**Estado actual del contrato (contradicción abierta, H1 de la auditoría):** el README v2.3 (2026-09-10) declara el Azul Medianoche **vigente** en su tabla de excepciones (scope `index.html` + S2–S7) y declara que **no existe un segundo naranja** — la regla D-P3 resuelve el contraste con tinta `#0A0612` sobre Ember (12.2:1; cifra correcta 6.53:1, corregido 2026-11-28), no con un ember oscurecido. Las dos decisiones están fechadas y firmadas y ninguna cita a la otra.

### Resolución — D-V1 cerrada (Diego · 2026-09-10)

**El Azul Medianoche se elimina del sistema.** Razón dada: nunca se usó y nunca fue importante. No es una excepción a revisar en v3.0 ni un scope a acotar — sale del contrato.

Qué implica, concretamente:

1. `--accent-secondary` (`#2F6FE0`) y `--accent-secondary-text` (`#457FE3`) se borran de `v2-tokens.css:18-27`, junto con su bloque de comentario de scope.
2. La fila del Azul Medianoche sale de la tabla de excepciones del README y pasa al changelog v2.4 como token retirado.
3. Las dos entradas salen de la lista de tokens públicos de `_adherence.oxlintrc.json` (`:59-60` y `:93-94`), lo que además cierra el hallazgo del metadato mal clasificado (`--accent-secondary-text` estaba como `font` siendo un color).
4. `design_handoff_azul_medianoche/` se archiva como registro del handoff que sí se hizo.
5. `--ember-cta: #BF452B` se retira igual: D-P3 resuelve el contraste con tinta `#0A0612` sobre Ember (6.53:1; corregido 2026-11-28, antes decía 12.2:1), sin añadir color.

**El sistema queda con un solo acento.** Donde el sitio usaba azul para diferenciar las secciones de método, la separación la hacen los neutros que ya existen (`--border`, `--t3`, `--t1`) más la regla D-A, que saca Ember de esas secciones y lo reserva al eyebrow y al CTA. No entra ningún color nuevo en su lugar.

**Por qué seguía siendo un problema aunque no lo usaras:** el contrato lo declaraba vigente en tres lugares (README, `v2-tokens.css`, linter) y un paquete de handoff congelaba una copia. Una auditoría mide lo que el contrato dice, no lo que se usa — y el linter marcaba como válido un token que nadie consumía. Al borrarlo de esos cuatro lugares deja de existir el problema.

---

## D-V2 · Arquitectura de secciones S1–S9 del sitio

Extraída de `uploads/index.html` (la copia con `canonical=https://diegomaury.mx/`). Es la estructura narrativa del sitio, independiente de qué build lo sirva hoy.

| # | `id` | Label de sección | Función narrativa | Contenido estructural |
|---|---|---|---|---|
| **S1** | `hero` | *(eyebrow: Strategic Program Director)* | Posicionamiento | H1 + subtítulo + 2 CTA (Calendly, CV) + 4 métricas (9,905 · 3,231 · +600% · 10+) + cinturón de respaldo institucional (7 logos) |
| **S2** | `tesis` | Propuesta de valor | El traductor entre dos idiomas | Dos columnas contrapuestas (Idioma C-level ⇄ Idioma trinchera) con puente central |
| **S3** | `patron` | El patrón | El método es repetible | Espina de 5 pasos: Caos → Diagnóstico → Diseño de sistema → Implementación → Escala |
| **S4** | `trabajo` | Selected work | Prueba, balanceada por horizonte | 3 casos (FlipHouse H1 · HEINEKEN Green Challenge H2 · HackSureste+REDUX H3), cada uno con Situación / Acción / Resultado / tags |
| **S5** | `ip` | Biblioteca de sistemas / IP propia | Metodología registrada, no consultoría | 2 fichas (REDUX Framework · HackSureste Ops Framework) con badge y 3 cifras cada una |
| **S6** | `forense` | Evidencia forense / Autopsias clínicas | Vulnerabilidad controlada como confianza B2B | 3 autopsias (HEINEKEN · Pandemia 2020 · Filtrado a escala), cada una con hipótesis errónea / diagnóstico real / resultado |
| **S7** | `servicios` | Oferta de liderazgo | Tres formas de trabajar | 3 modelos (Retainer fraccional · Proyecto acotado · Advisory) con lista y plazo |
| **S8** | `ainative` | Operación AI-Native | El sitio como evidencia operativa | Chips de stack (llms.txt · RAG-ready, MCP, …) |
| **S9** | — | CTA final | Cierre | Label centrado + H + 3 pasos del proceso + botones + línea de confianza |

**Nav:** Propuesta (`#tesis`) · Trabajo (`#trabajo`) · Sistemas (`#ip`) · Evidencia (`#forense`) · Servicios (`#servicios`) + CTA "Agendar diagnóstico". El nav no expone S3, S8 ni S9.

**Nota de deriva (no es parte de la decisión, es contexto):** esta copia corre con la paleta pre-v2.2 (`#2A1F3D`, `#9A8CB0`, `#8B7C9E` en `:58-70`), carga el peso 800 (`:54`, prohibido por D-C) y usa Ember en cifras, bullets `→`, tags y puntos de rol — ocho roles que D-A retiró. Si la estructura S1–S9 se reconstruye en el build de Astro, se reconstruye contra el contrato v2.3, no contra este archivo.

---

## D-V3 · Patrón de consumo correcto de tokens (rescatado de `ui_kits/portfolio/`)

El portfolio React se archiva (muerto: lo reemplazó Astro). Era el **único archivo del repo que consumía los tokens con un `@import` real** en vez de copiarlos en un `:root` local, y el único con foco visible. Ese patrón es lo que hay que preservar:

```css
/* ui_kits/portfolio/styles.css:4 — el patrón a conservar */
@import url('../../v2-tokens.css');
```

```css
/* ui_kits/portfolio/styles.css:145-151 — foco visible, 5 selectores */
a:focus-visible,
button:focus-visible,
[tabindex]:focus-visible {
  outline: 2px solid var(--ember);
  outline-offset: 3px;
}
```

Con el portfolio archivado, `v2-tokens.css` se queda con **cero consumidores** y el linter de adherencia sin objetivo. El runbook crea `consumer-example.html` para que el patrón siga vivo y verificable en el repo (Paso 0.6).

---

*Extraído por design-system-auditor · 2026-09-10 · precondición del Paso 0.2 de `cleanup-runbook.md`*


---

## D-H · Fuente de display (Diego · 2026-09-12)

**Decisión: Archivo para titulares.** Plus Jakarta Sans se queda en cuerpo, UI, labels y cifras; DM Mono conserva su rol de eyebrows, fechas y metadata. El sistema pasa de una voz a dos.

**Parámetros aprobados:** Archivo peso 700, `letter-spacing: -0.035em`, `line-height: 1.02` a 38px. El tracking negativo es parte de la decisión, no un ajuste por pieza: sin él, Archivo lee genérica.

### Qué implica

1. **Carga de fuentes:** Archivo entra al `<link>` del contrato con pesos 400 y 700. Plus Jakarta Sans conserva 300/400/500/700.
2. **Regla 10 reescrita.** Los titulares usan Archivo 700 con tracking -0.035em en toda la escala; el peso 300 de Plus Jakarta Sans deja de ser el recurso de display y queda solo para texto grande que no es titular. El 800 sigue sin existir.
3. **README:** la tabla de familias pasa de dos a tres filas, con el rol de cada una explícito.
4. **Escalas del contrato dimensional:** los tamaños no cambian. Cambia qué familia los pinta: `--doc-title`, `--deck-cover`, `--deck-title` y `--soc-quote` pasan a Archivo.
5. **Chequeo:** R15 confirma que un tamaño de titular se pinta con la familia display. Un bloque con `font-variant-numeric: tabular-nums` es una cifra, no un titular, y queda excusado.
6. **Piezas vivas:** Deck, Footer, Quote Cards y poster migradas el 2026-09-12 junto con las medidas.

### Estado de aplicación — 2026-09-12

| Pieza | Superficie | Qué cambió |
| --- | --- | --- |
| `Deck.html` | deck | Escenario de 1280×720 a **1920×1080** (la escala deck está definida para 1920). Tipografía a la lista cerrada 24/34/44/76/104/132; titulares y portada a Archivo; cifras (`m-num`, `phase-num`, precios) a Plus Jakarta 700 tabular — salen de mono; radios a 0; cromo marcado `/* surface: document */`. |
| `Quote Cards.html` | social | Citas a 40/64/88 en Archivo itálica; metadata a 20; atribución a 28; paddings a base 4 ×2; radios a 0; cromo y panel de edición marcados `/* surface: document */`. |
| `poster.html` | social | Titular de 100/140/54 a **64/88/40** — el 140 estaba fuera de la lista cerrada; las dos primeras líneas a Archivo. Labels mono a 20. |
| `Footer.html` | signature | Firma a 11/13/16 y X del isotipo a 32; página de demo marcada `/* surface: document */` con h1 a 38 en Archivo; radios a 0; botones con área táctil de 44px. |

**Nota de criterio (no es parte de D-H, es consecuencia):** el contrato dimensional define la escala deck para 1920×1080 y la social con tope de 88px. El deck vivía a 1280×720 y el poster titulaba a 140px; ambas piezas se movieron al contrato, no al revés. El poster pierde presencia de cartel respecto a la versión anterior — si esa presencia es lo que se quiere, lo que hay que abrir es la escala social, no la excepción de la pieza.

---

## D-B · Borde de control (Diego · 2026-09-15)

**Problema:** `--border` (`#6A291B`) es un filete de separación, no un contorno de control — da 1.86:1 sobre `--bg` y 1.69:1 sobre `--bg-2` (corregido 2026-11-28, antes decía 1.34:1). Un contorno de control interactivo (botón fantasma, chip, toggle, tarjeta con rol de botón) necesita 3:1 en ambos fondos del sistema y `--border` no llega.

**Candidatos evaluados**, contraste contra los dos fondos:

| Candidato | Sobre `--bg` (#0A0612) | Sobre `--bg-2` (#1A1128) | Resultado |
| --- | --- | --- | --- |
| `#8F4A33` | 3.05:1 | 2.77:1 | Falla en `--bg-2` |
| `#A55B40` | 3.98:1 | 3.61:1 | Pasa los dos (corregido 2026-11-28; antes decía 2.92:1 y falla) |
| `#B06A4E` | **4.79:1** | **4.35:1** | **Pasa los dos** |

**Corrección 2026-11-28:** la tabla se recalculó con la fórmula de contraste WCAG 2; los valores anteriores eran 3.12/2.25, 4.05/2.92 y 4.71/3.40. Con los valores corregidos, `#A55B40` también pasa 3:1 en ambos fondos, así que `#B06A4E` deja de ser el único que pasa. La decisión se mantiene.

**Decisión:** `#B06A4E` entra al contrato como `--border-control`, el de mayor contraste de los dos valores que pasan 3:1 en ambos fondos (corregido 2026-11-28, antes decía "único valor que pasa"; ver corrección arriba).

### Qué implica

1. **Token nuevo**, no una redefinición: `--border` se queda como está, para filetes y separadores. `--border-control` es exclusivo de contornos de elementos accionables.
2. **Ningún color nuevo en hover:** `.border-control:hover` reusa `var(--ember)` — el sistema sigue con un solo acento (ver D-V1).
3. **Consumo:** `.border-control { border: 1px solid var(--border-control); }` en `v2-tokens.css`, junto a `.border-default`.
4. **Chequeo de adherencia:** hasta que un consumidor real use el token (sitio o pieza), `.tools/ds-adherence-check.mjs --strict` marca R7 (token sin consumidor) — esperado, no se silencia con una excepción; el hallazgo cierra solo cuando el consumidor existe.

---

## Retiro de Quote Cards.html (Diego · 2026-09-27)

**Decisión:** se elimina `Quote Cards.html` (carousel interactivo 1080×1080, v2.1) del repo canónico, a pedido de Diego. Se retiran sus referencias en `README.md` (tabla "Piezas vivas"), `SKILL.md`, `CLAUDE.md` (lista de piezas de formato fijo con `:root` local), `.tools/ds-dimension-check.mjs` (`SURFACE_MAP`) y `_adherence-exceptions.json` (excepción R1 aprobada 2026-09-16, D-J, sobre los `rgba(42,31,61,.NN)` de `.s-light`). Las menciones históricas de esta pieza en el propio `decisions.md` (D-H, verificación Fase 1, changelog v2.1/v2.4) se conservan sin editar: son registro de lo que pasó, no la lista viva de piezas.

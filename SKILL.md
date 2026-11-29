---
name: diego-maury-design
description: Use this skill to generate well-branded interfaces and assets for Diego Maury (Strategic Program Director personal brand), either for production or throwaway prototypes/mocks/etc. Contains essential design guidelines, colors, type, fonts, assets, and UI kit components for prototyping.
user-invocable: true
---

# Diego Maury — Design Skill (V2.5 · Ember on Ink)

Esta skill es un resumen operativo. **La fuente de verdad es `README.md`** (reglas), `decisions.md` (por qué) y `.tools/ds-adherence-check.mjs` (lo que CI bloquea). Si esta skill contradice al README, gana el README y esta skill se corrige.

Puntos de entrada:

- `README.md` — contexto de marca, paleta, tipografía, reglas no negociables, excepciones.
- `styles.css` — entry point canónico: `@import` de `v2-tokens.css` (color + tipografía) y `v2-dimensions.css` (espaciado, escalas por superficie, radios, área táctil). **Importar este archivo** en piezas nuevas.
- `consumer-example.html` — único ejemplo del patrón de consumo correcto (`@import`, sin `:root` local).
- `assets/` — isotipos, lockups (`assets/logos/`) y pack distribuible (`assets/logo-pack/`).

## Cuando se invoca

Si se crean artefactos visuales (slides, mocks, prototipos, assets de redes), crear HTML estático que importe `styles.css`. Si es código de producción, leer `README.md` completo y aplicar todas sus reglas.

Si se invoca sin instrucciones específicas, preguntar qué se quiere construir, audiencia, superficie y formato.

Antes de entregar cualquier pieza dentro del repo: `node .tools/ds-adherence-check.mjs --strict` en 0 hallazgos.

## Sistema — Ember on Ink

> Dark-first. Acento único. Sin efectos. Todo autocontenido.

### Paleta

| Token | Hex | Nombre | Uso |
|---|---|---|---|
| `--bg` / `--color-bg-primary` | `#0A0612` | Deep Ink | Fondo principal |
| `--bg-2` / `--color-bg-secondary` | `#1A1128` | Surface | Cards, paneles, hover |
| `--bg-stage` | `#06030F` | Deep Ink -2 | Escenario fuera del lienzo (Deck, poster) |
| `--border` / `--color-border` | `#6A291B` | Ember Dark | Filetes y separadores |
| `--border-control` | `#B06A4E` | Ember Dark — control | Contorno de elementos accionables (D-B) |
| `--t1` / `--color-text-primary` | `#FAF8FC` | Off White | Headlines, nombre |
| `--t2` / `--color-text-secondary` | `#DDDBE0` | Near White | Rol, URL, metadata |
| `--t3` / `--color-text-tertiary` | `#A8A6AC` | Neutral Mid | Copy de apoyo |
| `--ember` / `--color-accent` | `#FF5C39` | Electric Ember | **Acento único** |

**Regla crítica (D-A):** Ember es señalización estructural: eyebrow / label de sección y llamada a la acción. Nunca en cifras, bullets, iconos decorativos ni palabras sueltas de un titular. No existe un segundo color vivo.

**Texto sobre Ember (D-P3):** siempre tinta `#0A0612` (6.53:1). Nunca blanco (3.07:1, no pasa AA). No existe un segundo naranja.

**Contorno de control (D-B):** botón fantasma, chip, toggle o tarjeta-botón usan `--border-control` (4.79:1 / 4.35:1), no `--border` (1.86:1 / 1.69:1). El hover reusa `var(--ember)`.

### Tipografía

```html
<!-- Google Fonts — cargar en el <head> -->
<link href="https://fonts.googleapis.com/css2?family=Archivo:wght@400;700&family=Plus+Jakarta+Sans:ital,wght@0,300;0,400;0,500;0,700;1,400;1,700&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
```

| Familia | Rol | Pesos |
|---|---|---|
| **Archivo** | Titulares (toda la escala) | 700 |
| **Plus Jakarta Sans** | Cuerpo · UI · Cifras · Logotipo | 300 · 400 · 500 · 700 · Itálica |
| **DM Mono** | Eyebrows · Fechas · Labels · Metadata · Tagline | 400 · 500 |

- **Archivo (D-H):** peso 700, `letter-spacing: -0.035em`, `line-height: 1.02`. Plus Jakarta Sans ya no hace titulares.
- **Cifras:** Plus Jakarta Sans 700 tabular, a cualquier tamaño. Nunca DM Mono, nunca Ember.
- **DM Mono:** uppercase, letter-spacing 0.06–0.18em. Nunca párrafos ni cifras.
- **Pesos:** solo 300 / 400 / 500 / 700. El 800 no existe.

### Escala por superficie

Cada pieza declara su superficie (`deck`, `social`, `poster`, `signature`, `document`, `docs`) y usa solo los tamaños de esa escala (`v2-dimensions.css`). Espaciado en base 4. Radio cero. `clamp()` solo en piezas web.

### Taglines

- **Invitación:** `"Hagamos que las cosas pasen."` → clase `.tagline-invite` (DM Mono 500, uppercase, +0.18em, Ember). Cuenta como el uso de Ember de esa zona.
- **Primera persona:** `"Hago que las cosas pasen."` → clase `.tagline-first` (DM Mono itálica, `--t2`).

### Logotipo

`DIEGO MAURY` / `DIEGOMAURY.MX` como logotipo o firma: Plus Jakarta Sans 700, uppercase, `letter-spacing: 0.04em`, Off-White `#FAF8FC` sobre fondo oscuro. Nunca Ember, nunca sobre claro. Única excepción: impresión a una tinta sobre papel claro, en tinta `#0A0612`.

### Lockup base

Definición canónica en `v2-tokens.css` (`.lockup`, `.lockup-divider`, `.lockup-name`, `.lockup-role`):

```html
<div class="lockup">
  <img src="assets/isotipo-final-ember.svg" width="32" height="32">
  <div class="lockup-divider"></div>
  <div>
    <div class="lockup-name">Diego Maury</div>
    <div class="lockup-role">Strategic Program Director</div>
  </div>
</div>
```

## Esencia de marca

| Atributo | Valor |
|---|---|
| **Nombre** | Diego Maury |
| **Título** | Strategic Program Director |
| **Tagline** | Hagamos que las cosas pasen. |
| **URL** | diegomaury.mx |
| **Substack** | diegomaury.substack.com · Haz que Pase |
| **Métricas** | 30+ programas · 900+ proyectos · 3,000+ emprendedores |

## Reglas no negociables (resumen; texto completo en README)

1. **Ember = señalización estructural** (D-A): eyebrow/label + CTA. Nada más.
2. **Sin efectos:** prohibidos gradientes, drop shadows, blur, glow.
3. **Dark mode primario:** fondo `#0A0612` por defecto.
4. **DM Mono restringido:** eyebrows, fechas, labels, metadata. Nunca párrafos ni cifras.
5. **Estructura en tinta + ember:** el violeta queda solo en los fondos (`#0A0612`, `#1A1128`).
6. **Espacio generoso.**
7. **Autocontenido:** sin dependencias externas salvo Google Fonts. Importar `styles.css`; si la pieza necesita `:root` local (formato fijo, doble clic), lleva sello `/* estado: ... */` + `/* snapshot vX.Y — AAAA-MM-DD */`.
8. **Ember sobre claro (D3):** nunca aislado sobre blanco ni como color de texto (2.91:1).
9. **Logotipo (D5):** ver arriba.
10. **Titulares (D-H):** Archivo 700, -0.035em.
11. **Texto sobre Ember (D-P3):** tinta `#0A0612`.
12. **Contorno de control (D-B):** `--border-control`.

## Prohibido

- Gradientes, sombras, blur, glow, efectos decorativos
- Más de un color vivo en la misma pieza
- DM Mono en párrafos o cifras
- Plus Jakarta Sans en titulares
- Blanco sobre Ember
- Arial, Times, Calibri, Inter, Roboto, Fraunces
- Emoji como íconos en el cuerpo de texto
- Archivos obsoletos: `colors_and_type.css`, `dm-brand.css`
- Imágenes por ruta relativa en piezas para copiar/pegar fuera del repo (firmas): usar URL pública absoluta y PNG

## Assets disponibles

### Isotipos (`assets/`)

| Archivo | Cuándo usar |
|---|---|
| `isotipo-dark.svg` | Fondos oscuros — **primario** |
| `isotipo-light.svg` | Fondos claros, impresión |
| `isotipo-final-ember.svg` | Sin fondo — uso libre |
| `isotipo-final-white.svg` | Una tinta, todo blanco |
| `isotipo-final-circulo.svg` | Contenedor circular, fondo Deep Ink |
| `isotipo-final-cuadrado.svg` | Contenedor cuadrado, fondo Deep Ink |

**Regla de modo:** el fondo determina el isotipo. Oscuro → `isotipo-dark.svg`. Claro → `isotipo-light.svg`. Las facetas Ember son invariables.

### Lockups

- `assets/logos/` — 6 lockups SVG: horizontal, vertical y vertical con tagline, cada uno en dark y light.
- `assets/logo-pack/svg/` · `assets/logo-pack/png/` — pack distribuible en SVG y PNG.

### Piezas vigentes

| Archivo | Formato |
|---|---|
| `Manual de Marca.html` | Manual de marca |
| `Deck.html` | 1280×720 · 8 slides |
| `Footer.html` | Web footer · oscuro y claro |
| `poster.html` | 1080×1080 · poster editorial |
| `Social Headers.html` | LinkedIn 1584×396 · Facebook 1640×624 · Substack (cabecera 1344×256, email 1100×220, wordmark 1200×300) · 2 variantes |
| `Firma de Correo.html` | Tabla HTML · Gmail/Outlook · oscuro y claro |

Las piezas v2.0–v2.1 (portadas LinkedIn/Facebook, fondos y foto de perfil, tarjeta, banners y cabeceras de Substack, Social Banners, Logo Specs, Sistema Tipográfico, Inventario de Assets) están retiradas y no se usan como referencia.

---

*Diego Maury Design System V2.5 · Ember on Ink · Noviembre 2026*

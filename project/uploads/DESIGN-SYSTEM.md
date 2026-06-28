# Portfolio Design System — Spec für Claude Code

Portfolio von Andreas Reiberger. Fokus: Bewegtbild und Foto. Stil: **Dark / Cinematic**, Palette **Moss & Ink** (tiefes Schwarzgrün mit Moss-Akzent).
Diese Datei ist die verbindliche Referenz. Beim Bauen der Website immer hier nachsehen, nichts hardcoden.

## Wie diese Dateien zusammengehören

- `tokens.css` — Single Source of Truth für alle Werte (Farben, Typo, Spacing, Motion). Im `<head>` jeder Seite vor dem eigenen Stylesheet einbinden.
- `DESIGN-SYSTEM.md` — diese Spec: Regeln und Komponenten.
- `styleguide.html` — visuelle Vorschau aller Tokens und Komponenten.

**Goldene Regel:** Jede Farbe, jeder Abstand, jede Schriftgröße kommt aus einer `var(--token)`. Tauchen feste Hex- oder px-Werte im Layout-CSS auf, ist das ein Fehler.

## Designprinzipien

1. **Das Bild führt.** UI tritt zurück, Stills und Clips bekommen Raum und Kontrast. Dunkler Hintergrund als Kinosaal.
2. **Ein Akzent.** Genau eine Signalfarbe (Moss `--color-accent`, #6f8f4e) für Links, aktive Zustände, Fokus. Sparsam.
3. **Ruhiges Raster, großzügiger Weißraum.** Sektionsrhythmus über `--space-9`/`--space-10`.
4. **Typo mit Haltung.** Display-Face groß und eng (`--tracking-tight`) für Headlines, sachliche Sans für Body.
5. **Bewegung dezent.** Übergänge kurz, `--ease-out`. `prefers-reduced-motion` respektieren (in tokens.css gelöst).

## Farben

| Rolle | Token | Einsatz |
| :-- | :-- | :-- |
| Seitenhintergrund | `--color-bg-000` | Body, Hero |
| Fläche | `--color-bg-100` / `--color-bg-200` | Sektionen, Cards |
| Hover-Fläche | `--color-bg-300` | Card-Hover, Overlays |
| Linien | `--color-border` | Trenner, Card-Rahmen |
| Text primär | `--color-text-primary` | Headlines |
| Text Body | `--color-text-secondary` | Fließtext |
| Text Meta | `--color-text-muted` | Credits, Captions, Jahreszahlen |
| Akzent | `--color-accent` | Links, aktive Nav, Fokus, CTA |

Für Text auf Bildern immer `--overlay-scrim` (Verlauf von unten) unterlegen, damit Captions lesbar bleiben.

## Typografie

Skala in `tokens.css` (`--text-xs` bis `--text-4xl`, fluid via `clamp`).

- **Hero / H1:** `--text-4xl`, `--font-display`, `--weight-bold`, `--leading-tight`, `--tracking-tight`.
- **H2 (Sektion):** `--text-2xl`, display, semibold.
- **H3:** `--text-xl`, display oder sans, medium.
- **Body:** `--text-base`, `--font-sans`, `--leading-relaxed`, max. `--container-narrow` breit.
- **Label / Eyebrow:** `--text-sm`, uppercase, `--tracking-caps`, `--color-text-muted`.
- **Credits / Meta:** `--text-xs`, `--font-mono` optional für Rollen-Listen.

Fonts: aktuell Platzhalter (Schibsted Grotesk + Inter). Beim Build per `@font-face` oder Google Fonts laden, sonst greift der System-Fallback.

## Spacing & Layout

- 4px-Skala (`--space-1` … `--space-10`).
- Sektionsabstand vertikal: `--space-9` bis `--space-10`.
- Content-Container: `--container-max` (1280px), Textseiten `--container-narrow` (720px).
- Seitenrand: `--gutter` (responsive).
- Galerie-Grid-Abstand: `--grid-gap`.
- Breakpoints: sm 480 · md 768 · lg 1024 · xl 1280.

## Komponenten

### Header / Navigation
Sticky, transparent über dem Hero, beim Scrollen `--color-bg-100` mit Hairline `--color-border`. Links in `--color-text-secondary`, aktiv/hover `--color-accent`. Höhe ~64px, Padding `--gutter`.

### Hero
Vollflächiges Showreel oder Standbild, darüber `--overlay-tint`. Titel `--text-4xl`, kurze Subline `--text-lg` in `--color-text-secondary`. Optional Play-Affordance für das Reel.

### Projekt-Galerie (Kern der Seite)
Responsives Grid, `--grid-gap`. Karten mit Seitenverhältnis 16:9 (Video) oder frei (Foto). Bild deckt die Karte, `border-radius: --radius-md`.
**Hover:** leichtes Heben (`translateY(-4px)`), `--shadow-md`, Scrim erscheint mit Titel + Jahr.
**Fokus (Tastatur):** sichtbarer Ring `--color-focus`, 2px Outline-Offset.

### Projekt-Karte (Caption)
Titel `--text-base` `--weight-semibold` `--color-text-primary`. Meta-Zeile `--text-xs` `--color-text-muted` (z. B. „Kurzfilm · 2025 · Regie"). Caption sitzt im unteren Scrim oder direkt unter der Karte.

### Lightbox / Detailansicht
Vollbild-Overlay `--z-modal`, Hintergrund `rgba(10,10,11,0.92)`. Medium zentriert, max. 90vw/90vh. Schließen oben rechts, Pfeile zum Blättern. Bei Video: nativer Player oder eingebettet, Controls sichtbar.

### Button
- **Primär:** Fill `--color-accent`, Text `--color-text-inverse`, `--radius-full`, Padding `--space-3 --space-5`. Hover `--color-accent-hover`.
- **Sekundär / Ghost:** transparent, Rahmen `--color-border-strong`, Text `--color-text-primary`. Hover Fläche `--color-bg-300`.
- Übergang `--duration-fast --ease-out`. Fokusring `--color-focus`.

### Link (im Text)
`--color-accent`, underline mit Offset; Hover `--color-accent-hover`.

### Footer
Fläche `--color-bg-100`, Hairline oben. Kontakt (`reiberger.andreas@gmail.com`), Social-Links, kurzer Impressum-Hinweis. Text `--color-text-muted`, Links `--color-accent` bei Hover.

## Barrierefreiheit

- Kontrast: Body-Text auf `--color-bg-000` erfüllt WCAG AA. Akzent nicht für reinen Fließtext nutzen.
- Sichtbarer Fokuszustand auf allen interaktiven Elementen (kein `outline: none` ohne Ersatz).
- Bilder mit `alt`, dekorative mit leerem `alt`.
- Video: Reel ohne Autoplay-Ton; Steuerung erreichbar.
- `prefers-reduced-motion` deaktiviert Übergänge (bereits in tokens.css).

## Hinweise für den Build mit Claude Code

- `tokens.css` zuerst laden, dann seitenspezifisches CSS.
- Neue Werte? Erst als Token in `tokens.css` ergänzen, dann referenzieren.
- Re-Skin: nur `--color-accent` (+ Hover/Muted) und die `--font-*` Variablen ändern, der Rest zieht nach.
- Mobile-first, Breakpoints von oben verwenden.

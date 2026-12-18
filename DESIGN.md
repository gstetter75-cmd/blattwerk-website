# DESIGN.md — BlattWerk e.V. (Cannabis Social Club Hildesheim)

> Diese Datei beschreibt das Aussehen der Webseite. Wer (Mensch oder KI) etwas an der Seite baut, hält sich an diese Regeln, damit alles einheitlich bleibt.
> Stand: 18.12.2026, ausgelesen aus `src/app/globals.css` und den Bausteinen in `src/components/`.

## 1. Stimmung und Stil

- **Hell, warm, natürlich.** Wie Leinen, Holz und Waldgrün. Ruhig und vertrauenswürdig, kein Kiffer-Klischee.
- Der **Verein und seine Gemeinschaft** stehen im Vordergrund: echte Menschen, Treffen, Garten, Anbau. Kein kaltes Infoportal.
- Es gibt einen **Hell- und einen Dunkelmodus** (Umschalter oben). Beide müssen immer gepflegt werden.
- Hinweis: `DESIGN_PROMPT.md` („Future Nature“, dunkel mit Gold) ist eine ältere Idee und **nicht** umgesetzt. Maßgeblich ist diese Datei.

## 2. Farben

### Hellmodus (Standard)
| Rolle | Name | Wert | Wofür |
|---|---|---|---|
| Hintergrund | Leinen | `#F3EEE4` | Seitenhintergrund |
| Fläche | Sand | `#EAE3D5` | Abschnitte, Kästen |
| Erhöhte Fläche | Creme | `#FBF8F2` | Karten, Dialoge |
| Dunkle Fläche | Tannengrün dunkel | `#1A2E22` | Footer, dunkle Bänder |
| Text | Tannengrün | `#1A2E22` | Fließtext, Überschriften |
| Text gedämpft | Moosgrau | `#4A6B5A` | Untertitel, Beschriftungen |
| Akzent | Logo-Grün | `#1E4D3B` | Buttons, Links, Icons |
| Akzent hover | Dunkelgrün | `#143528` | Button beim Drüberfahren |
| Akzent hell | Mintgrün | `#95D5B2` | Hinterlegungen, Markierungen |
| Gold | Bernstein | `#8A521B` | kleine Hervorhebungen (lesbar auf allen Sandflächen) |
| Warnung | Rostorange | `#9A4708` | Hinweise zu Risiken / Jugendschutz |

### Dunkelmodus
Hintergrund `#0E1A12`, Fläche `#152419`, Karten `#1C3024`, Text `#E8F0EC`, gedämpft `#9BB5A8`, Akzent `#52B788` (Buttons dann mit dunkler Schrift `#0E1A12`), Gold `#E8A54B`.

### Sorten-Farben (nur auf Sortenseiten)
Indica `#4338CA` (Violett) · Sativa `#92400E` (Braunorange) · Hybrid `#166534` (Grün). Im Dunkelmodus hellere Varianten (`#A5B4FC`, `#FCD34D`, `#86EFAC`).

**Regel:** Farben nie fest in Bausteine schreiben, sondern immer die Variablen nutzen (`--accent`, `bg-accent`, `text-ink` usw.), damit der Dunkelmodus automatisch passt.

## 3. Schriften

| Einsatz | Schrift | Hinweis |
|---|---|---|
| Überschriften | **Lora** (Serifenschrift) | warm, leicht klassisch |
| Fließtext, Buttons | **Nunito** | rund, freundlich |
| Zahlen/Codes | Fira Code | nur selten (z. B. THC-Werte) |

Überschriften groß und ruhig, nicht in Großbuchstaben. Fließtext gut lesbar, eher großzügiger Zeilenabstand.

## 4. Formen, Abstände, Schatten

- Ecken: Karten und Kästen `rounded-xl` (12 px), kleine Elemente `rounded-lg`, Tags und runde Icons `rounded-full`.
- Rahmen: hauchdünn (`--border`, 8 % Schwarz). Schatten sehr leicht, nur bei schwebenden Dingen (Cookie-Hinweis, Dialoge) kräftiger.
- Viel Luft zwischen Abschnitten. Inhalte mittig mit begrenzter Breite.

## 5. Bausteine

- **Button (Haupt):** Akzentgrün gefüllt, weiße Schrift, abgerundet; beim Drüberfahren dunkler.
- **Tag/Chip:** Akzent mit 10 % Deckkraft als Hintergrund, Rand 20 %, kleine Schrift, `rounded-full`.
- **Karte:** Creme-Fläche, dünner Rahmen, `rounded-xl`, Innenabstand 20 px.
- **Seitenkopf (PageHero):** große Lora-Überschrift, kurzer Einleitungstext, ruhiges Bild/Video.
- **Akkordeon** für FAQ und Risiken (Prävention), **Notfall-Leiste** unten auf Präventionsseiten.
- **Logo:** `BlattWerkLogo`, übernimmt die Textfarbe (funktioniert hell und dunkel).

## 6. Bewegung

- Sanftes Einblenden beim Scrollen (`reveal`, 0,5 s), leichte Verzögerung nacheinander (`stagger-1…4`).
- Framer Motion für größere Animationen, eigener Mauszeiger, Fortschrittsbalken beim Scrollen.
- **Immer** „Bewegung reduzieren“ des Geräts respektieren (ist schon eingebaut).

## 7. Inhaltliche Design-Regeln

- Keine Bilder oder Veranstaltungen mit Konsum-Bezug. Mischkonsum wird nirgends gezeigt.
- Keine großen grünen Hanfblätter als Deko-Klischee; Pflanzen eher dezent und botanisch.
- Seite zweisprachig (DE/EN): jeder neue Text braucht beide Sprachen.
- Kontrast mindestens 4,5 : 1 (Barrierefreiheit), Fokus-Rahmen sichtbar lassen.

## 8. Technik

Next.js (statischer Export) · Tailwind v4 (Farben in `globals.css` unter `@theme`) · Hosting Netlify.

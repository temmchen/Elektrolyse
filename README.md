# ⚡ Elektrolyse · Interaktives Dashboard

Ein interaktives, didaktisches Single-File-HTML-Dashboard zum Thema **Elektrolyse**.
Animierte Elektrolysezelle, frei kombinierbare Elektrolyte und Elektrodenmaterialien,
automatisch generierte Redox-Halbgleichungen, Hell- und Dunkelmodus.

> Reines HTML/CSS/JavaScript – keine Abhängigkeiten, kein Build, kein Server nötig.
> Einfach `index.html` im Browser öffnen.

---

## ✨ Features

- 🔬 **11 Elektrolyte** – wässrige Lösungen (NaCl, CuSO₄, H₂SO₄, NaOH, AgNO₃, ZnSO₄, HCl, KI) **und Schmelzen** (NaCl(l), PbBr₂(l), Al₂O₃/Kryolith)
- 🧲 **9 Elektrodenmaterialien** – inert (Pt, C, Au) und aktiv (Cu, Ag, Zn, Fe, Ni, Pb)
- ⚗️ **Automatisch generierte Halbgleichungen** für Anode (Oxidation) und Kathode (Reduktion) sowie die Gesamtreaktion
- 🎞️ **SVG-Animation** mit:
  - wandernden Kationen und Anionen
  - aufsteigenden Gasblasen (H₂, O₂, Cl₂, Br₂, I₂, CO₂)
  - wachsender Metallabscheidung an der Kathode
  - sich auflösender aktiver Anode
  - Elektronenfluss im Draht
- 🌗 **Hell- und Dunkelmodus** mit Auto-Erkennung und Speicherung
- 🎚️ **Spannungsregler** beeinflusst die Animationsgeschwindigkeit
- 📋 **Steckbrief, Edukte/Produkte und Praxis-Hinweise** für jede Konfiguration
- 📚 **Theorie-Kacheln**: Faraday-Gesetze, Zersetzungsspannung, inerte vs. aktive Elektroden, Schmelzflusselektrolyse, industrielle Anwendungen

## 🚀 Verwenden

### Lokal

```bash
# einfach Datei doppelklicken oder im Browser öffnen
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### GitHub Pages

1. Repository auf GitHub anlegen
2. Inhalt dieses Ordners pushen
3. Im Repo unter **Settings → Pages** den Branch `main` und Ordner `/ (root)` wählen
4. Nach wenigen Sekunden ist das Dashboard unter `https://<user>.github.io/<repo>/` erreichbar

## 📂 Projektstruktur

```
elektrolyse-dashboard/
├── index.html       # komplettes Dashboard (HTML + CSS + JS in einer Datei)
├── README.md        # dieses Dokument
├── LICENSE          # MIT-Lizenz
└── .gitignore
```

## 🧪 Enthaltene Reaktionen (Auswahl)

| Elektrolyt | Kathode (Reduktion) | Anode (Oxidation, inert) |
|---|---|---|
| NaCl(aq) | 2 H₂O + 2 e⁻ → H₂ + 2 OH⁻ | 2 Cl⁻ → Cl₂ + 2 e⁻ |
| CuSO₄(aq) | Cu²⁺ + 2 e⁻ → Cu | 2 H₂O → O₂ + 4 H⁺ + 4 e⁻ |
| H₂SO₄(aq) | 2 H⁺ + 2 e⁻ → H₂ | 2 H₂O → O₂ + 4 H⁺ + 4 e⁻ |
| NaOH(aq) | 2 H₂O + 2 e⁻ → H₂ + 2 OH⁻ | 4 OH⁻ → O₂ + 2 H₂O + 4 e⁻ |
| AgNO₃(aq) | Ag⁺ + e⁻ → Ag | 2 H₂O → O₂ + 4 H⁺ + 4 e⁻ |
| KI(aq) | 2 H₂O + 2 e⁻ → H₂ + 2 OH⁻ | 2 I⁻ → I₂ + 2 e⁻ |
| NaCl(l) | Na⁺ + e⁻ → Na | 2 Cl⁻ → Cl₂ + 2 e⁻ |
| PbBr₂(l) | Pb²⁺ + 2 e⁻ → Pb | 2 Br⁻ → Br₂ + 2 e⁻ |
| Al₂O₃/Kryolith | Al³⁺ + 3 e⁻ → Al | 2 O²⁻ + C → CO₂ + 4 e⁻ |

Mit **aktiver Anode** (z. B. Cu in CuSO₄) wird stattdessen das Anodenmaterial selbst oxidiert:

```
Cu → Cu²⁺ + 2 e⁻
```

Das ist die Grundlage von **Galvanik** und **Kupferraffination**.

## 🎓 Pädagogische Hinweise

Das Dashboard ist für den Chemieunterricht der Sekundarstufe II konzipiert und deckt die
Themenfelder Redoxchemie, Elektrochemie und industrielle Verfahren ab. Die generierten
Gleichungen entsprechen üblichen Lehrbüchern (Mortimer · Riedel · Atkins).

> ⚠️ Hinweis: In manchen Lösungen erscheinen wegen Überspannung andere Produkte als
> nach den Standard-Elektrodenpotenzialen erwartet (z. B. Cl₂ statt O₂ bei NaCl(aq),
> Zn statt H₂ bei ZnSO₄(aq)). Das Dashboard berücksichtigt diese Praxisfälle.

## 🛠️ Anpassen

Alle Daten stehen am Anfang des `<script>`-Blocks in den Objekten `ELECTROLYTES` und
`ELECTRODES`. Neue Elektrolyte oder Materialien einfach dort ergänzen – das UI
generiert sich automatisch.

## 📜 Lizenz

MIT – siehe [LICENSE](LICENSE). Frei verwendbar für Schule, Studium und private Zwecke.

---

Erstellt mit ❤️ für den Chemieunterricht.

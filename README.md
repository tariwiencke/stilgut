# Stilgut – Vereinsdesign, das die Übergabe übersteht

> Status: Konzept, noch kein Code. Beworben beim Prototype Fund (Jahrgang 03).

## Problem

Vereine lassen zu Beginn ein Erscheinungsbild von Profis entwickeln, meist in Adobe-Programmen. Übergeben wird nur das Ergebnis, nicht das Designsystem. Wer später Beiträge erstellt, arbeitet mit Word, Canva, dem Smartphone oder KI-Generatoren. Das Erscheinungsbild zerfällt.

## Ziel

Eine selbst hostbare Open-Source-Werkzeugkette, die das Erscheinungsbild eines Vereins in einer offenen Designdatei festhält und Dokumente, Grafiken und KI-Ergebnisse vor der Veröffentlichung automatisch dagegen prüft.

**Kein Editor.** Eine gemeinsame Quelle (Single Source of Truth) plus Prüfung. Ehrenamtliche arbeiten über eine Weboberfläche: Datei hochladen, Prüfbericht lesen, freigeben.

## Architektur (Skizze)

```mermaid
flowchart LR
  D[DESIGN.md<br/>Tokens + Begründung] --> T[W3C Design Tokens]
  A[Asset-Ablage<br/>Datenbank + Versionsverlauf] --> L
  T --> SD[Style Dictionary]
  SD --> W[Word-/Pandoc-Vorlage]
  SD --> TY[Typst-Vorlage]
  SD --> C[CSS: Obsidian, Web]
  D --> M[MCP-Server<br/>für KI-Assistenten]
  O[Fertige Datei<br/>PDF, DOCX, PNG/JPG<br/>Upload über Weboberfläche] --> L[Prüfwerkzeug]
  D --> L
  L -->|Bericht| U[Mensch gibt frei]
  U --> E[Export / Mastodon]
```

## Bausteine

| Teil | Grundlage | Lizenz |
|---|---|---|
| Designdatei | [DESIGN.md](https://github.com/google-labs-code/design.md) + eigenes Profil für Druck und Social Media | Apache-2.0 |
| Token-Austausch | [W3C Design Tokens Format](https://www.designtokens.org/tr/2025.10/) | – |
| Adapter | [Style Dictionary](https://github.com/style-dictionary/style-dictionary) | Apache-2.0 |
| KI-Kennzeichnung | [c2pa-js / c2pa-node](https://opensource.contentauthenticity.org/docs/c2pa-js/) | MIT |
| Asset-Ablage | PostgreSQL | PostgreSQL License |
| Prüfwerkzeug, Weboberfläche, MCP-Server | neu in diesem Projekt | Apache-2.0 |

## Abgrenzung

- **DESIGN.md-Referenzwerkzeug:** prüft die Designdatei, keine fertigen Dokumente.
- **Penpot:** offener Editor für Designteams; Ehrenamtliche arbeiten in Word oder Canva.
- **Style Dictionary:** übersetzt Tokens, prüft keine fertigen Dateien.
- **Canva-Brand-Kits, Markenportale:** proprietär; die Regeln gehören der Plattform, nicht dem Verein.

## Was das Prüfwerkzeug prüft (und was nicht)

Prüft: Farben gegen die Palette, verwendete Schriften, lesbare Kontraste (WCAG), Formate, Bildnachweise, Lizenzen und ob KI-Bilder gekennzeichnet sind (Standard C2PA, wo vorhanden).
Prüft nicht: ob ein Bild „gut“ oder „individuell“ ist. Das entscheidet ein Mensch.

## Pilotnutzer

- Werk e.V., Bremerhaven
- BdP Stamm Likedeeler, Fredenbeck

## Lizenz

Apache-2.0

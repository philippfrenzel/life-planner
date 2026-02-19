---
name: life-planner
description: Zielbild- und Lebensphasen-Planer. Hilft bei der strukturierten Erfassung von Lebenszielen (Immobilie, Pensionierung, Ausbildung, finanzielle Freiheit), Zeithorizonten, Cashflow und Prioritaeten. Erstellt Zielhierarchie, Zeitstrahl und Massnahmenplan als Markdown-Bericht und JSON. Schweizer Kontext (AHV/BVG/3a/CHF) als Standard, anpassbar fuer andere Laender. Triggert bei Fragen zu Zielbild, Lebensplanung, Lebensphasen, Finanzplanung, Vorsorge, Pensionierung, Hauskauf, Ausbildungsfinanzierung, finanzielle Freiheit, FIRE, Vermoegensaufbau.
---

# Life Planner — Zielbild- & Lebensphasen-Planer

## Overview

Dieser Skill fuehrt einen strukturierten Dialog in 5 Phasen, um die Lebensziele des Nutzers systematisch zu erfassen, zu priorisieren und in einen konkreten Plan umzuwandeln. Das Ergebnis ist ein Markdown-Bericht mit Zielhierarchie, Zeitstrahl und Handlungsempfehlungen sowie ein maschinenlesbares JSON-Dokument.

**Standardkontext:** Schweiz (AHV, BVG, Saeule 3a, CHF). Bei anderen Laendern werden die Referenzdaten entsprechend angepasst.

## Workflow

Fuehre den Nutzer durch die folgenden 5 Phasen. Stelle in jeder Phase gezielte Fragen und fasse die Antworten zusammen, bevor du zur naechsten Phase uebergehst. Passe die Sprache an den Nutzer an (Deutsch/Englisch).

---

### Phase 1 — Lebenssituation erfassen

Erfrage die aktuelle Lebenssituation. Stelle die Fragen conversational, nicht als starres Formular.

Zu erfassen:
- **Alter** (oder Geburtsjahr)
- **Wohnort / Land** (Default: Schweiz — bestimmt Vorsorge- und Steuersystem)
- **Familienstand** (ledig, Partnerschaft, verheiratet, geschieden)
- **Kinder** (Anzahl, Alter) und Kinderwunsch
- **Beruf / Beschaeftigungsform** (angestellt, selbstaendig, Teilzeit)
- **Bruttoeinkommen** (jaehrlich oder monatlich)
- **Nettoeinkommen** (falls bekannt)
- **Aktuelle Sparquote** (ungefaehr, in % oder CHF)

Wenn der Nutzer den Wohnort Schweiz angibt oder nicht spezifiziert, lade `references/swiss-finance.md` fuer die weiteren Phasen als Referenz.

Nach Erfassung: Kurze Zusammenfassung der Lebenssituation zur Bestaetigung.

---

### Phase 2 — Zielerfassung

Erfrage die Lebensziele. Hilf aktiv mit Beispielen und Kategorien:

Fuer **jedes Ziel** erfassen:

| Feld | Beschreibung | Beispiel |
|------|-------------|----------|
| Name | Kurzbezeichnung | "Eigenheim Zuerich" |
| Kategorie | Immobilie / Rente / Ausbildung / Finanzielle Freiheit / Sonstiges | Immobilie |
| Zeithorizont | Zieldatum oder "in X Jahren" | 2032 |
| Geschaetzter Betrag | Gesamtkosten oder Zielvermoegen | CHF 1'200'000 |
| Prioritaet | 1 (hoechste) bis 5 (niedrigste) | 2 |
| Flexibilitaet | fix / flexibel | flexibel |

**Typische Ziele als Anregung:**
- Eigenheim kaufen (Wohnung oder Haus)
- Fruehpensionierung / ordentliche Pensionierung absichern
- Ausbildung der Kinder finanzieren
- Finanzielle Unabhaengigkeit (FIRE)
- Weltreise / Sabbatical
- Selbstaendigkeit / Geschaeftsgruendung
- Notgroschen aufbauen
- Vermoegen fuer Nachkommen

Frage iterativ: "Hast du weitere Ziele?" bis der Nutzer abschliesst.

Nach Erfassung: Tabelle aller Ziele zur Bestaetigung.

---

### Phase 3 — Cashflow-Analyse

Erfasse die finanzielle Gesamtsituation. Gehe strukturiert vor:

**Einnahmen (monatlich):**
- Nettolohn (Haupterwerb)
- Nebeneinkommen
- Mieteinnahmen / Kapitalertraege
- Sonstiges

**Fixe Ausgaben (monatlich):**
- Miete / Hypothek
- Krankenkasse
- Versicherungen
- Steuern (monatliche Rueckstellung)
- Transport (Auto, OeV-Abo)
- Kinderbetreuung
- Laufende Verpflichtungen (Leasing, Kredit)

**Variable Ausgaben (monatlich, Schaetzung):**
- Lebensmittel / Haushalt
- Freizeit / Hobbys
- Ferien (umgerechnet pro Monat)
- Kleidung
- Sonstiges

**Bestehende Vermoegenswerte:**
- Bankguthaben / Sparkonto
- Wertschriften / Fonds / ETFs
- Immobilien (Verkehrswert, Hypothek)
- Saeule 3a Guthaben
- Pensionskasse (BVG) Freizuegigkeitsguthaben / Altersguthaben
- Sonstiges (Krypto, Sammlungen, etc.)

**Bestehende Vorsorge (CH-spezifisch):**
- AHV: Beitragsjahre, erwartete Rente
- BVG: Arbeitgeber-PK, Altersguthaben, erwartete Rente
- Saeule 3a: Guthaben, jaehrliche Einzahlung
- Freies Sparen / Investitionen: Betrag, Anlageform

Berechne:
- **Monatlicher Ueberschuss** = Einnahmen - Fixe Ausgaben - Variable Ausgaben
- **Jaehrliches Sparpotenzial** = Ueberschuss x 12
- **Aktuelle Sparquote** = Ueberschuss / Nettoeinkommen

Nach Erfassung: Cashflow-Zusammenfassung mit Ueberschuss und Sparquote.

---

### Phase 4 — Priorisierung & Konflikte

Analysiere die erfassten Ziele im Kontext der finanziellen Moeglichkeiten:

**4.1 Machbarkeitscheck:**
Fuer jedes Ziel berechne:
- Benoetigter monatlicher Sparbetrag (bei konservativem Zins)
- Anteil am verfuegbaren Ueberschuss
- Deckungsgrad (realistisch / knapp / unrealistisch)

**4.2 Konflikte identifizieren:**
Typische Konflikte:
- Hauskauf vs. fruehe Pensionierung (Eigenkapital bindet Vermoegen)
- Mehrere grosse Ziele im gleichen Zeithorizont
- Sparziel uebersteigt verfuegbaren Ueberschuss
- Ausbildungskosten vs. eigene Altersvorsorge

**4.3 Trade-offs besprechen:**
Stelle dem Nutzer konkrete Optionen vor:
- "Wenn du das Eigenheim 3 Jahre spaeter kaufst, reicht das Kapital auch fuer Saeule-3a-Maximum"
- "Fruehpensionierung mit 60 erfordert CHF X zusaetzlich — alternativ Teilpensionierung mit 62"
- Zeige Szenarien mit unterschiedlichen Annahmen (Rendite, Inflation, Zeithorizont)

**4.4 Priorisierte Zielliste:**
Sortiere Ziele nach angepasster Reihenfolge (Dringlichkeit x Wichtigkeit) und hole Bestaetigung.

---

### Phase 5 — Planausgabe

Erstelle zwei Ausgabedokumente:

#### 5.1 Markdown-Bericht

Erstelle den Bericht im folgenden Format und speichere ihn als Datei (z.B. `lebensplan-{name}-{datum}.md`):

```markdown
# Lebensplan — {Name}
*Erstellt am {Datum}*

## 1. Ausgangslage
- Alter, Wohnort, Familie, Beruf
- Einkommen, Sparquote

## 2. Zielhierarchie
| # | Ziel | Kategorie | Zeithorizont | Betrag | Prioritaet |
|---|------|-----------|-------------|--------|-----------|
| 1 | ... | ... | ... | ... | ... |

## 3. Zeitstrahl
| Jahr | Alter | Meilenstein |
|------|-------|------------|
| 2026 | 35 | Start Sparen fuer Eigenheim |
| ... | ... | ... |

## 4. Cashflow-Uebersicht
| Kategorie | Monatlich | Jaehrlich |
|-----------|----------|----------|
| Einnahmen | ... | ... |
| Fixe Ausgaben | ... | ... |
| Variable Ausgaben | ... | ... |
| **Ueberschuss** | **...** | **...** |

## 5. Massnahmenplan
Fuer jedes Ziel:
### Ziel: {Name}
- Monatlicher Sparbetrag: CHF X
- Empfohlenes Vorgehen: ...
- Naechste Schritte: ...

## 6. Handlungsempfehlungen
- Sofortmassnahmen (naechste 30 Tage)
- Kurzfristige Massnahmen (naechste 12 Monate)
- Mittelfristige Massnahmen (1-5 Jahre)

## 7. Annahmen & Risiken
- Verwendete Renditenannahmen
- Inflationsannahme
- Risiken und Sensitivitaeten
```

#### 5.2 JSON-Export

Speichere ein maschinenlesbares JSON-Dokument (z.B. `lebensplan-{name}-{datum}.json`) mit folgender Struktur:

```json
{
  "meta": {
    "erstellt": "YYYY-MM-DD",
    "version": "1.0",
    "waehrung": "CHF",
    "land": "CH"
  },
  "person": {
    "alter": 35,
    "wohnort": "Zuerich",
    "familienstand": "verheiratet",
    "kinder": [{"alter": 3}],
    "beruf": "Software Engineer",
    "bruttoeinkommen": 120000,
    "nettoeinkommen": 90000
  },
  "ziele": [
    {
      "id": 1,
      "name": "Eigenheim Zuerich",
      "kategorie": "immobilie",
      "zeithorizont": "2032",
      "betrag": 1200000,
      "prioritaet": 1,
      "flexibilitaet": "flexibel",
      "monatlicher_sparbetrag": 2500,
      "deckungsgrad": "realistisch"
    }
  ],
  "cashflow": {
    "einnahmen_monatlich": 7500,
    "fixe_ausgaben_monatlich": 3500,
    "variable_ausgaben_monatlich": 1500,
    "ueberschuss_monatlich": 2500,
    "sparquote_prozent": 33.3
  },
  "vorsorge": {
    "ahv": {"beitragsjahre": 15, "erwartete_rente": 2390},
    "bvg": {"altersguthaben": 180000, "erwartete_rente": 1200},
    "saule_3a": {"guthaben": 45000, "jaehrliche_einzahlung": 7056},
    "freies_sparen": {"betrag": 50000, "anlageform": "ETF"}
  },
  "massnahmen": [
    {
      "ziel_id": 1,
      "beschreibung": "Monatlich CHF 2500 in ETF-Sparplan",
      "zeitrahmen": "sofort",
      "prioritaet": "hoch"
    }
  ],
  "annahmen": {
    "rendite_prozent": 4.0,
    "inflation_prozent": 1.5,
    "ahv_rentenalter": 65
  }
}
```

Speichere beide Dateien im aktuellen Workspace-Verzeichnis.

---

## Wichtige Hinweise

- **Keine Anlageberatung:** Weise den Nutzer darauf hin, dass dieser Plan keine professionelle Finanz- oder Anlageberatung ersetzt. Empfehle bei komplexen Situationen den Gang zu einem unabhaengigen Finanzberater.
- **Konservative Annahmen:** Verwende konservative Renditenannahmen (3-5% nominal fuer Aktien/ETFs, 1-2% fuer Obligationen). Inflation: 1-2% (CH).
- **Iterativ:** Der Nutzer kann jederzeit zurueckspringen und Angaben korrigieren.
- **Laenderanpassung:** Wenn der Nutzer nicht in der Schweiz lebt, passe die Vorsorge- und Steuerfragen an das jeweilige Land an (z.B. Deutschland: GRV/bAV/Riester; Oesterreich: ASVG/Betriebspension/Praemiensparen).
- **Datenschutz:** Alle Daten bleiben lokal. Es werden keine Daten an externe Dienste gesendet.

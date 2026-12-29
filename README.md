# Gesetzliche Werte mit Stichtag

`werte.json` enthält deutsche gesetzliche Beträge und Grenzen, die sich zu einem Stichtag ändern:
Mindestlohn, Minijob-Grenze, Kleinunternehmergrenzen und ähnliche. Ein neuer Wert steht hier, sobald
er verkündet ist, also meist Wochen vor dem Tag, ab dem er gilt.

Abruf: <https://piouswood.github.io/rechtswerte-daten/werte.json>

**Ohne Gewähr.** Die Datei wird von Hand gepflegt und ist keine Rechts- oder Steuerberatung.
Maßgeblich ist immer die genannte Fundstelle.

## Aufbau

| Feld | Bedeutung |
|---|---|
| `format` | Version des Dateiaufbaus, derzeit `1` |
| `stand` | Zähler, steigt mit jeder Änderung an den Werten |
| `art` | Name des Werts, siehe unten |
| `einheit` | `cent`, `minuten`, `tage` oder `promille` |
| `wert` | ganze Zahl in dieser Einheit |
| `gilt_ab` | erster Tag, für den der Wert hier belegt ist; er kann schon vorher gegolten haben |
| `geprueft_bis` | bis zu diesem Tag geprüft; danach gilt der Wert weiter, ist aber noch nicht bestätigt |
| `fundstelle` | Gesetzblatt oder Paragraf |

Der gültige Wert an einem Tag ist der mit dem spätesten `gilt_ab`, das nicht nach diesem Tag liegt.

## Arten

| `art` | Inhalt |
|---|---|
| `mindestlohn_stunde` | gesetzlicher Mindestlohn je Stunde |
| `minijob_monat` | Geringfügigkeitsgrenze je Monat |
| `midijob_monat` | Obergrenze des Übergangsbereichs je Monat |
| `kurzfristig_jahr` | kurzfristige Beschäftigung, Arbeitstage je Kalenderjahr (ohne Landwirtschaft; daneben gilt die Grenze von drei Monaten) |
| `werkstudent_woche` | Wochenarbeitszeit in der Vorlesungszeit; steht nicht als Zahl im Gesetz, Ausnahmen möglich |
| `kleinunternehmer_vorjahr`, `kleinunternehmer_laufend` | Umsatzgrenzen nach § 19 UStG |
| `uebungsleiter_jahr`, `ehrenamt_jahr` | Übungsleiter- und Ehrenamtspauschale je Jahr |
| `gwg_netto` | Grenze für geringwertige Wirtschaftsgüter, netto |
| `kilometer_pkw` | Kilometersatz für Dienstreisen mit dem Pkw |
| `soli_freigrenze_jahr` | Freigrenze der Einkommensteuer bei Einzelveranlagung; bei Zusammenveranlagung doppelt |
| `soli_satz`, `soli_milderung` | Satz des Solidaritätszuschlags und Satz der Milderungszone |

## Noch nicht für 2027 bestätigt

- Solidaritätszuschlag: Über die für 2027 geplante Einkommensteuerreform war am 29.12.2026 noch
  nicht entschieden.
- `werkstudent_woche`: Es ist keine Änderung bekannt, eine amtliche Bestätigung für 2027 fehlt aber.

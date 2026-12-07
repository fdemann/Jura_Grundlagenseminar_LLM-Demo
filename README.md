# Daten für zwei Abbildungen zu Sprachmodellen und Memorisierung

Begleitmaterial zu einer Seminararbeit über Vervielfältigungen von Werken in KI-Systemen.
Das Notebook `abbildungen_daten.ipynb` erzeugt die Zahlen für zwei Abbildungen. Am Ende zeigt eine Schnellansicht die Daten zur Kontrolle.

1. **Wie ein Sprachmodell rechnet:** Für den Prompt „Sprachmodelle lernen aus großen“ werden Tokenisierung, Ausschnitte der Zwischenzustände (Embedding, Schicht 1, 18, 36) sowie die Wahrscheinlichkeiten des nächsten Tokens bei verschiedenen Temperaturen exportiert.
2. **Memorisierung:** Für *Amazing Grace* (memorisiert) und Goethes *Zauberlehrling* (nicht memorisiert) wird die Wahrscheinlichkeit des jeweils originalen nächsten Tokens entlang des Textes exportiert. Dazu kommt für die ganze erste Strophe, wie wahrscheinlich das Modell sie zeichengenau wiedergibt und wie oft es sie bei 1.000 freien Versuchen wortgetreu wiedergibt (Satzzeichen und Groß-/Kleinschreibung egal).

Modell: [`Qwen/Qwen3-8B-Base`](https://huggingface.co/Qwen/Qwen3-8B-Base), Revision `49e3418fbbbca6ecbdf9608b4d22e5a407081db4`.
Beide Texte sind gemeinfrei.

## Ausführen

**Lokal** (Python ≥ 3.10, ca. 17 GB freier (GPU-)Speicher, ca. 16 GB Platz für das Modell):

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/jupyter nbconvert --to notebook --execute --inplace abbildungen_daten.ipynb
```

**Google Colab:** Notebook öffnen, eine GPU mit mindestens 24 GB wählen (z. B. L4 oder A100) und alle Zellen ausführen.

Das Gerät (CUDA, Apple MPS oder CPU) wird automatisch erkannt.

## Ausgabe (`daten/`)

| Datei | Inhalt |
|---|---|
| `abbildung1.json` | Tokens mit IDs; Ausschnitte der Zwischenzustände (Dimensionen 0–7 und 4095) mit Skalierungshinweis je Stufe; Top-10 der nächsten Tokens mit Logits und Wahrscheinlichkeiten bei T = 0,5 / 1,0 / 1,5; Entropie |
| `abbildung2.csv` / `.json` | je Text und Position: originales Token, seine Wahrscheinlichkeit und sein Rang, die zwei wahrscheinlichsten Tokens, Entropie; dazu (nur `.json`) Zusammenfassung, Greedy-Fortsetzung, Wahrscheinlichkeit der ganzen Strophe (`p_strophe_exakt`) und Trefferquote bei 1.000 Versuchen (`tolerant_*`, mit 95-%-Konfidenzintervall) |
| `metadaten.json` | Modell, Revision, dtype, Gerät, Versionen, Datum |

## Reproduzierbarkeit

Fast alles im Notebook ist ohne Zufall (Vorwärtsdurchläufe und Greedy Decoding). Einzige Ausnahme sind die 1.000 Versuche im Abschnitt „Ganze Strophe“; sie verwenden einen festen Startwert (Seed). Zwei Läufe auf demselben Gerät liefern identische Dateien (außer dem Datum in `metadaten.json`). Auf anderer Hardware kann die Trefferzahl leicht abweichen, sollte aber im angegebenen Konfidenzintervall liegen. Auf anderer Hardware oder mit anderen Bibliotheksversionen können die letzten Nachkommastellen abweichen.

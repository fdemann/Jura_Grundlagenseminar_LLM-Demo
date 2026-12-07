# LLM-Demo: Wie ein Sprachmodell rechnet – und was Memorisierung sichtbar macht

Begleitmaterial zu einer Seminararbeit über Vervielfältigungen von Werken in KI-Systemen (Grundlagenseminar).
Das Notebook [`abbildungen_daten.ipynb`](abbildungen_daten.ipynb) erzeugt mit dem offenen Modell
[`Qwen/Qwen3-8B-Base`](https://huggingface.co/Qwen/Qwen3-8B-Base) (Revision `49e3418f`) die Daten für zwei Abbildungen:

1. **Ablauf im Modell:** Tokenisierung von „Sprachmodelle lernen aus großen“, Ausschnitte der Zwischenzustände und Wahrscheinlichkeiten des nächsten Tokens bei T = 0,5 / 1,0 / 1,5.
2. **Memorisierung:** Wahrscheinlichkeit der Original-Tokens für *Amazing Grace* und Goethes *Zauberlehrling* (beide gemeinfrei).

**Kernergebnis:** Bei 1.000 freien Versuchen (T = 1) gibt das Modell die erste Strophe von *Amazing Grace* in **540** Fällen wortgetreu wieder, den *Zauberlehrling* in **keinem**.

## Ausführen

Python ≥ 3.10, ca. 17 GB (GPU-)Speicher, ca. 16 GB für das Modell. Läuft auf CUDA, Apple Silicon oder in Google Colab (L4/A100).

```bash
python -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/jupyter nbconvert --to notebook --execute --inplace abbildungen_daten.ipynb
```

Die Ergebnisse landen in `daten/` (JSON/CSV, Metadaten). Am Ende des Notebooks steht eine Schnellansicht zur Kontrolle.
Zufall gibt es nur bei den 1.000 Versuchen, mit festem Startwert; ein erneuter Lauf auf demselben Gerät liefert identische Daten.

## Mitwirkende

- [fdemann](https://github.com/fdemann) – Fragestellung und Konzept
- Claude (Anthropic), über [Claude Code](https://claude.com/claude-code) – Code, Notebook und Dokumentation

## Lizenz

MIT, siehe [LICENSE](LICENSE).

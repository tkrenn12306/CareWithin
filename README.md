# CareWithin

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tkrenn12306/CareWithin/blob/main/CareWithin.ipynb)

CareWithin ist ein öffentliches Entwicklungsprojekt mit dem Ziel, verständliche Gesundheitsinformationen für Menschen zugänglicher zu machen, die sich medizinische Versorgung schlecht leisten können oder keinen einfachen Zugang dazu haben.

Der erste Prototyp untersucht mit fiktiven Fällen, wie [Google MedGemma 1.5 4B](https://huggingface.co/google/medgemma-1.5-4b-it) mögliche Ursachen von Beschwerden verständlich erklären, Warnzeichen aufzeigen und allgemeine risikoarme Selbsthilfemaßnahmen sowie Unterstützungsangebote beschreiben kann.

## Schnellstart

1. [CareWithin in Google Colab öffnen](https://colab.research.google.com/github/tkrenn12306/CareWithin/blob/main/CareWithin.ipynb).
2. Eine GPU-Laufzeit auswählen. Eine kostenlose GPU ist je nach Colab-Verfügbarkeit möglich.
3. Die Modellbedingungen auf Hugging Face akzeptieren.
4. Einen Hugging-Face-Lesetoken in den Colab-Geheimnissen als `HF_TOKEN` speichern und Zugriff erlauben.
5. Die Zellen der Reihe nach ausführen und einen fiktiven Fall auswählen.

## Aufbau

| Bestandteil | Inhalt |
| --- | --- |
| [CareWithin.ipynb](CareWithin.ipynb) | Installation, Modellzugriff, 4-Bit-Inferenz, Prompt und synthetische Testfälle |
| [.gitignore](.gitignore) | Ausschluss lokaler Geheimnisse, Modellgewichte und Notebook-Checkpoints |

## Entwicklungsstatus

Early prototype. Das Notebook dient der Erprobung und fachlichen Bewertung mit synthetischen Daten. Der Einsatz für persönliche Diagnosen, individuelle Behandlung oder tatsächliche Triage setzt geeignete unabhängige medizinische Validierung und Anpassung voraus. Google beschreibt diese Grenzen in der [MedGemma-Modellkarte](https://huggingface.co/google/medgemma-1.5-4b-it).

Colab führt den Code in einer Cloud-Laufzeit aus. Bitte keine persönlichen Gesundheitsdaten oder Zugangsdaten in Zellen, Notebook-Ausgaben, GitHub-Issues oder Pull Requests speichern.

Bei einem realen medizinischen Notfall den örtlichen Notruf wählen. In Österreich sind Rettung 144 und Gesundheitsberatung 1450 erreichbar. [Gesundheitsportal](https://www.gesundheit.gv.at/service/notruf/hotline.html)

## Projekt-Roadmap

- [x] Grundgerüst als Colab-Notebook
- [x] Integration des MedGemma-1.5-Checkpoints
- [x] Synthetische Fälle und fachliche Prüfkriterien
- [ ] Inferenz unter Colab-GPU verifizieren
- [ ] Medizinische Validierung mit repräsentativen Testfällen, insbesondere in deutscher Sprache
- [ ] Evidenzbasierte Informationen und regionale Hilfsangebote einbinden
- [ ] Datenschutz und Anforderungen für einen späteren Einsatz mit echten Nutzern prüfen

## Modellbedingungen

Die Modellgewichte werden nicht mit diesem Repository verteilt. Für den Zugriff und die Nutzung gelten Googles [Health AI Developer Foundations Terms of Use](https://developers.google.com/health-ai-developer-foundations/terms) und die [Prohibited Use Policy](https://developers.google.com/health-ai-developer-foundations/prohibited-use-policy).

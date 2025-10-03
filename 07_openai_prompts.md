# OpenAI Prompt Engineering Guide

Dieser Leitfaden fasst die offiziellen Empfehlungen und Best Practices von OpenAI für effektives Prompt Engineering zusammen. Die Informationen basieren auf der offiziellen OpenAI-Dokumentation und der OpenAI Academy.

## Grundlegende Prinzipien

**Prompt Engineering** ist der Prozess, effektive Anweisungen für ein Modell zu schreiben, sodass es konsistent Inhalte generiert, die Ihren Anforderungen entsprechen. Da die generierten Inhalte nicht-deterministisch sind, ist Prompting eine Mischung aus Kunst und Wissenschaft.

### Schlüsselkonzepte

Die OpenAI API ermöglicht es, Large Language Models (LLMs) zur Textgenerierung aus Prompts zu nutzen. Modelle können nahezu jede Art von Textantwort generieren – wie Code, mathematische Gleichungen, strukturierte JSON-Daten oder menschenähnliche Prosa.

## Message Roles (Nachrichtenrollen)

OpenAI-Modelle verwenden unterschiedliche Rollen für Nachrichten, die verschiedene Prioritätsstufen haben. Diese Rollen sind im [OpenAI Model Spec](https://openai.com/index/introducing-the-model-spec/) definiert.

| Rolle | Beschreibung | Priorität |
| --- | --- | --- |
| **developer** | Anweisungen vom Anwendungsentwickler bereitgestellt. Diese haben die höchste Priorität. | Höchste |
| **user** | Anweisungen vom Endbenutzer bereitgestellt. Diese haben eine niedrigere Priorität als `developer`-Nachrichten. | Mittel |
| **assistant** | Vom Modell generierte Nachrichten. | - |

**Analogie:** Man kann sich `developer`- und `user`-Nachrichten wie eine Funktion und ihre Argumente in einer Programmiersprache vorstellen:
- `developer`-Nachrichten liefern die Regeln und Geschäftslogik des Systems (wie eine Funktionsdefinition)
- `user`-Nachrichten liefern Eingaben und Konfigurationen, auf die die `developer`-Anweisungen angewendet werden (wie Argumente einer Funktion)

## OpenAI's 6 Strategien für bessere Ergebnisse

Basierend auf der offiziellen OpenAI-Dokumentation gibt es sechs Hauptstrategien für effektives Prompt Engineering:

### 1. Schreiben Sie klare Anweisungen

Modelle können nicht Ihre Gedanken lesen. Wenn die Ausgabe zu lang ist, bitten Sie um kürzere Antworten. Wenn die Ausgabe zu einfach ist, bitten Sie um Expertenniveau-Schreiben. Wenn Ihnen das Format nicht gefällt, demonstrieren Sie das gewünschte Format.

**Taktiken:**
- **Fügen Sie Details in Ihre Anfrage ein:** Je spezifischer Sie sind, desto besser die Ergebnisse
- **Bitten Sie das Modell, eine Persona anzunehmen:** "Schreibe als erfahrener Datenwissenschaftler..."
- **Verwenden Sie Trennzeichen:** Nutzen Sie Trennzeichen wie `"""`, `---` oder `###`, um verschiedene Teile der Eingabe klar zu kennzeichnen
- **Spezifizieren Sie die Schritte:** Geben Sie eine Schritt-für-Schritt-Anleitung, wenn die Aufgabe komplex ist
- **Geben Sie Beispiele:** Zeigen Sie dem Modell, wie die Ausgabe aussehen soll
- **Spezifizieren Sie die gewünschte Länge:** "In etwa 50 Wörtern", "In 2-3 Absätzen"

**Beispiel:**
```
Fasse den folgenden Text zusammen, der durch dreifache Anführungszeichen begrenzt ist, in etwa 50 Wörtern.

"""
[Text hier einfügen]
"""
```

### 2. Stellen Sie Referenztexte bereit

Modelle können selbstbewusst falsche Antworten erfinden, besonders bei obskuren Themen oder wenn sie nach Zitaten und URLs gefragt werden. So wie ein Spickzettel einem Schüler bei Tests helfen kann, kann das Bereitstellen von Referenztexten dem Modell helfen, mit weniger Erfindungen zu antworten.

**Taktiken:**
- **Weisen Sie das Modell an, mit einem Referenztext zu antworten:** Geben Sie relevante Dokumente oder Informationen mit
- **Weisen Sie das Modell an, mit Zitaten aus einem Referenztext zu antworten:** Dies erhöht die Überprüfbarkeit

**Beispiel:**
```
Beantworte die Frage anhand des bereitgestellten Kontexts. Wenn die Antwort nicht im Kontext enthalten ist, sage "Ich kann diese Frage nicht anhand der bereitgestellten Informationen beantworten."

Kontext:
"""
[Relevanter Text hier]
"""

Frage: [Ihre Frage]
```

### 3. Teilen Sie komplexe Aufgaben in einfachere Teilaufgaben auf

So wie es in der Softwareentwicklung gute Praxis ist, eine komplexe Aufgabe in modulare Komponenten zu zerlegen, gilt das Gleiche für Aufgaben, die an ein Sprachmodell übermittelt werden.

**Taktiken:**
- **Verwenden Sie Intent-Klassifizierung:** Identifizieren Sie zuerst die relevantesten Anweisungen für eine Benutzeranfrage
- **Fassen Sie lange Dokumente stückweise zusammen:** Teilen Sie lange Dokumente in Abschnitte und fassen Sie diese einzeln zusammen
- **Fassen Sie lange Dialoge rekursiv zusammen:** Fassen Sie vorherige Teile eines langen Gesprächs zusammen

**Beispiel für Intent-Klassifizierung:**
```
Klassifiziere die folgende Kundenanfrage in eine der folgenden Kategorien:
- Technischer Support
- Rechnungsfrage
- Produktinformation
- Beschwerde
- Sonstiges

Kundenanfrage: "[Anfrage hier]"

Kategorie:
```

### 4. Geben Sie dem Modell Zeit zum "Nachdenken"

Wenn Sie jemanden bitten, 17 × 28 im Kopf zu multiplizieren, wird er es möglicherweise nicht sofort wissen, kann aber mit der Zeit die Antwort herausfinden. Ähnlich macht ein Modell mehr Denkfehler, wenn es versucht, sofort zu antworten, anstatt Zeit zu nehmen, um eine Antwort auszuarbeiten.

**Taktiken:**
- **Weisen Sie das Modell an, seine eigene Lösung auszuarbeiten, bevor es zu einem Schluss kommt**
- **Verwenden Sie inneren Monolog oder eine Abfolge von Anfragen, um das Denken des Modells zu verbergen**
- **Fragen Sie das Modell, ob es etwas in früheren Durchgängen übersehen hat**

**Beispiel:**
```
Löse das folgende mathematische Problem Schritt für Schritt:

Problem: [Problem hier]

Zeige deine Arbeit:
1. [Schritt 1]
2. [Schritt 2]
...

Finale Antwort:
```

### 5. Verwenden Sie externe Tools

Kompensieren Sie die Schwächen von Modellen, indem Sie die Ausgaben anderer Tools einbeziehen. Wenn eine Aufgabe beispielsweise zuverlässiger durch ein externes Tool erledigt werden kann, lagern Sie sie aus.

**Beispiele für externe Tools:**
- **Text-Retrieval:** Verwenden Sie Embeddings-basierte Suche für effizientes Wissensretrieval
- **Code-Ausführung:** Lassen Sie das Modell Code schreiben und führen Sie ihn in einer Sandbox aus
- **Funktionsaufrufe:** Geben Sie dem Modell Zugriff auf spezifische Funktionen

**Beispiel:**
```
Berechne das Ergebnis der folgenden mathematischen Operation mit Python:

Operation: [komplexe Berechnung]

Schreibe Python-Code, um dies zu berechnen, und gib das Ergebnis zurück.
```

### 6. Testen Sie Änderungen systematisch

Manchmal ist es schwer zu sagen, ob eine Änderung Ihr System besser oder schlechter macht. Das Betrachten einiger weniger Beispiele kann darauf hindeuten, dass es besser ist, aber bei einer repräsentativeren Stichprobe könnte sich herausstellen, dass die Leistung tatsächlich schlechter ist.

**Taktiken:**
- **Evaluieren Sie Modellausgaben anhand von Goldstandard-Antworten**
- **Erstellen Sie ein Testset mit diversen Beispielen**
- **Messen Sie die Leistung mit Metriken (Genauigkeit, F1-Score, etc.)**

## Few-Shot Learning (Lernen mit wenigen Beispielen)

Few-Shot Learning ist eine Technik, bei der Sie dem Modell Beispiele der gewünschten Ausgabe zeigen, bevor Sie Ihre eigentliche Anfrage stellen.

**Struktur:**
```
Hier sind einige Beispiele:

Eingabe: [Beispiel 1 Eingabe]
Ausgabe: [Beispiel 1 Ausgabe]

Eingabe: [Beispiel 2 Eingabe]
Ausgabe: [Beispiel 2 Ausgabe]

Jetzt deine Aufgabe:
Eingabe: [Ihre tatsächliche Eingabe]
Ausgabe:
```

**Beispiel - Sentiment-Analyse:**
```
Klassifiziere das Sentiment der folgenden Texte als positiv, negativ oder neutral:

Text: "Ich liebe dieses Produkt! Es ist fantastisch."
Sentiment: Positiv

Text: "Der Service war schrecklich und das Essen kalt."
Sentiment: Negativ

Text: "Das Hotel war in Ordnung, nichts Besonderes."
Sentiment: Neutral

Text: "Die neue Funktion hat meine Produktivität verdoppelt!"
Sentiment:
```

## OpenAI Academy Prompt Packs

Die OpenAI Academy bietet spezialisierte Prompt-Sammlungen für verschiedene Arbeitsrollen:

### Allgemeine Arbeits-Prompts

#### Communication & Writing
- **Professionelle E-Mail schreiben:** "Write a professional email to [recipient]. The email is about [topic] and should be polite, clear, and concise. Provide a subject line and a short closing."
- **Für Klarheit umschreiben:** "Rewrite the following text so it is easier to understand. The text will be used in a professional setting. Ensure the tone is clear, respectful, and concise. Text: [paste text]."
- **Nachricht für Zielgruppe anpassen:** "Reframe this message for [audience type: executives, peers, or customers]. Adjust tone, word choice, and style to fit the intended audience. Text: [paste text]."

#### Meetings & Collaboration
- **Meeting-Agenda erstellen:** "Create a structured agenda for a meeting about [topic] scheduled for [date] at [time]. Include agenda items, goals, and preparation required."
- **Meeting-Notizen zusammenfassen:** "Summarize these meeting notes into a structured recap. Organize them into categories: key decisions, next steps, and responsibilities. Notes: [paste text]."
- **Aktionspunkte-Liste erstellen:** "Turn the following meeting notes into a clean task list. The tasks should be grouped by owner and include deadlines if available. Notes: [paste text]."

#### Organization & Productivity
- **Grundursache identifizieren:** "Analyze the following workplace issue: [describe issue]. The context is that the problem has occurred multiple times. Identify possible root causes and suggest questions to confirm them."
- **Optionen vergleichen:** "Compare the following two or more possible solutions: [list options]. The decision needs to be made in [timeframe]. Evaluate pros, cons, and potential risks for each option."

### Spezialisierte Rollen

Die OpenAI Academy bietet weitere spezialisierte Prompt Packs für:
- **Sales** - Vertriebsfokussierte Prompts für Outreach, Strategie und Wettbewerbsanalyse
- **Customer Success** - Onboarding, Account Planning und Kundenkommunikation
- **Product Management** - Wettbewerbsforschung, Strategie, UX-Design
- **Engineering** - Systemarchitektur, technische Recherche, Debugging
- **HR** - Recruiting, Mitarbeiterengagement, Policy-Entwicklung
- **IT** - Skripterstellung, Troubleshooting, Dokumentation
- **Marketing** - Content-Erstellung, Kampagnenplanung, Marktforschung
- **Management** - Teamführung, strategische Planung, Performance-Management

## Best Practices Zusammenfassung

1. **Seien Sie spezifisch:** Je detaillierter Ihre Anweisungen, desto besser die Ergebnisse
2. **Verwenden Sie Struktur:** Nutzen Sie Trennzeichen, Nummerierungen und klare Formatierungen
3. **Geben Sie Kontext:** Stellen Sie alle relevanten Hintergrundinformationen bereit
4. **Zeigen Sie Beispiele:** Few-Shot Learning ist sehr effektiv
5. **Iterieren Sie:** Der erste Versuch ist selten perfekt
6. **Testen Sie systematisch:** Verwenden Sie Evaluierungen, um Verbesserungen zu messen
7. **Nutzen Sie die richtigen Rollen:** `developer` für Systemanweisungen, `user` für Benutzereingaben
8. **Teilen Sie auf:** Komplexe Aufgaben in kleinere Schritte zerlegen

---

### Referenzen
[1] OpenAI, "Prompt Engineering Guide", [https://platform.openai.com/docs/guides/prompt-engineering](https://platform.openai.com/docs/guides/prompt-engineering)
[2] OpenAI Academy, "ChatGPT for any role", [https://academy.openai.com/public/clubs/work-users-ynjqu/resources/chatgpt-for-any-role](https://academy.openai.com/public/clubs/work-users-ynjqu/resources/chatgpt-for-any-role)
[3] OpenAI, "Best Practices for Prompt Engineering", [https://help.openai.com/en/articles/6654000-best-practices-for-prompt-engineering-with-the-openai-api](https://help.openai.com/en/articles/6654000-best-practices-for-prompt-engineering-with-the-openai-api)
[4] OpenAI, "Model Spec", [https://openai.com/index/introducing-the-model-spec/](https://openai.com/index/introducing-the-model-spec/)

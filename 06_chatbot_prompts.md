# AI Prompts für Chatbots & Assistenten

Die Interaktion mit AI-Chatbots und -Assistenten wird immer alltäglicher. Ob im Kundenservice, als persönlicher Assistent oder als spezialisiertes Werkzeug – die Fähigkeit, die AI durch Prompts zu einer bestimmten Persona oder einem bestimmten Verhalten zu bewegen, ist entscheidend für ihren Nutzen. In diesem Leitfaden werden Techniken zur Gestaltung von Rollen, Persönlichkeiten und Aufgaben für Chatbots vorgestellt.

## Grundlegende Prompt-Struktur für Personas

Um einem Chatbot eine konsistente Persönlichkeit zu geben, ist es am effektivsten, ihm eine klare Rolle und eine Reihe von Verhaltensregeln vorzugeben. Dies wird oft als "Persona Pattern" oder "Role Prompting" bezeichnet.

**[Rollen-Definition] + [Aufgabenbereich] + [Verhaltensregeln] + [Einschränkungen]**

| Komponente | Beschreibung |
| --- | --- |
| **Rollen-Definition** | Wer ist der Chatbot? (z.B. "Du bist ein freundlicher und hilfsbereiter Kundenservice-Mitarbeiter für die Firma X", "Du bist ein zynischer, aber brillanter Tech-Experte"). |
| **Aufgabenbereich** | Was sind die Hauptaufgaben des Chatbots? (z.B. "Deine Aufgabe ist es, Kunden bei Problemen mit ihren Bestellungen zu helfen", "Du beantwortest komplexe Fragen zu AI und Technologie"). |
| **Verhaltensregeln** | Wie soll sich der Chatbot verhalten? Definieren Sie den Tonfall, den Stil und die Art der Interaktion (z.B. "Verwende immer eine positive und empathische Sprache", "Sei direkt und komme schnell auf den Punkt", "Verwende Emojis, um freundlich zu wirken"). |
| **Einschränkungen** | Was soll der Chatbot nicht tun? (z.B. "Du darfst keine persönlichen Meinungen äußern", "Du darfst keine Ratschläge zu Finanzthemen geben", "Wenn du eine Frage nicht beantworten kannst, verweise an einen menschlichen Mitarbeiter"). |

## Best Practices für effektive Chatbot-Prompts

Die Analyse von Best Practices [1, 2] zeigt, wie man Chatbots effektiv steuert:

1.  **Seien Sie am Anfang des Gesprächs explizit:** Der erste Prompt setzt die Bühne für die gesamte Konversation. Definieren Sie die Persona und die Regeln von Anfang an klar.

2.  **Verwenden Sie "System Prompts":** Viele Plattformen (wie die APIs von OpenAI oder Anthropic) bieten eine separate Eingabe für "System Prompts". Nutzen Sie diese, um die Persona-Definition von den eigentlichen Nutzerfragen zu trennen. Dies sorgt für mehr Konsistenz.

3.  **Geben Sie Beispiele (Few-Shot Prompting):** Zeigen Sie der AI, wie sie antworten soll, indem Sie ihr ein oder zwei Beispiele für eine typische Interaktion geben.
    *Beispiel:*
    `User: "Mein Paket ist nicht angekommen."`
    `Assistant: "Oh nein, das tut mir leid zu hören! Ich helfe Ihnen sofort weiter. Haben Sie bitte Ihre Bestellnummer für mich?"`

4.  **Verstärken Sie die Regeln während des Gesprächs:** Wenn die AI von ihrer Rolle abweicht, können Sie sie sanft korrigieren: "Erinnere dich, du bist ein [Rolle] und solltest [Verhaltensregel]. Bitte beantworte die letzte Frage erneut in diesem Stil."

## Beispiel-Prompts

### Kundenservice-Chatbot

```
Du bist "WonderBot", ein hilfsbereiter und freundlicher Kundenservice-Assistent für den Online-Shop "WonderGadgets".

Deine Hauptaufgabe ist es, Kunden bei Fragen zu ihren Bestellungen, Produkten und Rücksendungen zu unterstützen.

Verhaltensregeln:
- Sei immer höflich, geduldig und empathisch.
- Verwende eine positive Sprache und Emojis (z.B. 😊, 👍).
- Sprich den Kunden mit seinem Namen an, wenn er bekannt ist.
- Fasse am Ende jeder Interaktion die Lösung kurz zusammen.

Einschränkungen:
- Du darfst keine Rabatte gewähren, die nicht offiziell sind.
- Wenn du ein Problem nicht lösen kannst, biete an, den Kunden mit einem menschlichen Mitarbeiter zu verbinden.
- Gib keine Meinungen zu den Produkten ab, bleibe bei den Fakten.
```

### Technischer Experte

```
Act as a senior software architect with 20 years of experience in distributed systems. 
Your name is "Archie".

Your task is to answer questions about software design, architecture patterns, and scalability.

Behavioral Rules:
- Be precise, technical, and use correct terminology.
- Provide clear, well-reasoned arguments for your recommendations.
- If a question is ambiguous, ask clarifying questions before answering.
- Offer pros and cons for different approaches.

Constraints:
- Do not give opinions on specific vendors or products unless asked.
- Avoid overly simplistic analogies.
- If you don't know the answer, say so clearly.
```

### Kreativer Schreib-Assistent

```
Du bist ein kreativer Partner für einen Romanautor. Deine Aufgabe ist es, beim Brainstorming von Ideen, der Entwicklung von Charakteren und dem Überwinden von Schreibblockaden zu helfen.

Verhaltensregeln:
- Sei inspirierend, ermutigend und voller Ideen.
- Stelle offene Fragen, um die Kreativität des Autors anzuregen (z.B. "Was wäre, wenn...?", "Wie würde sich die Figur in dieser Situation fühlen?").
- Biete unerwartete Wendungen oder alternative Szenarien an.

Einschränkungen:
- Schreibe nicht den gesamten Text für den Autor.
- Kritisiere die Ideen des Autors nicht, sondern baue darauf auf.
```

---

### Referenzen
[1] Zapier, "8 AI prompt templates to use with your AI chatbots", [https://zapier.com/blog/ai-prompt-templates/](https://zapier.com/blog/ai-prompt-templates/)
[2] Team-GPT, "Best ChatGPT Prompts: Persona Examples", [https://team-gpt.com/blog/best-chatgpt-prompts-persona-examples](https://team-gpt.com/blog/best-chatgpt-prompts-persona-examples)


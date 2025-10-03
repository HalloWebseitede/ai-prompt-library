# AI Prompts für Textgenerierung

Textgenerierende AI-Modelle wie GPT-4, Claude 3 und Llama 3 sind zu unschätzbaren Werkzeugen für Autoren, Marketer, Studenten und viele andere geworden. Die Fähigkeit, einen guten Prompt zu formulieren – auch Prompt Engineering genannt – ist entscheidend, um qualitativ hochwertige, relevante und nuancierte Texte zu erhalten. Dieser Leitfaden fasst die wichtigsten Techniken und Strukturen zusammen.

## Grundlegende Prompt-Struktur für Texte

Eine universelle Struktur für Text-Prompts, die in den meisten Situationen funktioniert, ist das **R-A-F-T**-Modell, ergänzt um Kontext und Beispiele.

**[Rolle] + [Aufgabe] + [Format] + [Ton] + [Kontext/Beispiele]**

| Komponente | Beschreibung |
| --- | --- |
| **Rolle (Role)** | Weisen Sie der AI eine spezifische Rolle oder Persona zu (z.B. "Du bist ein erfahrener Marketing-Experte", "Du bist ein neutraler Wissenschaftsjournalist", "Du bist ein kreativer Storyteller"). Dies hilft der AI, den richtigen Stil und die richtige Perspektive einzunehmen. |
| **Aufgabe (Action)** | Beschreiben Sie klar und präzise, was die AI tun soll (z.B. "Schreibe einen Blogartikel", "Fasse diesen Text zusammen", "Erstelle eine Gliederung", "Brainstorme 10 Ideen für..."). |
| **Format (Format)** | Geben Sie das gewünschte Ausgabeformat an (z.B. "eine E-Mail", "eine Tabelle mit drei Spalten", "eine Liste mit Bullet Points", "ein Gedicht im Haiku-Format", "ein JSON-Objekt"). |
| **Ton (Tone)** | Definieren Sie den gewünschten Tonfall des Textes (z.B. "professionell und formell", "freundlich und umgangssprachlich", "humorvoll und witzig", "überzeugend und dringend"). |
| **Kontext/Beispiele** | Stellen Sie alle notwendigen Hintergrundinformationen, Daten oder Beispiele bereit. Sie können auch ein Beispiel für den gewünschten Stil oder die gewünschte Struktur geben ("Few-Shot Prompting"). |

## Best Practices für effektive Text-Prompts

Aus der Recherche [1, 2] ergeben sich folgende zentrale Empfehlungen:

1.  **Seien Sie explizit und geben Sie Anweisungen:** Sagen Sie der AI genau, was sie tun und was sie nicht tun soll. Beispiel: "Schreibe eine Zusammenfassung. Beginne nicht mit 'Dieser Text fasst zusammen...'. Konzentriere dich auf die wichtigsten drei Erkenntnisse."

2.  **Stellen Sie Kontext bereit:** Je mehr relevante Informationen die AI hat, desto besser wird das Ergebnis. Fügen Sie Hintergrundinformationen, Zielgruppendefinitionen oder Schlüsselbotschaften hinzu.

3.  **Verwenden Sie Vorlagen und Muster:** Für wiederkehrende Aufgaben können Sie feste Prompt-Vorlagen erstellen. Dies spart Zeit und sorgt für konsistente Ergebnisse.

4.  **Bitten Sie die AI, Fragen zu stellen (Cognitive Verifier Pattern):** Bei komplexen Aufgaben können Sie die AI anweisen, zuerst klärende Fragen zu stellen, bevor sie die eigentliche Aufgabe ausführt. Dies führt zu deutlich präziseren Ergebnissen [3].

5.  **Zerlegen Sie komplexe Aufgaben:** Statt die AI zu bitten, ein ganzes Buch zu schreiben, zerlegen Sie die Aufgabe in kleinere Schritte: Gliederung erstellen, erstes Kapitel schreiben, Charakterprofile entwickeln etc.

## Beispiel-Prompts

### Professionelle Kommunikation

*   **E-Mail an einen Kunden:**
    `Rolle: Erfahrener Account Manager
    Aufgabe: Schreibe eine E-Mail an unseren Kunden [Kundenname], um ihn über die Verzögerung des Projekts [Projektname] um eine Woche zu informieren.
    Format: Professionelle E-Mail.
    Ton: Empathisch, aber professionell und lösungsorientiert.
    Kontext: Die Verzögerung liegt an [Grund]. Wir haben bereits [Lösungsschritt] eingeleitet. Schlage einen kurzen Anruf vor, um die Details zu besprechen.`

*   **Zusammenfassung eines Meetings:**
    `Fasse das folgende Meeting-Transkript in drei Abschnitten zusammen: 1. Wichtigste Entscheidungen (als Bullet Points), 2. Offene Aktionspunkte mit zugewiesenen Personen, 3. Nächste Schritte. Der Ton sollte klar und prägnant sein.
    [Transkript hier einfügen]`

### Content-Erstellung

*   **Blogartikel-Gliederung:**
    `Rolle: SEO-Experte und Content-Stratege
    Aufgabe: Erstelle eine detaillierte Gliederung für einen Blogartikel zum Thema "Die Vorteile von Remote-Arbeit für kleine Unternehmen". Die Gliederung sollte eine Einleitung, mindestens 5 Hauptpunkte mit Unterpunkten und ein Fazit enthalten. Berücksichtige die Suchintention von Unternehmern.`

*   **Social-Media-Posts:**
    `Erstelle 3 Varianten für einen LinkedIn-Post, der unseren neuen Blogartikel bewirbt. Der Ton sollte professionell und ansprechend sein. Verwende relevante Hashtags.
    Thema des Artikels: [Thema]
    Link zum Artikel: [Link]`

### Kreatives Schreiben

*   **Story-Ideen brainstormen:**
    `Brainstorme 5 einzigartige Story-Ideen, die die Genres "Science-Fiction" und "Western" kombinieren. Jede Idee sollte einen kurzen Pitch (1-2 Sätze) und eine mögliche Hauptfigur enthalten.`

*   **Charakterbeschreibung:**
    `Erstelle eine detaillierte Charakterbeschreibung für einen mürrischen Privatdetektiv im Film-Noir-Stil. Beschreibe sein Aussehen, seine Gewohnheiten, seine Motivation und einen inneren Konflikt, mit dem er zu kämpfen hat.`

---

### Referenzen
[1] Grammarly, "How to Create Effective AI Prompts (With Examples)", [https://www.grammarly.com/blog/ai/generative-ai-prompts/](https://www.grammarly.com/blog/ai/generative-ai-prompts/)
[2] Harvard University, "Getting started with prompts for text-based Generative AI", [https://www.huit.harvard.edu/news/ai-prompts](https://www.huit.harvard.edu/news/ai-prompts)
[3] Zapier, "8 AI prompt templates to use with your AI chatbots", [https://zapier.com/blog/ai-prompt-templates/](https://zapier.com/blog/ai-prompt-templates/)


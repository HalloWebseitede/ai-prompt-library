# AI Prompts für Programmierung & Code

AI-Assistenten wie GitHub Copilot, ChatGPT und Claude sind zu unverzichtbaren Werkzeugen für Entwickler geworden. Sie können Code generieren, Fehler beheben, Konzepte erklären und vieles mehr. Die Qualität der Ergebnisse hängt jedoch direkt von der Qualität der Prompts ab. Ein gut formulierter Prompt kann den Unterschied zwischen einer nutzlosen und einer brillanten Antwort ausmachen.

## Grundlegende Prompt-Struktur für Programmierung

Eine effektive Struktur für Programmier-Prompts sollte immer die Programmiersprache, den Kontext und eine klare Aufgabenstellung enthalten.

**[Rolle/Experten-Level] + [Sprache/Framework] + [Aufgabe] + [Kontext/Code-Snippet] + [Anforderungen/Constraints]**

| Komponente | Beschreibung |
| --- | --- |
| **Rolle/Experten-Level** | Weisen Sie der AI eine Rolle zu, um den Stil und die Tiefe der Antwort zu steuern (z.B. "Act as a senior Python developer", "You are an expert in SQL database optimization"). |
| **Sprache/Framework** | Geben Sie immer die Programmiersprache, Bibliotheken oder Frameworks an (z.B. "in Python 3.11 with Pandas", "for a React component"). |
| **Aufgabe** | Beschreiben Sie die Aufgabe so präzise wie möglich (z.B. "Write a function", "Debug this error", "Explain this regular expression", "Refactor this code for better readability"). |
| **Kontext/Code-Snippet** | Fügen Sie den relevanten Code, Fehlermeldungen oder Datenstrukturen hinzu. Ohne Kontext kann die AI nur raten. |
| **Anforderungen/Constraints** | Definieren Sie spezifische Anforderungen an die Ausgabe (z.B. "The function must be pure and have no side effects", "Prioritize performance over readability", "Provide the answer in a single code block"). |

## Best Practices für effektive Programmier-Prompts

Die Recherche [1, 2] zeigt, dass folgende Praktiken zu besseren Ergebnissen führen:

1.  **Seien Sie hyper-spezifisch:** Statt "Schreibe Code, um eine Datei zu lesen", sagen Sie "Schreibe eine Python-Funktion, die eine CSV-Datei namens 'data.csv' mit Pandas liest und ein DataFrame zurückgibt."

2.  **Stellen Sie den kompletten Kontext bereit:** Fügen Sie nicht nur die fehlerhafte Zeile, sondern die gesamte Funktion oder Klasse sowie die vollständige Fehlermeldung (inklusive Traceback) hinzu.

3.  **Zerlegen Sie Probleme:** Bei komplexen Problemen, bitten Sie die AI nicht, die gesamte Anwendung zu schreiben. Bitten Sie sie stattdessen, eine Funktion, eine Klasse oder ein Modul zu erstellen. Bauen Sie die Lösung schrittweise auf.

4.  **Bitten Sie um Erklärungen:** Fordern Sie die AI auf, ihren Code zu erklären. "Explain the logic of this function step-by-step" hilft Ihnen, den Code zu verstehen und zu lernen.

5.  **Fordern Sie Alternativen an:** Wenn Sie mit einer Lösung nicht zufrieden sind, fragen Sie nach Alternativen. "Can you provide an alternative approach using functional programming concepts?"

## Beispiel-Prompts

### Code-Generierung

*   **Funktion schreiben:**
    `Act as a senior Python developer.
    Write a Python function named 'calculate_ema' that calculates the Exponential Moving Average (EMA) for a list of numbers.
    The function should accept two arguments: a list of floats ('data') and an integer ('span').
    It should return a list of floats representing the EMA values.
    Include a docstring explaining the function.`

*   **API-Endpunkt erstellen (Flask):**
    `Create a complete Flask API endpoint in Python.
    The endpoint should be at the route '/users/<int:user_id>'.
    It should handle GET requests.
    When a request is received, it should query a hypothetical database for the user with the given ID and return the user's data (id, name, email) as a JSON object.
    Assume a function 'get_user_from_db(user_id)' exists.`

### Debugging

*   **Fehler beheben:**
    `I'm getting a 'TypeError' in my JavaScript code when trying to map over an array.
    Here is the full error message:
    [Paste full error message here]
    Here is the React component code:
    [Paste your component code here]
    My goal is to render a list of items. Can you explain why this error is happening and how to fix it?`

### Code-Verständnis & Refactoring

*   **Code erklären:**
    `Explain the following Python code snippet, which uses list comprehension and a lambda function. Describe what it does and how it works step-by-step.
    [code_snippet]`

*   **Code refaktorisieren:**
    `Refactor the following Python code to be more efficient and Pythonic. The current code uses a for-loop to create a new list. Can you rewrite it using list comprehension or other more efficient methods?
    [for-loop code snippet]`

*   **Best Practices anwenden:**
    `Review this Java method. Does it follow best practices regarding exception handling and resource management? If not, please rewrite it and explain the improvements.
    [Java method code]`

---

### Referenzen
[1] LearnPrompt.org, "31 Powerful ChatGPT Prompts for Coding", [https://www.learnprompt.org/chat-gpt-prompts-for-coding/](https://www.learnprompt.org/chat-gpt-prompts-for-coding/)
[2] GitHub, "Awesome Claude Prompts", [https://github.com/langgptai/awesome-claude-prompts](https://github.com/langgptai/awesome-claude-prompts)


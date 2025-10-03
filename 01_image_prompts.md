# AI Prompts für Bildgenerierung

Die Generierung von Bildern mittels künstlicher Intelligenz hat sich zu einem mächtigen Werkzeug für Künstler, Designer und Kreative entwickelt. Die Qualität der erzeugten Bilder hängt jedoch maßgeblich von der Präzision und dem Detailgrad der verwendeten Prompts ab. In diesem Dokument werden grundlegende Strukturen, Best Practices und konkrete Beispiele für die Erstellung effektiver Bild-Prompts vorgestellt.

## Grundlegende Prompt-Struktur

Eine bewährte Grundstruktur für Bild-Prompts, die von vielen Modellen wie DALL-E, Midjourney oder Stable Diffusion gut interpretiert werden kann, folgt diesem Schema:

**[Motiv] + [Stil] + [Details] + [Komposition/Kamera] + [Technische Parameter]**

| Komponente              | Beschreibung                                                                                                                                |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **Motiv (Subject)**     | Das zentrale Objekt oder die zentrale Figur des Bildes (z.B. "ein alter Zauberer", "eine futuristische Stadt").                               |
| **Stil (Style)**        | Der künstlerische Stil, in dem das Bild generiert werden soll (z.B. "im Stil von Van Gogh", "Cyberpunk", "Fotorealistisch", "Aquarell"). |
| **Details**             | Spezifische Merkmale des Motivs oder der Umgebung (z.B. "mit einem langen weißen Bart", "leuchtende Neonreklamen", "goldene Rüstung"). |
| **Komposition/Kamera**  | Anweisungen zur Perspektive, zum Bildausschnitt und zur Beleuchtung (z.B. "Nahaufnahme", "Weitwinkel", "dramatische Beleuchtung").        |
| **Technische Parameter**| Modell-spezifische Befehle zur Steuerung von Aspektverhältnis, Auflösung etc. (z.B. `--ar 16:9`, `--hd`).                                     |

## Best Practices für effektive Bild-Prompts

Basierend auf der Analyse verschiedener Quellen [1, 2] lassen sich folgende Best Practices ableiten:

1.  **Seien Sie spezifisch und beschreibend:** Je mehr Details Sie liefern, desto genauer kann die AI Ihre Vision umsetzen. Statt "ein Auto" ist "ein roter 1960er Ford Mustang Cabrio, der bei Sonnenuntergang eine Küstenstraße entlangfährt" deutlich effektiver.

2.  **Verwenden Sie beschreibende Adjektive:** Wörter wie "lebendig", "düster", "mystisch", "episch" oder "minimalistisch" helfen der AI, die gewünschte Stimmung zu treffen.

3.  **Definieren Sie die Beleuchtung:** Die Lichtstimmung ist entscheidend für die Atmosphäre. Nutzen Sie Begriffe wie "weiches, diffuses Licht", "goldene Stunde", "dramatisches Gegenlicht" oder "Neonlicht".

4.  **Geben Sie den künstlerischen Stil an:** Nennen Sie konkrete Künstler ("im Stil von Salvador Dalí"), Kunstrichtungen ("Impressionismus", "Surrealismus") oder visuelle Stile ("Cyberpunk", "Steampunk", "Art Deco").

5.  **Bestimmen Sie die Komposition:** Geben Sie Anweisungen zur Kameraperspektive und zum Bildausschnitt. Beispiele sind "Porträtfoto", "Landschaftsaufnahme", "Vogelperspektive", "Nahaufnahme des Gesichts".

6.  **Kombinieren Sie Konzepte:** Scheuen Sie sich nicht, unerwartete Elemente zu kombinieren, um kreative und einzigartige Ergebnisse zu erzielen (z.B. "ein Astronaut, der auf einem Pferd durch ein Blumenfeld reitet").

## Beispiel-Prompts

### Fotorealismus

*   `portrait photo of a asia old warrior chief, tribal panther make up, blue on red, side profile, looking away, serious eyes, 50mm portrait photography, hard rim lighting photography`
*   `ultrarealistic, (native american old woman) portrait, cinematic lighting, award winning photo, no color, 80mm lense`
*   `a vibrant professional studio portrait photography of a young, pale, goth, attractive, friendly, casual, delightful, intricate, gorgeous, female, piercing green eyes, wears a gold ankh necklace, femme fatale, nouveau, curated collection, annie leibovitz, nikon, award winning, breathtaking, groundbreaking, superb, outstanding, lensculture portrait awards, photoshopped, dramatic lighting, 8k, hi res`

### Konzeptkunst & Fantasy

*   `A breathtaking fantasy landscape with a floating castle in the clouds, waterfalls cascading into a lush valley, and mythical creatures flying in the sky, digital painting, concept art, epic, highly detailed, by Greg Rutkowski.`
*   `The interior of a magical library in a giant tree, with glowing books, winding staircases, and shafts of light filtering through the leaves, fantasy, intricate, cinematic lighting, ArtStation.`
*   `A lone knight in shining armor standing on a cliff overlooking a stormy sea, holding a glowing sword, dramatic, atmospheric, oil painting, by Frank Frazetta.`

### Architektur & Szenerie

*   `A futuristic cyberpunk city street at night, filled with neon signs, flying vehicles, and diverse crowds, Blade Runner aesthetic, cinematic, photorealistic, 8K.`
*   `A serene Japanese zen garden with a koi pond, cherry blossom trees, and a traditional pagoda in the background, soft morning light, peaceful, realistic photo.`
*   `An elaborate art deco lobby of a grand hotel, with geometric patterns, gold accents, and luxurious furniture, symmetrical, elegant, vintage style.`

---

### Referenzen
[1] invideo.io, "80+ AI Image Prompts for Effortless Visual Creation", [https://invideo.io/blog/ai-image-prompts/](https://invideo.io/blog/ai-image-prompts/)
[2] Metaverse Post, "Best 100+ Stable Diffusion Prompts", [https://mpost.io/best-100-stable-diffusion-prompts-the-most-beautiful-ai-text-to-image-prompts/](https://mpost.io/best-100-stable-diffusion-prompts-the-most-beautiful-ai-text-to-image-prompts/)


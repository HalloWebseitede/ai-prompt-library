# AI Prompts für Videogenerierung

Die Erstellung von Videos mit künstlicher Intelligenz (Text-to-Video) ist ein sich schnell entwickelndes Feld. Modelle wie Sora, Runway Gen-3 und Kling ermöglichen es, aus reinen Textbeschreibungen dynamische Videoszenen zu generieren. Effektive Prompts sind hierbei der Schlüssel, um die AI präzise zu steuern und die gewünschten visuellen Ergebnisse zu erzielen.

## Grundlegende Prompt-Struktur für Videos

Ähnlich wie bei der Bildgenerierung profitieren auch Video-Prompts von einer strukturierten Herangehensweise. Eine gute Struktur umfasst die Beschreibung der Szene, der Handlung und der filmischen Gestaltung.

**[Szene/Umgebung] + [Subjekt(e) und Aussehen] + [Handlung/Bewegung] + [Kamerastil/Aufnahme] + [Visueller Stil]**

| Komponente                | Beschreibung                                                                                                                                                           |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Szene/Umgebung**        | Wo findet die Handlung statt? (z.B. "Eine belebte Straße in Tokio bei Nacht", "Ein ruhiger Wald im Nebel").                                                              |
| **Subjekt(e) und Aussehen** | Wer oder was ist in der Szene zu sehen? (z.B. "Eine Frau mit rotem Mantel", "Ein Roboterhund, der mit einem Ball spielt").                                                |
| **Handlung/Bewegung**     | Was passiert in der Szene? Beschreiben Sie die Aktionen und Bewegungen präzise (z.B. "geht langsam durch den Regen", "springt freudig in die Luft").                   |
| **Kamerastil/Aufnahme**   | Wie wird die Szene gefilmt? (z.B. "Langsamer Kameraschwenk", "Handkamera-Aufnahme", "Drohnenflug über die Landschaft", "Extreme Nahaufnahme").                            |
| **Visueller Stil**        | Der ästhetische Look des Videos (z.B. "Kinoreif, 35mm-Filmkorn", "Hochglanz-Werbespot", "Vintage-Super-8-Film", "Anime-Stil").                                            |

## Best Practices für effektive Video-Prompts

Die Recherche [1, 2] zeigt, dass folgende Praktiken zu besseren Ergebnissen führen:

1.  **Beschreiben Sie Bewegungen klar:** Video ist Bewegung. Seien Sie explizit, wie sich Subjekte und die Kamera bewegen. Verwenden Sie aktive Verben (z.B. "sprintet", "gleitet", "fällt").

2.  **Denken Sie in Szenen, nicht nur in Bildern:** Ein guter Video-Prompt beschreibt einen kurzen Handlungsablauf. Definieren Sie einen Anfang, eine Mitte und ein Ende für die kurze Sequenz.

3.  **Spezifizieren Sie die Kamerabewegung:** Dies ist einer der wichtigsten Unterschiede zur Bildgenerierung. Begriffe wie "tracking shot" (Verfolgungsschuss), "dolly zoom", "pan left/right" (Schwenk links/rechts) oder "crane shot" (Kranfahrt) geben der AI klare filmische Anweisungen.

4.  **Definieren Sie die Stimmung und Atmosphäre:** Nutzen Sie Beschreibungen für Wetter, Tageszeit und Beleuchtung, um die gewünschte Stimmung zu erzeugen (z.B. "düstere, regnerische Nacht", "sonniger Nachmittag", "magische Dämmerung").

5.  **Halten Sie es (zuerst) einfach:** Komplexe Szenen mit vielen interagierenden Elementen sind für aktuelle Modelle noch schwierig. Beginnen Sie mit einem klaren Fokus auf ein Subjekt und eine Handlung. Fügen Sie dann schrittweise Komplexität hinzu.

## Beispiel-Prompts

### Filmische Szenen

*   `Slow tracking shot of a weathered cobblestone street lined with medieval half-timbered houses. The morning fog is beginning to lift, revealing intricate details on the architecture. Cinematic, moody, 4K.`
*   `A woman with neatly combed grey hair stands behind a colorful birthday cake with numerous candles at a wood dining table. The shot is a close-up, showing her gentle smile as she looks at the cake. The lighting is warm and intimate.` (Adaptiert von Sora-Beispiel [3])
*   `Drone shot flying over a spectacular, giant wave that is breaking on a beach. A surfer is skillfully riding the wave. The water is a deep turquoise blue. Golden hour lighting.`

### Action & Bewegung

*   `A dog sprints gleefully across the beach and catches a ball in the air. The action is captured in slow motion, highlighting the dog's excitement and athleticism. Shot on a GoPro, dynamic and immersive.`
*   `Handheld shot following a person running through a dense, green jungle. Shafts of sunlight break through the canopy. The feeling is urgent and adventurous.`
*   `A futuristic car speeding down a neon-lit highway in a cyberpunk city. The camera is mounted low to the ground, emphasizing the sense of speed. Lens flares and motion blur.`

### Visuelle Stile

*   `A beautiful blooming flower, time-lapse, macro photography, studio light, vibrant colors.`
*   `A cup of coffee on a wooden table, with steam gently rising. The background is a cozy, out-of-focus café. Shot in the style of a vintage photograph, with warm tones and film grain.`
*   `A group of friends laughing around a campfire at night. The scene is animated in a classic 2D cartoon style, with simple lines and expressive characters.`

---

### Referenzen
[1] RunwayML, "Gen-3 Alpha Prompting Guide", [https://help.runwayml.com/hc/en-us/articles/30586818553107-Gen-3-Alpha-Prompting-Guide](https://help.runwayml.com/hc/en-us/articles/30586818553107-Gen-3-Alpha-Prompting-Guide)
[2] Adobe, "Writing effective text prompts for video generation", [https://helpx.adobe.com/firefly/web/work-with-audio-and-video/work-with-video/writing-effective-text-prompts-for-video-generation.html](https://helpx.adobe.com/firefly/web/work-with-audio-and-video/work-with-video/writing-effective-text-prompts-for-video-generation.html)
[3] Filmart.ai, "Master Sora Prompts: 6 steps Guide to Perfect AI Videos", [https://filmart.ai/guide-to-sora-prompts/](https://filmart.ai/guide-to-sora-prompts/)


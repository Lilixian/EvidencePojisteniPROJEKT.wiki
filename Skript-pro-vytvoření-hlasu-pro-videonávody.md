### Skript vytvoření hlasu pro videonávody

***

```markdown
```python
import asyncio
import edge_tts
import soundfile as sf
import numpy as np
import os

# Seznam částí textu a odpovídajících délek pauz v milisekundách
segments = [
    ("Export faktur se  nachází v  hlavním menu aplikace vlevo.", 270),
    ("Přehled fakturací pro export obsahuje provedené fakturace. Stačí požadovanou fakturu označit k exportu a kliknout na tlačítko exportovat.", 100),
    ("V tuto chvíli se faktura přemístila do sekce hotové exporty a je připravená ke stáhnutí v .zip souboru pro Vaši účetní. ", 270),
    ("Tím je práce definitivně uzavřena a máte jistotu, že jste svému zákazníkovi nezapomněli nic vyfakturovat 
      a účetní bude mít radost, jak pěkné doklady dostane k dispozici pro účetní zpracování.", 50),
    

    # Přidej další segmenty podle potřeby
]

# Funkce pro generování segmentu textu na řeč
async def generate_segment(text, filename):
    communicate = edge_tts.Communicate(text, "cs-CZ-AntoninNeural", rate="-12%")
    await communicate.save(filename)

# Funkce pro vytvoření pauzy ve formátu WAV (náhrada za pydub AudioSegment)
def create_silence(duration_ms):
    # Délka pauzy v sekundách
    duration_sec = duration_ms / 1000.0
    # Generování pole nulových hodnot (ticha) - mono zvuk
    silence = np.zeros(int(duration_sec * 44100))  # 44100 Hz (standardní vzorkovací frekvence)
    return silence

async def main():
    audio_segments = []
    for idx, (text, pause_duration) in enumerate(segments):
        filename = f"segment_{idx}.mp3"
        await generate_segment(text, filename)

        # Načtení souboru WAV (generovaného text-to-speech)
        audio, samplerate = sf.read(filename)
        audio_segments.append(audio)

        # Vytvoření a přidání pauzy
        pause = create_silence(pause_duration)
        audio_segments.append(pause)

        # Odstranění dočasného souboru
        os.remove(filename)

    # Spojení všech segmentů do jednoho audio souboru
    final_audio = np.concatenate(audio_segments)

    # Uložení do výsledného souboru
    sf.write("export.mp3", final_audio, samplerate)
    print("Vygenerováno: export.mp3")

if __name__ == "__main__":
    asyncio.run(main())

```

***

V Terminálu při novém spuštění zadat cestu ke složce:
 
   _cd "C:\Users\...\Projekt1_cz"_ 

-> poté příkaz pro uložení výstupu do dané složky: 

   _py projekt.py_



**CZ hlas:**

   - cs-CZ-AntoninNeural


**ENG hlas:**

   - communicate = edge_tts.Communicate(text, "en-US-GuyNeural", rate="-12%")

Alternativní anglické hlasy:

       - en-US-GuyNeural – muž, americká angličtina

       - en-US-JennyNeural – žena, americká angličtina

       - en-GB-RyanNeural – muž, britská angličtina

       - en-GB-SoniaNeural – žena, britská angličtina


**DE hlas:**

   - communicate = edge_tts.Communicate(text, "de-DE-KatjaNeural", rate="-12%")

Alternativní německé hlasy:

       - de-DE-ConradNeural – mužský hlas

       - de-DE-KatjaNeural – ženský hlas





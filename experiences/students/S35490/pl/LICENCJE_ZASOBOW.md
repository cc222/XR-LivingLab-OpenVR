[English version](../en/ASSETS_LICENSE.md)

# Rejestr zasobów

Scena 3D (pokój, meble, narzędzia, słoik, lampa), dzieła i wszystkie faktury są generowane w `main.py` (siatki w Pythonie, shadery GLSL). Projekt nie zawiera plików modeli ani tekstur.

| Plik | Autor | Adres źródła | Dokładna licencja | Uznanie autorstwa | Czy wolno redystrybuować? | Zmiany |
|---|---|---|---|---|---|---|
| sounds/olowek.wav | Joseph Sardin (BigSoundBank), nr 0221 „Pencil #1” | https://bigsoundbank.com/pencil-s0221.html | CC0 | niewymagane; podano dobrowolnie | tak | całość (32,6 s); filtr 70 Hz, wyrównanie głośności, łagodne spłaszczenie szczytów, wejście i wyjście z ciszy (tools/prepare_recordings.py) |
| sounds/pedzel.wav | Joseph Sardin (BigSoundBank), nr 1106 „Brush on wood” | https://bigsoundbank.com/brush-on-wood-s1106.html | CC0 | niewymagane; podano dobrowolnie | tak | całość (12,7 s); jak wyżej |
| sounds/woda.wav | Joseph Sardin (BigSoundBank), nr 0651 „Stir in water #2” | https://bigsoundbank.com/stir-in-water-2-s0651.html | CC0 | niewymagane; podano dobrowolnie | tak | całość (34,0 s); jak wyżej, wzmocnienie ok. 2,8× |
| sounds/paleta.wav | Joseph Sardin (BigSoundBank), nr 0686 „Yoghurt pot” | https://bigsoundbank.com/yoghurt-pot-s0686.html | CC0 | niewymagane; podano dobrowolnie | tak | fragment 30 s od 6,5 s; jak wyżej, wzmocnienie ok. 4,9× |
| fonts/Cinzel-Regular.ttf | The Cinzel Project Authors (Natanael Gama) | https://github.com/NDISCOVER/Cinzel | SIL OFL 1.1 (fonts/OFL-Cinzel.txt) | zachować notę o prawach i licencji (dołączona) | tak, z licencją; nie sprzedawać samej czcionki | brak |
| fonts/EBGaramond-Medium.ttf | The EB Garamond Project Authors | https://github.com/octaviopardo/EBGaramond12 | SIL OFL 1.1 (fonts/OFL-EBGaramond.txt) | jak wyżej | tak, z licencją | brak |
| sounds/pokoj.wav, sounds/misa.wav | Laura | wygenerowano przez tools/generate_sounds.py (filtrowany szum i tony sinusoidalne, bez próbek) | GPL-3.0 | Laura | tak | – |
| podglad.png | Laura | zrzut ekranu z działającego doświadczenia (ze znakiem „Powered by Vizard” licencji Free) | GPL-3.0 | Laura | tak | – |

Licencję CC0 sprawdzono na stronach źródłowych 9.12.2026. Oryginalnych nagrań nie ma w projekcie; `tools/prepare_recordings.py` odtwarza z nich pliki projektu. Tylko „Pencil #1” dokładnie odpowiada czynności widocznej w scenie; pozostałe trzy to przybliżenia czekające na odsłuch.

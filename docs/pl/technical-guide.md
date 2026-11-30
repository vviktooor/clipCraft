<p><a href="../technical-guide.md"><img alt="English" src="https://img.shields.io/badge/English-526077?style=flat-square"></a>&nbsp;<img alt="Polski" src="https://img.shields.io/badge/Polski-20C9B0?style=flat-square"></p>

# Instrukcja techniczna: clipCraft

Autor: WR · [Powrót do README](../../README.pl.md)

## Architektura i zależności

| Moduł | Rola |
|---|---|
| `clipcraft/chapters.py` | `split_into_chapters()`: całe zdania do zadanej długości |
| `clipcraft/config.py` | `Settings.from_env()`: klucze i ścieżki ze środowiska; `missing()` wypisuje, czego brakuje wybranym krokom |
| `clipcraft/pipeline.py` | Kroki: `generate_images` (OpenAI `dall-e-3`), `generate_voices` (TikTok TTS), `generate_video` (moviepy, 30 kl./s, H.264/AAC), `add_subtitles` (SRT z AssemblyAI + napisy ImageMagick) |
| `clipcraft/tiktokvoice.py` | Klient TTS zaadaptowany z TikTok-Voice-TTS autorstwa GiorDior (podziękowania w pliku) |
| `clipcraft/gui.py` | Okno CustomTkinter; kroki działają w osobnym wątku |
| `clipcraft/i18n.py`, `locales/` | Teksty EN/PL; `APP_LANG`, potem ustawienia systemu, na końcu angielski |

Ciężkie biblioteki są importowane wewnątrz kroków, więc GUI i testy startują bez nich.

## API, baza danych, integracje, bezpieczeństwo

- Zewnętrzne API: OpenAI Images (`OPENAI_API_KEY`), transkrypcja AssemblyAI (`ASSEMBLYAI_API_KEY`), publiczne endpointy TikTok TTS z `tiktokvoice.py` (bez klucza, usługa zewnętrzna, bez gwarancji dostępności).
- Brak bazy danych; wynikiem są pliki w wybranym folderze.
- Bezpieczeństwo: klucze tylko ze środowiska (`.env.example` podaje nazwy), nigdy nie są pokazywane w UI ani zapisywane w logach; `.env` jest w `.gitignore`. Tekst scenariusza jest wysyłany do OpenAI, AssemblyAI i usługi TTS.

## Testy, utrzymanie i diagnostyka

```bash
ruff check . && ruff format --check .
python3 -m unittest discover -s tests
python3 .github/wr/repo_check.py .
```

- `tests/test_chapters.py`: dzielenie na zdania i limity długości.
- `tests/test_config.py`: ustawienia ze środowiska i wykrywanie brakujących kluczy.
- Kroki z API nie mają testów automatycznych (wymagają płatnych kluczy); sprawdzaj je ręcznie krótkim scenariuszem.

---

Dokument jest aktualizowany przy każdym wydaniu.

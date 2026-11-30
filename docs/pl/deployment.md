<p><a href="../deployment.md"><img alt="English" src="https://img.shields.io/badge/English-526077?style=flat-square"></a>&nbsp;<img alt="Polski" src="https://img.shields.io/badge/Polski-20C9B0?style=flat-square"></p>

# Wdrożenie: clipCraft

Autor: WR · [Powrót do README](../../README.pl.md)

## Wymagania i zależności

- Python 3.10 lub nowszy z Tkinter.
- Pakiety Pythona z `requirements.txt` (`customtkinter`, `moviepy` 1.0.3, `openai`, `assemblyai`, `requests`, `pillow`).
- ImageMagick (`magick` lub `convert`) do napisów; FFmpeg instaluje `moviepy` (`imageio-ffmpeg`).
- Dostęp do sieci: API OpenAI (obrazy, `dall-e-3`), AssemblyAI (transkrypcja do napisów), publiczny endpoint TikTok TTS (lektor).
- Klucze API: `OPENAI_API_KEY` do obrazów, `ASSEMBLYAI_API_KEY` do napisów. Korzystanie z obu API jest płatne na Twoich kontach.

## Instalacja, konfiguracja, weryfikacja i rollback

```bash
git clone https://github.com/vviktooor/clipCraft.git
cd clipCraft
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # uzupełnij klucze i wczytaj je do powłoki
export OPENAI_API_KEY=... ASSEMBLYAI_API_KEY=...
python3 -m clipcraft
```

Zmienne opcjonalne: `IMAGEMAGICK_BINARY` (ścieżka do `magick`, gdy nie ma go w `PATH`), `SUBTITLE_FONT` (domyślnie `Poppins-Bold`), `APP_LANG` (`en` albo `pl`).

Weryfikacja: okno się otwiera; ze scenariuszem z dwóch zdań i zaznaczonym tylko krokiem **Głos i wideo** (bez kluczy) w folderze wyjściowym powstają `voices/` i `complete_clip.mp4`.
Rollback: przełącz się na poprzedni tag lub commit i zainstaluj ponownie `requirements.txt`. Wygenerowane klipy zostają w swoich folderach.

## Zdrowie usług i diagnostyka

- *Brakujące ustawienia: OPENAI_API_KEY*: zaznaczony krok potrzebuje klucza, którego nie ma w środowisku.
- Napisy kończą się błędem ImageMagick: ustaw `IMAGEMAGICK_BINARY` na pełną ścieżkę do `magick`; w Linuksie zezwól na renderowanie tekstu w `policy.xml` ImageMagick.
- Lektor nie działa: publiczny endpoint TikTok TTS to usługa zewnętrzna, może być niedostępny lub limitowany; spróbuj później.
- Postęp i błędy są widoczne w oknie i w loggerze `clipcraft`; klucze nigdy nie trafiają do logów.

---

Dokument jest aktualizowany przy każdym wydaniu.

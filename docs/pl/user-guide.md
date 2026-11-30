<p><a href="../user-guide.md"><img alt="English" src="https://img.shields.io/badge/English-526077?style=flat-square"></a>&nbsp;<img alt="Polski" src="https://img.shields.io/badge/Polski-20C9B0?style=flat-square"></p>

# Instrukcja użytkownika: clipCraft

Autor: WR · [Powrót do README](../../README.pl.md)

## Role i dostęp

Jeden lokalny użytkownik. Klucze API są pobierane wyłącznie ze zmiennych środowiskowych i nigdy nie są wpisywane w oknie.

## Scenariusze krok po kroku

1. Wklej historię w pole **Scenariusz**.
2. Wybierz **Folder wyjściowy**, **Rozmiar obrazu** (`1024x1792` pionowo, `1024x1024`, `1792x1024`), **Długość rozdziału (znaki)** i **Głos lektora**.
3. Zaznacz **Kroki**: **Generuj obrazy**, **Głos i wideo**, **Napisy**.
4. Kliknij **Utwórz klip**. Linia statusu pokazuje krok i postęp (np. *Trwa: obrazy (2/5)*).
5. Po komunikacie *Gotowe* otwórz folder wyjściowy: `images/image_N.png`, `voices/chapterN.mp3`, `complete_clip.mp4` i `complete_clip_subtitles_<czas>.mp4`.

Scenariusz jest dzielony na całe zdania do zadanej długości; każdy rozdział to jeden obraz i jeden plik z głosem.

## Obsługa błędów i FAQ

- *Najpierw wklej scenariusz.*: pole scenariusza jest puste.
- *Długość rozdziału musi być liczbą całkowitą większą od 0.*: popraw długość rozdziału.
- *Brakujące ustawienia: …*: ustaw wskazaną zmienną środowiskową i uruchom aplikację ponownie.
- *Krok … nie powiódł się: …*: wskazany krok się zatrzymał (sieć, limit API, ImageMagick); pliki z wcześniejszych kroków zostają.
- **Czy da się zrobić klip bez płatnych API?** Tak: zaznacz tylko **Głos i wideo** i wrzuć własne `image_1.png`, `image_2.png` … do `images/`.

---

Dokument jest aktualizowany przy każdym wydaniu.

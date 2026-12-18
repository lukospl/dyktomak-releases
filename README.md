<div align="center">

<img src="assets/app-icon.png" width="128" height="128" alt="Dyktomak" />

# Dyktomak

**Lokalne, prywatne dyktowanie głosowe po polsku z inteligentną korektą AI dla macOS.**

Naciśnij skrót, mów naturalnie — Dyktomak usuwa zawahania, dopasowuje styl do aktywnej aplikacji i wkleja gotowy tekst w miejscu kursora. W 100% offline, bez chmury i bez abonamentu.

<p>
  <a href="https://github.com/lukospl/dyktomak-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/lukospl/dyktomak-releases?style=flat-square&label=wersja&color=18181B" alt="Najnowsza wersja" />
  </a>
  <img src="https://img.shields.io/badge/macOS-14%20Sonoma%2B-18181B?style=flat-square&logo=apple&logoColor=white" alt="macOS 14 Sonoma+" />
  <img src="https://img.shields.io/badge/Apple%20Silicon-M1%E2%80%93M4%2B-18181B?style=flat-square" alt="Apple Silicon M1–M4+" />
  <img src="https://img.shields.io/badge/prywatno%C5%9B%C4%87-100%25%20offline-16A34A?style=flat-square" alt="100% offline" />
  <img src="https://img.shields.io/badge/Apple-podpisana%20i%20po%C5%9Bwiadczona-2563EB?style=flat-square&logo=apple&logoColor=white" alt="Podpisana i poświadczona przez Apple" />
</p>

<p>
  <a href="https://github.com/lukospl/dyktomak-releases/releases/latest">
    <img src="https://img.shields.io/badge/Pobierz%20Dyktomak%20dla%20macOS-Najnowsze%20wydanie-FF3B30?style=for-the-badge&logo=apple&logoColor=white" alt="Pobierz Dyktomak dla macOS" />
  </a>
</p>

<p>
  <a href="#co-potrafi-dyktomak">Co potrafi</a> ·
  <a href="#5-stylów-dopasowanych-do-aplikacji">Style tekstu</a> ·
  <a href="#instalacja-w-3-krokach">Instalacja</a> ·
  <a href="#wymagania">Wymagania</a> ·
  <a href="#najczęstsze-pytania">FAQ</a> ·
  <a href="#zgłaszanie-błędów-i-licencja">Zgłoś błąd</a>
</p>

</div>

---

## Co potrafi Dyktomak

- **100% prywatności i pracy offline** — cała transkrypcja oraz korekta AI działają wyłącznie na Twoim Macu. Zero chmury, zero kont, zero abonamentów i zero zapisywanych plików audio.
- **Świetna polszczyzna i terminologia techniczna** — radzi sobie z naturalną polską mową mieszaną z angielskimi nazwami narzędzi, produktów czy kodu, korzystając z kontekstu aktywnego okna oraz Twojego własnego słownika.
- **Inteligentna korekta w locie** — usuwa zawahania, powtórzenia i falstarty, stawia poprawną interpunkcję i dba o wielkie litery, zachowując 100% sensu i faktów.
- **5 automatycznych stylów tekstu** — sam rozpoznaje, czy piszesz na komunikatorze, w poczcie, notatniku czy edytorze kodu, i dopasowuje formatowanie do aplikacji.
- **Dyskretna praca w tle** — mieszka na pasku menu, podczas mówienia pokazuje lekki pływający wskaźnik nagrywania (z szybkim przełącznikiem stylu), a po wklejeniu tekstu oddaje zawartość Twojego schowka.
- **Historia z podglądem innego stylu** — przechowuje wyłącznie tekstową historię dyktowań i pozwala jednym kliknięciem podejrzeć dowolny wpis w innym stylu formatowania.
- **Automatyczne aktualizacje** — od wersji `0.6.0` kolejne poprawki i nowości instalują się jednym kliknięciem prosto z poziomu aplikacji.

---

## 5 stylów dopasowanych do aplikacji

| Styl | Kiedy się sprawdza | Mówisz | Dyktomak wkleja |
| :--- | :--- | :--- | :--- |
| **Czysty** | Ogólne pisanie, dokumenty, przeglądarka | *„yyy no więc chciałem powiedzieć że w piątek eee nie w czwartek mamy przegląd projektu i trzeba przygotować wyniki”* | W czwartek mamy przegląd projektu i trzeba przygotować wyniki. |
| **E-mail i dokument** | Poczta, dłuższa korespondencja | *„dzień dobry przesyłam krótkie podsumowanie po pierwsze domknęliśmy testy po drugie musimy jeszcze wysłać wersję do klienta”* | Dzień dobry,<br><br>przesyłam krótkie podsumowanie:<br>- domknęliśmy testy,<br>- musimy jeszcze wysłać wersję do klienta. |
| **Czat** | Slack, Wiadomości, Discord, Teams | *„hej będę za piętnaście minut na miejscu”* | Hej, będę za 15 minut na miejscu |
| **Zwięzła notatka** | Notatki, szybkie listy zadań | *„no więc tak musimy jutro rano zaktualizować certyfikat potem sprawdzić logi na serwerze i jeszcze napisać do Marka”* | - Zaktualizować certyfikat jutro rano<br>- Sprawdzić logi na serwerze<br>- Napisać do Marka |
| **Kod i terminal** | Edytory kodu, terminal, prompty | *„otwórz plik daemon kropka py i uruchom pytest z flagą minus q oraz sprawdź funkcję resolve profile”* | Otwórz plik `daemon.py`, uruchom `pytest` z flagą `-q` oraz sprawdź funkcję `resolve_profile`. |

> **Dopasowanie pod siebie:** Styl wybiera się automatycznie dla aktywnej aplikacji, ale możesz go przełączyć na żywo w trakcie nagrywania albo dopisać własne reguły formatowania w ustawieniach profili.

---

## Instalacja w 3 krokach

1. Wejdź na stronę **[Najnowsze wydanie](https://github.com/lukospl/dyktomak-releases/releases/latest)** i pobierz plik instalacyjny `Dyktomak-…-macos-arm64.dmg`.
2. Otwórz pobrany obraz i przeciągnij ikonę **Dyktomak** do folderu **Aplikacje**.
3. Uruchom **Dyktomak** z folderu **Aplikacje** — krótki, 3-krokowy kreator poprowadzi Cię przez nadanie uprawnień (*Dostępność* i *Mikrofon*), wybór skrótu klawiszowego (domyślnie `Prawy ⌘`) oraz jednorazowe pobranie lokalnych modeli AI.

> [!TIP]
> **Jak dyktować na co dzień:** Ustaw kursor w dowolnym polu tekstowym, naciśnij `Prawy ⌘`, powiedz to, co chcesz napisać, i naciśnij `Prawy ⌘` ponownie — gotowy tekst pojawi się w miejscu kursora. W **Ustawieniach** możesz też przełączyć skrót w tryb przytrzymania klawisza.

### Automatyczne aktualizacje

Od wersji `0.6.0` Dyktomak sam sprawdza dostępność nowych wersji i dyskretnie informuje o nich na górnym pasku oraz w oknie aplikacji. Aktualizacje instalują się jednym kliknięciem w postaci małych łatek różnicowych — bez ręcznego pobierania kolejnych plików `.dmg`. Możesz też sprawdzić aktualizacje w dowolnej chwili z paska menu (*Sprawdź aktualizacje…*).

---

## Wymagania

- **Komputer:** Mac z procesorem **Apple Silicon** (`M1` / `M2` / `M3` / `M4` lub nowszy).
- **System:** **macOS 14 Sonoma** lub nowszy.
- **Miejsce na dysku:** ok. `400 MB` na aplikację oraz jednorazowe pobranie lokalnych modeli AI (ok. `4 GB` dla Maców z `16 GB` RAM lub ok. `6,5 GB` dla Maców z `24 GB` RAM i więcej; przy samej transkrypcji bez korekty AI wystarczy ok. `1,6 GB`).
- **Uprawnienia:** *Mikrofon* (nagrywanie głosu) oraz *Dostępność* (globalny skrót klawiszowy i wklejanie tekstu).

---

## Najczęstsze pytania

<details>
<summary><strong>Czy moje nagrania albo teksty są gdzieś wysyłane?</strong></summary>

Nie. Zarówno rozpoznawanie mowy, jak i korekta AI działają w 100% lokalnie na Twoim Macu. Aplikacja nie wysyła nagrań do chmury i nie zapisuje plików audio na dysku. Połączenie z internetem jest używane wyłącznie do jednorazowego pobrania modeli oraz sprawdzania aktualizacji.

</details>

<details>
<summary><strong>Czy muszę omijać komunikaty bezpieczeństwa macOS?</strong></summary>

Nie. Dyktomak jest oficjalnie podpisany i poświadczony przez Apple (*notarized*), więc uruchamia się od razu po przeciągnięciu do folderu **Aplikacje** bez żadnych obejść Gatekeepera.

</details>

<details>
<summary><strong>Ile pamięci RAM zużywa aplikacja w tle?</strong></summary>

Dyktomak automatycznie dopasowuje rozmiar modelu do ilości pamięci Twojego Maca. Na komputerach z `16 GB` RAM używa lżejszego modelu i automatycznie zwalnia pamięć po 5 minutach bezczynności. Na Macach z `24 GB` RAM i więcej utrzymuje modele w gotowości dla natychmiastowej reakcji. Pamięć możesz też zwolnić ręcznie w każdej chwili w **Ustawieniach**.

</details>

<details>
<summary><strong>Czy mogę używać samej transkrypcji bez korekty AI?</strong></summary>

Tak. W **Ustawieniach** możesz wyłączyć korektę AI — wtedy Dyktomak działa w trybie samej szybkiej transkrypcji głosu na tekst i zajmuje jeszcze mniej miejsca na dysku i w pamięci.

</details>

<details>
<summary><strong>Gdzie mogę zgłosić błąd albo pomysł na nową funkcję?</strong></summary>

Wystarczy otworzyć zgłoszenie w zakładce **[Zgłoszenia (Issues)](../../issues/new/choose)** — przygotowaliśmy tam krótkie formularze po polsku.

</details>

---

## Zgłaszanie błędów i licencja

- **Błędy i pomysły:** [Otwórz zgłoszenie w zakładce Issues](../../issues/new/choose)
- **Licencja:** Dyktomak jest udostępniany bezpłatnie jako aplikacja w wersji wczesnego dostępu o zamkniętym kodzie źródłowym — szczegóły w pliku [LICENSE](LICENSE).

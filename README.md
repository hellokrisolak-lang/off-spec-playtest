# OFF-SPEC: playtest 1.26

![An empty chair under a lamp at Station 18](screenshots/station-18.png)

**Then Station 18 confirms a delivery. Nobody works at Station 18.**

**[Download for Windows (ZIP, 46 MB)](https://github.com/hellokrisolak-lang/off-spec-playtest/raw/v1.26/OFF-SPEC-1.26-playtest.zip)**

[Polska wersja poniżej](#polski)

A night shift in the returns department, 1983. You inspect parcels, recordings and photographs, then sign the report. This test build contains the first three cases, 004 to 006, in English and Polish.

## What's new in 1.26

The first outside tester got stuck in the opening calibration, so this update makes it clearer.

- The bench now shows the calibration once before you do it yourself. Any click or key stops the demo.
- The line at the bottom of the screen gives one step at a time and changes when you finish it.
- At the last step, the report on the desk gently brightens so it is easier to find.
- REC and REPLAY are switched off during calibration, because pressing them there made the evidence disappear. They work as before afterwards.
- A very quiet room tone plays during calibration, so you can tell that the sound works. M mutes it.
- `playtest.log` also notes when the demo ended, when you first opened the report and when you passed calibration. It still stays on your computer.

The cases and their solutions are unchanged. Your saved progress from 1.25 still works.
## Screenshots

![The OFF-SPEC title screen](title.png)

| | |
|---|---|
| ![The shadow of a mug above an empty sorter](screenshots/shadow-mug.png) | ![The inspection bench with parcels](screenshots/bench.png) |
| ![The freight lift](screenshots/freight-lift.png) | ![A work order](screenshots/work-order.png) |

## How to start

1. Download the ZIP and extract all of it.
2. Run `OFF-SPEC-playtest.exe`. Nothing is installed.
3. Windows may warn about an unknown publisher, because this test build is not signed. Choose **More info**, then **Run anyway**.

You need 64-bit Windows 10 or 11 and a graphics card with Vulkan or Direct3D 12 support. Stereo headphones are recommended.

## Keys

| Key | Action |
|---|---|
| H | In-game manual |
| F2 | English / Polish |
| F10 | Back to the title |
| F11 | Full screen |
| M | Sound on / off |

Progress is saved at the **start of each case**. If you quit in the middle of a case, you begin that case again.

## How to test

- Play the way you normally would. There is no time limit and no wrong way to do it.
- If you can, say out loud or write down what you think is going on.
- If you get stuck, note where, and what you tried.

## What to send back

**First, [fill in the survey](https://docs.google.com/forms/d/e/1FAIpQLSd0POg3sgibiq07g3CuRwr-ynzSxotGSwOCFBCuKtCJDqN0ng/viewform).** It takes about 5 minutes.

You can also send a message to [u/Spiritual-Raise-5641](https://www.reddit.com/user/Spiritual-Raise-5641) on Reddit. These help most:

1. The file `playtest.log`. Press **Win + R**, paste `%APPDATA%\OFF-SPEC` and press Enter to find it. If you cannot attach it, open it and paste the text.
2. Where you got stuck, and what you expected to happen next.
3. Anything that looked broken, with a screenshot if possible.

The log is a short text file with opening and closing times and refused reports. **The game sends nothing by itself.**

Please do not post solutions publicly. Other testers may read them.

## How it is made

OFF-SPEC is made with the help of AI tools. The character model was generated with Tripo. Codex and Claude helped me write and test the code, draft and translate the in-game text, and suggested ideas for cases. I decide what the story is, which puzzles stay and what goes into the game. The sounds are not recordings: the game's own code creates them. Some textures were also made with AI.

---

## Polski

**Potem Stanowisko 18 potwierdza dostawę. Na Stanowisku 18 nikt nie pracuje.**

Nocna zmiana w dziale reklamacji, rok 1983. Sprawdzasz paczki, nagrania i zdjęcia, a potem podpisujesz raport. Ta wersja testowa zawiera trzy pierwsze sprawy, od 004 do 006, po polsku i po angielsku.

**[Pobierz na Windows (ZIP, 46 MB)](https://github.com/hellokrisolak-lang/off-spec-playtest/raw/v1.26/OFF-SPEC-1.26-playtest.zip)**

### Co nowego w 1.26

Pierwszy tester z zewnątrz utknął na początkowej kalibracji, więc ta aktualizacja lepiej ją tłumaczy.

- Stanowisko raz samo pokazuje kalibrację, zanim zrobisz ją samodzielnie. Pokaz przerywa każde kliknięcie lub klawisz.
- Pasek na dole ekranu podaje jeden krok naraz i zmienia się po jego wykonaniu.
- Przy ostatnim kroku raport na biurku delikatnie się rozjaśnia, żeby łatwiej było go znaleźć.
- REC i PRÓBA są wyłączone podczas kalibracji, bo ich naciśnięcie sprawiało, że dowód znikał. Potem działają jak dotąd.
- Podczas kalibracji słychać bardzo cichy szum pokoju, więc wiadomo, że dźwięk działa. M go wycisza.
- `playtest.log` zapisuje też koniec pokazu, pierwsze otwarcie raportu i zaliczenie kalibracji. Nadal zostaje na twoim komputerze.

Sprawy i ich rozwiązania się nie zmieniły. Zapis z wersji 1.25 nadal działa.
### Jak uruchomić

1. Pobierz ZIP i rozpakuj go w całości.
2. Uruchom `OFF-SPEC-playtest.exe`. Niczego nie trzeba instalować.
3. Windows może ostrzec o nieznanym wydawcy, bo ta wersja nie jest podpisana. Wybierz **Więcej informacji**, a potem **Uruchom mimo to**.

Potrzebujesz 64-bitowego Windows 10 lub 11 i karty graficznej z obsługą Vulkan lub Direct3D 12. Polecamy słuchawki stereo.

### Klawisze

| Klawisz | Działanie |
|---|---|
| H | Instrukcja w grze |
| F2 | Polski / angielski (gra startuje po angielsku) |
| F10 | Powrót do ekranu startowego |
| F11 | Pełny ekran |
| M | Dźwięk |

Postęp zapisuje się na **początku każdej sprawy**. Jeśli wyjdziesz w trakcie, zaczniesz tę sprawę od nowa.

### Jak testować

- Graj tak jak zwykle. Nie ma limitu czasu ani złego sposobu.
- Jeśli możesz, mów na głos albo zapisuj, co twoim zdaniem się dzieje.
- Jeśli utkniesz, zanotuj gdzie i czego próbujesz.

### Co odesłać

**Najpierw [wypełnij ankietę](https://docs.google.com/forms/d/e/1FAIpQLSd0POg3sgibiq07g3CuRwr-ynzSxotGSwOCFBCuKtCJDqN0ng/viewform).** Zajmuje około 5 minut. Pytania są po angielsku.

Możesz też napisać na Reddicie do [u/Spiritual-Raise-5641](https://www.reddit.com/user/Spiritual-Raise-5641). Najbardziej pomogą:

1. Plik `playtest.log`. Naciśnij **Win + R**, wklej `%APPDATA%\OFF-SPEC` i naciśnij Enter, żeby go znaleźć. Jeśli nie da się go załączyć, otwórz go i wklej treść.
2. Gdzie utknąłeś i co twoim zdaniem miało wydarzyć się dalej.
3. Wszystko, co wyglądało na zepsute, najlepiej ze zrzutem ekranu.

To krótki plik tekstowy z czasami otwarcia i zamknięcia spraw oraz odrzuconymi raportami. **Gra sama niczego nie wysyła.**

Nie publikuj rozwiązań. Mogą je przeczytać inni testerzy.

### Jak powstaje gra

OFF-SPEC powstaje z pomocą narzędzi AI. Model postaci wygenerował Tripo. Codex i Claude pomagają mi pisać i testować kod oraz pisać i tłumaczyć teksty w grze, podsuwały też pomysły na sprawy. O fabule, wyborze zagadek i o tym, co trafia do gry, decyduję ja. Dźwięki nie są nagraniami: tworzy je kod gry. Część tekstur też powstała z pomocą AI.

---

SHA-256 of the ZIP / suma kontrolna ZIP-a:
`3b7741ce5fe05b382aedec158a4e4709ee484a93cd684da529717815572f09f8`

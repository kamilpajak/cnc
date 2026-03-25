# Plan testów manualnych — migracja AXIS → QtDragon

## Wymagania wstępne
- [ ] Maszyna SP-864 podłączona do prądu (7i76 wymaga zasilania)
- [ ] Branch `feature/qtdragon-migration` aktywny
- [ ] E-stop fizyczny w pozycji RESET

## 1. Uruchomienie
- [ ] `linuxcnc ~/linuxcnc/configs/sp-864/sp-864.ini` — brak błędów w terminalu
- [ ] QtDragon wyświetla się poprawnie (DRO, przyciski, podgląd G-code)
- [ ] Brak komunikatów o brakujących pinach HAL

## 2. Podstawowe sterowanie
- [ ] F1 — E-stop on/off działa
- [ ] F2 — Machine on/off działa
- [ ] DRO pokazuje pozycje XYZ
- [ ] Przełączanie trybu Manual / MDI / Auto

## 3. Jogowanie (tryb Manual)
- [ ] Jog X+ / X− (przyciskami GUI)
- [ ] Jog Y+ / Y−
- [ ] Jog Z+ / Z−
- [ ] Zmiana inkrementu (5mm → 1mm → 0.1mm → continuous)
- [ ] Zmiana prędkości jog sliderem

## 4. Wrzeciono
- [ ] Start wrzeciona CW (M3) z MDI
- [ ] Wyświetlacz RPM pokazuje prędkość (sprawdzić `spindle.0.speed-in`)
- [ ] Stop wrzeciona (M5) z MDI
- [ ] Slider override wrzeciona reaguje (50%–140%)

## 5. Zmiana narzędzia
- [ ] Wpisz w MDI: `T1 M6` — powinien pojawić się popup QtDragon
- [ ] Potwierdź zmianę — program kontynuuje
- [ ] Wpisz `T0 M6` — ponownie popup, potwierdź

## 6. Auto-podnoszenie Z przy pauzie
- [ ] Załaduj prosty program G-code (np. ruch XY z włączonym wrzecionem)
- [ ] Naciśnij Pause podczas ruchu
- [ ] Z powinno się automatycznie podnieść
- [ ] Wrzeciono powinno się zatrzymać (spindle inhibit)
- [ ] Resume — Z wraca na miejsce, wrzeciono startuje, program kontynuuje

## 7. Plik G-code
- [ ] File Manager widzi pliki w `/home/operator/CNC/programy`
- [ ] Załadowanie pliku `.ngc` — podgląd 3D ścieżki narzędzia
- [ ] Cycle Start — program się wykonuje
- [ ] Cycle Stop — program się zatrzymuje

## 8. Overrides
- [ ] Feed override slider (0%–120%) — wpływa na prędkość posuwu
- [ ] Rapid override slider — wpływa na szybkie przejazdy
- [ ] Spindle override slider (50%–140%)

## 9. MDI
- [ ] Wpisanie `G0 X0 Y0` — maszyna jedzie na pozycję
- [ ] Historia MDI zapisuje się (strzałka w górę przywołuje)

## 10. Awaryjne
- [ ] E-stop fizyczny — natychmiastowe zatrzymanie
- [ ] Escape — abort ruchu
- [ ] Po E-stop → reset → machine on → jogging działa

## Uwagi po testach

| Test | Wynik | Komentarz |
|------|-------|-----------|
| Uruchomienie | | |
| Jog XYZ | | |
| Wrzeciono | | |
| Tool change | | |
| Auto Z raise | | |
| G-code | | |
| Overrides | | |
| MDI | | |
| E-stop | | |

**Data testu:**
**Tester:**
**Wynik końcowy:** PASS / FAIL

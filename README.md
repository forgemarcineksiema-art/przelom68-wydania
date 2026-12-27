# Przełom ’68 na Androida

**[Pobierz Bazę ’68 1.3.1 · APK](https://raw.githubusercontent.com/forgemarcineksiema-art/przelom68-wydania/refs/tags/baza-131/Baza68.apk)** · [Baza w ZIP](https://raw.githubusercontent.com/forgemarcineksiema-art/przelom68-wydania/refs/tags/baza-131/Baza68.zip) · [Historia wydań](https://github.com/forgemarcineksiema-art/przelom68-wydania/releases)

**Przełom ’68 0.4.9** to gra offline na mapie Zapora R-9. Wybierz jeden z trzech czołgów, przećwicz strzelanie do ruchomego celu i wejdź do bitwy 5 na 5 z dziewięcioma botami. Wymagany jest Android 8 lub nowszy i OpenGL ES 3.0.

**Wersja 0.4.9 · Siła uderzenia** dodaje różne odgłosy uderzeń, ruch zawieszenia po trafieniu, lunetę ×20 i analizę penetracji. Otwórz **Ustawienia → Gra i interfejs → Wibracje trafień → Oba wozy**, a potem **Poligon → Drugi strzał**. Traf w gąsienicę Żubra i sprawdź, czy kolejny pocisk zdąży przed naprawą.

## Aktualizacja Bazy i gry

1. Zakończ bitwę i połącz się z Wi-Fi. Jeśli masz już Bazę 1.3.1, przejdź do kroku 2. W pozostałych przypadkach otwórz **Baza68.apk** i wybierz **Aktualizuj**. Przy pierwszej instalacji wybierz **Zainstaluj**. Jeżeli pobierasz ZIP, wypakuj go w aplikacji Pliki. Zostaw poprzednią grę na telefonie. Odinstalowanie gry usuwa lokalne ustawienia i statystyki.
2. Otwórz **Bazę ’68**. U góry zobaczysz numer Bazy. Pole **Na telefonie** pokazuje zainstalowaną wersję gry. Jeśli poprzednia próba utknęła i nie ma już okna instalatora Androida, wybierz **Przejdź do APK** i potwierdź **Przejdź**. Baza przestanie czekać na starą próbę.
3. Na telefonie ze starszą wersją wybierz **Aktualizuj i graj** lub **Przygotuj i graj**. Aby uzyskać 0.4.9, poczekaj na sprawdzenie GitHuba. Z gry 0.4.8 Baza pobierze ok. 3,02 MB. Pakiet wbudowany w Bazę 1.3.1 bez internetu prowadzi do 0.4.3. Na telefonie bez gry wybierz **Pobierz i graj**.
4. Jeśli Android poprosi o zezwolenie na instalację gry, sprawdź, czy źródłem jest **Baza ’68**. Wróć do Bazy i potwierdź komunikat systemowy. Zostaw włączone Play Protect.
5. Gdy zobaczysz **0.4.9** w polu **Na telefonie**, możesz grać. Numer gry jest także w garażu. Strzałka przy stanie gry ponawia sprawdzenie. Przy problemie z plikami skorzystaj z opcji **Sprawdź pliki od nowa** w ustawieniach Bazy.

## Oficjalna i DEV

Domyślnie otwiera się ekran oficjalnej gry. Do zwykłej gry wystarczy **Graj**. Wersja testowa jest opcjonalna i wymaga prywatnego dostępu do LAB.

### Jak włączyć automatyczne pobieranie DEV

1. Jeśli masz dostęp do prywatnych testów i blokadę ekranu, otwórz **suwaki → Dodaj DEV** lub **Zarządzaj DEV**. Wybierz **Aktualizuj DEV z GitHuba**.
2. Przez **Otwórz GitHub** utwórz token typu **fine-grained**. Zaznacz **Only select repositories**, wskaż wyłącznie repozytorium projektu i ustaw **Actions → Read-only**. Pozostaw automatyczne **Metadata → Read-only**. Wybierz krótki okres ważności. Token wklej tylko w Bazie, wybierz **Włącz** i potwierdź dostęp blokadą telefonu.
3. Baza automatycznie sprawdza główną gałąź projektu, pobiera zweryfikowane paczki i podpisuje DEV lokalnym kluczem Android Keystore. W zakładce **DEV** wybierz **Zainstaluj DEV** lub **Aktualizuj DEV**. Zatwierdź instalację w Androidzie, potem wybierz **Graj DEV**. MIUI może opóźniać pobieranie w tle. W razie potrzeby wybierz **Sprawdź DEV**.
4. Starszy ręcznie zainstalowany LAB ma inny podpis. Tylko jeśli zgadzasz się na utratę zapisów LAB, usuń stary LAB, a następnie zainstaluj DEV z Bazy. Zachowaj Bazę oraz grę oficjalną. Odinstalowanie Bazy lub wyczyszczenie jej danych może usunąć lokalny klucz DEV.

**Odłącz DEV** usuwa dostęp zapisany w aplikacji. Token unieważnij też na GitHubie. Nadal możesz korzystać z ręcznego łączenia LAB przez SHA-256. Gry mają oddzielne zapisy.

## Xiaomi, Redmi i POCO

- Baza 1.3.1 domyślnie przekazuje APK gry do instalatora systemowego. Potwierdź aktualizację w Androidzie. Zachowaj włączoną ochronę MIUI.
- Gdy okno się nie pojawia, wybierz **Zapisz APK gry**, wskaż **Pobrane** i poczekaj na potwierdzenie. W aplikacji Pliki otwórz właśnie zapisany APK, wybierz **Aktualizuj** i wróć do Bazy. W razie potrzeby dotknij strzałki obok stanu gry.
- Możesz wybrać **Graj w obecną wersję**. W ustawieniach Bazy znajdziesz też **Diagnostyka** i opcję **Zapisz TXT**. Raport pozostaje na telefonie do Twojej decyzji.

## Jak działają aktualizacje

- Baza sprawdza podpis opisu wydania, pobrany pakiet i certyfikat gry. Do pobierania oficjalnej gry nie trzeba konta GitHub.
- Automatyczne pobieranie domyślnie działa w sieci bez limitu danych. W ustawieniach Bazy możesz zmienić tę opcję. Android może opóźniać pobieranie w tle.
- Do instalacji otwórz Bazę. Na pozostałych telefonach z Androidem 12 lub nowszym system może sam zatwierdzić aktualizację, jeśli poprzednią wersję zainstalowała Baza i tryb „Instalacja z APK” jest wyłączony.
- Ikona gry otwiera ją z pominięciem sprawdzania aktualizacji. Aktualizacje samej Bazy mają osobny instalator.

## Pozostałe pliki

[Pełna gra 0.4.9 w ZIP · 16,77 MB](https://raw.githubusercontent.com/forgemarcineksiema-art/przelom68-wydania/refs/tags/android-4090/Przelom68.zip) · [Zmiany w grze 0.4.9](https://github.com/forgemarcineksiema-art/przelom68-wydania/releases/tag/android-4090) · [Sumy kontrolne SHA-256](https://raw.githubusercontent.com/forgemarcineksiema-art/przelom68-wydania/refs/tags/baza-131/SHA256.txt)

Jeśli instalujesz grę ręcznie, wypakuj ZIP i otwórz **Przelom68-Android-0.4.9.apk**. Pliki **kanal.p68** i **zmiany.p68** pobiera sama Baza.

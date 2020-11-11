# Pierwsze uruchomienie

**Przy pierwszym uruchomieniu Logusia, zależnie od tego czy mamy pecha czy też nie wyświetli nam się jedna z tych wiadomości:**

![filenotfound](images/file_notfound.png)

![consolelognotfound](images/file_found_butnoconsolelog.png)

#### Natomiast jeśli nie mamy pecha, przejdziemy od razu do prekonfiguracji, o której mowa na **końcu** tej strony.

* **Co robić, jeśli mimo prób dalej Logus nie przepuszcza nas dalej?**
  * Upewnij się, że w folderze logs znajduje się plik console.log,
    * Jeżeli znalazłeś owy plik, a program nadal nie przechodzi dalej, skorzystaj z [[Kontakt]].
    * Jeżeli nie znalazłeś pliku, uruchom MTA i spróbuj ponownie. Jeżeli to nie przynosi skutku, skorzystaj z [[Kontakt]].

# Dodatkowe kroki dla systemów starszych niż Windows 8 (opcjonalne dla nowszych systemów)

Z uwagi na ograniczone możliwości wbudowanej konsoli cmd.exe w systemie Windows 7 i niżej,
do poprawnego działania Logusia wymagany jest zewnętrzny program, emulator konsoli, np. **[Cmder](https://cmder.net/)**.  
Jeśli posiadamy system Windows 10, a wygląd cmd.exe nieszczególnie trafia w twe gusta, ciekawym zamiennikiem jest **[Windows Terminal](https://www.microsoft.com/pl-pl/p/windows-terminal/9n0dx20hk701?activetab=pivot:overviewtab)**. Uprzedzając, nie jest to program przystępny dla niezbyt zaawansowanych użytkowników komputera. Kolejną alternatywą dla systemu Windows 10 jest **[Fluent Terminal](https://www.microsoft.com/pl-pl/p/fluent-terminal/9p2krlmfxf9t?activetab=pivot:overviewtab)**, który jest prostszy w obsłudze i posiada polski język.

### Pobrałem Windows Terminal, co teraz?
  * Przeczytaj **[dokumentację](https://docs.microsoft.com/en-us/windows/terminal/) Windows Terminal**.
  * Jeśli konfiguracja okaże się zbyt wymagająca, a spodobał ci się wygląd programu - chętnie ci pomożemy 😉.

### Pobrałem Fluent Terminal, co teraz?
  * W lewym górnym rogu kliknij na trzy "kreski" i dostosuj ustawienia do swoich potrzeb (wartymi uwagi jest zakładka "Profile" ![Profile](images/fluent.png)).
  Warto ustawić sobie Logusia jako profil domyślny, aby automatycznie uruchamiać go wraz z uruchomieniem Terminalu.
  * W lokalizacji powłoki należy ustawić lokalizację pliku .exe Logusia, a jako katalog roboczy wybrać lokalizację folderu z Logusiem.
  * W ustawieniach ogólnych wyłączyć "Pokaż w zasobniku systemowym".
  * W skrótach klawiszowych obowiązkowo usunąć przypisanie dla klawisza Esc.

# Asystent konfiguracji

Jeśli pomyślnie przejdziemy przed powyższe kroki powinna ukazać nam się prekonfiguracja - czyli absolutnie nieirytujący asystent konfiguracji:

![Courses](images/coursesconfig.png)

- Zależnie od preferencji wybieramy <kbd>1</kbd> lub <kbd>2</kbd>. Dalsza część konfiguracji odbywa się analogicznie i nie powinna sprawić kłopotu, ale aby dla pewności piszę kilka z kolejnych kroków:


![Mover](images/logmoverconfig.png)

 - Kliknięcie <kbd>1</kbd> uruchomi nam automatycznie przenoszenie logów, jeśli plik console.log przekroczy 99KB.

 ![Start](images/autostartconfig.png)

 - <kbd>1</kbd> Uruchomienie Logusia zwyczajnie przejdzie do informacji o wersji.
 - <kbd>2</kbd> Szybki start LiveChat - czyli uruchomienie Logusia automatycznie połączy nas z serwerem (nawet jeśli już na nim jesteśmy, wtedy po prostu połączy ponownie).
 - <kbd>3</kbd> Tryb zalecany - uruchomienie programu pozostawi nas w menu.

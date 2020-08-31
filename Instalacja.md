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
Jeśli posiadamy system Windows 10, a wygląd cmd.exe nieszczególnie trafia w twe gusta, ciekawym zamiennikiem jest **[Windows Terminal](https://www.microsoft.com/pl-pl/p/windows-terminal/9n0dx20hk701?activetab=pivot:overviewtab)**. Uprzedzając, nie jest to program przystępny dla niezbyt zaawansowanych użytkowników komputera.

### Pobrałem Cmder, co teraz?

  * Nic trudnego, wypakuj go w wybranym przez siebie folderze, uruchom `Cmder.exe` i postępuj zgodnie z poniższym gifem:
   
  ![Cmder](images/settings_Cmder.gif)

  * Dostosuj ustawienia do swoich potrzeb (gotowe ustawienia - [KLIK](images/forleniuchy.xml), wybierz plik używając przycisku `Import` w ustawieniach, a następnie kliknij `Save settings`)
  * Jeśli wszystko poszło pomyślnie, polskie znaki itp. powinny wyświetlać się poprawnie.

### Pobrałem Windows Terminal, co teraz?
  * Przeczytaj **[dokumentację](https://docs.microsoft.com/en-us/windows/terminal/) Windows Terminal**.
  * Jeśli konfiguracja okaże się zbyt wymagająca, a spodobał ci się wygląd programu - chętnie ci pomożemy 😉.

# Prekonfiguracja

Jeśli pomyślnie przejdziemy przed powyższe kroki powinna ukazać nam się prekonfiguracja - czyli absolutnie nieirytujący konfigurator dla ustawień:

![Wybór języka](images/preconfig.png)

Zależnie od preferencji wybieramy <kbd>1</kbd> lub <kbd>2</kbd>. Dalsza część konfiguracji odbywa się analogicznie i nie powinna sprawić kłopotu.
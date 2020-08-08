# Pierwsze uruchomienie

**Jeśli uruchomimy program bez wcześniejszego przeniesienia go do folderu z logami MTA, otrzymamy następującą wiadomość:**

![filenotfound](images/filenotfound.gif)

Jak można wywnioskować z powtarzającego się tekstu Logus **musi znajdować się w folderze z logami MTA**, czyli (o ile nie zmienialiśmy domyślnej lokalizacji podczas instalacji MTA) **`C:\Program Files (x86)\MTA San Andreas 1.5\MTA\logs\`**.

* **Przeniosłem Logusia do folderu z logami i program dalej pokazuje powyższe wiadomości, co robić?**
  * Upewnij się, że w folderze znajduje się plik console.log,
    * Jeżeli znalazłeś owy plik, a program nadal nie przechodzi dalej, skorzystaj z [[Kontakt]].
    * Jeżeli nie znalazłeś pliku, uruchom MTA i spróbuj ponownie. Jeżeli to nie przynosi skutku, skorzystaj z [[Kontakt]].

# Dodatkowe kroki dla systemów starszych niż Windows 8 (opcjonalne dla nowszych systemów)

Z uwagi na ograniczone możliwości wbudowanej konsoli cmd.exe w systemie Windows 7 i niżej,
do poprawnego działania Logusia wymagany jest zewnętrzny program, emulator konsoli, np. **[Cmder](https://cmder.net/)**.

### Pobrałem Cmder, co teraz?

  * Nic trudnego, wypakuj go w wybranym przez siebie folderze, uruchom `Cmder.exe` i postępuj zgodnie z poniższym gifem:
   
  ![Cmder](images/settings_Cmder.gif)

  * Dostosuj ustawienia do swoich potrzeb (gotowe ustawienia - [KLIK](images/forleniuchy.xml), wybierz plik używając przycisku `Import` w ustawieniach, a następnie kliknij `Save settings`)
  * Jeśli wszystko poszło pomyślnie, polskie znaki itp. powinny wyświetlać się poprawnie.

# Prekonfiguracja

Jeśli pomyślnie przejdziemy przed powyższe kroki powinna ukazać nam się prekonfiguracja - czyli absolutnie nieirytujący konfigurator dla ustawień:

![Wybór języka](images/preconfig_sayhello.png)

Zależnie od preferencji wybieramy <kbd>1</kbd> lub <kbd>2</kbd>. Następnie ukaże nam się prośba o podanie nicku - wpisujemy go i klikamy <kbd>Enter</kbd>. Dalsza część konfiguracji jest raczej logiczna i nie powinna sprawić kłopotu.
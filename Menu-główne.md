# Opis opcji w menu

Uruchamiając Logusia (zakładając, że przeszliśmy już przez proces konfiguracji lub/i mamy wygenerowany plik konfiguracyjny) naszym oczom ukaże się menu główne:

![mainMenu](images/mainmenu.png)

### Zaczynając od opcji pod klawiszem <kbd>Enter</kbd> szczegółowo opiszę wszystkie opcje.

* **[<kbd>Enter</kbd>] Uruchom MTA i połącz z PTS / Połącz ponownie**
  * **opis:** łączy się z wybranym serwerem za pomocą `mtasa://IP_serwera_MTA`, gdzie IP to zmienna kryjąca się pod nazwą IP_serwera_MTA w pliku logus.ini
* **[<kbd>L</kbd>] PTS TOTOLOTEK - Lotto Logus**
  <details><summary>Rozwiń</summary>
  
  ![lotto_main](images/lotto_main.png)
  * **[<kbd>1</kbd>] Dodaj graczy**
    * **opis:** ![lotto_1](images/lotto_1.png)
  * **[<kbd>L</kbd>] Losowanie**
    * **opis:** ![lotto_L](images/lotto_L.png)
  * **[<kbd>R</kbd>] Replay losowania wygranych**
    * **opis:** ![lotto_L](images/lotto_L.png)
  * **[<kbd>S</kbd>] Statystyki, % szansa wygranej**
    * **opis:** ![lotto_L](images/lotto_stats.png)
  * **[<kbd>Esc</kbd>] Exit**
    * **opis:** tak, to wyjście
  ___
  </details>
* **[<kbd>s</kbd>] Szybki start LiveChat + PTS: Nie uruchamiaj, ani nie wyświetlaj info o wersji**
  * **opis:** tekst mówi o aktualnym działaniu opcji "szybkiego startu". Każdorazowe wywołanie klawisza <kbd>s</kbd> zmienia ustawienie, które to następnie jest wywoływane podczas startu programu
    * **Szybki start LiveChat + PTS: Nie, ale wyświetl info o wersji**
      * **opis:** po uruchomieniu Logusia wyświetla wersję, a następnie przechodzi do menu głównego
    * **Szybki start LiveChat + PTS: Tak, uruchom MTA:PTS przy starcie Logusa**
      * **opis:** po uruchomieniu Logusia wywołuje opcję pod klawiszem <kbd>Enter</kbd> i przechodzi do LiveChat
    * **Szybki start LiveChat + PTS: Nie uruchamiaj, ani nie wyświetlaj info o wersji**
      * **opis:** po uruchomieniu Logusia przechodzi do menu
* **[<kbd>t</kbd>] LiveChat - czat z gry w konsoli z komunikatami dźwiękowymi**
  * **opis:** patrz [[LiveChat]]
* **[<kbd>5</kbd>] Ustawienia Logusa**
  * **opis:** patrz [[Ustawienia]]
* **[<kbd>1</kbd>] Szukaj wiadomości teamowych w plikach .log**
  * **opis:** wydruk wiadomości teamowych z wybranego pliku .log
* **[<kbd>2</kbd>] Szukaj PW oraz odpowiedzi w plikach .log**
  **opis:** wydruk PW oraz wiadomości z wybranego pliku .log
* **[<kbd>3</kbd>] Szukaj wiadomości teamowych we wszystkich plikach .log**
  * **opis:** wydruk wiadomości teamowych z plików *.log
* **[<kbd>4</kbd>] Szukaj PW oraz odpowiedzi we wszystkich plikach .log**
  **opis:** wydruk PW oraz wiadomości z plików *.log
* **[<kbd>p</kbd>] Szukaj przelewów od i do do graczy we wszystkich plikach**
  * **opis:** wydruk przelewów od i do graczy we wszystkich plikach
* **[<kbd>o</kbd>] Szukaj w plikach .log po dacie od-do**
  * **opis:** po podaniu poprawnej daty (spokojnie, jak podasz źle to nic nie wyszuka) pokazuje wydruk logów począwszy od daty końocowej do początkowej
* **[<kbd>w</kbd>] Test ping - szybkie sprawdzenie, czy jest internet**
  * **opis:** po kliknięciu ukaże się wybór host, a następnie szybko sprawdzimy czy jest internet
* **[<kbd>k</kbd>] Komis - ceny skupu i sprzedaży**
  * **opis:** po kliknięciu ukaże się menu z komisem, a w nim pyszne opcje, które są logiczne (chyba)
* **[<kbd>j</kbd>] Język - zmień na English**
  * **opis:** zmiana języka. Mimo to należy pamiętać, że jest to język Logusia, a nie język na PTS (który zmienia się w ustawieniach, patrz [[Ustawienia]])
* **[<kbd>9</kbd>] Zmiana dźwięku na losowy**
  * **opis:** tak, robi dokładnie to co w nazwie ;P
* **[<kbd>0</kbd>] Kodowanie (legacy): UTF-8/852**
  * **opis:** zmiana kodowania, przydaje się (chyba) tylko w systemie starszym niż Windows 8, wyżej nie używać, nigdy
* **[<kbd>u</kbd>] TEST UTF8 - EMOJI**
  * **opis:** jeśli mamy cywilizowany emulator konsoli wyświetli nam emotikonki i inne dzikie znaczki
* **[<kbd>i</kbd>] INFO**
  * **opis:** pokazuje informacje o wersji oraz, jeśli kontynuujemy - nowości
* **[<kbd>Esc</kbd>] Wyjście i zapis**
  * **opis:** tak, to wyjście i zapis :-D
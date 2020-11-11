# Opis LiveChat

### LiveChat po uruchomieniu przywita nas następującym widokiem:

![liveChat](images/liveChat.png)

**HUD oznaczony kolorem czerwonym jest na tyle prosty, że nie wymaga dodatkowego wyjaśniania.**
> Wygląd LiveChat może się różnić zależnie od posiadanych ustawień oraz wersji.

> Jeśli nie słyszymy powiadomień, a nie są one wyciszone (z poziomu Logusia) upewnij się, że dźwięki systemowe są wystarczająco głośne.

### Przypisania klawiszy w LiveChat i ich rola

* **<kbd>t</kbd> Start Timer**
	* Uruchamia timer dla wybranej metody załadunku * czas ładowania 110%.
* **<kbd>s</kbd> Stop Timer**
	* Wyłącza timer.
* **<kbd>m</kbd> Przenoszenie logów**
	* Manualne przeniesienie logów.
* **<kbd>0</kbd> Reset trasy**
	* Resetuje trasę.
* **<kbd>v</kbd> Zapis ustawień**
	* Zapis utawień.
* **<kbd>r</kbd> Odczyt ustawień**
	* Odczyt ustawień.
* **<kbd>s</kbd> Stop Timer**
	* Wyłącza timer.
* **<kbd>Esc</kbd> Wyjście**
	* Wyjście do menu głównego.
___

### Komendy LiveChat

Spora część funkcjonalności LiveChat dzieje się z poziomu konsoli MTA i to właśnie opisem takich się zajmiemy.

> Wszystkie podane komendy możemy wpisać tylko i wyłącznie w konsoli pod tyldą <kbd>~</kbd> lub <kbd>F8</kbd> w MTA.

> Jeśli komenda zawiera "[ ]", pomijamy je i wpisujemy po prostu pożądaną wartość.

> Na sam koniec, jeśli komenda jest prawidłowa (pomijając jej wartość), w LiveChat będzie ona oznaczona kolorem bordowym zamiast czerwonym.

* **Komenda "set ts"**
	* Przełącza tryb timestampów (pokazuje godzinę wysłania wiadomości z poziomu LiveChat).
* **Komenda "set engine"**
	* Przełącza silnik wyświetlania czatu, aktualnie zalecany jest tryb experimental (który nie miga).
* **Komenda "cls"**
	* Jeśli z jakiegoś powodu wyświetlanie LiveChat zbuguje się, możemy wpisać tą komendę aby wymusić ponowne wyświetlenie.
* **Komenda "set dyn"**
	* Włącza lub wyłącza dynamiczne odświeżanie.
		* Halo, halo. Ale jak wiedzieć jaki jest aktualny tryb?
			* Sprawdzić w ustawieniach lub przyjrzeć się wskaźnikowi (obracająca się kreska), jeśli kolor różni się od reszty HUD'u, mamy włączone dynamiczne odświeżanie.
* **Komenda "autorr"**
	* Uruchamia połączonatora3000 (który próbuje się połączyć z PTS aż do skutku).
		* Połączanatora300 można wyłączyć klikając Esc w Logusiu (lub łącząc się z serwerem).
* **Komenda "rr"**
	* Odpowiednik komendy /reconnect w grze.
* **Komenda "quit"**
	* Wyłącza Logusia (i MTA).
* **Komenda "tt"**
	* Uruchamia timer z czasem metoda załadunku (losowy lub sam wybiorę) * czas ładowania 110%.
* **Komenda "t'"**
	* Uruchamia timer z czasem metoda załadunku (losowy lub sam wybiorę) * czas ładowania 100%.
* **Komenda "nick [nowy nick]"**
	* Jeśli nie mamy pewności, że Logus załapie zmiany nicku w sposób klasyczny, tj. komendą /nick normalnie na czacie, możemy uzyć tej (w konsoli!), aby ze spokojem zaktualizować swój nick w grze jak i w Logusiu.
* **Komenda "set tr xx"**
	* Trasa - przydatne jeśli wozimy w relacji AP-LS.
		* W parametrach xx do wyboru A1, A2, L1 oraz L2.
* **Komenda "set t [00:00]"**
	* Uruchamia timer z podanym czasem. PS.: 0:00 też działa.
* **Komenda "nickdb add [nick]"**
	* Dodaje nick do bazy graczy (baza wykorzystywana jest w systemie powiadomień, jeśli nick gracza zostanie znaleziony podczas dołączania, wychodzenia, wbijania statusu zw, jj lub śmierci).
* **Komenda "nickdb del [nick]"**
	* To co wyżej, ale usuwa nick z bazy.
* **Komenda "set m [ilość]"**
	* Ustawia podaną ilość zarobionego kwitu.
* **Komenda "set c [ilość]"**
	* Ustawia podaną ilość kursów.
* **Komenda "set l [00:00]"**
	* Ustawia podany czas ładowania towaru, docelowo z 110% załadunku. PS.: 0:00 też działa.
* **Komenda "find tf"**
	* Wyszukuje wszystkie przelewy do/od z plików console.log i logus.log. Należy się tutaj upewnić, że nie jedziemy - inaczej możemy się zdziwić (wyskoczy nam domyślny edytor tekstu). W przypadku nie znalezienia niczego - nic nam się nie pokaże.
* **Komenda "find word [tekst]" oraz "find Word [tekst]"**
	* Wariant "word" nie uwzględnia wielkości liter, "Word" już tak. Wyszukuje podaną frazę w plikach console.log i logus.log. Podobnie jak już napisane wyżej, wyskoczy nam edytor tekstu z gotowym wynikiem (o ile jest).
* **Komenda "open cfg"**
	* Otwiera plik z ustawieniami Logusia. Po edycji zapisujemy plik i klikamy "r" w LiveChat. Jak wyżej, uważamy na wyskakujące okno z edytorem.
* **Komenda "open console.log" oraz "open logus.log"**
	* Otwiera plik z logami w domyślnym edytorze tekstu. Jak wyżej, uważamy na wyskakujące okno z edytorem.
* **Komenda "set minr [ilość]" oraz "set maxr [ilość]""**
	* Pierwsza komenda ustawia minimalną dynamiczną wartość odświeżania, a druga maksymalną. Ze swojej strony radzę nie przekraczać minimalnego odświeżania 100, a maksymalnego 1000.
* **Komenda "set refr [ilość]"**
	* Ustawia refresh LiveChat - jeśli mamy włączony dynamiczne odświeżanie, komenda może być bezużyteczna.
* **Komenda "set re"**
	* Resetuje stan stan kursów i zarobku, pomijając jedynie minimalny i maksymalny zarobek za kurs.
* **Komenda "set hre"**
	* To co wyżej, ale resetuje stan kursów, zarobku oraz minimalny i maksymalny zarobek za kurs.



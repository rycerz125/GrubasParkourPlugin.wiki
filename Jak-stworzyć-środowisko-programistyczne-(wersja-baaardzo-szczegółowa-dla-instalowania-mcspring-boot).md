Na samym początku pobierz i zainstaluj najnowszą wersję Intellij (środowisko programistyczne) (testowane na 2021.3.2)

<a href="https://www.jetbrains.com/idea/" target="_blank">Link do intellij</a> (wybierz wersję community)

Kiedy już zainstalujesz ją, musisz jeszcze zainstalować framework mc-springboot:

1. Sclonuj projekt mc-springboot z https://github.com/AyBiCi/mcspring-boot.git (można to zrobić używając Intellij)

Wybieramy opcję Get from VCS

![obraz](https://user-images.githubusercontent.com/70965841/154131909-a5274315-2a30-43a9-a46f-8665a5b2c7ac.png)

Zainstaluj git, klikając na Download and install

![obraz](https://user-images.githubusercontent.com/70965841/154132179-4e6cfb60-2f03-4af3-8c7b-cfd2b80a2096.png)


Wklej w adres URL : https://github.com/AyBiCi/mcspring-boot.git i kliknij Clone
![obraz](https://user-images.githubusercontent.com/70965841/154119993-d7c399f3-39d6-4d49-8a91-1f47ddf77874.png)

Kliknij przycisk Trust project

![obraz](https://user-images.githubusercontent.com/70965841/154132757-f13f9788-bda7-4b13-a0d9-5f8f895e1ed1.png)

Po chwili powinien się stworzyć i otworzyć nowy projekt, teraz trzeba zainstalować go w lokalnym repozytorium maven'a

Zamknij tipy/podpowiedzi

![obraz](https://user-images.githubusercontent.com/70965841/154132985-e1c75dcc-5be5-467e-bd28-7c3315d19786.png)

Najpierw jednak upewnijmy się, że odpowiednia wersja Javy jest zainstalowana i używana w projekcie

Najpierw wchodzimy w File->Project Structure

![obraz](https://user-images.githubusercontent.com/70965841/154120625-7105d51b-25b2-4768-be67-09384a78d267.png)

Potem z listy wysuwanej albo wybieramy Java 17 lub pobieramy nową wersję z zakładki add SDK ->download JDK

![obraz](https://user-images.githubusercontent.com/70965841/154120824-0a4492a8-d750-476b-9ec7-b5ff9a0d3f63.png)

Wybieramy wersję Java 17 i z drugiej listy wybieramy dostawcę (testowane na Java 17 amazon corretto)

![obraz](https://user-images.githubusercontent.com/70965841/154121022-a9bc96da-ed1e-472c-9cb2-377addc854f8.png)

Po zainstalowaniu i wybraniu wersji Java 17, musimy ustawić dodatkowo wersję kompilacji javy na 17-sealed types...

![obraz](https://user-images.githubusercontent.com/70965841/154121379-9a1ac99a-b93c-43f3-bf7f-598328e10a32.png)

Aby wszystko zatwierdzić, klikamy guzik OK

![obraz](https://user-images.githubusercontent.com/70965841/154121579-a6ea8555-eb81-41ee-946f-5f3b4c3f2ca6.png)

Teraz musimy poczekać na pobranie i zainstalowanie javy, java zainstaluje się wtedy, kiedy zniknie pasek w prawym dolnym rogu okna Intellij

![obraz](https://user-images.githubusercontent.com/70965841/154121741-fa917976-e09f-4c97-a4b1-83168a8b8a80.png)

Jak java się zainstalowała, musimy jeszcze ustawić używanie jej przez maven'a:

W tym celu klikamy File->Settings

![obraz](https://user-images.githubusercontent.com/70965841/154121876-6b14e673-1195-412d-8558-59639731e935.png)

Potem w nowo otworzonym oknie wybieramy z drzewka opcje Build, Execution, Deployment -> Build Tools -> Maven -> Runner (tak jak na screenie pod tą wiadomością), klikając na runner dwuklikiem

![obraz](https://user-images.githubusercontent.com/70965841/154122084-835f49f9-8e61-4a70-91aa-d7c0d54c8696.png)

Teraz w oknie po prawo ustawiamy opcję JDK na wcześniej pobraną wersję Javy 17 i klikamy OK.

![obraz](https://user-images.githubusercontent.com/70965841/154122436-d485d8a2-debb-4f0a-b0f0-c491ccb55b64.png)

Aby dodatkowo upewnić się, że projekt dobrze się skompiluje, wchodzimy w File->Project Structure...

![obraz](https://user-images.githubusercontent.com/70965841/154122565-9578add5-032b-4f46-bbe2-ae424b93502d.png)

Potem wybieramy z lewego drzewka opcję Modules i wybieramy wcześniej pobraną wersję Javy 17

![obraz](https://user-images.githubusercontent.com/70965841/154122782-3ab6b10a-0510-44dc-be6e-5d16e1d7b37d.png)

Teraz po tych wszystkich zmianach nasz projekt dalej nie będzie się kompilował z tego względu, iż maven w tym czasie jest na skraju zmiany bezpieczeństwa połączeń z repozytoriami, zostały zablokowane połączenia http do repozytoriów, których mc-springboot używa.

Z tego powodu musimy wyłączyć filtrowanie połączeń w mavenie, w tym celu musimy zedytować plik settings.xml znajdujący się w folderze instalacyjnym maven3/config, tutaj tutorial będzie prowadzony dla użytkowników windows'a 10:

Na początek musimy znaleźć ścieżkę maven'a, w tym celu możemy spróbować znaleźć go prostym trickiem:

Po prawej stronie okna Intellij znajdują się pionowe zakładki, jedną z nich lub tylko jedną będzie zakładka maven, klikamy ją, wyłączamy testy, klikając niebieskie kółko z piorunem i klikamy dwukrotnie opcję Spring Boot Spigot Starter -> lifecycle -> package 

![obraz](https://user-images.githubusercontent.com/70965841/154120471-b491fdd4-14e4-4d2e-a796-7131c7733fc1.png)

Na tym etapie build nie powinien się udać, jednak u nas się to udało, jednak nie będzie to miało żadnego znaczenia.

Wybieramy główną opcję z drzewa po lewo, a potem scrollujemy na samą górę po prawej

![obraz](https://user-images.githubusercontent.com/70965841/154124792-d0f93108-72ea-4c6c-a629-e405dbb2de24.png)

Używając scrollbarów w pierwszej linijce wyjścia powinna się pojawić ścieżka maven'a, oznaczona maven.home, skopiuj ją.

![obraz](https://user-images.githubusercontent.com/70965841/154124945-32b19e18-8ac2-44e1-aac8-2fb91d50be58.png)

Teraz otwieramy notatnik z uprawnieniami administratorskimi, używając wyszukiwarki windowsa, wpisujemy w nią notatnik a potem klikamy na niego prawym przyciskiem myszki, z menu kontekstowego wybieramy "Uruchom jako administrator"

![obraz](https://user-images.githubusercontent.com/70965841/154125358-5ca96679-eff6-4a43-ac51-db0e6cd0ed9a.png)

W menu notatnika klikamy Plik->Otwórz

![obraz](https://user-images.githubusercontent.com/70965841/154125694-4478bba4-f3bc-432e-8479-1200e53a7acc.png)

W ścieżce wklejamy skopiowaną wcześniej ścieżkę maven'a i klikamy enter

![obraz](https://user-images.githubusercontent.com/70965841/154125952-da55e26b-8522-476e-9ff1-9546757a69dc.png)

Wchodzimy w folder conf

![obraz](https://user-images.githubusercontent.com/70965841/154126078-23d2a7a4-4164-4577-8481-1ae3861df105.png)

ustawiamy widok na wszystkie pliki

![obraz](https://user-images.githubusercontent.com/70965841/154126144-a3d1fd77-ac61-4462-8a31-1436bba21c61.png)

i klikamy settings.xml

![obraz](https://user-images.githubusercontent.com/70965841/154126221-9c6b7e24-1917-4255-bcd9-ef996bdda9bb.png)

Używamy menu wyszukiwania klikając ctrl + f, wyszukujemy słowo blocked i klikamy znajdź następny

![obraz](https://user-images.githubusercontent.com/70965841/154126536-3c996e7a-a21d-412c-bae8-6ad734f8a73d.png)

Teraz usuwamy zaznaczone na screenie linijki i klikamy ctrl + s aby zapisać plik

![obraz](https://user-images.githubusercontent.com/70965841/154126684-986dca48-a6a2-4342-ba63-03ec8cab4327.png)

![obraz](https://user-images.githubusercontent.com/70965841/154126786-b1f07c9f-df67-49bb-b31b-4348c136bc6c.png)

TERAZ MUSIMY ZRESTARTOWAĆ INTELLIJ!!!!
TERAZ MUSIMY ZRESTARTOWAĆ INTELLIJ!!!!
TERAZ MUSIMY ZRESTARTOWAĆ INTELLIJ!!!!
TERAZ MUSIMY ZRESTARTOWAĆ INTELLIJ!!!!
TERAZ MUSIMY ZRESTARTOWAĆ INTELLIJ!!!!

zamykamy i otwieramy intellij

po tych wszystkich zabiegach kod powinien się kompilować

teraz powtarzamy instalację mc-springboot: 

![obraz](https://user-images.githubusercontent.com/70965841/154120471-b491fdd4-14e4-4d2e-a796-7131c7733fc1.png)

W tym momencie mc-springboot powinien być zainstalowany

![obraz](https://user-images.githubusercontent.com/70965841/154127304-8bf9d09a-7fbf-4515-9a9e-5486be8fcf06.png)


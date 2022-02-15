Gdy już mamy zainstalowany mcspring-boot, teraz wystarczy sclonować projekt GrubasParkourPlugin

W tym celu klikamy File->New->Project from Version Control...

![obraz](https://user-images.githubusercontent.com/70965841/154127728-d16bcc8c-8e20-4eef-9331-80b3e524d91e.png)

W nowo otwartym okienku wklejamy do pola URL https://github.com/rycerz125/GrubasParkourPlugin.git i klikamy Clone.

PAMIĘTAJ, ABY KLIKNĄĆ TRUST PROJECT!!!
PAMIĘTAJ, ABY KLIKNĄĆ TRUST PROJECT!!!
PAMIĘTAJ, ABY KLIKNĄĆ TRUST PROJECT!!!

![obraz](https://user-images.githubusercontent.com/70965841/154127957-4861559d-b97a-4548-b4b0-5ae0100a65e1.png)

Tak jak w tutorialu z mcspring-boot, musimy ustawić Javę na wersję 17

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

Potem w nowo otworzonym oknie wybieramy z drzewka opcje Build, Execution, Deployment -> Build Tools -> Maven -> Runner, klikając na runner dwuklikiem

![obraz](https://user-images.githubusercontent.com/70965841/154122084-835f49f9-8e61-4a70-91aa-d7c0d54c8696.png)

Teraz w oknie po prawo ustawiamy opcję JDK na wcześniej pobraną wersję Javy 17 i klikamy OK.

![obraz](https://user-images.githubusercontent.com/70965841/154122436-d485d8a2-debb-4f0a-b0f0-c491ccb55b64.png)

Aby dodatkowo upewnić się, że projekt dobrze się skompiluje, wchodzimy w File->Project Structure...

![obraz](https://user-images.githubusercontent.com/70965841/154122565-9578add5-032b-4f46-bbe2-ae424b93502d.png)

Potem wybieramy z lewego drzewka opcję Modules i wybieramy wcześniej pobraną wersję Javy 17

![obraz](https://user-images.githubusercontent.com/70965841/154122782-3ab6b10a-0510-44dc-be6e-5d16e1d7b37d.png)


PO INSTALACJI JAVY PROJEKT POWINIEN SIĘ KOMPILOWAĆ.

Teraz robimy superkombinację, otwieramy zakładkę maven z prawej strony okna intellij, klikamy reload all projects, potem klikamy niebieskie kółko z piorunem tak, aby było zaznaczone, na sam koniec klikamy dwuklikiem lifecycle -> package.

![obraz](https://user-images.githubusercontent.com/70965841/154129503-7150cc8d-61fe-419b-9bfa-8d5b93c95df2.png)

Po udanej kompilacji plik parkourplugin-*.jar powinien pojawić się w folderze target

![obraz](https://user-images.githubusercontent.com/70965841/154130209-1edbb7b1-bf30-4e5f-80b5-b6c7433cb50c.png)





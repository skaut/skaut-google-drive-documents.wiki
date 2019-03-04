## Nastavenie prístupových údajov
0. Po úspešnej aktivácii pluginu, sa zobrazí v menu nová položka "Google Drive Documents"
   * _Na tejto stránke nájdete všetky nastavenia potrebné pre správne fungovanie pluginu_
1. Na stránke nastavenia pluginu sa zobrazí odkaz, ktorý vás presmeruje na stránky Google, pre získanie prístupových údajov
![Settings Page 1](https://github.com/skaut/skaut-google-drive-documents/blob/master/images/settings-00.png)
2. Po presmerovaní na stránky Google je potrebné sa uistiť že ste prihlásený pod účtom ktorý chcete používať v aplikácii a následne v hornej modrej lište kliknúť na "**Select a project**" a následne v pravom hornom rohu "**New project**"
![Settings Page 2](https://github.com/skaut/skaut-google-drive-documents/blob/master/images/settings-01.png)
![Settings Page 3](https://github.com/skaut/skaut-google-drive-documents/blob/master/images/settings-02.png)
3. Na stránke **New Project** je potrebné vyplniť názov projektu (slúži len pre vašu osobnú potrebu, pre uľahčenie identifikácie) a následne vytvoriť projekt tlačidlom **Create**
  
   ![Settings Page 4](https://github.com/skaut/skaut-google-drive-documents/blob/master/images/Settings-03.png)

4. Následne vyberiete v ľavom menu **Library** a v zozname nájdete a kliknite na dlaždicu **Google Drive API**
  
   ![Settings Page 5](https://github.com/skaut/skaut-google-drive-documents/blob/master/images/Settings-04.png)

5. Na ďalšej stránke kliknite na **Enable**

   ![Settings Page 6](https://github.com/skaut/skaut-google-drive-documents/blob/master/images/settings-05.png)

6. Po aktivácii budete presmerovaný na stránku **Overview**, v ľavom menu vyberiete možnosť **Credentials** a kliknete na link **Credentials in APIs & Services**

   ![Settings Page 7](https://github.com/skaut/skaut-google-drive-documents/blob/master/images/settings-06.png)

   ![Settings Page 8](https://github.com/skaut/skaut-google-drive-documents/blob/master/images/settings-07.png)

7. Na stránke **Credentials** vyberiete **OAuth consent screen**, kde vyplníte názov aplikácie, napríklad **Drive Documents** a do poľa **Authorized domains** vložíte **Google Drive Documents -> Authorized Domain** ktorý nájdete na svojej stránke v nastaveniach pluginu, **potrebné potvrdiť tlačidlom ENTER**!, a potvrdíte tlačidlom **Save**

   ![Settings Page 9](https://github.com/skaut/skaut-google-drive-documents/blob/master/images/settings-08.png)
   ![Settings Page 10](https://github.com/skaut/skaut-google-drive-documents/blob/master/images/settings-09.png)

8. Po uložení se automaticky vrátite na záložku **Credentials**, uprostred stránky kliknete na modré tlačidlo **Create credentials** a vyberiete „OAuth client ID“

   ![Settings Page 11](https://github.com/skaut/skaut-google-drive-documents/blob/master/images/settings-10.png)

9. Na nasledújúcej stránke vyplníte
   * **_Application type_** zvolíte **Web application**
   * **_Name_** zadáte **Drive Documents**
   * **_Authorized JavaScript origins_** zadáte **Google Drive Documents -> Authorized Origin** ktorý nájdete na svojej stránke v nastaveniach pluginu, **potrebné potvrdiť tlačidlom ENTER**!
   * **_Authorized redirect URIs_** zadáte **Google Drive Documents -> Redirect Uri** ktorý nájdete na svojej stránke v nastaveniach pluginu, **potrebné potvrdiť tlačidlom ENTER**!

   ![Settings Page 12](https://github.com/skaut/skaut-google-drive-documents/blob/master/images/settings-11.png)

10. Zobrazí sa dialógové okno v ktorom nájdete **Client ID** a **Client secret**. Tieto údaje prekopírujte na vašu webstránku do príslušných textových polí v nastaveniach pluginu. 
(**Je dôležité skontrolovať že PRED skopírovaným clientID/secret sa NENACHÁDZA medzera, v určitých prípadoch sa pri kopírovaní môže pridať medzera PRED tento text a je potrebné ju odstrániť!**)

    ![Settings Page 13](https://github.com/skaut/skaut-google-drive-documents/blob/master/images/settings-12.png)

    ![Settings Page 14](https://github.com/skaut/skaut-google-drive-documents/blob/master/images/settings-13.png)

11. Pre uloženie je potrebné kliknúť na tlačidlo **Save Settings**. Následne kliknúť na tlačidlo **Grant Permission**. To vás presmeruje na stránku google, kde je potrebné sa prihlásiť pod rovnakým účtom ako ste vytvorili aplikáciu. Po potvrdení všetkých výziev budete presmerovaný späť na web. Ak všetko prebehlo v poriadku, všetky polia na stránke nastavenia budú sivé a nebude možné ich upravovať
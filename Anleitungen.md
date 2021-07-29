# Anleitung fürs lokale Laufenlassen der Applikation
[ Die Schritte 1a bis 2c können übersprungen werden, wenn du diese bereits einmal durchlaufen hast.] 
1. Git clonen<br>
a. Terminal öffnen: WINDOWS-Taste / "cmd" eingeben <br>
b. Zum Pfad navigieren, wo Git-Repository abgelegt werden soll <br>
c. `git clone git@github.com:tlau10/OR-WebSS21.git`<br>

2. Konfigurationen für Vuetify<br>
a.Nodejs LTS installieren: <a href=https://nodejs.org/en/>https://nodejs.org/en/</a> <br>
b.vue cli installieren (cmd als Admin ausführen): `npm install -g @vue/cli`<br>
c.Dependencies installieren (im Projektverzeichnis ausführen): `npm install`<br>

3. Lokalen Server starten<br>
a. Projekt öffnen in IDE<br>
b. Terminal in IDE öffnen <br>
c. Befehl `cd frontend` ausführen, sodass man sich dann im Ordner `...\OR-WebSS21\frontend` befindet<br>
d. Applikation auf lokalen Server starten: `npm run serve`<br>

# Anleitung zum Einbinden von Methoden
1. Im Ordner <a href="https://github.com/tlau10/OR-WebSS21/tree/main/frontend/src/views/Methods">views/Methods</a> ein File namens <Methodenname>.vue anlegen. Darin kann der HTML-Code eingepflegt werden.
2. Route in <a href="https://github.com/tlau10/OR-WebSS21/blob/main/frontend/src/router/index.js">index.js</a> sowie in <a href="https://github.com/tlau10/OR-WebSS21/blob/main/frontend/src/App.vue">App.vue</a> eintragen
```html
 {
    path: '/<Methodenname>',
    name: '<Methodenname>',
    component: () => import(/* webpackChunkName: "about" */ '../views/Methods/<Methodenname>.vue')
  },
```
3. Im <a href="https://github.com/tlau10/OR-WebSS21/blob/main/frontend/src/views/Methodenuebersicht.vue">Methodenuebersicht.vue</a> das method[]-Array ergänzen mit <br>
```html 
  {
        name: "<Methodenname>",
        Kategorie: "<Kategorie_der_Methode>",	   //nach der Kategorie werden die Daten gruppiert 
        start: "<Methodenname>", 	           //Verlinkungsdaten für Aufruf der vue-Seite
        download: "DownloadCenter#<Methodenname>", //Verlinkungsdaten für Aufruf des DownloadCenter.vue (#<Methodenname> verweist auf `:id`-property im DownloadCenter.vue)
      },
```
4. Auch im <a href="https://github.com/tlau10/OR-WebSS21/blob/main/frontend/src/views/DownloadCenter.vue">DownloadCenter</a> das item[]-Array ergänzen mit <br>
```html
      {
        name: "<Methodenname>",
        Art: "Methoden",                                                                //nach der Art werden die Daten gruppiert 
        Kategorie: "<Kategorie_der_Methode>",	   
        start: "<Methodenname>", 				                        //Verlinkungsdaten für Aufruf der vue-Seite
        dokumentation: "Methods/<MethodennameVersionsNr>_Dokumentation.[pdf|zip]",	//Technische Dokumentation
        handbuch: "Methods//<MethodennameVersionsNr>_Benutzerhandbuch.[pdf|zip]",	//Benutzerhandbuch
        download: "Methods/<MethodennameVersionsNr>_Programm.zip", 			//Programm
      },
```
5. Im Ordner <a href="https://github.com/tlau10/OR-WebSS21/tree/main/frontend/public/Methods">public/Methods</a> werden die Dateien für diese Methode, die später zum Download zur Verfügung stehen sollen, eingepflegt. Dabei sollte die folgende <a href="https://github.com/tlau10/OR-WebSS21/wiki/Aufgaben#ordnerstruktur--namenskonvention-f%C3%BCr-herunterladbare-files-im-public-ordner">Namenskonvention</a> beachtet werden. 

# Anleitung zum Einbinden von Solver
1. Im Ordner <a href="https://github.com/tlau10/OR-WebSS21/tree/main/frontend/src/views/Solver">views/Solver</a> ein File namens <Solvername>.vue anlegen. Darin kann der HTML-Code eingepflegt werden.
2. Route in <a href="https://github.com/tlau10/OR-WebSS21/blob/main/frontend/src/router/index.js">index.js</a> sowie in <a href="https://github.com/tlau10/OR-WebSS21/blob/main/frontend/src/App.vue">App.vue</a> eintragen
```html
 {
    path: '/<Solvername>',
    name: '<Solvername>',
    component: () => import(/* webpackChunkName: "about" */ '../views/Solver/<Solvername>.vue')
  },
```
3. Im <a href="https://github.com/tlau10/OR-WebSS21/blob/main/frontend/src/views/Solveruebersicht.vue">Solveruebersicht.vue</a> das solver[]-Array ergänzen mit
```html 
  {
        name: "<Solvername>",
        Kategorie: "<Kategorie_des_Solvers>",	   //nach der Kategorie werden die Daten gruppiert 
        start: "<Solvername>", 			   //Verlinkungsdaten für Aufruf der vue-Seite
        download: "DownloadCenter#<Solvername>",   //Verlinkungsdaten für Aufruf des DownloadCenter.vue (#<Solvername> verweist auf `:id`-property im DownloadCenter.vue)
      },
```
4. Auch im <a href="https://github.com/tlau10/OR-WebSS21/blob/main/frontend/src/views/DownloadCenter.vue">DownloadCenter</a> das Array ergänzen mit
```html
      {
        name: "<Solvername>",
        Art: "Solver", //nach der Art werden die Daten gruppiert 
        Kategorie: "<Kategorie_des_Solvers>",	   
        start: "<Solvername>", 				   	                        //Verlinkungsdaten für Aufruf der vue-Seite
        dokumentation: "Methods/<SolvernameVersionsNr>_Dokumentation.[pdf|zip]",	//Technische Dokumentation
        handbuch: "Methods//<SolvernameVersionsNr>_Benutzerhandbuch.[pdf|zip]",		//Benutzerhandbuch
        download: "Methods/<SolvernameVersionsNr>_Programm.zip", 			//Programm
      },
```

5. Im Ordner <a href="https://github.com/tlau10/OR-WebSS21/tree/main/frontend/public/Solver">public/Solver</a> werden die Dateien für diese Methode, die später zum Download zur Verfügung stehen sollen, eingepflegt. Dabei sollte die folgende <a href="">Namenskonvention</a> beachtet werden.

# Anleitung für *_Programm.zip Dateien
Sobald das gewünschte _Programm.zip vom DownloadCenter heruntergeladen wurde, kann das Programm entpackt werden (z.B. mithilfe von WinZIP: Rechte Maustaste auf ZIP-Datei/ "Extract to... " auswählen). In dem entzippten Ordner befindet sich entweder eine .EXE- oder .JAR-Datei, die ausgeführt werden kann. Die .EXE-Datei kann einfach mittels Doppelklick geöffnet werden, wohingegen bei der JAR-Datei gilt es weitere Schritte zu beachten (siehe nächste Überschrift). Ggf. muss der Solverpfad in der ausführbaren Datei angepasst werden (siehe Refactoring OR.xls / Tabellenblatt ORWebSS21 kann eingesehen werden, welche Programme dies betrifft). Eine genaue Anleitung dafür befindet sich in der beigefügten READ.ME-Datei.

## Anleitung zum Ausführen/Öffnen der  .JAR Dateien
<a href="https://www.giga.de/extra/java/tipps/jar-datei-oeffnen-ausfuehren-so-gehts/">
https://www.giga.de/extra/java/tipps/jar-datei-oeffnen-ausfuehren-so-gehts/</a>
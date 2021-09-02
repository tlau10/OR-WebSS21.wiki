# Anleitung fürs lokale Laufenlassen der Applikation
[ Die Schritte 1a bis 2c können übersprungen werden, wenn du diese bereits einmal durchlaufen hast.] 
1. Git clonen<br>
a. Terminal öffnen: WINDOWS-Taste / "cmd" eingeben <br>
b. Zum Pfad navigieren, wo Git-Repository abgelegt werden soll <br>
c. `git clone https://github.com/tlau10/OR-WebSS21.git`<br>

2. Konfigurationen für Vuetify<br>
a.Nodejs LTS installieren: <a href=https://nodejs.org/en/>https://nodejs.org/en/</a> <br>
b.vue cli installieren (cmd als Admin ausführen): `npm install -g @vue/cli`<br>
c.Dependencies installieren (im Projektverzeichnis ausführen): `npm install`<br>

3. Lokalen Server starten<br>
a. Projekt öffnen in IDE (z.B. Visual Studio Code) <br>
b. Terminal in IDE öffnen (in Visual Studio Code mittels Shortcut: Strg+ Shift + ö)<br>
c. Befehl `cd frontend` ausführen, sodass man sich dann im Ordner `...\OR-WebSS21\frontend` befindet<br>
d. Applikation auf lokalen Server starten: `npm run serve`<br>
e. zweites Terminal in IDE öffnen (in Visual Studio Code mittels Shortcut: Strg+ Shift + ö) <br>
f. Befehl `cd backend` ausführen, sodass man sich dann im Ordner `...\OR-WebSS21\backend` befindet<br>
g. Um das Backend zu starten, den Befehl `mvn spring-boot:run` im zweiten Terminal ausführen <br>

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

# Anleitung für Einbettung von Methode oder Solver
## Frontend
1. Neue Vue `<name>Execute.vue` erstellen<br>
2. Vue muss folgende JS Methoden und Variablen enthalten:<br>
a. `function socket()`<br>
```
function socket() {
  let wsUri = "ws://localhost:8080/web-socket";
  let message = createMessage();
  let websocket = new WebSocket(wsUri);
  //onopen-Funktion wird erst ausgeführt, sobald eine WebSocket Verbindung verfügbar ist
  websocket.onopen = function () {
    websocket.send(message);
  };
  websocket.onmessage = function (responseMsg) {
    writeToScreen(responseMsg);
  };
 websocket.onclose = function () {
    websocket.close();
  };
}
```

b. `function createMessage()`<br>
Methode soll Benutzereingabe zu einem String zusammensetzen. Genauer Inhalt abhängig von Methode/Solver<br>

c. `function writeToScreen()`<br>
Methode soll die Antwort des Backend verarbeiten und im Frontend darstellen. Genauer Inhalt abhängig von Methode/Solver<br>

d. Globale Konstante `const methodenID` oder `const solverID`<br>
Nocht nicht vergebene, eindeutige ID. Um im Backend unterscheiden zu können, an welchen Thread Anfrage weitergeleitet werden muss.
`methodenID/solverID;` an Anfang der Message anhängen</p>

## Backend
1. In `backend\src\main\java\com\orweb\main\Threads` neuen Thread `<name>Thread.java` anlegen <br>
2. Bereits existierende Java Klassen von Methode/Solver übernehmen<br>
a. Für Methode in `backend\src\main\java\com\orweb\main\logic\Methods` `<name>.java` anlegen<br>
b. Für Solver in `backend\src\main\java\com\orweb\main\logic\Solver` `<name>.java` anlegen<br>
3. In `backend\src\main\java\com\orweb\main\Handler\WebSocketHandler.java` `switch-case` erweitern
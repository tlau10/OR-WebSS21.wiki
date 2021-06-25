# Methodenübersicht
[TODO Verlinkung zu Wireframe einpflegen]: <> 
Wir haben uns entschlossen die Methoden tabellarisch in einer Methodenübersicht anzuzeigen. 
Erste Entwurf sieht wie folgt aus:<br>

<br>
Wir haben uns dazu entschlossen, dass die Versionsnummer der jeweiligen Methode im Methodennamen aufscheint und zur Zeit keine extra Spalte für die Versionsnummer benötigt wird, weil jede Methode nur einmal vorkommt und nicht mit mehreren Versionen vertreten ist.
Die Spalte "Kurzbeschreibung" wurde aus der Tabelle entfernt, da die Seite ansonsten zu überladen gewirkt hatte. Außerdem wird mittels Klick auf die Methode die Seite der Methode geöffnet. Diese Methoden-Seite beinhaltet eine Beschreibung.
Die Icons (im Bild als Kontrollkästchen angezeigt) wurden von der Seite <a href="https://materialdesignicons.com/">https://materialdesignicons.com/</a> ausgewählt, da diese Seite jede Menge Icons anbietet und auch mithilfe von Suchbegriffen die gewünschten Icons schnell gefunden werden können.
Mittels Klick auf das Icon wird die Seite des Download-Centers an entsprechender Stelle geöffnet. Im Download-Center kann das Benutzerhandbuch, technische Doku oder die Files der zuvorausgewählten Methode gedownloadet werden.

# Methoden
In der Applikation werden die nativen Methoden (nicht die Web-Methoden) von Kategorie A aus der Methodenbank vom SS2018 bereitgestellt. Da bei der Ausführung von der .JAR-Datei von Methode Zuordnungsplanung Fehler wirft, haben wir uns entschlossen diese nicht einzubauen. Da die .JAR-Datei von Methode Hotelmanager 5.0 sich aufhängt, sobald man eine Reservierung tätigen will und anschließend auf den Button "Anfrage starten" klickt, wird diese ebenso nicht eingebaut in die Applikation. Alle restlichen nativen Methoden werden zur Verfügung gestellt (siehe Refactoring OR-Software.xls/ Tabellenblatt ORWeb_SS21).

# DownloadCenter
## Layout
Fürs Downloadcenter haben wir uns auch für eine tabellarische Ansicht der Solver und Methoden entschieden.

## Funktionalität: Download der Dateien
Die größte Herausforderungen war hier die Funktionalität, Dateien (Handbuch, technische Dokumentation sowie Sourcecode) herunterladen zu können, herzustellen. Dies wurde schlussendlich gewährleistet durch ein `v-btn` mithilfe der `download`-Property sowie der Verlinkung `:href`, die auf das File, das zwingend im Ordner public (oder einen Unterordner von public) verweist. Die Syntax lautete dann wie folgt: `<v-btn :href="'public/<fileName>'" download>`.

## Ordnerstruktur & Namenskonvention für herunterladbare Files im public-Ordner
Im public-Ordner befindet sich 2 Unterordner ( Methoden und Solver).
Darin werden die Dateien wie folgt abgespeichert: <br>

`<NameVersionsNr>_Benutzerhandbuch.pdf`: enthält Dokumentation für einen Benutzer. <br>
`<NameVersionsNr>_Dokumentation.pdf`: enthält die technische Dokumentation.<br>
`<NameVersionsNr>_Programm.zip`: enthält das ausführbare Programm (entweder .jar oder .exe) der Methode bzw. des Solvers. Wir haben uns dagegen entschieden, zusätzlich den Sourcecode der Methode bzw. des Solvers bereitzustellen, da wir die Applikation so schlank wie möglich halten wollen.<br>

Mit <i>Name</i> ist der Name des Solvers bzw. der Methode von der betroffenen Datei gemeint. Der Name enthält keine Leerzeichen und auch zwischen Name und VersionsNr gibt es keine Leerzeichen. Der Name wird ggf. in Camelcase geschrieben. (z.B.: `InnerbetrieblicheStandortplanung1.1_Benutzerhandbuch.pdf`). Dadurch sind alle Dateien, die zu einer Methode bzw. Solver gehören, leichter zu finden.


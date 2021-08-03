# Funktionalität
Diese Applikation stellt Methoden und Solver zur Verfügung, die im Bereich OR verwendet werden. 
Dabei werden Informationen in Form von ....
	* Beschreibung, welche in der detaillierten Ansicht ersichtlich ist, wenn man die entsprechende Methode in Methodenübersicht, den entsprechenden Solver in der Solverübersicht oder Methoden/Solver im Downloadcenter auf den Methoden- bzw. Solvernamen anklickt.
	* technischer Dokumentation und Benutzerhandbuch zur Software, welche im Downloadcenter heruntergeladen werden kann.
Auch zugehörige Software zur Methode bzw. Solver können als ZIP-Datei im Downloadcenter heruntergeladen werden, entpackt und auf dem Endnutzergerät ausgeführt werden und ggf. in der Applikation selbst gestartet werden.
Eine detaillierte Beschreibung der Funktionalität findet siehe nächsten Abschnitte.

## Navbar
Die Navbar (Synonym: Navigationsleiste) kann auf- und zugeklappt werden mittels Klick auf das TODO-Symbol. Sie dient zum Navigieren durch die Seiten. 

Mittels Klick auf den Menüpunkt in der Navigationsleiste öffnet sich die entsprechende Seite. Im der folgenden Zeilen wird nach dem #-Symbol kurz beschrieben, was der Inhalt der jeweiligen Seite ist:
```
.
├── Home				# Home bzw. Willkommensseite
├── Methodenübersicht	# enthält Liste der Methoden, Links zum Downloadcenter sowie zur detaillierten Beschreibung der Methode
├── Solverübersicht		# enthält Liste der Solver, Links zum Downloadcenter sowie zur detaillierten Beschreibung des Solvers
├── Downloadcenter		# enthält technische Dokumentation, Benutzerhandbuch und Programm für Solver und Methoden, die heruntergeladen werden können
└── Impressum					
```
## Home
ToDo Bild
Auf der Home bzw. Willkommenseite findet man eine kurze Beschreibung zur Anwendung.


## Methoden- & Solverübersicht
ToDo Bilder
Die Methodenübersicht enthält alle Methoden, die in der Applikation zur Verfügung stehen. Hingegen beinhalt die Solverübersicht alle Solver, die in der Applikation zur Verfügung stehen. Beide Seiten enthalten Name der Methode bzw. Name des Solver, Link zur Methode- bzw. Solver - Seite mit detaillierten Beschreibung und Link zum Downloadcenter.
Der Link zur Methode- bzw. Solver - Seite mit einer detaillierten Beschreibung kann aufgerufen werden, mittels Klick auf TODO-Symbol oder auf Methoden- bzw. Solvernamen.
Der Aufruf des Links zum Downloadcenter erfolgt mittels Klick auf TODO-Symbol.
Außerdem enthält sowohl Methoden- als Solverübersicht eine Suchleiste, in welcher der Suchbegriff einfach eingegeben werden kann.
Bei Methodenübersicht kann nach Methodennamen oder nach Kategorie (z. B. Bestellmengenplanung) gesucht werden. Bei Solverübersicht kann nach Solvernamen oder nach Kategorie (z.B. Interaktive Solver) gesucht werden.

## Downloadcenter
ToDO Bild
Das Downloadcenter enthält technische Dokumentation, Benutzerhandbuch und Programm für Solver und Methoden, die heruntergeladen werden können.
Die Tabelle im Downloadcenter enthält folgende Spalten:
1.    Name der Methode/Solver mit Link zur detaillierten Ansicht,
2.    Link für Download des Benutzerhandbuches,
3.    Link für Download der technischen Dokumentation und
4.    Link zum Download der ausführbaren Datei.
Ebenso enthält das Downloadcenter eine Suchleiste, in welcher der Suchbegriff einfach eingegeben werden kann.
Bei Downloadcenter kann nach Methoden- und Solvernamen gesucht werden. 

## Anleitung für Download der *_Programm.zip Dateien
Sobald das gewünschte _Programm.zip vom DownloadCenter heruntergeladen wurde, kann das Programm entpackt werden (z.B. mithilfe von <a href="https://www.winzip.com/de/">WinZIP</a>: Rechte Maustaste auf ZIP-Datei/ "Extract to... " auswählen). In dem entzippten Ordner befindet sich entweder eine .EXE- oder .JAR-Datei, die ausgeführt werden kann. Die .EXE-Datei kann einfach mittels Doppelklick geöffnet werden, wohingegen bei der JAR-Datei gilt es weitere Schritte zu beachten (siehe nächste Überschrift). Ggf. muss der Solverpfad in der ausführbaren Datei angepasst werden (siehe <a href="https://github.com/tlau10/OR-WebSS21/blob/dev-dokumentation/documentation/Refactoring%20OR-Software%20-%20%C3%9Cbersicht.xlsx">Refactoring OR.xls</a> / Tabellenblatt ORWebSS21 kann eingesehen werden, welche Programme dies betrifft). Eine genaue Anleitung dafür befindet sich in der beigefügten READ.ME-Datei.

## Anleitung zum Ausführen/Öffnen der .JAR Dateien
<a href="https://www.giga.de/extra/java/tipps/jar-datei-oeffnen-ausfuehren-so-gehts/">
https://www.giga.de/extra/java/tipps/jar-datei-oeffnen-ausfuehren-so-gehts/</a>

## Detaillierte Ansicht von Methoden / Solver
ToDo Bild
Auf diese Ansicht gelangt man, wenn zuvor jenen Methoden- oder Solvernamen beim Downloadcenter (oder beim Methoden- oder Solverübersicht) angeklickt wird, für die bzw. den man sich interessiert. Diese Seite enthält nähere Information zur Methode bzw. zum Solver, ein Link zum Downloadcenter sowie ggf. ein Link zum Ausführen der Methode bzw. des Solvers in der Applikation selbst.
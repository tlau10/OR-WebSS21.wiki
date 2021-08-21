
Die Version sind nach Alter absteigend geordnet.<br>
(Älteste Version = 1. Überschrift usw.) <br>
Notiz für zeitliche Einordnung: Ab 23.03.2021 stand uns die Methodenbank zur Verfügung. Am 13.4.2021 konnten wir auf einen Teil des Projektes (inkl. Sourcecodes) von ORWeb_SS2017 zugreifen, welche uns von Herrn Eiermann zur Verfügung gestellt wurde. Am 22.04.2021 erhielten von Herrn Önnisan wir weitere Versionen: ORAlpha_WS1516, Methodenbank_SS2018 und  Teamprojekt_WS1718. Am 26.05.2021 haben wir einen Abzug vom letzten Stand des GitRepos ORWeb_SS2017 von Markus Jäckle erhalten. Alle Projektversionen können hier gedownloadet werden: https://bwsyncandshare.kit.edu/s/ZkmsbYKNteArwZK (Anmeldung:  Mitglied im bwSync&Share-Verbund /"HTWG Konstanz" / Proceed / eigener Hochschul-Acc + eigenes PW). 

# Methodenbank
Die <a href="https://github.com/tlau10/Methodenbank">Methodenbank</a> wurde uns anfangs zur Verfügung gestellt. 
Im  Excel-Sheet <a href="https://github.com/tlau10/OR-WebSS21/blob/5e7d4e2f34ddc99033c6cf4cee1ac7827a95a2cd/documentation/Refactoring%20OR-Software%20-%20%C3%9Cbersicht.xlsx">Refactoring OR-Software</a> kann im Tabellenblatt "Methodenbank_ALT_Übersicht" ein erster Überblick gewonnen werden. Im Tabellenblatt "Methodenbank_ALT_Solver" analysierten wir folgende Details über die Solver:
* Funktionert der Solver?
* Gibt es eine dazugehörige Doku?
* Wo ist die Ausführungsdatei des Solvers zu finden?
* Ist der Sourcecode kommentiert?
* In welcher Programmiersprache ist der Solver geschrieben worden?
* Gibt es für den Solvern Java Code bzw. Bibliotheken? (Ursprünglich wollten wir die Methodenbank in Java refactoren)

Auch für Methoden wurde eine Analyse im Tabellenblatt "Methodenbank_ALT_Methoden" durchgeführt. Spalte A+B zeigt die Ordnerstruktur vom Ordner Datei. In Spalte C+D ist die Ordnerstruktur im Ordner Methoden aufgelistet. In Spalte G ist die Ordnerstruktur so wie in der OR_Alpha.exe bzw. im or-alpha.xml abgebildet. Im ersten Schritt viel auf, dass sich im Ordner Methoden einige Methoden doppelt vorkommen (Spalte C: orange gekennzeichnet). Anschließend wurde identifiziert, welche Methoden in OR_Alpha eingepflegt wurden und welche nicht (Spalte E: rot markiert, falls Methode nicht in OR_Alpha enthalten ist). Danach analysierten wir folgende weitere Details:
* Ist die Methode eine Native oder Web-Methode?
* Wo ist die Ausführungsdatei des Solvers zu finden?
* In welcher Programmiersprache wurde die Methode geschrieben?
* Gibt es sonstige Auffälligkeiten?

# ORAlpha_WS1516
Bei diesem Projekt <a href="https://bwsyncandshare.kit.edu/s/CY7j5X5mwFGg9JN">ORAlpha_WS1516</a> hatten wir uns nur in den Sourcecode eingelesen.

# ORWeb_Teamprojekt_SS17
Einen weiteren Überblick ist im Excel-Sheet <a href="https://github.com/tlau10/OR-WebSS21/blob/5e7d4e2f34ddc99033c6cf4cee1ac7827a95a2cd/documentation/Refactoring%20OR-Software%20-%20%C3%9Cbersicht.xlsx">Refactoring OR-Software</a> in Tabellenblätter "OR_Web_SS17" sowie "OR_Web_SS17_MariaDB" ersichtlich. Auch gibt es hierzu eine <a href="https://github.com/tlau10/OR-WebSS21/blob/dev-dokumentation/documentation/Vorherige%20Projekte/SS17_ORWeb_technisches_Handbuch.pdf">technische Dokumentation</a>. Das ORWeb_Teamprojekt_SS17 inkl. Sourcecode steht <a href="https://github.com/tlau10/OR-WebSS21/blob/dev-dokumentation/documentation/Vorherige%20Projekte/ORWeb_Teamprojekt_SS17.zip">hier</a>als ZIP-Datei zum Download zur Verfügung.

## Wichtigsten Daten auf einen Blick
Die Voraussetzung für den Zugriff auf diese IP-Adresse bzw. Webseite ist eine bestehende VPN-Verbindung zur Hochschule Konstanz sowie ggf. eine Freischaltung dafür vom Rechenzentrum Konstanz (rechenzentrum@htwg-konstanz.de ). 

<br>
<table>
<tr>
  <td>IP-Adresse</td>
  <td> <a href="http://141.37.122.49/">http://141.37.122.49/</a></td>
</tr>
<tr>
  <td>Web-Seite</td>
  <td> <a href="http://or.in.htwg-konstanz.de/">http://or.in.htwg-konstanz.de/</a></td>
</tr>
<tr>
  <td>Login-Daten für ORWeb</td>
  <td>
      <table>
        <tr>
           <th> user</th>
           <th> pw</th>
        </tr>
        <tr>
           <td>admin@orweb.de </td>
           <td>.h7;KE!3d6\*+RVzb</td>
        </tr>
      </table>
</tr>
<tr>
  <td>SSH</td>
  <td>
     <table>
        <tr>
           <th> user</th>
           <th> pw</th>
        </tr>
        <tr>
           <td>root</td>
           <td>37j36g=fo)4)</td>
        </tr>
        <tr>
           <td>orweb</td>
           <td>(4t44K6@8Ka/</td>
        </tr>
 </table>
  </td>
</tr>
<tr>
  <td>Maria DB</td>
  <td>
     <table>
        <tr>
           <th> user</th>
           <th> pw</th>
        </tr>
        <tr>
           <td>root</td>
           <td>3N473pP=t8cM</td>
        </tr>
        <tr>
           <td>orweb</td>
           <td>4dpGn9wH4M98</td>
        </tr>
   </table>
  </td>
</tr>

</table>
<br>

**************************************************************************************************************************************
## Zugriff mittels SSH
Voraussetzung: Zugriff auf den Web-Server kann per E-Mail an klaus.eiermann@htwg-konstanz.de freigeschalten werden.
Hinweis:  Der letzte Commit, laut .git Folder der auf diesem Server liegt, erfolgte am 21.06.2017. Eine aktuellere Version ist <a href="https://github.com/tlau10/OR-WebSS21/blob/dev-dokumentation/documentation/Vorherige%20Projekte/ORWeb_Teamprojekt_SS17.zip">ORWeb_Teamprojekt_SS17.zip</a> zu finden.<br>
1. PowerShell öffnen		
2. Folgendes eingeben, z.B.:	`ssh orweb@141.37.122.49`
     (Syntax: `ssh user@ip-adresse`)	<br>	
                           user: orweb <br>
                           user: root<br>
                           ip-adresse: 141.37.122.49
3. Passwort eingeben:<br>
	PW für orweb: (4t44K6@8Ka/ <br>
	PW für root: 37j36g=fo)4)
4. Aufs benötigte Verzeichnis wechseln:	<br>
 bei orweb: `cd git`<br>
 bei root: `cd /home/orweb/git`
5. Inhalt auflisten:	`ls -al`
6. Verbindung schließen:	`exit`

### Login mittels PuTTy
Falls man die SSH-Verbindung öfters benötigt, kann man mittels PuTTy sich schneller einloggen.
Voraussetzung: Bestehende VPN-Verbindung
1. Download <a href="https://www.putty.org/">PuTTy</a>
2. PuTTy installieren
3. PuTTy Verknüpfung senden an Desktop
4. Rechte Maustaste auf PuTTy Verknüpfung / Eigenschaften auswählen
5. Bei Ziel folgendes eintragen: `"[Speicherpfad_von_putty.exe]" [user]@[ip-adresse] -pw [pw]` <br>
(z.B. `"C:\Program Files\PuTTY\putty.exe" root@141.37.122.49 -pw 37j36g=fo)4)`)
6. Übernehmen / OK
7. Doppelklick auf die eben eingerichtete Verknüpfung, um die Verbindung aufzubauen.


### MariaDB Zugriff mittels SSH
1. `mysql -u <user> -p`	<br>
             Ersetze `<user> ` mit root  oder	orweb
2. PW eingeben	<br>
 für root: 3N473pP=t8cM <br>
 für orweb: 4dpGn9wH4M98 <br>
3. `SHOW DATABASES;`		
4. `USE orweb;`		
5. `SHOW TABLES;`		
6. `SELECT * FROM user;`	

### Aufgetretene Probleme & weitere gewonnene Erkenntnisse
#### Hauptproblem
Öffnet man die Webseite von ORWeb im Browser und navigiert man zu Administration/Login, so wird man aufgefordert die E-Mail-Adresse und Passwort einzugeben. Versucht man diese Daten einzugeben, wird die Fehlermeldung "invalid credentials" geworfen.

#### import.sql
Im ORWeb_Teamprojekt_SS17\master\ORWeb_Frontend\src\main\resources\import.sql sind die Benutzerdaten, die in die Datenbank vermutlich eingefügt werden sollten. In dieser Datei ist das Connection Profile leer und der Status "Disconnected, Auto Commit". In der READ.ME von ORWeb_Frontend kann man zu dem Eintrag "import.sql" Folgendes finden:

    #### database access
    	* while developing a embedded h2 in-memory db is used
    	* DB Tables are user, method, solver, downloads, chart_visited
    	* the schema is automatically created by hibernate when the application starts
    	* the necessary initial data for the db is loaded from the [import.sql]((src/main/resources/import.sql) file
    	* you can connect a console for the db at http://localhost:8080/consoley
    	* credentials for the console login: **user: "sa"** / **password: "<blank>"** / **jdbc url: "jdbc:h2:mem:testdb"** 

Dies ist insofern interessant, weil im pom.xml ist nur die Dependency für MariaDB (und nicht von h2) eingerichtet wurde. Auch das Verbinden zur Console http://localhost:8080/console funktioniert nicht und wirft einen Fehler mit Fehlercode 404. Im import.sql fanden wir die private E-Mail-Adresse von Stephen Beck, über welche wir ihn kontaktierten und um Hilfe fragten. Über ihm erhielten wir später Kontakt zu Markus Jäckle.

#### MariaDB & .mysql_history
Zu diesem Zeitpunkt hatten wir nur Zugriff auf mittels SSH und keine grafische Oberfläche.
Wenn man zugreift auf den WebServer und anschließend "top" im SSH eingibt, sieht man die aktuell laufenden Prozesse auf dem WebServer. Dann kann man auf den eigenen Rechner die ORWeb-Website aufrufen und beim Login von ORWeb_SS17 sich versuchen einzuloggen. Als die Login-Request versendet wurde, taucht in top kurz der Prozess "mysqld" auf. (q drücken,um top wieder zu schließen.)
Nach einer weiteren Recherche haben wir herausgefunden, dass der Prozess von einer MariaDB (also nicht H2 DB) ausgeht.
Mittels SSH kann man in der Konsole Befehle ausführen (siehe <a href="https://github.com/tlau10/OR-WebSS21/wiki/Vorherige-Projektversionen/_edit#mariadb-zugriff-mittels-ssh">MariaDB Zugriff mittels SSH</a>). Es steht bei table `user` ein anderes PW für admin@orweb.de als im import.sql.<br>

Loggt man sich mittels SSH/PuTTy ein und gibt den Befehl `ls -al` ein, so findet man im Verzeichnis ein `.mysql_history`-Ordner vor. 
Hier ist eine Historie über alle eingegebenen Befehle für MariaDB ersichtlich. Im Excel-Sheet <a href="https://github.com/tlau10/OR-WebSS21/blob/dev-dokumentation/documentation/Refactoring%20OR-Software%20-%20%C3%9Cbersicht.xlsx">Refactoring OR-Software</a> / Tabellenblatt OR_Web_SS17_MariaDB sind alle Passwörter aufgelistet, die wir probiert aufgelistet hatten. 

#### VNC
Loggt man sich mittels SSH/PuTTy ein und gibt den Befehl `ls -al` ein, so findet man im Verzeichnis ein `.vnc`-Ordner vor. VNC ist ähnlich wie Remote Desktop Protokoll (RDP) (Remotedesktop Verbindung /TeamViewer). Virtual Network Computing (VNC) ist eine Software, die den Bildschirminhalt eines entfernten Rechners auf einem lokalen Rechner anzeigt und im Gegenzug Tastatur- und Mausbewegungen des lokalen Rechners an den entfernten Rechner sendet. Dadurch hätte man eventuell den Sourcecode am Web-Server debuggen können. Im RZ war leider nicht bekannt, wie die Zugangsdaten für diesen VNC-Server lauten. Nach unseren erfolglosen Versuchen uns eine VNC-Verbindung herzustellen und da die Neukonfigurierung eines VNC-Servers zu viel Zeit in Anspruch nehmen würde, entschlossen wir uns, dass wir im nächsten Schritt versuchen, OR-Web lokal auf unseren eigenen Rechnern laufen zu lassen.

<i>Kurze Anleitung für VNC:</i>
1. Download & Installieren: <a href="https://de.softonic.com/download/tigervnc/windows/post-download">https://de.softonic.com/download/tigervnc/windows/post-download</a>
1. `vncserver -list` : Befehl im PuTTy eingeben; zeigt ein TigerVNC an & aktive Verbindungen an
1. Befehl fürs Starten des VNC Servers im PuTTy eingeben: `vncserver`
1. Zugriff mittels VNC Viewer: Starte VNC Viewer auf eigenen PC
1. Eingabe der IP: `141.37.122.49[:Port]`
1. Befehl fürs Beenden des VNC-Servers im PuTTy eingeben: `vncserver –kill`
	
<i>Unsere Versuche:</i>
1. `xtigervncviewer -SecurityTypes VncAuth -passwd /home/orweb/.vnc/passwd :2` wird vorgeschlagen von VNC-Server nach dem Start
1. Firewall ganz abschalten: kommt andere Fehlermeldung (Vermutlich weil RZ generell keinen Zugriff ohne Firewall erlaubt)
1. Firewall Ports 5900, 5800 öffnen

<i>Manual für TigerVNC:</i>	<a href="https://tigervnc.org/doc/vncviewer.html">https://tigervnc.org/doc/vncviewer.html</a>
**************************************************************************************************************************************

## Anleitung fürs lokale Laufenlassen von ORWeb
1. Projekt in IDE öffnen
1. `cd ORWeb_Common`
2. `mvn clean install` (-> Falls hier Fehler auftritt, ist Fehlerbehandlung im Abschnitt "Fehler mvn unbekannt" oder "Fehler java.xml.bind" ersichtlich.)
3. `cd ../ORWeb_LPS`
4. `mvn clean install`
5. `cd ../ORWeb_Frontend`
6. `npm install`
7. `gulp`  (-> Falls hier Fehler auftritt, ist Fehlerbehandlung im Abschnitt "Fehler gulp" ersichtlich.)
8. `mvn clean install`  (-> Falls hier Fehler auftritt, ist Fehlerbehandlung im Abschnitt "Fehler MariaDB" ersichtlich.)
9. Tomcat konfigurieren (siehe unten)
10. ORWeb_Frontend / src/main/java  / de.htwg.orweb öffnen
11. OrwebApplication.java öffnen / Bean Kommentierung aufheben (Zeile 31 - 37) & import Bibliotheken
12. Rechte Maustaste auf  OrwebApplication.java / Run As / Run Configurations ...
13. Register "Arguments" / Program arguments: "passwort" /Apply /Run


### Fehler mvn unbekannt
https://mkyong.com/java/how-to-set-java_home-on-windows-10/

### Fehler java.xml.bind

in jede pom.xml (also: von ORWeb_Common,ORWeb_Frontend und ORWeb_LPS) zwischen den `<dependencies>`-Tags hinzufügen:<br>
`		<dependency>
			<groupId>jakarta.xml.bind</groupId>
			<artifactId>jakarta.xml.bind-api</artifactId>
			<version>2.3.2</version>
		</dependency>`

### Fehler gulp

a. Falls ihr schon eine lokale gulp Version habt, könnt ihr folgenden Befehl ausführen:
`npm uninstall -l gulp `

b. gulp  installieren: `npm install --global gulp-cli`

c. lokale version von gulp installieren: `npm install --save-dev gulp`

d. Befehl, um Package für neuere Version von runSequence für gulpfile.js zu installieren: `npm install gulp4-run-sequence`

e. gulpfile.js im ORWeb_Frontend mit gulpfile.js mit der folgenden aktualisierten Version ersetzen: https://github.com/tlau10/OR-WebSS21/blob/dev-dokumentation/documentation/Vorherige%20Projekte/gulpfile.js

f. Befehl, um Package für neuere Version von folders für gulpfile.js zu installieren:  `npm i gulp-folders-4x` <br>

HINWEISE:
* gulp ist ein  Taskrunner, d.h. führt automatisiert wiederholbare Aufgaben aus (z.B. kompellieren von Code)
* Bei Version <3.6.2  taucht Fehlermeldungen "Unsupported gulp version"  bzw. "primordials is not defined" auf.
Ab Version 3.7.0 wird gulp version wieder supported (Stand 27.04.2021)


### Fehler MariaDB
https://mariadb.org/download/ <br>
**WICHTIGER HINWEIS!**  Sollte nach der Installation dein Rechner extrem langsam starten, dann drücke Windows-Taste, gib "Dienste" ein, wähle mit der rechten Maustaste aus der Liste die MariaDB aus, klick auf Eigenschaften und wähle den Starttyp "Manuell" aus.  <br>

a. Bei Installation PW von root verwenden: 3N473pP=t8cM

b. "MySQLClient (MariaDB)" starten

c. PW von root eingeben (Copy+ Paste funktioniert nicht - also PW abtippen)

d. Folgenden Befehl ausführen: `CREATE USER orweb IDENTIFIED BY '4dpGn9wH4M98';`

e. Folgenden Befehl ausführen: `CREATE USER 'orweb'@'%';`

f. Folgenden Befehl ausführen: `CREATE DATABASE orweb;`

g. Folgenden Befehl ausführen: `grant all on orweb.* to orweb@localhost identified by '4dpGn9wH4M98';`

Hinweis: mit den Befehl `select user, password, host from mysql.user;` findet man heraus, welche user in der DB bereits existieren

### Fehler java.lang.ExceptionInInitializerError bzw. MojoExecutionException
In der ORWeb_Frontend / pom.xml ab zeilen 66-70 ersetzen mit:
`<dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>1.16.22</version>
        </dependency>`

### 9. Tomcat konfigurieren
Rechte Maustaste auf ORWeb_Frontend / Others / Server / Apache / TomCat & JRE auswählen <br>
Laut ORWeb_Frontend/READ.ME sind folgende Einstellungen zu setzen:

    Port: 8081
    Location: /opt/tomcat8
    Start/Stop: /etc/init.d/tomcat8 start/stop


Weiterführende Quellen:<br>
https://www.torsten-horn.de/techdocs/jee-tomcat-eclipse.htm<br>
https://crunchify.com/tomcat-starts-but-home-page-does-not-open-on-browser-with-url-http-localhost8080/

# Teamprojekt_WS1718
Von diesem Projekt <a href="https://bwsyncandshare.kit.edu/s/HQ7ANtftDQcn8iN">Teamprojekt_WS1718</a> ist nur Dokumentation vorhanden, aber wir erhielten dazu kein Sourcecode.

# MethodenbankSS18
Im  Excel-Sheet <a href="https://github.com/tlau10/OR-WebSS21/blob/dev-dokumentation/documentation/Refactoring%20OR-Software%20-%20%C3%9Cbersicht.xlsx">Refactoring OR-Software</a> im Tabellenblatt "OR_AlphaSS18" wurde dokumentiert, welche Solver und Methoden ausführbar bzw. nicht ausführbar sind und ob dazugehörige Dokumentation vorhanden ist oder fehlt. Der Sourcecode von diesem Projekt ist <a href="https://bwsyncandshare.kit.edu/s/MSHXabPZtAaNfLT">hier</a> auffindbar.

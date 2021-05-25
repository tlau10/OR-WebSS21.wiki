# Vorgegangene Projekt-Versionen
Die Version sind nach Alter absteigend geordnet.<br>
(Älteste Version = 1. Überschrift usw.) <br>

## Methodenbank
[TODO Verlinkung zu Excel + Sourcecode einpflegen]: <> 

## ORAlpha_WS1516
[TODO Verlinkung zu Excel + Sourcecode einpflegen]: <> 

## ORWeb_Teamprojekt_SS17

[TODO Verlinkung zu Excel + Sourcecode einpflegen]: <> 
**************************************************************************************************************************************
### Zugriff mittels SSH
Voraussetzung: Zugriff auf den Web-Server kann per E-Mail an klaus.eiermann@htwg-konstanz.de freigeschalten werden.
1. PowerShell öffnen		
2. Folgendes eingeben, z.B.:	`ssh orweb@141.37.122.49`
     (Syntax: `ssh user@ip-adresse`		
                           user: orweb
                           user: root
                           ip-adresse: 141.37.122.49
3. Passwort eingeben:<br>
	PW für orweb: (4t44K6@8Ka/ <br>
	PW für root: 37j36g=fo)4)
4. Aufs benötigte Verzeichnis wechseln:	<br>
 bei orweb: `cd git`<br>
 bei root: `cd /home/orweb/git`
5. Inhalt auflisten:	`ls -al`
6. Verbindung schließen:	`exit`

#### MariaDB Zugriff mittels SSH
1. `mysql -u <user> -p`	<br>
             Ersetze `<user> ` mit root  oder	orweb
2. PW eingeben	<br>
 für root: 3N473pP=t8cM <br>
 für orweb: 4dpGn9wH4M98 <br>
3. `SHOW DATABASES;`		
4. `USE orweb;`		
5. `SHOW TABLES;`		
6. `SELECT * FROM user;`	

**************************************************************************************************************************************

### Anleitung fürs Lokal laufen lassen auf ORWeb
1. `cd ORWeb_Common`
2. `mvn clean install` (-> Falls hier Fehler auftritt, ist Fehlerbehandlung im Abschnitt "Fehler mvn unbekannt" oder "Fehler java.xml.bind" ersichtlich.)
3. `cd ../ORWeb_LPS`
4. `mvn clean install`
5. `cd ../ORWeb_Frontend`
6. `npm install`
7. `gulp`  (-> Falls hier Fehler auftritt, ist Fehlerbehandlung im Abschnitt "Fehler gulp" ersichtlich.)
8. `mvn clean install`  (-> Falls hier Fehler auftritt, ist Fehlerbehandlung im Abschnitt "Fehler MariaDB" ersichtlich.)
9. Tomcat konfigurieren (siehe unten)


#### Fehler mvn unbekannt
https://mkyong.com/java/how-to-set-java_home-on-windows-10/

#### Fehler java.xml.bind

in jede pom.xml (also: von ORWeb_Common,ORWeb_Frontend und ORWeb_LPS) zwischen den <dependencies>-Tags hinzufügen:
"		<dependency>
			<groupId>jakarta.xml.bind</groupId>
			<artifactId>jakarta.xml.bind-api</artifactId>
			<version>2.3.2</version>
		</dependency>"

#### Fehler gulp
[TODO Verlinkung zu gulpfile einpflegen]: <> 

a. Falls ihr schon eine lokale gulp Version habt, könnt ihr folgenden Befehl ausführen:
`npm uninstall -l gulp `

b. gulp  installieren: `npm install --global gulp-cli`

c. lokale version von gulp installieren: `npm install --save-dev gulp`

d. Befehl, um Package für neuere Version von runSequence für gulpfile.js zu installieren: `npm install gulp4-run-sequence`

e. gulpfile.js im ORWeb_Frontend mit gulpfile.js von discord/notizen ersetzen 

f. Befehl, um Package für neuere Version von folders für gulpfile.js zu installieren:  `npm i gulp-folders-4x` <br>

HINWEISE:
* gulp ist ein  Taskrunner, d.h. führt automatisiert wiederholbare Aufgaben aus (z.B. kompellieren von Code)
* Bei Version <3.6.2  taucht Fehlermeldungen "Unsupported gulp version"  bzw. "primordials is not defined" auf.
Ab Version 3.7.0 wird gulp version wieder supported (Stand 27.04.2021)


#### Fehler MariaDB
https://mariadb.org/download/ <br>
a. Bei Installation PW von root verwenden: 3N473pP=t8cM

b. "MySQLClient (MariaDB)" starten

c. PW von root eingeben (Copy+ Paste funktioniert nicht - also PW abtippen)

d. Folgenden Befehl ausführen: `CREATE USER orweb IDENTIFIED BY '4dpGn9wH4M98';`

e. Folgenden Befehl ausführen: `CREATE USER 'orweb'@'%';`

f. Folgenden Befehl ausführen: `CREATE DATABASE orweb;`

g. Folgenden Befehl ausführen: `grant all on orweb.* to orweb@localhost identified by '4dpGn9wH4M98';`

Hinweis: mit den Befehl `select user, password, host from mysql.user;` findet man heraus, welche user in der DB bereits existieren

#### Fehler java.lang.ExceptionInInitializerError bzw. MojoExecutionException
In der ORWeb_Frontend / pom.xml ab zeilen 66-70 ersetzen mit:
```<dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>1.16.22</version>
        </dependency>```

#### 9. Tomcat konfigurieren

a.	RM auf ORWeb_Frontend / Others / Server / Apache / TomCat & JRE auswählen

b.	Tab Server / Server auswählen & starten

c.	ORWeb_Frontend /  src/main/java		/  de.htwg.orweb	/ 	OrwebApplication.java öffnen

d.	Run As Java Applikation With Configuration ... mit Parameter "passwort" 


## Teamprojekt_WS1718
kein Sourcecode

[TODO Verlinkung zu Doku]: <> 

## MethodenbankSS18
[TODO Verlinkung zu Excel + Sourcecode einpflegen]: <> 


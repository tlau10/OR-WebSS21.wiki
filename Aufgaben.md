# Allgemeine Designentscheidungen
Hier werden die Designentscheidungen beschrieben, die den Großteil von der Applikation oder die ganze Applikation betreffen.

Auf alle Seiten außer bei Home-Seite befindet sich oben rechts Breadcrumbs. 

Ebenso einigten wir uns darauf, dass Methoden-, Solverübersicht sowie DownloadCenter in einer tabellarischen Form dargestellt wird. Um diese tabellarische Form zu realisieren, gibt es viele verschiedene Möglichkeiten. Die folgenden haben wir der Reihe nach ausprobiert:
1. HTML (ToDo Verlinkung): Hier wurde ein <table> in html-Code erzeugt und die Daten statisch eingetragen.  
2. HTML + JavaScript (ToDo Verlinkung): Hier wurden die Daten dann ausgelagert in einem JavaScript-Array und in ein <v-simple-table> eingefügt. 
3. V-DataTable (ToDo Verlinkung): V-DataTable bietet viele zusätzliche Funktionen (wie z.B. <a href="https://vuetifyjs.com/en/components/data-tables/#grouping"> Gruppierung von Daten</a>).<br> 
Da wir uns schlussendlich auf den V-DataTable geeinigt hatten, fällten wir weitere Entscheidungen:
* Gruppierung wird verwendet<br>
Quellen:<br>
https://www.youtube.com/watch?v=lv-KHdoeSoI<br>
https://www.youtube.com/watch?v=6FsM3ZhfQwU<br>
https://vuetifyjs.com/en/components/data-tables/#grouping<br>
* Table Footer wird immer ausgeblendet
* In der 1. Spalte befindet sich immer Name der Methode bzw. Solver. Ein Klick auf 1. Spalte leitet den User weiter zur detaillierten Ansicht der Methode bzw. des Solvers.
* Die Icons für die letzten Spalten wurden von der Seite <a href="https://materialdesignicons.com/">https://materialdesignicons.com/</a> ausgewählt, da diese Seite jede Menge Icons anbietet und auch mithilfe von Suchbegriffen die gewünschten Icons schnell gefunden werden können.
* Außerdem wird eine Suchleiste bei der Tabelle zur Verfügung gestellt, in der man den Suchbegriff eingeben kann und die Zeile, die den Suchbegriff enthält, angezeigt wird.  
	* Mögliche Suchbegriffe je View:
		* Bei Methodenuebersicht kann nach Methodennamen gesucht werden
		* Bei Solveruebersicht kann nach Solvernamen gesucht werden
		* Bei DownloadCenter kann nach Methoden- und Solvernamen gesucht werden 
	* Quellen: 
https://vuetifyjs.com/en/components/data-tables/#custom-filter
https://youtu.be/lv-KHdoeSoI?t=2488

Eine weitere Alternative für die tabellarische Ansicht, die wir nicht verwendeten, wäre IndexDB oder Localbase. Dabei werden die Daten in eine Datenbank ausgelagert und dynamisch in den Tabellen geladen werden.
Da wir so wenig Schnittstellen wie möglich haben wollten, entschlossen wir uns gegen diese Alternative.
Literaturempfehlung: 
 - Für IndexDB: E-Book Titel: Building Progressive Web Applications with Vue.js, Autor: Carlos Rojas, Erscheidungsjahr: 2020, ISBN: 978-1-4842-5333-5  (steht als Download in der HTWG Bib zu Verfügung)
 - Für Localbase: https://www.youtube.com/watch?v=KJnupY2HPCg

# Methodenübersicht
## Aufbau & Gruppierung der Tabelle
Der erste Entwurf sieht wie folgt aus: 
TODO
<br> 

Die Methodenübersicht besteht aus einer Tabellen mit 3 Spalten:
1. Name der Methode mit Link zur detaillierten Ansicht
2. Link zur detaillierten Ansicht
3. Link zum DownloadCenter<br>

Gruppierung erfolgt hier nach Kategorie der Methode. 

## Features
Mittels Klick auf das Icon in der 3. Spalte wird die Seite des DownloadCenters an entsprechender Position geöffnet. Im DownloadCenter kann das Benutzerhandbuch, technische Doku oder die Files der zuvorausgewählten Methode gedownloadet werden.<br>
Quellen:
* Quelle für Verwendung von `id` :<br>
 https://stackoverflow.com/questions/24739126/scroll-to-a-specific-element-using-html<br>
* Quelle für auf nächste Seite verlinken:<br>
 https://stackoverflow.com/questions/56199247/how-to-scroll-to-a-specific-anchor-using-a-router-link<br>
* Quelle für router/index.js:<br>
 https://stackoverflow.com/questions/40341939/how-to-create-anchor-tags-with-vue-router<br>
* Weiterführende Quelle für `id` weitergeben:<br>
 https://youtu.be/-uCUCmrNgeo?t=702<br>
* Weiterführende Quelle bzgl. Routing Dokumentation:<br>
 https://router.vuejs.org/api/#router-link-props<br>
* Weiterführende Quelle bzgl. Hash vs History Routing<br>
 https://www.youtube.com/watch?v=js5Sr_ZSHDs<br>

# DownloadCenter
## Aufbau & Gruppierung der Tabelle
Die Tabelle im DownloadCenter besteht aus 4 Spalten:
 1. Name der Methode/Solver mit Link zur detaillierten Ansicht
 2. Link für Download des Benutzerhandbuches
 3. Link für Download der technischen Dokumentation
 4. Link zum Download der ausführbaren Datei

Die Gruppierung erfolgt hier nach Typ (also: Methode oder Solver). Wir haben uns gegen eine zusätzliche Gruppierung nach Kategorien entschieden, weil man sonst zu viel herum klickt. Diese zusätzliche Gruppierung hätte mit einer V-treeview vermutlich umgesetzt werden können.
- V-treeview in v-data-table      
https://github.com/vuetifyjs/vuetify/issues/9466
https://vuetifyjs.com/en/components/treeview/#examples
--> https://www.npmjs.com/package/v-tree-data-table
--> https://stackoverflow.com/questions/65761782/vuetify-tree-data-table
--> https://jsfiddle.net/arnedesmedt/7my8L42q/?ref=madewithvuejs.com

### Ordnerstruktur & Namenskonvention für herunterladbare Files im public-Ordner
Im public-Ordner befindet sich 2 Unterordner ( Methoden und Solver).
Darin werden die Dateien wie folgt abgespeichert: <br>

`<NameVersionsNr>_Benutzerhandbuch.pdf`: enthält Dokumentation für einen Benutzer. <br>
`<NameVersionsNr>_Dokumentation.[pdf|zip]`: enthält die technische Dokumentation(en).<br>
`<NameVersionsNr>_Programm.zip`: enthält das ausführbare Programm (entweder .jar oder .exe) der Methode bzw. des Solvers. Wir haben uns dagegen entschieden, zusätzlich den Sourcecode der Methode bzw. des Solvers bereitzustellen, da wir die Applikation so schlank wie möglich halten wollen.<br>

## Funktionalität
### Download der Dateien
Die größte Herausforderungen war hier die Funktionalität, Dateien (Handbuch, technische Dokumentation sowie Sourcecode) herunterladen zu können, herzustellen. Dies wurde schlussendlich gewährleistet durch ein `v-btn` mithilfe der `download`-Property sowie der Verlinkung `:href`, die auf das File, das zwingend im Ordner public (oder einen Unterordner von public) verweist. Die Syntax lautete dann wie folgt: `<v-btn :href="'public/<fileName>'" download>`.

#### Verworfene Umsetzungsalternativen
Die folgenden Umsetzungsalternativen hatten wir verworfen, da die zuvor genannte Lösung am einfachsten & am elegantesten umzusetzen war.

**Axios**<br>
--> https://www.youtube.com/watch?v=jmwbDWcHH1s
--> https://codepen.io/nigamshirish/pen/ZMpvRa
https://stackoverflow.com/questions/53772331/vue-html-js-how-to-download-a-file-to-browser-using-the-download-tag<br>
https://medium.com/js-dojo/force-file-download-in-vuejs-using-axios-a7fe1b5dfe7b<br>
https://www.npmjs.com/package/vue-axios<br>
https://www.youtube.com/watch?v=UnqTTQSksy0<br>

**Vue Ressource** <br>
-->https://codepen.io/nigamshirish/pen/ZMpvRa<br>
https://javascript.tutorialink.com/how-to-download-a-vue-file-as-pdf-file-in-vuejs/<br>
https://stackoverflow.com/questions/51073691/how-to-use-links-to-download-pdf-files-in-vue-nuxt<br>

**Firebase**<br>
https://stackoverflow.com/questions/63590279/how-to-download-a-file-from-firebase-storage-in-a-vue-web-app<br>
Firebase dient zum Speichern von Daten & Dateien - Nachteil: Login erforderlich<br>

### Ausgeblendete Icons
Ist ein Link für Download des Benutzerhandbuches oder technischen Dokumentation nicht vorhanden, so wird das Icon ausgeblendet (Quelle: https://stackoverflow.com/questions/34469587/how-to-compare-v-if-with-a-value-in-vue-js/34472503).
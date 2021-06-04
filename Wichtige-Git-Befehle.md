# Wichtige Git-Befehle fürs Terminal

Voraussetzung:
* Gewünschtes Git-Repo geclont
* Navigieren zum Order, der .git-Ordner enthält
## Basics
<table>
<tr>
<td> git pull </td>
<td> Änderungen ziehen; Branch aktualisieren </td>
</tr>
<tr>
<td> git commit -m "This is a commit Message"  </td>
<td> Änderung lokal speichern und mit Commit-Message dokumentieren</td>
</tr>
<tr>
<td> git push </td>
<td> Änderungen auf den Branch drücken </td>
</tr>
<tr>
<td> git status</td>
<td> aktuellen Stand zu Änderungen, Branches, Commits anzeigen lassen </td>
</tr>
<tr>
<td> git log</td>
<td>alle commits anzeigen</td>
</tr>
</table>


## Neuen Branch erstellen
Wie in <a href="https://github.com/tlau10/OR-WebSS21/wiki/Das-Projekt#organisation">Projekt/Organisation</a> bereits erwähnt, wird je Aufgabe ein neuer Branch erstellt.
1.  Letzte Änderungen auf den Master-Branch ziehen:
`git pull`
2.  Neuen Branch erstellen und in diesen Branch wechseln:
`git checkout -b [name_vom_neuen_branch]`
3.  Neuen Branch auf Git pushen:
`git push origin [name_vom_neuen_branch]`

## Branches zusammenführen
1. In den Master-Branch wechseln: `git checkout master`
1. Zusammenführung (Merge) von einem Branch in den Master: `git merge [name_von_branch_von_dem_Änderungen_übernommen_werden_sollen]`<br>

Bei einem "Merge conflict" kann `git status`  oder `git diff [master] [name_von_branch_von_dem_Änderungen_übernommen_werden_sollen]` in der Commandozeile ausgeführt werden, um nähere Details dazu zu erfahren. Falls man vorab schon vermutet, dass es zu einem Merge Conflict kommt, wäre es empfehlenswert, den Branch mittels Visual Studio Code zu mergen, da man dort besser sehen kann, welche Änderungen übernommen werden sollen und welche nicht.

## Letzten Commit rückgängig machen, wenn bereits gepusht wurde
1. `git reset --hard [commit_hash]`
1. `git commit -m "revert"`
1. `git push -f origin main`<br>

## Letzten Commit rückgängig machen, wenn bereits gepusht wurde
1. `git revert <commit hash>`
1. `git commit -m "revert"`
1. `git push`

##Head auf älteren Commit setzen
1. `git reset --hard <commit_hash_von_neuem_Head>`
1. `git push -f origin <branch_name>`<br>

## Letzten Commit rückgängig machen, wenn noch <i>nicht</i> gepusht wurde
`git reset --soft HEAD~1`

# Wichtige Git-Befehle für VisualStudio Code
## Einrichten von Git Repo + Commit + Push
<a href="https://youtu.be/3Tn58KQvWtU">https://youtu.be/3Tn58KQvWtU</a>

## Arbeiten mit Shortcut: Strg+Shift+P
<a href="https://youtu.be/ghL-KlAhBnc?t=1980">https://youtu.be/ghL-KlAhBnc?t=1980</a>

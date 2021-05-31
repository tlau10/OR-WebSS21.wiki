Voraussetzung:
* Gewünschtes Git-Repo geclont
* Navigieren zum Order, der .git-Ordner enthält
# Basics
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
</table>


# Neuen Branch erstellen
Wie in <a href="https://github.com/tlau10/OR-WebSS21/wiki/Das-Projekt#organisation">Projekt/Organisation</a> bereits erwähnt, wird je Aufgabe ein neuer Branch erstellt.
1.  Letzte Änderungen auf den Master-Branch ziehen 
`git pull`
2.  Neuen Branch erstellen und in diesen Branch wechseln
`git checkout -b [name_of_your_new_branch]`
3.  Neuen Branch auf Git pushen
`git push origin [name_of_your_new_branch]`

# Branches zusammenführen
(Merge Branch)
ToDo

# Letzten Commit rückgängig machen, wenn bereits gepusht wurde
1. `git revert <commit hash>`
1. `git commit -m "revert"`
1. `git push`

# Letzten Commit rückgängig machen, wenn noch <i>nicht</i> gepusht wurde
1. `git reset --soft HEAD~1`
1. `git commit -m "revert"`
1. `git push`
# Todo App

Einfache Beispielanwendung zur Übung von Git im Rahmen der Übung Software Engineering (WS 2026/27).

## Szenario 6: Merge-Konflikt lösen

- **Wann entsteht ein Merge-Konflikt?**  
  Wenn zwei Branches oder Entwickler dieselbe Datei an derselben Stelle unterschiedlich geändert haben und Git beim Zusammenführen (`git merge`) nicht selbst entscheiden kann, welche Version übernommen werden soll.
- **Wie kennzeichnet Git widersprüchliche Änderungen?**  
  Git schreibt Konfliktmarker direkt in die betroffene Datei: `<<<<<<< HEAD` markiert den Beginn des aktuellen Branch-Stands, `=======` trennt die beiden konkurrierenden Versionen und `>>>>>>> <Branch-Name>` markiert das Ende der Änderungen aus dem zusammengeführten Branch.
- **Wie kann ein Merge-Konflikt aufgelöst werden?**  
  Die betroffene Datei öffnen, den gewünschten Inhalt auswählen oder kombinieren, alle Konfliktmarker (`<<<`, `===`, `>>>`) entfernen, speichern und den Merge mit `git add <Datei>` und `git commit` abschließen.

## Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren

- **Wie funktioniert git revert?**  
  `git revert` nimmt einen bestehenden Commit, bildet die exakten Gegenänderungen (Hinzugefügtes wird entfernt, Gelöschtes wird wiederhergestellt) und erzeugt daraus einen neuen Commit.
- **Warum wird beim Revert ein neuer Commit erzeugt?**  
  Damit die bestehende Versionsgeschichte nicht verändert oder gelöscht wird – das ist besonders wichtig, wenn Commits bereits geteilt oder auf ein Remote-Repository gepusht wurden, weil Fehler und Korrektur so nachvollziehbar bleiben.
- **Was ist der Unterschied zwischen git revert und git reset?**  
  `git revert` hängt einen neuen Rückgängig-Commit an und lässt die bisherige Historie bestehen. `git reset` setzt den aktuellen Branch-Zeiger auf einen früheren Commit zurück und kann – je nach Option (`--soft`, `--mixed`, `--hard`) – spätere Commits aus dem Branch entfernen und Änderungen verwerfen.

## Szenario 8: Änderungen vorübergehend sichern (Stashing)

- **Wozu dient git stash?**  
  `git stash` legt uncommittete Änderungen aus dem Working Directory (und der Staging Area) vorübergehend auf einen internen Stash-Stapel ab und setzt das Arbeitsverzeichnis auf den letzten Commit zurück.
- **Wann ist Stashing sinnvoll?**  
  Wenn man mitten in einer unfertigen Arbeit steckt, noch keinen Commit erstellen möchte, aber sofort einen sauberen Arbeitsstand braucht – etwa für einen schnellen Branch-Wechsel oder vor einem `git pull`.
- **Was ist der Unterschied zwischen git stash apply und git stash pop?**  
  `git stash apply` wendet die zwischengespeicherten Änderungen wieder an, lässt den Eintrag aber im Stash bestehen. `git stash pop` wendet die Änderungen ebenfalls an und löscht den obersten Stash-Eintrag direkt danach.

## Szenario 9: Mit einem Remote-Repository arbeiten

- **Was ist der Unterschied zwischen einem lokalen und einem Remote-Repository?**  
  Ein lokales Repository liegt direkt auf dem eigenen Rechner im Projektordner und erlaubt eigenständiges Arbeiten und Committen. Ein Remote-Repository liegt auf einem Server (z. B. GitHub oder GitLab) als zentraler Austauschpunkt und Backup für die Teamarbeit.
- **Worin unterscheiden sich git fetch und git pull?**  
  `git fetch` lädt nur neue Commits, Branches und Refs vom Remote-Repository herunter, ohne den eigenen lokalen Branch oder das Arbeitsverzeichnis automatisch zu verändern. `git pull` führt zuerst `git fetch` aus und integriert die Änderungen anschließend direkt in den aktuellen lokalen Branch (`merge` bzw. je nach Einstellung `rebase`).
- **Was passiert bei git push?**  
  `git push` überträgt lokale Commits (und den jeweiligen Branch) vom eigenen Rechner auf das Remote-Repository (z. B. `origin`), sodass andere Teammitglieder darauf zugreifen können.

## Szenario 10: Zusammenarbeit im Team (Pull- bzw. Merge-Requests)

- **Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?**  
  Über Branches (z. B. Feature-Branches pro Aufgabe/Funktion) sowie das Synchronisieren über ein gemeinsames Remote-Repository (`git clone`, `git push`, `git fetch`, `git pull`), sodass Änderungen isoliert entstehen und später kontrolliert zusammengeführt werden können.
- **Welche Aufgabe haben Pull Requests bzw. Merge Requests?**  
  Sie dienen dazu, Änderungen aus einem Branch zur Überprüfung (Code Review), Diskussion und Qualitätssicherung vorzuschlagen, bevor diese in den Zielbranch (z. B. `main`) integriert werden.
- **Warum sollte der Hauptbranch möglichst stabil bleiben?**  
  Der Hauptbranch (`main`) dient als verlässliche Referenz- und Basisversion für das Team (und ggf. für Releases/Deployments). Bleibt er stabil, können alle anderen auf einem funktionierenden Stand aufbauen und Fehler werden frühzeitig in eigenen Branches abgefangen.
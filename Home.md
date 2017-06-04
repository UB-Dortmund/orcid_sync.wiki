English version is coming soon!

# ORCID Integration

Die ORCID-Integration besteht technisch im Wesentlichen aus zwei Teilen: der Verknüpfung von ORCID iD mit der institutionellen ID einer forschenden Person sowie einem Verfahren für den Datenaustausch zwischen der ORCID-Plattform und institutionellen Systemen.

## Verknüpfung von ORCID iD und *Institutional Account*

Hierzu muss ein OAuth2-Verfahren implementiert werden, welches einerseits die ORCID iD in das institutionelle System überspielt, andererseits auch Zugriffswünsche der Institution autorisiert.

Eine mögliche Implementierung ist Bestandteil eines weiteren Projekt. Link folgt an dieser Stelle noch.

## ORCID Datensynchronisation

Die ORCID-Plattform erlaubt es zum einen Daten in eigene System zu exportieren und zum anderen auch Daten in den ORCID-Datensätzen zu platzieren oder zu verändern. Um den vollen Umfang nutzen zu können ist eine Mitgliedschaft bei ORCID notwendig. Damit erhält man den Zugang zu der umfassenden API. Zusätzlich müssen während der Verknüpfung der Identitäten (siehe voriger Abschnitt) die Rechte von der forschenden Person eingeholt werden und somit die Institution zur *trusted party* für die Person werden.

Das Projekt **orcid_sync** implementiert den Datenaustausch zwischen der ORCID Plattform und dem [Metadata Management System (MMS)](https://github.com/UB-Dortmund/mms), welches ebenfalls an der UB Dortmund entwickelt wurde. Die Verbindung zum MMS geschieht ausschließlich über dessen REST API, so dass mit orcid_sync auch andere Systeme nutzbar sein sollten.

Im folgenden wird das Verfahren sowie die von der MMS-API erwarteten Daten beschrieben.

... coming soon ...

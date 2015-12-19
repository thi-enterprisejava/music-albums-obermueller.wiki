# Wiki zu mymusic (JavaEE Applikation)
_Studentenprojekt an der Technischen Hochschule Ingolstadt im Fach:   
Implementierung von Informationssystemen_

## Inhaltsverzeichnis:
* [[Docker|docker]]


# Docker <docker>
## postgressql
### Build Image
Im Verzeichnis src/main/docker/postgressql ist das Dockerfile zur Erstellung des Postgressql-Images zu finden.
Befehl zur Erzeugung des Images:  
`docker build --rm=true -t michaelobermueller/mymusic_postgressql:9.4 .`
  
Befehl für das erstmalige Starten des Containers:  
`docker run -i -t -p 5432:5432 --name pg_music michaelobermueller/mymusic_postgressql:9.4`

Mithilfe des vergebenen Container-Namen **pg_music** kann der Container einfacht gestoppt und wieder gestartet werden:  
`docker stop pg_music`  
`docker start pg_music`



# Wiki zu mymusic (JavaEE Applikation)
_Studentenprojekt an der Technischen Hochschule Ingolstadt im Fach:   
Implementierung von Informationssystemen_

## Inhaltsverzeichnis:
* [[Docker|docker]]


# Docker <docker>
## Postgressql
### Build Image
Im Verzeichnis src/main/docker/postgressql ist das Dockerfile zur Erstellung des Postgressql-Images zu finden.
Befehl zur Erzeugung des Images:  
`docker build --rm=true -t michaelobermueller/mymusic_postgressql:9.4 .`

### Run Image 
Befehl für das erstmalige Starten des Containers:  
`docker run -i -t -p 5432:5432 --name pg_music michaelobermueller/mymusic_postgressql:9.4`

Mithilfe des vergebenen Container-Namen **pg_music** kann der Container einfacht gestoppt und wieder gestartet werden:  
`docker stop pg_music`  
`docker start pg_music`

## Filecontainer
### Build Image
Im Verzeichnis src/main/docker/filecontainer ist das Dockerfile zur Erstellung eines Datencontainers der zur Ablage der Bilddateien dient.  
Befehl zur Erzeugung des Images:  
`docker build --rm=true -t michaelobermueller/filecontainer .`  

### Run Image
Erstmaliges Starten des Containers:  
`docker run -d --name imagecontainer michaelobermueller/filecontainer tail -f /dev/null`

Anschließendes Starten und Stoppen des Containers:  
`docker stop imagecontainer`  
`docker start imagecontainer`

## Wildfly
### Build Image
`docker build --rm=true -t michaelobermueller/mymusic:0.1 .`

### Run Image
`docker run -i -t --volumes-from imagecontainer -p 8080:8080 -p 9990:9990 --name mymusic michaelobermueller/mymusic:0.1`  

Anschließendes Starten und Stoppen des Containers:  
`docker stop mymusic`  
`docker start mymusic`




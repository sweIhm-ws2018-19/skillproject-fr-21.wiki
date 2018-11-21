#  Gruppe FR-21 Praktikum Software Engineering der Hochschule für angewandte Wissenschaften München
###  Die Gruppe besteht aus:
* Teng Fung Lam
* Beniamin Bratulescu
* Aleksandar Ivanov
* Alexander Schreiner

## Alexa Skill zur ÖPNV "GuideLines" - Systemidee
Unser großes Projekt zur Vorlesung dieses Semester ist gemeinsam mit Tourismusmanagment-Studenten der FK14
einen Alexa Skill zu entwickeln. Gemeinsam mit Timo Bunghardt und Sina Lorenz entwickeln wir einen Alexa-Skill, der dem Benutzer hilft Bahn- und Busverbindungen intuitiv zu erfragen.
Durch die anfängliche Erstellung eines Nutzerprofils werden personalisierte Ziele festgelegt.
Diese und die Berücksichtigung der aktuellen Verkehrslage helfen dabei, eine verlässliche und schnelle Auskunft über die Abfahrtszeit bereitzustellen.
Die Storyline als grobes "Gerüst" dieser Anwendung ist [hier](https://getstoryline.com/shared/projects/bf4d507c3a4a7754d54daa1de084d6f40d21c23f)
zu finden.

## Anwendungsfalldiagramm
![Anwendungsfalldiagramm](https://github.com/sweIhm-ws2018-19/skillproject-fr-21/blob/master/GuideLines/anwendungsfalldiagramm.png)


## Fachklassenmodell (Analyseklassenmodell)
![FachklassenmodellV3](https://github.com/sweIhm-ws2018-19/skillproject-fr-21/blob/master/GuideLines/FachklassenV3.png)

## Sprint 1 - Prototyp

Unser Ziel für den ersten Sprint ist es, herauszufinden, wie man mittels DysnamoDB Werte in dem Alexa Skill speichern kann, sodass diese bei späterer Verwendung verwendet werden können. Später sollen so die Profile mit Startadresse und Zieladressen gespeichert werden. Außerdem wollen wir das grobe Gerüst für die Einrichtung implementieren. Also alle IntentHandler die dafür notwendig sind.
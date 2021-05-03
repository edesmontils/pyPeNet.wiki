# Cahier des charges

## Contexte et présentation du projet

Avec le développent de l'enseignement à distance dû à la crise sanitaire de nouvelle 
problématique se sont posées.
Ce projet a pour but de faciliter et d'aider les enseignants notamment en distanciel
plus particulièrement pour le module ISI de L2 Info.
le principe du Bot est simple : 

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/PrincipeduBot.PNG||alt=octocat]]

## Besoins et contraintes liés au projet

Le but est de faciliter l'enseignement par la création d'un bot permettant l'utilisation 
de la bibliothèque pyPenet de façons simple et ludique. Le bot devra permettre au étudiants 
de s'exercer sur les réseaux de petri à travers une conversation avec lui.
Le bot devra fournir un trace écrite des interactions avec l'élève et décrire les actions qu'il effectue 
sur le réseau de petri afin que l'enseignant puisse voir les exercices effectué par l'élève et lui venir en aide.
La communication avec le Bot devra être simple et nécessiter de message trop complexe.

### fonction attendu : 

* création d'un réseau part un message 
* choix d'un mode d'utilisation du réseau
* déroulement transition par transition 
* affichage du réseau de petri après un suite d'exécution ou après chaque transition

On peut attendre un fonctionnement proche de l'exemple qui suit:

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/Botinteractionex.PNG||alt=octocat]]


### contraintes : 

* Un Bot simple d'utilisation : 
  * message commande simple et claire 
  * Bot documenté (code commenté et existence d'un fonction help qui détaille les commande possible en lien avec notre Bot)
  * retour du Bot claire et organisé afin de facilité  l'apprentissage  

* Un Bot utiliser par plusieurs personne en même temps:
  * suivi individualiser pour chaque élève avec intervention de l'enseignant possible
  * Pas de coupure de message (attend de la fin d'exécution du programme ou de la question d'un élève avant d'en commencer un autre)

* un Bot d'apprentissage :  
  * Message délimité et aide a la compréhension avec des message de début et de fin
  * Possibilité d'explication ou en cas de non compréhension d'envoie d'un message dans un Channel dédier pour l'enseignant

* Un Bot qui fonctionne de façon presque identique sur Slack et Discord : 
  * Même notation
  * Commande identique 


## Résultats attendus 

Une Bot capable d'interagir avec les élèves et enseignants afin de travailler sur les réseaux de petri.
les interactions devront être simple et permettre de réaliser des exercice avec fluidité.

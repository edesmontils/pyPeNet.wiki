# Cahier des charges

## Contexte et présentation du projet

Avec le développent de l'enseignement à distance dû à la crise sanitaire de nouvelles
problématiques se sont posées.
Ce projet a pour but de faciliter et d'aider les enseignants notamment en distanciel
en particulièrement pour le module ISI de L2 Info.
Le principe du Bot est simple : 

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/PrincipeduBot.PNG||alt=octocat]]

## Besoins et contraintes liés au projet

Le but est de faciliter l'enseignement par la création d'un Bot permettant l'utilisation 
de la bibliothèque pyPenet de façon simple et ludique. Le Bot devra permettre aux étudiants 
de s'exercer sur les réseaux de Petri à travers une conversation avec lui.
Le Bot devra fournir une trace écrite des interactions avec l'élève et décrire les actions qu'il effectue 
sur le réseau de Petri afin que l'enseignant puisse voir les exercices effectués par l'élève et lui venir en aide.
La communication avec le Bot devra être simple et ne pas nécessiter de message trop complexe.

### fonctions attendues : 

* création d'un réseau part un message 
* choix d'un mode d'utilisation du réseau
* déroulement transition par transition 
* affichage du réseau de Petri après une suite d'exécutions ou après chaque transition

On peut attendre un fonctionnement proche de l'exemple qui suit:

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/Botinteractionex.PNG||alt=octocat]]


### contraintes : 

* Un Bot simple d'utilisation : 
  * Message commande simple et claire 
  * Bot documenté (code commenté et existence d'une fonction help qui détaille les commandes possibles en lien avec notre Bot)
  * Retour du Bot clair et organisé afin de faciliter l'apprentissage  

* Un Bot utilisé par plusieurs personnes en même temps:
  * Suivi individualisé pour chaque élève avec intervention de l'enseignant possible
  * Pas de coupure de message (attente de la fin d'exécution du programme ou de la question d'un élève avant d'en commencer un autre)

* un Bot d'apprentissage :  
  * Message délimité et aide a la compréhension avec des message de début et de fin
  * Possibilité d'explication ou en cas de non compréhension d'envoie d'un message dans un Channel dédier pour l'enseignant

* Un Bot qui fonctionne de façon presque identique sur Slack et Discord : 
  * Même notation
  * Commande identique 


## Résultats attendus 

Un Bot capable d'interagir avec les élèves et enseignants afin de travailler sur les réseaux de Petri.
Les interactions devront être simples et permettre de réaliser des exercices avec fluidité.

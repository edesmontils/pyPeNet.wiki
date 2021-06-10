# Tuto installation BOT sur Slack

### 1. installation préalable
### 2. création d'une application Slack
### 3. codage du BOT
### 4 mise en ligne et interactions


***

## 1. installation préalable

Pour réalise le tutoriel qui suit on va avoir besoin de plusieurs bibliothèque et de ngrok.

Pour les bibliothèques:

    pip install slackclient 
    pip install slackeventsapi
    pip install flask
    pip install python-dotenv

Pour ngrok: il faut créer un compte et télécharger la version gratuite: il nous suffira ensuite de récupérer le token lier a notre compte

https://ngrok.com/


***

## 2. création d'une application Slack

Pour créer un application slack il faut se rendre sur slack api : 

https://api.slack.com/

cliquer sur : "your apps"

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/slackApi.PNG|alt=octocat]]

puis sur "create new app":

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/Newapp.PNG|alt=octocat]]

Après avoir donné le nom de votre application vous devriez arriver sur la page suivante:


[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/apptobot.PNG|alt=octocat]]

avec sur la gauche le menu suivant:

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/appmenu.PNG|alt=octocat]]


cliquer sur l'onglet bot

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/apphome.PNG|alt=octocat]]

cliquez ensuite sur review scopes to add:

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/tokenandinstall.PNG|alt=octocat]]



pour que notre Bot puisse interagir avec  nous dans le chat nous allons lui donnée les permission suivante:


[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/addscope.PNG|alt=octocat]]

Nous allons maintenant donner à notre bot une souscription a un évènement pour cela nous allons avoir besoin d'une URL de requête valide. on va dont lancer ngrok et récupérer celle ci. On la place ensuite dans la case de requête et on y ajoutera /slack/events . on va sélectionner l'évènement de message et le rentrer pour que notre bot puisse y réagir.

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/souscriptionevenement.PNG|alt=octocat]]

nous sommes maintenant prêt à coder notre bot!


***


### 3. codage du BOT

voici le code que nous allons utiliser:

    import slack
    import os
    from pathlib import Path
    from dotenv import load_dotenv
    from flask import Flask, request, Response
    from slackeventsapi import SlackEventAdapter
    import string
    import json
    env_path=Path('.')/'.env'
    load_dotenv(dotenv_path=env_path)

    app = Flask(__name__)
    slack_event_adapter = SlackEventAdapter(os.environ['SigningSecret'], '/slack/events', app)

    client = slack.WebClient(token=os.environ['SLACK_TOKEN'])
    BOT_ID=client.api_call('auth.test')['user_id']
    @slack_event_adapter.on('message')
    def message(payload):
        event = payload.get('event',{})
        channel_id= event.get('channel')
        user_id= event.get('user')
        text=event.get('text')
        if BOT_ID != user_id:
            client.chat_postMessage(channel=channel_id , text=text)

    
    if __name__ == "__main__":
        app.run(debug=True,port=3000)


nous allons nous intéresser à la compréhension de certaines parti du code:


    slack_event_adapter = SlackEventAdapter(os.environ['SigningSecret'], '/slack/events', app)

ici on doit récupérer la signature secrète de  notre application sur ca page d'accueil et la placer dans un fichier .env  sous le nom de 
SigningSecret : la signature secrète de votre application

    client = slack.WebClient(token=os.environ['SLACK_TOKEN'])

création de notre client qui va permettre les interactions avec la récupération de son token dans un fichier .env

    @slack_event_adapter.on('message')
    def message(payload):
        event = payload.get('event',{})
        channel_id= event.get('channel')
        user_id= event.get('user')
        text=event.get('text')
        if BOT_ID != user_id:
            client.chat_postMessage(channel=channel_id , text=text)

création de l'évènement réponse lorsque l'évènement est détecté

    if __name__ == "__main__":
        app.run(debug=True,port=3000)

lancement de notre bot quand on exécute le fichier. veiller a ce que le port sois le même que pour ngrok.

***


### 4 mise en ligne et interactions


Pour les slash commandes dans slack il faut paramétrer chaque slash commandes dans l'onglet dédier du Bot 
ensuite dans le code on utilisera flask et on rentrera les routes des slash commandes suivi de leurs définitions.

tuto vidéo: 
https://www.youtube.com/watch?v=sEFx0b9y_Xo

***
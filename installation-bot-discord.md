# **Installation d’un Bot discord en Python**


**1.Compte discord un développeur**

**2.Paramétrage du Bot et récupération des informations**

**3.Installation nécessaire**
	
**4.Premier code de notre Bot**

**5.commande slash**

***









## **1.Compte discord un développeur**


Il vous faut dans un premier temps vous munir d’un compte discord . 
Un fois votre compte choisi il faut vous rendre sur discord un développeur portal :
https://discord.com/developers/applications 

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/menudev.PNG|alt=octocat]]

Pour commencer il faut cliquer sur new application: 

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/menudevfleche.png|alt=octocat]]

Quand on clique sur le bouton on obtient l’onglet suivant nous permettant de choisir un nom à l’application:

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/cr%C3%A9ation.PNG|alt=octocat]]

Un fois le nom choisi on se retrouve sur la page d’accueil de l’application:

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/AccueilAP.PNG|alt=octocat]]

Votre compte est donc maintenant en un développeur ! 

***

## **2.Paramétrage du Bot et récupération des informations**

Nous arrivons donc maintenant à l’état de paramétrage du Bot:


L’écran d’accueil de notre application.
On peut ici modifier toutes les informations de l’application mais aussi les autorisations et autres paramètres.
Nous allons aller directement dans la catégorie qui nous intéresse c’est à dire l’onglet bot:

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/Menubot.PNG|alt=octocat]]

Nous voulons créer un bot donc on clique sur add Bot:

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/Menubotfleche.png|alt=octocat]]

un panneau de configuration suivant s’ouvre:

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/Bot.PNG|alt=octocat]]

On peut donc changer son nom, sa photo et récupérer son token (cela nous sera utile par la suite car le token est l’identifiant de notre Bot ).

On se dirige vers l’onglet OAuth2 qui va nous permettre de gérer les autorisations et notamment celle du bot:
On coche donc la case bote:

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/Botselect.PNG|alt=octocat]]

Un onglet va s’ouvrir en dessous: ici on coche Administrateur qui offre au Bot toutes les autorisation mais on peut aussi sélectionner les autorisation 1 à 1 selon celle que l'on souhaite

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/Botpermi.PNG|alt=octocat]]

On retourne plus haut afin de récupérer le lien d’ajout du bot. on le copie et le rentre dans la barre de recherche.

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/Botselectfleche.png|alt=octocat]]


On obtient alors un menu d’ajout du bot dans le serveur où notre compte a les droits d’ajout du Bot:

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/invitation.PNG|alt=octocat]]

On clique sur ajouter et c’est fini le Bot est dans le serveur:

[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/Botsurserveur.PNG|alt=octocat]]

Notre Bot est sur notre serveur ! il ne peut pour l’instant rien … Nous allons donc remédier à cela!

***

## **3.Installation nécessaire**

Pour commencer il faut avoir une version de python supérieure ou égale à la 3.6.
On crée ensuite un dossier pour les fichiers de notre bot: un fichier main.py ou nous allons coder notre fonction pour notre bot et un fichier token.json qui comprendra le token d'identification de notre bot. !!! attention ne pas communiquer le token.

Il va ensuite falloir installer le package qui va nous permettre de paramétrer notre bot sur discord : discord.py.
Pour cela nous allons utiliser la ligne de commande suivante : pip install -U discord.py

Une fois installés nous somme fin prêt pour commencer à créer notre bot !

***

## **4.Premier code de notre Bot**

Voici un code qui permet au bot de répondre hello quand un utilisateur marque $hello

    import discord
    import os
    import json
 
    with open('token.json') as json_data:
        data = json.load(json_data,) 
 
    client = discord.Client()
    #affichage dans la console quand le bot est lancer
    @client.event
    async def on_ready():
        print('connecté en tant que {0.user}'.format(client))
 
    #event quand un message est placer dans le channel
    @client.event
    async def on_message(message):
    if message.author == client.user:
        return
 
        if message.content.startswith('Bonjour'):
            await message.channel.send('Bonjour!')
 
    #récupération du token pour connexion au bot
    client.run(data['token']) 
 


nous allons découper ce code pour plus de détaille:
les imports:

    import discord
    import os
    import json



la récupération du .json:

    with open('token.json') as json_data:
        data = json.load(json_data,) 

Création d’un client avec discord.py et affichage dans la console quand il est lancer et opérationnel:

    client = discord.Client()
    #affichage dans la console quand le bot est lancer
    @client.event
    async def on_ready():
        print('connecté en tant que {0.user}'.format(client))




Création d’un event lors d’un message:

    #event quand un message est placer dans le channel
    @client.event
    async def on_message(message):
        if message.author == client.user:
            return
 
        if message.content.startswith('Bonjour'):
            await message.channel.send('Bonjour!')



Connexion du client ou Bot (lien effectué par le token):

    #récupération du token pour connexion au bot
    client.run(data['token'])


fichier token.json:

    {
        "token": "votre token"
    }


Pour lancer le bot il suffit de rentrer dans un terminal: 

    py main.py

il devrait s’y afficher : 

    connecté en tant que BotISI#1370

Pour fermer le Bot :dans la console effectué 

    CTRL C


[[https://github.com/edesmontils/pyPeNet/blob/Discord/botdiscordtuto/Bothello.PNG|alt=octocat]]


Voilà donc le premier mot de notre Bot!


***


Lien vers d’autre tuto:
https://www.docstring.fr/blog/creer-un-bot-discord-avec-python/
 
https://realpython.com/how-to-make-a-discord-bot-python/
 
https://www.freecodecamp.org/news/create-a-discord-bot-with-python/ 


***

## **5.commande slash**

Pour implémenter des commandes slash dans le bot discord il suffit de les rentrer directement dans le code
pour se faire nous avons besoin de la bibliothèque : 
    
    pip install discord-py-slash-commandCopy

après cela nous allons réaliser le code suivant:

    import discord
    from discord.ext import commands
    from discord_slash import SlashCommand, SlashContext
    import json

    with open('token.json') as json_data:
        data = json.load(json_data,)  

    client = discord.Client()
    slash = SlashCommand(client, sync_commands=True) # Declares slash commands through the client.

    @client.event
    async def on_ready():
        print("Ready!")

    guild_ids = [placer id du server ici] # Put your server ID in this array.

    @slash.slash(name="ping", guild_ids=guild_ids)
    async def _ping(ctx): # Defines a new "context" (ctx) command called "ping."
        await ctx.send(f"Pong! ({client.latency*1000}ms)")


    client.run(data['tokendiscord'])

et voilà si maintenant on lance ce code et qu'on va dans le server la commande est présente avec le raccourcis /


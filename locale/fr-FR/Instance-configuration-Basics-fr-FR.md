- [Configure a destination instance](#configure-a-destination-instance)
- [CORS](#cors)

# Configuration d’instance / Principes fondamentaux

Avant de commencer toute synchronisation, nous devons ajouter les instances de destination. Afin de configurer les nouvelles instances, cliquez sur « Réglages de l’instance de destination » dans le panneau principal de MDSync.

![Instance%20configuration%20Basics/configuration.png](Instance%20configuration%20Basics/configuration.png)

La première page vous montrera la liste d’instances qui sont déjà configurées.

![Instance%20configuration%20Basics/instance_settings.png](Instance%20configuration%20Basics/instance_settings.png)

Pour ajouter une nouvelle instance de destination, veuillez simplement cliquer sur l’icône « Ajouter » au coin inférieur droit de l’écran.

Un écran modal apparaitra où vous pouvez ajouter de nouvelles données du serveur.

- **Nom de serveur**: Un nom pertinent pour vous et votre équipe.
-	**Lien URL de la destination** : l’adresse du serveur
-	**Nom d’utilisateur** : Ceci doit être un utilisateur qui existe dans l’instance de destination et qui a le droit de modifier les données et métadonnées.
-	**Mot de passe** : le mot de passe pour cet utilisateur


![Instance%20configuration%20Basics/remote_instance_configuration.png](Instance%20configuration%20Basics/remote_instance_configuration.png)

Veuillez essayer la connexion avant de sauvegarder les détails de configuration de l’instance.
***
<img align="left" width="32" height="32" src="icons/ok.png">

*MDSync n’a besoin d’être installé qu’à l’instance de source. Elle n’a pas besoin d’être installée à l’instance de destination.*
***

Répétez le processus pour chaque instance que vous avez besoin de synchroniser.
***
<img align="left" width="32" height="32" src="icons/link.png">

Il y a un autre bouton: "mappage de métadonnées". [Apprenez comment faire le mappage de métadonnées de l’instance de source contre l’instance de destination ](Mapping-DHIS2-instances)
***

# CORS

[Les listes blanches CORS ](https://docs.dhis2.org/master/en/user/html/system_access_settings.html) doivent être configurées sur **l’instance de destination**, autrement il ne sera pas possible d’établir la connexion.

> *Le Cross-origin resource sharing (CORS, ou partage de ressources entre origines multiples) est un mécanisme qui permet aux ressources restreintes (par exemple, les fichiers JavaScript) sur une page web de répondre aux requêtes d’un autre domaine au-delà du domaine duquel la ressource était originalement servie.*

Pour configurer la liste blanche CORS, accédez les  **Configurations de système DHIS2 → Accès → Section liste blanche CORS**

![Instance%20configuration%20Basics/Untitled.png](Instance%20configuration%20Basics/Untitled.png)

Chaque item devra être ajouté sur une nouvelle ligne. Vous pouvez inscrire l’adresse IP ou le nom du domaine. Par exemple :

```bash
http://127.0.0.1:8000
http://dhis2.myserver1.com
http://localhost
http://dhis2.myserver1.com:8080
```

Là où le chemin à une adresse se présente comme *http://pro.myserver.com/pro/app*, 

la liste blanche à l’instance de destination doit inclure le chemin sur différentes lignes:


```bash
http://pro.myserver.com
http://pro.myserver.com/pro
http://pro.myserver.com/pro/app
```

---
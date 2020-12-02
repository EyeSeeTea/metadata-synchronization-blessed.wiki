# Synchronisation manuelle / Données

La synchronisation des événements enverra des éléments de données de votre instance de source vers votre instance de destination. 

Dans cette section, nous expliquons l’interface de synchronisation manuelle, mais si vous créez une synchronisation [directement en tant que règle, ](Synchronization-Rules-fr-FR), le processus est le même avec quelques étapes additionnelles. 

***
<img align="left" width="32" height="32" src="icons/warning.png">

Si les métadonnées aux instances de source et de destination sont différentes, vous devez les mapper avant de lancer une opération de synchronisation.  [Apprenez-en plus sur le processus de mappage ici.](Mapping-DHIS2-instances-fr-fr)

***

![Manual%20Sync%20Data/eng.png](Manual%20Sync%20Data/eng.png)

Quelques cas communs :

- Un pays qui envoie les données ramassées pour un programme spécifique vers une région.
- Synchroniser les données entre des instances dev et production.

*MDSync* vous permet de synchroniser :

- **Données agrégées** (ensemble de données)

- **Évènements** (programme) avec:
  - **Indicateurs** : la formule pour l'indicateur sera calculée localement et la destination recevra les résultats.
  - **Éléments de données**


Le processus est similaire dans les deux cas. Apprenez-en plus ici :

[Manual Sync / Data / Events Synchronization](Events-Synchronization-fr-fr)

[Manual Sync / Data / Aggregated data](Aggregated-data-Synchronization-fr-fr)
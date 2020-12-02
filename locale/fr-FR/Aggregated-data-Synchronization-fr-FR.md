# Données agrégées
**→ MetaData Synchronization /  Aggregated data sync / Manual Sync**

## Select Aggregated dataset

La synchronisation pour les ensembles de données est similaire à la synchronisation des évènements.

_MDSync_ montrera un écran avec une liste d'objets de métadonnées. Pour faciliter la recherche, vous pouvez trier les objets selon le nom, le type de métadonnées et la date de la dernière mise-à-jour.

***
<img align="left" width="32" height="32" src="icons/warning.png">

*Vous ne trouvez pas ce que vous recherchez? Il peut y avoir plusieurs pages sur cet écran. Utilisez la pagination sous les résultats de recherche.*
***

![Manual%20Sync%20Data%20Aggregated%20data/dataset_sync_main.png](Manual%20Sync%20Data%20Aggregated%20data/dataset_sync_main.png)

***
<img align="left" width="32" height="32" src="icons/pointing.png">

*Notez que vous n'avez pas besoin de synchroniser la totalité d'un ensemble de données. Dans cette page, vous pouvez dérouler l'ensemble et sélectionner ou désélectionner les éléments de l'ensemble. Ceci peut être utile pour l'anonymisation des données ou pour envoyer seulement les informations importantes à l'instance de destination.*
***

À la suite de la sélection des éléments à synchroniser, commencez le processus en cliquant sur le bouton de synchronisation (coin inférieur droit). La fenêtre modale de synchronisation apparaitra pour vous guider au travers des 6 étapes. Explorons le processus :


![Manual%20Sync%20Data%20Aggregated%20data/wizzard_exported.gif](Manual%20Sync%20Data%20Aggregated%20data/wizzard_exported.gif)

1. Sélectionnez les unités organisationnelles pour lesquelles les ensembles de données seront synchronisées
2. Sélectionnez la période pour laquelle les données doivent être synchronisées.
3. Options de catégories. Sélection manuelle optionnelle.
4. Agréger (optionnel).
5. Sélectionnez l'instance de destination.
6. Finalement, lancez la synchronisation ou sauvegardez-la en tant que règle.


# Processus guidé

### 1. Unités organisationnelles

La première étape vous permet de trier les évènements selon l'unité organisationnelle où elles ont été enregistrées. Cliquez sur chaque unité organisationnelle que vous devez synchroniser ou utilisez les sélecteurs à droite pour faire multiples sélections.

![Manual%20Sync%20Data%20Aggregated%20data/dataset_sync_OU.png](Manual%20Sync%20Data%20Aggregated%20data/dataset_sync_OU.png)

***
<img align="left" width="32" height="32" src="icons/warning.png">

Lors de la sélection de l'unité organisationnelle dans l'arborescence, remarquez que la sélection de l'unité parent ne signifie pas la sélection de tous ses enfants.

Ce comportement est différent lorsque vous choisissez d'agréger les données à l'étape 4.

***

### Période

À cette étape, vous sélectionnez les évènements selon la date à laquelle ils ont été enregistrés.Vous pouvez choisir une période prédéfinie ou choisir une date de début et de fin.

![Manual%20Sync%20Data%20Aggregated%20data/Period.png](Manual%20Sync%20Data%20Aggregated%20data/Period.png)

### 3 Options de catégorie

Vous pouvez choisir soit de synchroniser _toutes les options de catégories d'attributs_ ou de faire une sélection manuelle et de fixer l'échéancier.

Lorsque vous faites une sélection manuelle, un nouveau panneau apparaitra avec les sous-ensembles de catégories qui sont liées aux métadonnées que vous avez sélectionnées.

Seules les données avec les catégories choisies sur le volet de droite seront envoyées vers l'instance de destination.

![Manual%20Sync%20Data%20Aggregated%20data/Untitled.png](Manual%20Sync%20Data%20Aggregated%20data/Untitled.png)

### 4 Aggregation

Malgré le fait que les données que nous synchronisons sont déjà agrégées, à cette étape nous pouvons appliquer une autre agrégation.

Lorsque vous l'activez, cette agrégation se produira en deux dimensions : temporelle et spatiale simultanément. À cette étape, vous choisissez l'agrégation temporelle (puisqu'elle est définie par les unités organisationnelles que vous avez sélectionné à l'étape 1). Par exemple, considérons ce qu'il se produit lorsque vous choisissez l'agrégation *mensuelle* à cette étape, à la suite d'avoir sélectionné trois unités organisationnelles précédemment.

![Manual%20Sync%20Data%20Aggregated%20data/dataset_sync_OU.png](Manual%20Sync%20Data%20Aggregated%20data/dataset_sync_OU.png)

Le résultat est que les données agrégées qui correspondent aux trois unités organisationnelles choisies, ainsi que leurs enfants seront envoyées selon le mois choisie. Donc, l'opération recueille les unités organisationnelles choisies et agrège les informations de celles-ci et de leurs enfants.

Si vous ne sélectionnez pas l'option agrégations, les données n'incluront pas celles des enfants.

### 5. Sélection de l'instance**

À cette étape, vous sélectionnez l'instance de destination où les données agrégées seront envoyées.

![Manual%20Sync%20Data%20Aggregated%20data/Untitled%201.png](Manual%20Sync%20Data%20Aggregated%20data/Untitled%201.png)

**Options avancées :**

- Dry run : Un test. Essayer le transfert sans appliquer les changements à l'instance de destination.
- Nouvelles et mises-à-jour / Nouvelles / Mises-à-jour
    - **Nouvelles** : Synchronise seulement les nouvelles données
    - **Mises-à-jour** : Synchronise seulement les données qui ont changées de la source à la destination
    - **Nouvelles et mises-à-jour** : Synchronise les deux options ci-dessus


### *6. Résumé**

Cette étape présente un résumé des action impliquées dans la synchronisation. Tout comme les autres types de synchronisation, vous pouvez choisir de :

- Synchroniser immédiatement
- Sauvegarder en tant que [règle de synchronisation.](Synchronization-Rules-fr-fr)
- Télécharger le ficher JSON qui contient le fichier.



# Synchronization Results

Lorsque le processus est terminé, le « rapport des résultats de la synchronisation » présente un résumé de l'opération avec les informations suivantes :

- Résumé: Combien de valeurs ont été synchronisés (effacés, mis-à-jour, créés) ou ignorés
- Statistiques de données : La liste d'éléments de données créés / mis-à-jour / effacés… avec le nombre de valeurs de données (pas désagrégées par option de catégorie)
- Réponse JSON : la réponse brute de l'instance de destination

![Manual%20Sync%20Data%20Aggregated%20data/Untitled%202.png](Manual%20Sync%20Data%20Aggregated%20data/Untitled%202.png)

![Manual%20Sync%20Data%20Aggregated%20data/Untitled%203.png](Manual%20Sync%20Data%20Aggregated%20data/Untitled%203.png)

![Manual%20Sync%20Data%20Aggregated%20data/Untitled%204.png](Manual%20Sync%20Data%20Aggregated%20data/Untitled%204.png)

***
<img align="left" width="32" height="32" src="icons/link.png">

*Tous les rapports des tentatives de synchronisation sont sauvegardés dans la [section de l'historique](History-fr-FR)*
***

On peut se trouver dans différents cas :
* Atlas existant sans données SIG
* Atlas existant avec données SIG (mais pas encore conforme au standard)
* Nouvel atlas

Le premier cas peut lui-même se subdiviser en plusieurs sous catégories : la phase de test a montré que certains avaient les limites et d’autres les polygones, que les données SIG pouvaient être disponibles sur certains niveaux de découpages mais pas sur tous.

# Ordre des opérations 
Par quoi faut-il commencer ? par les polygones ou par les limites ? par les découpages les plus fins ou au contraire par les découpages de niveau supérieur ?
Le principe général est d’éviter de saisir manuellement plusieurs fois la même géométrie pour des raisons d’efficacité du travail et de cohérence des données. 
L’ordre des opérations dépend à la fois du cas de départ et des fonctionnalités de l’outil de saisie.

### Cas 1 : Atlas existant sans données SIG
Le mieux est probablement de saisir le niveau le plus fin puis de créer les niveaux supérieurs par agrégation.
Par exemple, saisir les unités paysagères et obtenir les ensembles paysagers puis l’emprise de l’atlas par agrégation. 

### Cas 2 : Atlas existant avec données SIG
Utiliser au mieux les données existantes. 
Par exemple, la phase de tests a montré que certains étaient partis d’une couche de lignes pour créer les polygones alors que d’autres avaient fait le contraire.  

### Cas 3 : Nouvel atlas
Il peut être plus facile et plus logique de saisir d’abord l’emprise de l’atlas puis d’obtenir par scission les découpages paysagers, du plus gros au plus fin :
-	Ensembles paysagers
-	Unités paysagères
-	Sous-unités paysagères


# Topologie
Idéalement, les données doivent respecter des règles de topologie interne, i.e. entre les classes du jeu de données correspondant à un atlas donné (ex : éviter les trous et les recouvrements entre UP ou entre EP) et des règles de topologie externe pour permettre de combiner proprement les données paysage d’un atlas donné avec les données paysage d’un atlas voisin ou des données d’autres couches. En pratique, ces règles de topologie externe concernent surtout les limites administratives qui peuvent être utilisées pour définir l’emprise de l’atlas et de certains découpages paysagers. La solution est d’utiliser le référentiel national des limites administratives (BD TOPO) pour s’assurer d’une même représentation géométrique de ces limites entre divers jeux de données.

Néanmoins, pour les atlas existants, ces règles de topologie n’ont pas forcément été respectées. Par exemple, dans certains atlas, il peut y avoir des recouvrements entre unités paysagères.  Lors de la création des données SIG, il faut donner la priorité à la fidélité par rapport à l’atlas : le standard tolère le non-respect des règles de topologie pour les données issues d’atlas existants.  Par contre, il faut éviter ou corriger les erreurs de topologie dues à la saisie des données. 
Par exemple, c’est ce qui a été fait à l’occasion d’un des tests : des erreurs de topologie ont été détectées puis corrigées lors de l‘agrégation de la géométrie des UP pour créer les EP.  


# Echelle de saisie
Globalement, il n'y a pas de consigne sur une échelle harmonisée de saisie car l'échelle dépend du territoire, en particulier pour les atlas existant.
Là encore, les consignes dépendent du cas de départ.

###  Cas 1 : Atlas existant sans données SIG
Il y a une recommandation de cohérence entre les données SIG et les cartes et illustrations de l'atlas : pour chaque UP, le mieux est donc de faire la saisie à l'échelle utilisée pour les cartes les plus précises de l'atlas concernant cette UP.

### Cas 2 : Atlas existant avec données SIG
Utiliser les données existantes. 

### Cas 3 : Nouvel atlas
Pour délimiter les découpages paysagers, utiliser de préférence le kit de données géographiques recommandé par la nouvelle méthode d’élaboration des atlas départementaux : BD TOPO, BD ALTI, OCS GE, etc.



NOTE 1 : Cette échelle de saisie doit être renseignée dans les  métadonnées sous le champ résolution spatiale : celle-ci est définie comme l’échelle de référence du document utilisé pour la saisie. Cette notion de « document » peut être comprise au sens large comme l’ensemble des données source ayant contribué à la saisie.
Pour les nouveaux atlas, les découpages paysagers seront probablement délimités à partir de données géographiques numériques (BD TOPO, BD ALTI, OCS GE, etc.) dont la plupart sont à l'échelle du 1: 10 000 (à conformer par le GT Méthode). Le 10K pourrait donc être considéré comme l'échelle de production des futures données SIG sur le paysage.

NOTE2 : Dans le monde réel, les limites des découpages paysagers sont souvent floues ; le problème n’est pas vraiment d’avoir une saisie très précise de la géométrie des découpages paysagers mais plutôt de bien informer l’utilisateur sur ce caractère flou des limites. Pour les données SIG,  c’est le but de la classe LimiteDecoupagePaysager.  


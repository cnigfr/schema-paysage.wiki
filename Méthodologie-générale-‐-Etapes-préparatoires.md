Quelques points à prévoir. La liste ci-dessous n’est pas forcément dans l’ordre chronologique.

# Ressources humaines

Les tests ont montré la nécessité de disposer de compétences SIG et de compétences paysage. Une bonne façon de procéder est de travailler sous forme d’un binôme, composé d’un géomaticien ou administrateur de données et  d’une personne du métier (paysage).
Lors des tests, le temps nécessaire pour dériver des données SIG conformes au standard à partir d’un atlas existant a été estimé à 4 jours mais c’est probablement très variable selon divers facteurs : nombre de découpages paysagers, existence préalable on non de données SIG, richesse et structuration des informations dans l’atlas, etc.
Lors de la réalisation d’un nouvel atlas, ce temps risque d’être plus difficile à mesurer car la production des données SIG doit accompagner l’élaboration de l’atlas. 


# S’imprégner du standard

Une lecture attentive du standard et de son guide de mise en œuvre est bien sûr un préalable à sa mise en œuvre. Dans le cas de la réalisation d’un nouvel atlas, c’est aussi un préalable à l’atlas lui-même puisque le standard donne une partie des attendus.
Il est conseillé de procéder à plusieurs itérations : 
-	une première lecture pour avoir une vue d’ensemble et pour comprendre également la structure du document et savoir dans quel chapitre trouver quel genre d’information
-	des lectures plus approfondies pour identifier les principales exigences ou les points pouvant poser problème.
-	des lectures ponctuelles ensuite pour la mise en œuvre effective et pour résoudre les éventuelles incertitudes.


# Evaluer l’atlas

Dans le cas d’un atlas existant, le but est d’évaluer  à quel point l’atlas va permettre  une dérivation facile et complète  de données SIG conformes au standard. Il est donc conseillé de faire un petit bilan sur le contenu de l’atlas et sur les ressources associées :
-	L’atlas est-il publié en ligne ? C’est un préalable à la mise en œuvre du standard car le modèle contient des liens vers l’atlas
-	Les documents et illustrations liés à l’atlas sont-ils de bonne qualité ?  sont-ils disponibles de façon indépendante ou faut-il les extraire  de l’atlas ?
-	Des données SIG existent elles déjà ?
-	L’atlas contient-il des informations de dynamiques ?
-	L’atlas est-il bien structuré ?
La comparaison entre d’une part les exigences ou recommandations du standard et d’autre part, le contenu de l’atlas et les ressources associées doit permettre de décider de la pertinence de mettre en œuvre certaines classes facultatives (DocumentPaysage, Dynamique) et de mieux évaluer le travail nécessaire.


# Outil de production

L’outil de production est au choix de l’organisme. Lors des tests, les participants ont surtout utilisé des SIG comme QGIS ou ArcGIS mais certains ont préféré des outils de gestion de base de données (PostGIS).
NOTE : Le choix du format de diffusion des données peut influencer le choix de l’outil et vice versa. Il peut donc être judicieux de faire le choix du format en même temps que le choix de l’outil.


# Préparer la base physique

La base physique est la structure des tables contenant les classes et attributs du modèle, adaptée pour le logiciel de production. 
Le plus simple est de récupérer les gabarits de base physique déjà disponibles :
-	Schéma au format JSON sur schema.data.gouv : _lien _; c’est un schéma dans un format JSON qui peut être importé pour créer la structure d’une base de données
-	Ensemble des tables au format .shapefile : _à venir_
-	Fichier préconfiguré GeoPackage : _à venir_
Si ces gabarits ne sont pas adaptés à l’outil choisi, c’est au géomaticien de construire la structure de cette base. 
NOTE : Dans cette base physique, il est possible d’ajouter des informations par rapport au modèle du standard pour usage interne. Néanmoins, ces informations supplémentaires devront être filtrées lors de la publication des données conformes au standard.

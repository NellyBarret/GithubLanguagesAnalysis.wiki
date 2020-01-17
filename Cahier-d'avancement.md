Cette page a pour objectif de rendre compte de notre progression.

## Graphe cordial et rayon de soleil

Le graphe ressemblera à ceci :

![Diagramme_cordial](https://github.com/NellyBarret/GithubLanguagesAnalysis/blob/master/diagramme_cordial.jpg)

 - Les langages sont répartis le long du cercle selon leur catégorie (obtenue via wikipedia)
 - L'utilisation d'un langage est le nombre de projets qui l'utilise, pondéré par : le pourcentage du langage dans le projet concerné, le nombre de forks du projet, et le nombre d'étoiles du projet.
 - Les traits représentent le nombre de fois où les langages sont utilisés ensemble à l'intérieur d'un même projet, pondéré par le nombre d'utilisations du langage dans les projets.

Nous ne pouvons pas travailler tous ensemble sur la première version de ce diagramme. Jonathan s'occupera de faire une petite V1 que nous améliorerons ensuite tous ensemble.

## Diagramme temporel 

Le diagramme ressemblera à ceci :

![Diagramme_temporel](https://github.com/NellyBarret/GithubLanguagesAnalysis/blob/master/diagramme_temporel.jpg)

De même que pour le premier diagramme, il faut qu'une personne s'occupe de faire la V1. Il s'agira de Juliette.


Pour les deux diagrammes, il faut penser à ajouter la métrique pour la taille des étiquettes ou la taille des ronds.

## Récupération des données

Nelly a commencé et va continuer la récupération des données via un script Python interrogeant l'API de github. 
Luc s'occupera de traiter ces données brutes récupérées, afin qu'elles correspondent à ce que l'on attend exactement dans les diagrammes.

Il faut aussi récupérer des données sur les langages depuis wikipedia. Jonathan veut bien s'en charger.

## Point lors de la séance du 20/12/2019

Deux problèmes principaux ont été soulevés depuis notre dernière réunion :
 * La liste déroulante prévue n'est pas idéale comme représentation du temps => nous allons adopter un système de barre qui se déplace en haut du diagramme pour modéliser le temps
 * L'idée des bulles représentant chacune un langage n'est pas idéale, car on ne peut pas leur définir facilement une position dans un espace à deux dimensions => changer le graphe
Nous avons donc développé deux nouvelles idées de représentation pour nos données : 

### Répartition du travail sur les 15 prochains jours de vacances

La répartition du travail pour les vacances de Noël sera donc la suivante :
 - Nelly : Finir la récupération des données depuis l'API de github
 - Luc : Sortir les données récupérées par Nelly sous forme de fichiers JSON utilisables directement dans les graphes
 - Juliette : Faire une première version du diagramme temporel
 - Jonathan : Faire une première version du graphe cordial / rayon de soleil
 - Nelly/Luc : Scan et mise en ligne des nouveaux diagrammes (Nelly) ; Mise à jour du cahier d'avancement par rapport au dernier point du 20 décembre (Luc)

![Diagramme cordial](https://drive.google.com/uc?export=view&id=1IUsJbWMFXspKRtlBCLEtTkxYaylwi4qM)

### Mise à jour 

Jonathan s'est occupé de prendre en compte les améliorations proposées durant la soutenance. Nelly et Juliette se sont occupées de mettre à jour les différents documents et de finaliser le rendu selon les consignes. Luc a terminé la récupération de données.


## Point du 06/01/2020

Remarques à prendre en compte :
 1. Mieux lier les graphiques
 2. Parmi les controles, supprimer ceux qui ne sont pas judicieux.
 3. Donner des valeurs / estimations / ordres de grandeur 

## Point du  17/01/2020

Nous avons allégé l'interface des paramètres des deux visualisations en utilisant des tooltip et des points d'interrogation que l'on peut sruvoler pour plus de détails. Nous avons aussi revu, sous les conseils de notre enseignant, les sliders des années.

## Point final

Nous avons réussi à tenir les objectifs principaux que nous nous étions fixés. Finalement, nous n'avons pas utilisé WikiData car nous nous sommes rendus compte que cela n'apporterai pas assez de bénéfices à nos visualisations. Nous avons aussi contextualisé notre projet pour que chacun puisse s'y retrouver. 
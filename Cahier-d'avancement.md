# Cahier d'avancement
Cette page a pour objectif de rendre compte de notre progression

## Point lors de la séance du 20/12

Deux problèmes principaux ont été soulevés depuis notre dernière réunion :
 * La liste déroulante prévue n'est pas idéale comme représentation du temps => nous allons adopter un système de barre qui se déplace en haut du diagramme pour modéliser le temps
 * L'idée des bulles représentant chacune un langage n'est pas idéale, car on ne peut pas leur définir facilement un position dans un espace à deux dimensions => changer le graphe
Nous avons donc développé deux nouvelles idées de représentation pour nos données : 

### Graphe cordial et rayon de soleil

Le graphe ressemblera à ceci :



Nous ne pouvons pas travailler tous ensembles sur la première version de ce diagramme. Jonathan s'occupera de faire une petite V1 que nous améliorerons ensuite tous ensemble

### Diagramme temporel 

Le diagramme ressemblera à ceci :

De même que pour le premier diagramme, il faut qu'une personne s'occupe de faire la V1. Il s'agira de Juliette

### Récupération des données

Nelly a commencé la récupération des données via un script python interrogeant l'API github.
Elle va continuer la récupération des données.
Luc s'occupera de traiter ces données brutes récupérées, afin qu'elles correspondent à ce que l'on attend exactement dans les diagrammes

Il faut aussi récupérer des données sur les langages depuis wikipedia. Jonathan veut bien s'en charger

### Répartition du travail sur les 15 prochains jours de vacances

La répartition du travail pour les vacances de Noël sera donc la suivante :
 - Nelly : Finir la récupération des données depuis l'API de github
 - Luc : Sortir les données récupérées par Nelly sous forme de fichiers JSON utilisables directement dans les graphes
 - Juliette : Faire une première version du diagramme temporel
 - Jonathan : Faire une première version du graphe cordial / rayon de soleil
 - Nelly/Luc : Scan et mise en ligne des nouveaux diagrammes (Nelly) ; Mise à jour du cahier d'avancement par rapport au dernier point du 20 décembre (Luc)

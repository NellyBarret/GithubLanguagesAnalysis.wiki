# Document de cadrage

### Quel est le problème abordé / à quel besoin répondez vous ?

> Expliquer en un paragraphe le problème que vous abordez, et le besoin auquel vous souhaitez répondre.

Nous souhaitons visualiser l'évolution de la popularité des langages au fil des années (notamment par type d'utilisation) et les langages utilisés conjointement.

### À qui s’adresse la visualisation, quelles tâches seront effectuées au travers de votre projet ?

> Clarifier le public principal de votre projet. Lister 3 tâches que votre projet permettra d’effectuer. Par ex. : “identifier l'application qui consomme le plus de données sur mon smartphone”. Expliquer pourquoi ces tâches vous semblent les plus importantes.

Le public ciblé est celui des **développeurs**.

* _Identifier quel langage utilisé pour tel type de projet (web, système, script, mobile, etc)._ Ainsi un développeur débutant peut s'inspirer de ces tendances pour choisir un langage en particulier en fonction de son type de projet.
* _Mettre en place un "écosystème" de langages autour d'un projet (quel langage utiliser conjointement avec le langage principal du projet pour combler ses faiblesses ?)._ Un développeur qui travaille sur un prototype pourra par exemple le combiner avec un langage Web (e.g. HTML) pour faire une interface.
* _Identifier les langages novateurs, qui gagnent rapidement en popularité pour se positionner sur le marché._ Les développeurs pourront ainsi connaître les tendances et rester à la pointe du progrès dans leurs projets.

### Sources de données choisies

> Lister les sources de données identifiées, pour chacune identifier leur intérêt principal et leurs limites potentielles. Clarifier si vous souhaitez en fusionner plusieurs ou pensez privilégier une en particulier. En cas de surprise/problème imprévu lié aux données, quel est votre plan de secours ?

* API Github.
  * Intérêt : nous pouvons récupérer une masse conséquente de données sur tous les projets mis en public.
  * Limites : données uniquement sur les projets (et pas du tout sur les langages)
* Wikidata
  * Intérêt : nous apporte des informations supplémentaires sur les langages de programmation
  * Limites : peut être compliqué à combiner avec les projets GitHub

Les données ont déjà été testées sans problème. Nous avons déjà fait un script qui récupère les données (générales de type langages utilisés, taille du dépôt, ...) de plusieurs centaines des projets GitHub afin de les stocker dans un fichier JSON. Nous avons aussi fait plusieurs méthodes qui permettent de récupérer des données plus spécifiques sur un projet en particulier (e.g. le nombre d'étoiles)

### Travaux importants liés au projet

> Lister 3 projets liés au votre, par exemple : des projets avec des jeux de données similaires, des projets proposant des techniques de visualisation que vous trouvez intéressantes, des articles scientifiques présentant une technique ou une description du problème qui vous sera utile... Pour chaque travail, expliquer en quoi il vous semble intéressant par rapport à votre projet, et en quoi il pourrait être amélioré.

- le papier [A Large Scale Study of Programming Languages and Code Quality in Github](https://web.cs.ucdavis.edu/~filkov/papers/lang_github.pdf) propose 17 langages répartis selon leur utilisation dans des projets GitHub. Par contre, la période d'étude de chaque langage varie. Cet article peut nous aider à compléter notre projet au sens où il nous permettra d'avoir un benchmark de comparaison par rapport à nos résultats.
- la page Wikipédia [Comparison of programming languages](https://en.wikipedia.org/wiki/Comparison_of_programming_languages) permet d'avoir une comparaison d'environ 150 langages ce qui nous permettra d'avoir un large panel des langages, mêmes ceux qui sont peu (ou plus) utilisés.
- Le [Stack Overflow’s annual Developer Survey](https://insights.stackoverflow.com/survey/2019#technology) permet d'avoir une vue d'ensemble sur l'utilisation des langages selon le type de langages. Ce survey nous permettra d'aider à catégoriser les langages utilisés.

### Organisation

> * Quels moyens de communications avez vous mis en place (email, tracking github, slack...) ?
> * Quelles sessions de travail avez vous prévu hors du cours d’ici au 9 janvier ?
> * Quels rôles avez vous identifiés au sein du groupe (design, développement D3, pré-traitement des données, suivi, etc.) ? Ces rôles ne sont pas exclusifs, et il est attendu que tout le monde contribue à la conception et au code des visualisations. Nous utilisons les fonctions de suivi de projet de github pour évaluer en partie la contribution de chacun au projet.

Pour la communication nous avons mis en place une discussion Messenger pour tracer le suivi de notre projet. Le GitHub nous permettra d'avoir un trakcing du code tout au long du projet. Nous avons prévu des sessions durant les week-end à venir. Le planning sera fait dans les jours à venir.

- Nelly : code + scripts de récupération des données + documentation du projet
- Luc : code + suivi du projet
- Jonathan : code + gestion Git
- Juliette : code + design

Ces rôles sont à titre indicatif et pourront évoluer au long du projet en fonction des facilités de chacun.

### Scan des esquisses finales

> Si votre projet a évolué depuis, en créer de nouvelles.
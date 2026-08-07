# Sprint DevOps Promo 001

Mon carnet de bord du sprint MeggieOnTheStack.

## Semaine 1, Linux

* **Jour 1 — Installation de ma machine**
  J'ai installé et préparé ma machine Linux pour commencer le sprint.

* **Jour 2 — Le shell**
  J'ai appris à utiliser le terminal et différentes commandes Linux pour me déplacer dans les dossiers, manipuler des fichiers et comprendre un peu mieux le fonctionnement du système.

* **Jour 3 — Les utilisateurs et les permissions**
  J'ai travaillé avec les utilisateurs, les groupes et les permissions. J'ai notamment compris pourquoi la permission `x` sur un dossier ne signifie pas simplement « exécuter » comme pour un fichier, mais permet notamment de traverser le dossier.

* **Jour 4 — Les processus et systemd**
  J'ai appris à repérer les processus qui utilisent les ressources de la machine et à comprendre les services avec systemd. J'ai créé et utilisé mes propres services, notamment `veilleur` et `verificateur`.
  J'ai aussi appris à faire la différence entre un service qui est actuellement `active (running)` et un service qui est `enabled`, donc configuré pour démarrer automatiquement au démarrage de la machine.

  Pendant l'incident, un programme consommait énormément de CPU. J'ai utilisé plusieurs commandes pour identifier le processus responsable et j'ai fini par trouver le programme qui consommait le plus de ressources. J'ai aussi rencontré un problème avec le service `veilleur` : systemd cherchait un fichier qui n'existait plus au chemin indiqué. Le message `203/EXEC` m'a permis de comprendre que le problème venait de l'exécution du fichier.

* **Jour 5 — Le réseau et ma page servie par ma machine**
  J'ai découvert les interfaces réseau, les adresses IP, les routes et les ports en écoute. J'ai utilisé `ip a`, `ip r`, `ss`, `ping` et `curl` pour vérifier le fonctionnement du réseau.

  J'ai ensuite installé nginx et compris le lien entre un service, un port et une requête HTTP. Avant nginx, le port 80 n'était pas utilisé. Après son démarrage, nginx s'est mis à écouter sur le port 80 et `curl http://localhost` m'a renvoyé une réponse HTTP `200 OK`.

  J'ai ensuite remplacé la page nginx par défaut par ma propre page et j'ai pu l'afficher depuis un navigateur en utilisant l'adresse IP de ma machine virtuelle.

## Ce que j'ai cassé et réparé

Cette semaine, j'ai surtout appris en faisant face à de vraies pannes.

J'ai eu un processus qui consommait énormément de CPU. Au début, je savais voir les processus, mais je ne comprenais pas immédiatement lequel était réellement responsable du problème. En utilisant différentes commandes et en regardant la consommation CPU, j'ai fini par identifier le programme qui posait problème.

J'ai également cassé un service systemd. Le service était configuré pour lancer un fichier qui n'existait pas au chemin indiqué. Le message d'erreur indiquait `No such file or directory` et `status=203/EXEC`. Cela m'a permis de comprendre que systemd pouvait être correctement configuré en apparence mais échouer au moment d'exécuter le fichier demandé.

J'ai aussi appris à ne pas confondre `active` et `enabled`. Un service peut être actif maintenant sans être configuré pour démarrer automatiquement au prochain démarrage.

## Ce que je ne savais pas faire il y a une semaine

Il y a une semaine, je connaissais déjà certaines commandes Linux, mais je n'avais pas encore une vision claire de ce qui se passe réellement derrière.

Je ne comprenais pas aussi bien la différence entre un processus et un service, ni entre un service actif et un service activé au démarrage.

Je savais utiliser certaines commandes, mais maintenant j'essaie davantage de comprendre ce que leur résultat signifie au lieu de simplement les exécuter.

J'ai aussi découvert une autre manière de diagnostiquer un problème : partir du symptôme, chercher des indices dans les sorties des commandes, puis éliminer progressivement les possibilités.

Cette semaine m'a surtout appris que Linux ne consiste pas seulement à connaître des commandes. Il faut comprendre ce que le système nous dit et savoir utiliser ces informations pour trouver la cause d'un problème.

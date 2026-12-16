# Compétences et projets

Ce document rassemble les projets visibles dans ce dépôt et les compétences
techniques qu’ils permettent d’illustrer. Les compétences sont formulées à
partir des README, du code, des configurations et des tests présents ici.
Elles correspondent à des pratiques mises en œuvre dans ces projets ; le dépôt
ne mesure pas à lui seul un niveau de maîtrise professionnel.

Les mots-clés en français et en anglais sont volontairement mêlés pour
faciliter la réutilisation dans un CV, un profil LinkedIn ou une candidature
avec tri ATS. Les bibliothèques et logiciels tiers intégrés au dépôt ne sont
pas présentés comme des réalisations personnelles.

## Synthèse du profil technique

- **Programmation système et bas niveau :** C, pointeurs, allocation mémoire,
  chaînes, fichiers, processus, signaux Unix et bibliothèques réutilisables.
- **Algorithmique :** piles, tris, parsing, recherche de chemin, raycasting,
  calculs de score et analyse de cas limites.
- **Programmation orientée objet :** C++98, classes, héritage, polymorphisme,
  exceptions, templates et conteneurs STL.
- **Concurrence et communication :** threads POSIX, mutex, signaux, sockets,
  `poll()` et WebSockets.
- **Systèmes et infrastructure :** Linux/Debian, administration système,
  Docker Compose, réseaux de conteneurs, volumes, secrets et NGINX.
- **Développement web :** Python/Django, API HTTP/JSON, React, TypeScript,
  routage front-end et gestion d’état asynchrone.
- **Données et services :** PostgreSQL, MariaDB, Redis, migrations, Judge0,
  recherche documentaire avec ChromaDB et intégration d’un service LLM.
- **Pratiques d’ingénierie :** Makefiles, scripts Shell, tests, validation
  d’entrées, documentation technique et intégration de composants.

## Projets par cercle

### Cercle 0

#### libft — bibliothèque C

[Projet et README](Cercle_0/libft/README.md)

Recréation d’un ensemble de fonctions courantes de la libc afin de constituer
une bibliothèque réutilisable dans les projets suivants.

- **Compétences pratiquées :** manipulation de mémoire et de chaînes,
  conversions, allocation/libération, gestion d’erreurs, pointeurs, listes
  chaînées, découpage de chaînes et compilation avec Makefile.
- **Exemples techniques :** `memcpy`/`memmove`, fonctions `str*`, `split`,
  conversions numériques et opérations sur listes.
- **Mots-clés CV/ATS :** `C`, `libc`, `low-level programming`, `memory
  management`, `pointers`, `linked lists`, `string manipulation`, `Makefile`,
  `static library`.

### Cercle 1

#### ft_printf — affichage formaté en C

[Projet et README](Cercle_1/ft_printf/README.md)

Implémentation d’un sous-ensemble de `printf`, avec traitement des arguments
variadiques et des conversions usuelles.

- **Compétences pratiquées :** lecture d’une chaîne de format, parcours de
  `va_list`, distribution vers des fonctions de conversion, affichage de
  caractères et chaînes, conversions décimales, hexadécimales et de pointeurs,
  comptage du résultat.
- **Périmètre :** les conversions présentes comprennent notamment `%s`, `%c`,
  `%d`/`%i`, `%u`, `%x`/`%X`, `%p` et `%%`. Ce projet ne doit pas être décrit
  comme une réimplémentation complète de toutes les options de `printf`.
- **Mots-clés CV/ATS :** `C`, `variadic functions`, `va_list`, `format
  parsing`, `integer conversion`, `modular design`, `file descriptor`.

#### get_next_line — lecture ligne par ligne

[Projet et README](Cercle_1/get_next_line/README.md)

Lecture d’un descripteur de fichier jusqu’à la prochaine fin de ligne, en
conservant les données restantes entre les appels. Une variante bonus gère
plusieurs descripteurs.

- **Compétences pratiquées :** appels système `read`, buffers, état persistant,
  allocation dynamique, découpage de données et gestion des descripteurs de
  fichiers.
- **Mots-clés CV/ATS :** `C`, `file I/O`, `file descriptors`, `buffer
  management`, `static storage`, `dynamic memory`, `line-oriented reading`.

#### Born2beRoot — administration d’une machine virtuelle Linux

[Projet et README](Cercle_1/Born2beRoot/README.md)

Documentation de la configuration d’une VM Debian et de mesures de base
d’administration et de sécurisation.

- **Compétences documentées :** virtualisation, comptes et privilèges, SSH,
  pare-feu UFW, politique de mots de passe, stockage/LVM, chiffrement et
  monitoring planifié.
- **Limite à préciser :** le dépôt contient le README du projet, mais pas la VM
  ni ses configurations opérationnelles. Il constitue donc une trace de
  documentation des notions, pas une preuve inspectable de chaque réglage.
- **Mots-clés CV/ATS :** `Linux`, `Debian`, `system administration`, `virtual
  machine`, `SSH`, `UFW`, `sudo`, `LVM`, `disk encryption`, `system
  monitoring`.

### Cercle 2

#### Push_Swap — tri avec un jeu d’opérations limité

[Projet et README](Cercle_2/Push_Swap/README.md)

Tri d’une séquence d’entiers en utilisant deux piles et un ensemble défini
d’opérations.

- **Compétences pratiquées :** validation des arguments, détection des
  doublons, représentation de piles, indexation des valeurs, choix de
  déplacements selon leur coût et réduction du nombre d’opérations.
- **Mots-clés CV/ATS :** `C`, `sorting algorithms`, `stacks`, `algorithm
  optimization`, `input validation`, `complexity`, `cost-based strategy`.

#### Minitalk — communication par signaux Unix

[Projet et README](Cercle_2/Minitalk/README.md)

Communication client-serveur où les caractères sont transmis sous forme de
bits au moyen de `SIGUSR1` et `SIGUSR2`.

- **Compétences pratiquées :** signaux POSIX, communication
  inter-processus (IPC), opérations bit à bit, reconstitution de données et
  synchronisation avec accusé de réception.
- **Mots-clés CV/ATS :** `C`, `Unix signals`, `SIGUSR1`, `SIGUSR2`, `IPC`,
  `bitwise operations`, `process communication`, `POSIX`.

#### So_long — jeu 2D en C

[Projet et README](Cercle_2/So_long/README.md)

Jeu en vue de dessus utilisant MiniLibX, avec carte, collecte d’objets,
déplacement du joueur et gestion d’événements.

- **Compétences pratiquées :** lecture et validation de carte, vérification
  d’accessibilité par parcours de graphe/flood fill, rendu de sprites, boucle
  de jeu, événements clavier, animations et gestion des ressources.
- **Mots-clés CV/ATS :** `C`, `game development`, `MiniLibX`, `2D graphics`,
  `event loop`, `map parsing`, `flood fill`, `graph traversal`, `Linux`.

### Cercle 3

#### minishell — interpréteur de commandes

[Projet et README](Cercle_3/minishell/README.md)

Création d’un shell interactif en C qui analyse et exécute des commandes avec
les fonctionnalités demandées par le projet.

- **Compétences pratiquées :** tokenisation et parsing, gestion des guillemets,
  expansion de variables, commandes intégrées, environnement, création de
  processus, `execve`, pipes, redirections, here-documents, signaux et
  descripteurs de fichiers.
- **Mots-clés CV/ATS :** `C`, `Unix shell`, `process management`, `fork`,
  `execve`, `pipes`, `I/O redirection`, `lexer`, `parser`, `environment
  variables`, `file descriptors`.
- **Périmètre :** il s’agit d’un shell pédagogique avec un sous-ensemble de
  comportements inspirés de Bash, et non d’un remplacement complet de Bash.

#### Philosophers — synchronisation de threads

[Projet et README](Cercle_3/philo/README.md)

Simulation du problème des philosophes, centrée sur la coordination de
threads, l’accès aux fourchettes et la détection des arrêts.

- **Compétences pratiquées :** threads POSIX, mutex, sections critiques,
  synchronisation de ressources partagées, mesure du temps, monitoring de
  l’état des philosophes et arrêt propre de la simulation.
- **Mots-clés CV/ATS :** `C`, `POSIX threads`, `pthreads`, `mutex`,
  `concurrency`, `synchronization`, `race conditions`, `deadlock
  prevention`, `time management`.

### Cercle 4

#### cub3D — moteur de rendu 3D par raycasting

[Projet et README](Cercle_4/cub3d/README.md)

Rendu d’un environnement à la première personne à partir d’une carte 2D et de
textures, avec déplacements et collisions.

- **Compétences pratiquées :** parsing et validation de carte, raycasting,
  algorithme DDA, calculs vectoriels et trigonométriques, projection de murs,
  textures, événements graphiques, collisions et nettoyage des ressources.
- **Outils et dépendances visibles :** C, Make, MiniLibX, X11, libft et
  bibliothèques mathématiques.
- **Mots-clés CV/ATS :** `C`, `raycasting`, `DDA algorithm`, `computer
  graphics`, `vector math`, `texture mapping`, `collision detection`, `map
  parsing`, `MiniLibX`.

#### NetPractice — adressage et routage IPv4

[Projet et README](Cercle_4/NetPractice/README.md)

Résolution d’exercices de configuration réseau sur plusieurs topologies ; les
réponses des niveaux sont enregistrées dans le dépôt.

- **Compétences pratiquées :** adressage IPv4, masques CIDR, sous-réseaux,
  adresses réseau et broadcast, passerelles, routes statiques, next-hop,
  routage par défaut et raisonnement sur les chemins entre machines.
- **Périmètre :** l’application d’exercice incluse est un outil fourni ; le
  travail visible porte sur la compréhension des scénarios et les
  configurations de niveaux, pas sur le développement de l’application.
- **Mots-clés CV/ATS :** `networking`, `IPv4`, `CIDR`, `subnetting`, `static
  routing`, `gateway`, `next hop`, `network troubleshooting`, `OSI model`.

#### C++ Module 00 — classes et encapsulation

[Projet et README](Cercle_4/cpp/cpp_module_00/README.md)

Exercices d’introduction au C++98 : petits programmes CLI, annuaire et
modélisation de comptes.

- **Compétences pratiquées :** classes et objets, encapsulation, constructeurs,
  méthodes membres, flux d’entrée/sortie, chaînes et compilation de petits
  programmes.
- **Mots-clés CV/ATS :** `C++98`, `object-oriented programming`, `classes`,
  `encapsulation`, `constructors`, `CLI`.

#### C++ Module 01 — mémoire et durée de vie

[Projet et README](Cercle_4/cpp/cpp_module_01/README.md)

Exercices sur l’allocation, les pointeurs et références, ainsi que l’usage de
méthodes membres et de fichiers.

- **Compétences pratiquées :** `new`/`delete`, tableaux dynamiques, pointeurs,
  références, durée de vie des objets, pointeurs vers fonctions membres,
  lecture/écriture de fichiers et remplacement de texte.
- **Mots-clés CV/ATS :** `C++98`, `dynamic allocation`, `pointers`,
  `references`, `object lifetime`, `file I/O`, `member function pointers`.

#### C++ Module 02 — forme canonique et nombres à virgule fixe

[Projet et README](Cercle_4/cpp/cpp_module_02/README.md)

Conception d’une classe de nombres à virgule fixe et exercices de surcharge
d’opérateurs, jusqu’à un test géométrique.

- **Compétences pratiquées :** forme canonique orthodoxe, constructeurs de
  copie, opérateur d’affectation, surcharge d’opérateurs, conversions et
  représentation numérique à virgule fixe, test géométrique de point dans un
  triangle.
- **Mots-clés CV/ATS :** `C++98`, `orthodox canonical form`, `operator
  overloading`, `fixed-point arithmetic`, `numeric types`, `geometry`.

#### C++ Module 03 — héritage

[Projet et README](Cercle_4/cpp/cpp_module_03/README.md)

Modélisation d’une hiérarchie de classes autour de personnages/robots
`ClapTrap`.

- **Compétences pratiquées :** héritage simple et multiple, constructeurs et
  destructeurs, visibilité, réutilisation de classes et organisation d’une
  hiérarchie.
- **Mots-clés CV/ATS :** `C++98`, `inheritance`, `multiple inheritance`,
  `class hierarchy`, `constructors`, `destructors`, `OOP`.

#### C++ Module 04 — polymorphisme et classes abstraites

[Projet et README](Cercle_4/cpp/cpp_module_04/README.md)

Exercices de polymorphisme dynamique, de classes abstraites et de gestion de
copies d’objets.

- **Compétences pratiquées :** fonctions virtuelles, classes abstraites,
  interfaces, destructeurs virtuels, copie profonde, clonage et composition
  d’objets.
- **Mots-clés CV/ATS :** `C++98`, `runtime polymorphism`, `abstract classes`,
  `virtual functions`, `deep copy`, `interfaces`, `object composition`.

### Cercle 5

#### Webserv — serveur HTTP en C++98

[Projet et README](Cercle_5/webserv/README.md)

Développement d’un serveur HTTP multi-client non bloquant, avec configuration
de serveurs et de routes.

- **Compétences pratiquées :** sockets TCP, création et configuration de
  sockets, multiplexage d’I/O avec `poll()`, parsing de requêtes HTTP,
  traitement de réponses, méthodes GET/POST/DELETE, uploads, réponses
  chunked, redirections, pages d’erreur et exécution de CGI avec processus et
  pipes.
- **Mots-clés CV/ATS :** `C++98`, `HTTP server`, `TCP sockets`, `non-blocking
  I/O`, `poll`, `I/O multiplexing`, `HTTP parsing`, `CGI`, `processes`,
  `pipes`, `file upload`, `virtual hosts`.
- **Périmètre :** le dépôt montre une implémentation de serveur et des
  configurations de démonstration ; les résultats de charge annoncés dans le
  README ne sont pas assimilés ici à un benchmark reproductible.

#### Inception — infrastructure WordPress conteneurisée

[Projet et README](Cercle_5/inception/README.md)

Assemblage d’une infrastructure de services autour de WordPress, NGINX,
PHP-FPM et MariaDB, pilotée par Docker Compose.

- **Compétences pratiquées :** construction d’images, orchestration de
  conteneurs, réseaux bridge, volumes persistants, secrets, initialisation
  automatisée des services, reverse proxy et configuration TLS.
- **Mots-clés CV/ATS :** `Docker`, `Docker Compose`, `containerization`,
  `Linux`, `Debian`, `NGINX`, `reverse proxy`, `TLS`, `PHP-FPM`, `WordPress`,
  `MariaDB`, `persistent volumes`, `container networking`, `secrets
  management`.
- **Périmètre :** WordPress et WP-CLI sont des logiciels tiers installés par
  les scripts du projet ; les compétences illustrées concernent surtout
  l’assemblage, la configuration et l’automatisation de l’infrastructure.

#### C++ Module 05 — exceptions et formulaires

[Projet et README](Cercle_5/cpp/cpp_module_05/README.md)

Modélisation de grades et de formulaires exécutant des actions spécifiques,
avec création dynamique d’instances.

- **Compétences pratiquées :** exceptions, validation d’invariants, classes
  abstraites, polymorphisme, séparation signature/exécution et factory
  `Intern`.
- **Mots-clés CV/ATS :** `C++98`, `exceptions`, `try/catch`, `polymorphism`,
  `abstract classes`, `factory pattern`, `validation`.

#### C++ Module 06 — conversions et RTTI

[Projet et README](Cercle_5/cpp/cpp_module_06/README.md)

Exercices de conversions explicites, sérialisation d’adresse et identification
d’objets polymorphes.

- **Compétences pratiquées :** `static_cast`, `reinterpret_cast`,
  `dynamic_cast`, RTTI, représentation d’adresses et identification de types
  à l’exécution.
- **Mots-clés CV/ATS :** `C++98`, `type conversion`, `RTTI`, `dynamic
  casting`, `serialization`, `uintptr_t`, `polymorphic types`.

#### C++ Module 07 — templates

[Projet et README](Cercle_5/cpp/cpp_module_07/README.md)

Implémentation de fonctions et classes génériques, dont un tableau dynamique
avec vérification des accès.

- **Compétences pratiquées :** templates de fonctions et de classes,
  itération générique, gestion des erreurs et exceptions, conception d’un
  conteneur réutilisable.
- **Mots-clés CV/ATS :** `C++98`, `templates`, `generic programming`,
  `iterators`, `dynamic array`, `bounds checking`, `exception safety`.

#### C++ Module 08 — STL et conteneurs

[Projet et README](Cercle_5/cpp/cpp_module_08/README.md)

Exercices d’utilisation des conteneurs et algorithmes de la STL, ainsi que de
la personnalisation d’un adaptateur de conteneur.

- **Compétences pratiquées :** `std::vector`, `std::stack`, `std::deque`,
  itérateurs, algorithmes génériques, exceptions et adaptation de conteneurs.
- **Mots-clés CV/ATS :** `C++98`, `STL`, `standard containers`, `iterators`,
  `container adaptors`, `generic algorithms`, `exception handling`.

#### C++ Module 09 — parsing et algorithmes sur conteneurs

[Projet et README](Cercle_5/cpp/cpp_module_09/README.md)

Petits programmes orientés données et algorithmique : historique de valeurs,
calcul RPN et comparaison d’implémentations de tri.

- **Compétences pratiquées :** parsing de fichiers/données, `std::map`,
  `std::stack`, `std::vector`, `std::deque`, notation polonaise inversée,
  recherche et tri Ford–Johnson.
- **Mots-clés CV/ATS :** `C++98`, `STL`, `data parsing`, `map`, `stack`,
  `vector`, `deque`, `RPN`, `Ford–Johnson algorithm`, `algorithm comparison`.
- **Périmètre :** les temps d’exécution affichés dépendent de la machine ; ils
  illustrent une comparaison, pas un benchmark reproductible indépendant.

### Cercle 6

#### ft_transcendence — plateforme d’apprentissage et de duels de programmation

[Dépôt du projet](Cercle_6/ft_ranscendence/README.md) ·
[Documentation technique](Cercle_6/ft_transcendence/doc/)

Plateforme de défis C avec parcours solo, exécution et soumission de code,
duels multijoueurs, profils, classements, chat et aide pédagogique. Le
portfolio racine la présente comme un projet en cours.

- **Frontend :** React et TypeScript, Vite, routage, composants réutilisables,
  formulaires, interface de profil et de jeu, TanStack Query pour les appels
  et mutations asynchrones, CodeMirror pour l’éditeur C/C++, et WebSocket pour
  les notifications et le chat.
- **Backend :** Python et Django, applications séparées par domaine, modèles
  relationnels, migrations, API HTTP/JSON, authentification par session,
  inscription/connexion, réinitialisation de mot de passe, OAuth GitHub,
  profils, progression, classements et règles métier de duel.
- **Temps réel et jeu :** Django Channels, WebSockets et Redis pour le chat,
  la présence, les invitations et les notifications ; calcul de score et
  variation ELO pour les joueurs et les exercices.
- **Exécution pédagogique :** intégration de l’API Judge0 pour lancer et
  soumettre du code, interpréter les résultats des tests et renvoyer erreurs
  de compilation/sorties. Le sandbox d’exécution lui-même est fourni par
  Judge0, et non développé dans ce dépôt.
- **Assistant pédagogique :** service FastAPI séparé, découpage de documents
  de référence, indexation/recherche avec ChromaDB et intégration d’un service
  LLM compatible OpenAI. Le contexte d’exercice, les restrictions de
  fonctions et l’historique sont transmis pour produire des réponses
  pédagogiques.
- **Déploiement :** Docker Compose pour les services, PostgreSQL, Redis,
  NGINX, configurations développement/production, réseaux et volumes
  distincts, healthchecks et gestion des secrets via les mécanismes de
  Compose.
- **Tests et qualité :** présence de tests Django, de tests ciblant certaines
  règles de sécurité et de tests du service RAG ; présence de types
  TypeScript et de configurations de lint/format. La présence de ces fichiers
  ne signifie pas que tous les tests ont été exécutés ou sont actuellement
  passants.
- **Mots-clés CV/ATS :** `Python`, `Django`, `React`, `TypeScript`, `REST API`,
  `PostgreSQL`, `Redis`, `Django Channels`, `WebSockets`, `real-time
  communication`, `Judge0 API`, `FastAPI`, `RAG`, `ChromaDB`, `LLM
  integration`, `Docker Compose`, `NGINX`, `OAuth`, `ELO rating`, `CodeMirror`,
  `full-stack development`.

## Mots-clés transversaux réutilisables

### Programmation

`C`, `C++98`, `Python`, `TypeScript`, `Shell scripting`, `low-level
programming`, `object-oriented programming`, `memory management`, `pointers`,
`data structures`, `generic programming`, `STL`.

### Algorithmique et résolution de problèmes

`sorting`, `stack algorithms`, `parsing`, `input validation`, `graph
traversal`, `flood fill`, `raycasting`, `DDA`, `fixed-point arithmetic`,
`Ford–Johnson`, `ELO rating`, `complexity awareness`.

### Systèmes, réseau et concurrence

`Linux`, `Debian`, `Unix`, `POSIX`, `process management`, `signals`, `IPC`,
`pthreads`, `mutex`, `synchronization`, `TCP sockets`, `HTTP`, `poll`,
`non-blocking I/O`, `WebSockets`, `IPv4`, `CIDR`, `static routing`.

### Web, données et infrastructure

`React`, `Django`, `FastAPI`, `REST API`, `PostgreSQL`, `MariaDB`, `Redis`,
`Docker`, `Docker Compose`, `NGINX`, `reverse proxy`, `TLS`, `OAuth`,
`database migrations`, `real-time applications`, `RAG`, `ChromaDB`, `LLM
integration`.

### Ingénierie logicielle

`Makefile`, `Git`, `unit testing`, `security testing`, `debugging`, `code
review`, `technical documentation`, `modular design`, `error handling`,
`build automation`.

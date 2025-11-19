# A. Description textuelle complète permettant de BIEN comprendre l'objectif du projet

## Vue d'ensemble du projet

Notre projet vise à développer une solution complète d'analyse et de visualisation des données de performance pour ```l'Ultimate frisbee```. Il s'agit d'un système innovant qui combine la collecte de données en temps réel sur le terrain avec une plateforme web d'analyse avancée.

## Collecte des données

Le système de collecte repose sur une infrastructure technologique composée de :

- **Puces électroniques portées par les joueurs** : Chaque joueur sera équipé d'une puce permettant de ```tracker``` sa position, sa vitesse, ses déplacements et autres métriques de performance en temps réel
- **Réseau de capteurs GPS** : Quatre capteurs stratégiquement placés aux quatre coins du terrain formeront un système de triangulation précis pour localiser les joueurs et leurs mouvements avec une haute précision

## Données collectées

Le système capturera diverses métriques de performance incluant :

- Position GPS précise de chaque joueur en temps réel
- Vitesse instantanée et vitesse moyenne
- Distance parcourue totale et par segment de jeu
- Accélérations et décélérations
- Zones de couverture du terrain
- Patterns de déplacement et trajectoires

## Plateforme web d'analyse

Les données collectées alimenteront une application web complète offrant :

### Fonctionnalités de _review_ de match

- **Visualisation temporelle** : Replay animé des matchs avec positionnement des joueurs en 2D (vue du dessus)
- **Moments clés** : Identification et analyse des actions décisives
- **Cartes de chaleur** : Zones d'activité et de couverture des joueurs

### Gestion d'équipes

- **Profils joueurs** : Base de données complète des joueurs avec historique des performances
- **Composition d'équipe** : Outils de création et gestion des équipes

### Analyse comparative et statistiques

- **Tableaux de bord personnalisés** : Métriques clés par joueur, équipe et match
- **Comparaisons inter-joueurs** : Analyse comparative des performances individuelles
- **Évolution temporelle** : Suivi des progrès et tendances sur la durée

## Objectif final

Ce projet a pour but de changer l'approche analytique de l'ultimate frisbee en fournissant aux entraîneurs, joueurs et analystes des outils professionnels à un prix plus bas que ceux existant dans le domaine du sport. La solution permettra une amélioration des performances individuelles et collectives grâce à aux données précises et accessibles obtenues.

# A (suite). Maquettes ou schémas en support

Ecran de base :

<img src="https://github.com/user-attachments/assets/0c1eec14-9867-473e-bd51-013629e46b0d" width="350">

Vue équipes (coach) et en mode gestion :

<img src="https://github.com/user-attachments/assets/42af8503-5f51-476a-8225-671291bfff06" width="350">

<img src="https://github.com/user-attachments/assets/6b5de9b5-1f52-4702-b5ba-df096424f18e" width="350">

Aperçu d’une équipe (coach) :

<img src="https://github.com/user-attachments/assets/fea3ec4a-08e7-4fea-85a3-0950e56fcffa" width="350">

Aperçu d’un joueur (coach) :

<img src="https://github.com/user-attachments/assets/a4566219-fb48-438e-abb3-a9deb2a710d3" width="350">

# B. Objectif / valeur ajoutée du projet pour le client et par rapport au solutions existantes

Suite à plusieurs recherches, l'utilisation des outils pour le sport est très récurent de nos jours. La suivi des positions, l'activité cardiaque, les statistiques (comme l'équilibre, la hauteur de saut, contact avec le sol, etc), les préventions de blessures, l'utilisation de caméra avec plusieurs angles et l'IA. Surtout les sports connus comme le football, le basketball, le rugby, la course, le cyclysme, etc. µ

Mais aussi pour les entrainements. Bien sûre, même dans le frisbee, il y a des applications comme "Statto: Ultimate Frisbee Stats" pour montrer les statistiques(nombres de passes, de bloc,etc), "Ultiapps Frisbee Stat Tracker" qui sert aussi à montrer des statistiques mais aussi la localisation d'où le disque à été attraper et un petit review du match(leurs scores).

## Les outils actuels

Les outils actuels nous donnes déjà beaucoup de fonctionnalité :

- Donner les statistiques de l'utilisateur.
- Donner la localisation (position, distance parcouru, trajet,etc).
- Donner l'état de la santé (suivi de sommeil, fréquence cardiaque,etc).
- Review de plusieurs angles par des caméras après le match ou manuellenment.
- Capteurs de mouvement.

Mais l'un des plus grands inconvénients de ces fonctionnalités ou bien même de ces outils, c'est que c'est très coûteuse comme le GPS qui coûtent des centaines d'euros, les caméras aussi qui montent dans les milliers d'euros. Ceux qui fait que c'est souvent des grands club ou des équipes nationales qui peuvent les utiliser.

## Les différences par rapport à notre projet

Le but de notre projet a pour but d'amener une meilleure accessibilitée aux utilisateurs comme les amateurs de sports, des semi-pros ou bien des équipes d'écoles. Mais aussi en fusionnant tout les fonctionnalités qui existe déjà tout en apportant des meilleurs expérience aux utilisateurs. Les reviews des matches sont généralement disponible après un match, les fonctionnalités sont pas tous réunis.

Ceux que notre projet peut répondre à ces limites:

- Avoir un systeme/application et des matériaux moins coûteuse mais plus efficace.
- Faire un review directement lors du match.
- Réunir les fonctionnalités pour facilité l'utilisateur.
- Capter la vitesse, la localisation, les passes réussis pendant le match.
- Choisir et voir les statistiques du joueur sélectionné.

# C. Liste des contraintes (techniques, financières, technologiques, utilisateurs, …)

## financières

Nous restons des étudiants et nous voulons proposer un produit accessible au grand public. C'est pourquoi, nous devons faire attention à notre budget

# Techniques terrain et matériel

- Précision de localisation visée: ±0,5–1,5 m en extérieur; latence bout-en-bout < 1–2 s pour suivi quasi temps réel.
- calibration rapide en début de séance.
- portée radio couvrant un terrain complet (~100 × 37 m).
- Autonomie: capteurs joueurs ≥ 2\*30 min; balises terrain ≥ 4–6 h; alertes et gestion de batterie.
- Confort/sécurité joueur: fixation stable, masse réduite
- coexistence Wi‑Fi/4G/5G

# Données et logiciel

- Volumétrie: dimensionner stockage (nb joueurs × Hz × durée); export CSV/JSON.
- Sécurité/RGPD: consentement joueurs, droits d’accès (coach vs joueur), anonymisation, droit à l’oubli.
- Compatibilité: application Android/iOS.
- API/intégration: endpoints pour données de match; import listes joueurs/équipes.

# Organisationnelles et financières

- Coût: solution plus abordable que le marché
- Planning: jalons courts alignés sur réunions (chaque semaine, le mercredi).
- Documentation/formation

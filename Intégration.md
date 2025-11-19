```diff
+Expliquer clairement quels sont les aspects "intégration" dans votre projet et quelles sont les compétences de la formation impliquées.
```

# Électronique

Grâce à des capteurs sur les joueurs, si possible, au niveau du pied de ce dernier, il sera possible de capter la position du joueur grâce à des capteurs fixes délimitant le terrain. Grâce à cette position, différentes données découlant de la position du joueur et du temps écoulé peuvent être calculées comme :

- tracé du joueur au fil du match
- vitesse moyenne
- pic de vitesse
- longueur de pas
- temps de course
- ...

# Sécurité

- Utilisation de ```Argon2id``` pour le hachage de mots de passe.
- Utilisation des recommandations ```OWASP``` pour la création de mots de passe.
- Utilisation d'utilisateurs avec moins de droits pour se connecter à la base de données et interdiction de se connecter au root à distance ou avec un mot de passe. Nous forçons la connexion par clé ```ssh```.

# Développement Web

## Stack

- M : Mariadb(MySQL)
- E : Express JS
- R : React Natif
- N : Node

### React Natif

Nous avons choisis ```React Natif``` car il nous fallait une application mobile. En effet, il est plus simple d'utiliser son téléphone sur le bord du terrain que d'avoir un ordinateur qui est moins pratique dans ce genre de situation;

### MariaDB

#### Avantages de MariaDB

- Bonne gestion des connexions concurrentes et des utilisateurs.
- Excellentes performances pour les applications multi-clients.
- Support des transactions, procédures stockées, vues, triggers.
- Open source, maintenue activement par la communauté.
- Intégration fluide avec ```Node.js``` via des modules comme ```mysql2```.

#### Inconvénients de MariaDB

- Nécessite une configuration et un serveur dédié.
- Moins pratique pour les très petits projets ou scripts rapides.
- Demande un peu plus de ressources que ```SQLite```.

# Gestion de donées

_**en réflection**_

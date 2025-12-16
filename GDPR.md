# Les réflexions et les mesures mises en place dans le contexte du GDPR. (En lien notamment avec le cours de droit.)

## Protection des mots de passes
- Les mots de passe sont _hachés_ au sein de la base de données. S'ils venaient à être diffusés, ils seraient donc inutilisables. Nous utilisons ```Argon2id``` qui est un des meilleurs systèmes de hachage de mot de passe.

- Nous demandons et on oblige les utilisateurs à utiliser des mots de passe forts. Nous respectons les recommandations de ```OWASP``` (https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
ce qui réduit fortement les chances de se faire voler son compte et donc ses données.

## Gestion des emails

- Nous ne partageons pas les adresses e-mail à des services tiers, elles servent uniquement à l'authentification, la récupération de mot de passe et une newsletter si l'utilisateur l'accepte.

## Gestion de la localisation

- L'application demande explicitement l'autorisation d'accéder à la localisation GPS de l'utilisateur. Cette autorisation peut être accordée ou refusée à tout moment dans les paramètres du téléphone.

- La localisation est utilisée uniquement pour :
  - **Créer des terrains** : En se plaçant aux 4 coins de celui-ci pour valider les coordonnées GPS.
  - **Localiser les joueurs** : Pour afficher leur position sur le terrain durant un match.

- **Si l'utilisateur refuse l'autorisation** : Il peut toujours utiliser l'application mais devra saisir manuellement l'adresse du terrain.

- Les données de localisation ne sont **pas partagées avec des tiers** et ne sont **pas stockées en permanence**. Seule l'adresse du terrain est enregistrée dans la base de données (pas les coordonnées GPS brutes des joueurs).

## Gestion des données des utilisateurs

- Il sera possible à tout moment d'effacer et de récupérer toute ses données d'utilisateur.
    - Si le coach supprime son compte, toutes les équipes dont il est lié seront effacées.
- Les données physiologiques d'un joueur sont visibles par les joueurs de son équipe, mais les autres équipes et donc les autres joueurs ne peuvent pas voir ses données.

- Seul le coach d'une équipe donnée peut rajouter un joueur dans son équipe. On utilise un système de demande et d'acceptation, ce qui signifie que le coach demande à un joueur s'il veut rejoindre son équipe et le joueur ne sera rajouté que quand il aura accepté cette demande. Avant d'accepter, il aura un message qui le prévient que ses données seront visibles par les autres joueurs de cette équipe. Les données ne seront donc partagées avec les autres joueurs de l'équipe seulement si ce joueur accepte cette demande.
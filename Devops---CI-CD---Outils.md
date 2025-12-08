# page devops

## Quelles automatisations avez-vous mis en place ? Au niveau déploiement, test, etc… ?

## Quels outils utiles avez-vous utilisés pour gérer votre projet ? Comment ? (En lien avec le cours de gestion de projet.)

Nous utilisons `sonar cloud`. C'est un outil de révision de code que nous avons vu durant le cours de gestion de projet avancé. Il nous est utile car il nous permet de générer un code propre grâce à une analyse automatique lors d'un push sur le main. Il permet d'avoir une norme unique de code.

Nous utilisons aussi `trivy`. il nous permet de vérifier si nos fichier possède des vulnérabilité ou des mauvaises configuration. C'est aussi un outil que nous avons vu durant le cours de gestion de projet avancé.

Pour un format unifié entre tout le groupe, nous utilisons Biome, qui nous permet aussi d'avoir un linter en plus. Nous utilisons cette option suite à la présentation de l'outil par un groupe pendant le cours de gestion de projet. Pour plus de détail, il y a une explication de Biome dans la page [Intégration](https://github.com/Saint-Patic/Projet-d-integration-2025-2026/wiki/Intégration)

# Last Soldier — support & confidentialité

Les deux pages qu'App Store Connect exige pour la fiche du jeu, servies par
GitHub Pages :

| page | URL | champ App Store Connect |
|---|---|---|
| `index.html` | https://sharik-dev.github.io/lastsoldier-support/ | Support URL |
| `privacy.html` | https://sharik-dev.github.io/lastsoldier-support/privacy.html | Privacy Policy URL |

Ces deux URL sont écrites dans le jeu, sous
`fastlane/metadata/{en-US,fr-FR}/{support,privacy}_url.txt` — les changer ici
demande de les changer là-bas aussi, sinon `deliver` republie les anciennes à la
prochaine soumission.

Les deux pages sont **bilingues dans un seul fichier** (anglais puis français,
séparés par un filet, avec un lien d'ancre en haut). C'est le même parti que
`salat-support` : deux fichiers par langue doubleraient le nombre d'URL à tenir
à jour dans App Store Connect, pour un document que presque personne n'ouvre.

## Ce que la politique dit, et pourquoi ce n'est pas « rien n'est collecté »

Le jeu lui-même ne collecte rien : pas de compte, pas de serveur, pas de
statistiques. **Mais il embarque le SDK Google AdMob**, qui lit l'IDFA et
remonte des données d'usage pour choisir et mesurer ses annonces. Une politique
qui dirait « aucune donnée collectée » serait donc fausse, et elle serait
contredite par l'app elle-même : la demande de suivi (ATT) et les
`SKAdNetworkItems` du plist disent publiquement qu'il y a une régie.

La page dit donc exactement ça, dans cet ordre : ce qui reste sur l'appareil,
ce que la publicité collecte (en tableau), ce qui arrive si le suivi est refusé
— rien, le jeu est identique —, et le cas UE/RU.

## Modifier

Éditer, pousser sur `main`. GitHub Pages reconstruit en une minute. Penser à la
date en haut de chaque page : elle est écrite en clair, dans les deux langues.

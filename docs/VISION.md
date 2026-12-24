# SurvivorMinds : vision et périmètre

Document de référence du projet, version 1 (3 décembre 2026).

## Objet

Un **moteur de personnalité** pour bots survivants dans DayZ Standalone. Ce n'est pas un simple mod.

- Le bot décide selon ce qu'il pense (`survivorminds`) : émotions, mémoire, objectifs, peur, besoins.
- Ses mouvements et actions primaires sont appris à partir de données de référence : les déplacements (bitmaps de mouvement) des zombies et des animaux du jeu.
- Il doit rendre le jeu plus intense en **PvP, PvE et RP**. C'est ce que le prototype doit prouver.
- Le prototype sert de base à un futur DayZ 2 : on valide le concept sur DayZ Standalone.

## Répartition des responsabilités

| Partie | Qui | Où |
|---|---|---|
| Moteur de personnalité (décisions, émotions, mémoire, objectifs) | EliteScripts | Python, côté développement |
| Entraînement du mouvement de base (bitmaps zombies/animaux) | EliteScripts | Python, côté développement |
| Ajout du mod et des personnages au serveur | Admin du serveur | Serveur DayZ Standalone |
| Jeu | Joueurs | Client DayZ **sans mod** |

Le serveur admin gère les bots. Le joueur n'a rien à installer.

## Règles non négociables

1. **Le client ne porte aucun mod.** Tout ce qui est ajouté tourne côté serveur.
2. **Un bot n'appartient à aucun joueur.** Il n'écoute pas un joueur en particulier et ne l'observe pas comme propriétaire. Il perçoit le monde comme un survivant ordinaire.
3. **Pas de personnages ni de patchs de maisons ou de bâtiments.** Le prototype n'altère pas le monde ni les bâtiments.
4. **Réalisme dans le paradigme DayZ Standalone** : pas de magie, pas de connaissance de l'emplacement des joueurs au-delà de ce qu'un humain verrait ou entendrait, mêmes contraintes physiques (fatigue, faim, soif, blessures, bruit).
5. **Runtime en jeu sans modèle de langage et sans connexion sortante.** Claude reste côté développement (conception, génération de fiches, tests). Les données externes sont validées avant usage.
6. **Personnages inventés uniquement** ; pas d'enfants ; pas de contenu haineux ni sexuel.

## Ce qu'il faut prouver (critères de réussite du prototype)

Chaque critère doit être mesurable sur un serveur de test, avec des comparaisons à un serveur de référence sans bots.

- **PvP** : les bots créent des situations de confrontation (fuite, embuscade, négociation, refus) qui changent le rythme des joueurs.
- **PvE** : les bots réagissent aux zombies et aux animaux comme des survivants crédibles (discrétion, fuite, combat, évitement).
- **RP** : les bots produisent des rencontres, des échanges et des choix qui donnent des histoires aux joueurs.
- **Réalisme** : déplacements et réactions indistinguables de ceux d'un joueur sur des séquences courtes, validées par observation.

Indicateurs à définir dans `docs/METRIQUES.md` (à créer) avant toute mesure.

## Hors périmètre du prototype

- Mod client, interface joueur, HUD joueur.
- Patchs de bâtiments, maisons, loot personnalisé.
- Multi-serveurs, distribution, monétisation.
- Conversation libre par un modèle de langage en jeu.

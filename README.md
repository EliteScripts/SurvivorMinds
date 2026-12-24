<p align="center"><img src=".github/banner.png" width="100%" alt="SurvivorMinds : un survivant à capuche dont le visage est un réseau de pensées, devant une forêt de sapins"></p>

<h1 align="center">SurvivorMinds</h1>
<p align="center"><b>Un moteur de personnalité pour des bots survivants dans DayZ Standalone.</b></p>
<p align="center"><a href="#principe">Principe</a> · <a href="#règles-du-projet">Règles</a> · <a href="#feuille-de-route">Feuille de route</a> · <a href="docs/VISION.md">Vision</a></p>

---

Chaque bot décide selon ce qu'il ressent, ce dont il se souvient et ce qu'il cherche : fuir, se cacher, observer, négocier ou attaquer. L'objectif est de rendre le jeu plus intense en PvP, en PvE et en RP, sans rien installer côté joueur.

> [!NOTE]
> **État : conception.** Ce dépôt contient la vision et le périmètre du prototype. Il n'y a pas encore de code ni de version à installer.

## Principe

```mermaid
flowchart LR
    P["Perception<br/>vue, ouïe"] --> E["Personnalité<br/>émotions, mémoire,<br/>besoins, objectifs"]
    E --> D["Intention<br/>fuir, se cacher, observer,<br/>parler, fouiller, attaquer"]
    D --> A["Action en jeu<br/>côté serveur"]
    M["Mouvement appris<br/>zombies et animaux du jeu"] --> A
    A --> P
```

| Partie | Rôle | Technologie prévue |
|---|---|---|
| Moteur de personnalité | Émotions, mémoire, objectifs, décisions | Python |
| Mouvement de base | Appris à partir des déplacements des zombies et des animaux du jeu | Python |
| Intégration | Exécute les intentions des bots en jeu | Mod serveur DayZ |

## Règles du projet

- **Aucun mod côté client.** Tout tourne sur le serveur.
- **Aucun propriétaire.** Un bot perçoit le monde comme un survivant ordinaire et n'obéit à aucun joueur.
- **Aucune triche.** Il ne sait que ce qu'un humain pourrait voir ou entendre, et subit la fatigue, la faim, la soif et les blessures.
- **Aucun modèle de langage en jeu**, ni connexion sortante.
- **Un monde intact.** Ni les bâtiments ni la carte ne sont modifiés.

## Feuille de route

- [x] Vision et périmètre
- [ ] Indicateurs de mesure PvP, PvE et RP
- [ ] Apprentissage du mouvement de base
- [ ] Couche de décision
- [ ] Intégration côté serveur
- [ ] Comparaison avec un serveur de référence sans bots

Le détail des règles, des critères de réussite et du hors-périmètre est dans [docs/VISION.md](docs/VISION.md).

## Contact

Une question ou une idée ? Ouvrez une [issue](https://github.com/EliteScripts/SurvivorMinds/issues).

---

<sub>Projet indépendant, non affilié à Bohemia Interactive. DayZ est une marque de Bohemia Interactive a.s.</sub>

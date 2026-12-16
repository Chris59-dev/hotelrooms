# HotelRooms

Plateforme pour réserver des chambres d'hôtel à prix réduit.

Le voyageur indique la ville, le nombre de personnes et les dates. L'application lui présente la liste des hôtels avec leurs tarifs réduits. Il consulte le détail d'une offre, l'enregistre dans **Ma liste**, contacte l'hôtel ou réserve directement. Dans Ma liste, il compare les offres pré-sélectionnées et en supprime si besoin.

## Liens

- Pilotage : [GitHub Project HotelRooms](https://github.com/users/Chris59-dev/projects/1) (vues Roadmap et Kanban)
- Maquettes : [Excalidraw des 4 écrans](docs/maquettes-excalidraw.png) et [Figma, design system](https://www.figma.com/design/nqNMxMdShpDmnKxDhntNtG)

## Maquettes

Parcours : Recherche → Liste des promos → Détail de l'offre → Ma liste.

![Maquettes des 4 écrans](docs/maquettes-excalidraw.png)

## Stack

Ruby on Rails 8, PostgreSQL, Devise, Bootstrap 5, simple_form. Déploiement sur Heroku.

## Équipe

| Membre | Rôle |
|---|---|
| Christian | Chef de projet : planification, priorisation, revue, recette |
| Alice | Back-end : modèle Offer, recherche, réservation |
| Bilal | Back-end : Ma liste, seeds, tests |
| Chloé | Front-end : design system, écrans Recherche et Détail, accessibilité |
| David | Full-stack / DevOps : setup, authentification, liste des promos, déploiement |

## Organisation

Lancement du projet : réunion d'onboarding le lundi 04/01/2027.


- **Roadmap** (vue Timeline) : 4 phases, une échéance (milestone) à la fin de chaque phase.
  1. Cadrage & conception, du 04/01 au 08/01/2027 (M1 · Conception validée)
  2. Setup & back-end, du 11/01 au 22/01/2027 (M2 · Back-end MVP)
  3. Front-end & intégration, du 25/01 au 05/02/2027 (M3 · Parcours complet intégré)
  4. Tests, recette & mise en prod, du 08/02 au 19/02/2027 (M4 · Mise en production)
- **Kanban** (vue Board) : Backlog → Ready → In progress → In review → Done. Une carte par issue, avec une priorité (P0 à P2), un·e développeur·euse responsable et des dates.
- **Dépendances** : chaque issue indique les issues qui la bloquent (relation « Blocked by » de GitHub).
- **Rituels** : daily de 15 min, revue de sprint chaque vendredi, point d'avancement publié dans le Project.
- **Workflow Git** : une branche par issue, Pull Request relue par un·e autre membre avant le merge sur main.

## Définition de « terminé »

Les critères d'acceptation de l'issue sont remplis, le code est relu et mergé, les tests passent et le rendu est conforme à la maquette Figma.

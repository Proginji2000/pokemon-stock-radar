<div align="center">
  <img src="logo.png" alt="Pokémon Stock Radar" width="220">

# Pokémon Stock Radar

**Veille e-commerce spécialisée Pokémon TCG — France**

Suivi multi-boutiques · Prix · Disponibilité · Alertes · Références ciblées

[🌐 Voir la vitrine GitHub Pages](https://proginji2000.github.io/pokemon-stock-radar/)
</div>

---

## À propos

**Pokémon Stock Radar (PSR)** est un projet indépendant de veille e-commerce consacré au **Pokémon TCG**.

L'objectif est de centraliser des informations utiles provenant de plusieurs marchands afin de réduire la veille manuelle et de faciliter le suivi des **disponibilités**, **prix**, **nouvelles références** et autres changements pertinents sur des produits ciblés.

Ce dépôt contient uniquement la **vitrine publique GitHub Pages** du projet.

> Le code source du moteur de surveillance, les configurations, bases de données, journaux, sessions, identifiants et secrets d'exécution ne sont pas publiés dans ce dépôt.

## Fonctionnalités présentées

- Surveillance multi-boutiques
- Suivi de disponibilité
- Observation des prix
- Références Pokémon TCG ciblées
- Détection de changements pertinents
- Alertes et redirection vers les fiches marchandes
- Présentation synthétique de l'état d'avancement du projet

## Périmètre

Le projet se concentre actuellement sur le marché français et sur des produits Pokémon TCG scellés présentant un intérêt particulier :

- Boosters
- Tripacks
- Bundles
- ETB
- Coffrets
- Portfolios
- Pokébox et autres formats associés

## Approche technique

La logique générale repose sur une chaîne de traitement structurée :

```text
Sélection des références
        ↓
Collecte des informations disponibles
        ↓
Normalisation des titres / prix / statuts
        ↓
Réconciliation et comparaison d'état
        ↓
Détection d'un changement pertinent
        ↓
Restitution / alerte / redirection
```

Les détails internes du moteur, de l'infrastructure et des mécanismes spécifiques aux marchands restent volontairement hors de ce dépôt public.

## État du projet

**Développement actif.**

Les travaux portent notamment sur :

- la fiabilité des signaux prix / stock ;
- la qualité des alertes ;
- la réduction du bruit et des faux changements ;
- la robustesse des différents chemins de surveillance ;
- l'observabilité et les diagnostics ;
- la sécurité des composants locaux.

La feuille de route détaillée reste interne et évolue au fur et à mesure des validations techniques.

## Structure de ce dépôt

```text
.
├── index.html   # Page GitHub Pages
├── styles.css   # Styles de la vitrine
├── logo.png     # Identité visuelle PSR
├── favicon.png  # Icône du site
└── README.md    # Présentation du dépôt
```

## Sécurité et confidentialité

Ce dépôt public ne doit contenir **aucune donnée d'exploitation sensible**.

Ne doivent notamment jamais y être ajoutés :

- clés API ou tokens ;
- fichiers de configuration réels ;
- cookies ou données de session ;
- bases de données ;
- logs et diagnostics d'exécution ;
- profils navigateur ;
- identifiants ou mots de passe ;
- chemins locaux ou informations d'infrastructure inutiles à la vitrine.

## Contact

Pour toute question liée au projet, partenariat ou échange professionnel :

**pokemonstockradar@gmail.com**

## Partenariats et affiliation

La page peut servir de support de présentation pour des marchands, partenaires ou plateformes d'affiliation.

Certains liens marchands pourront éventuellement être affiliés. Une commission peut alors être versée sans surcoût pour l'utilisateur final.

## Mention légale

Pokémon Stock Radar est un **projet indépendant** et n'est pas affilié à **The Pokémon Company, Nintendo, Creatures Inc. ou Game Freak**.

Les noms, marques et visuels associés à Pokémon appartiennent à leurs propriétaires respectifs.

---

<div align="center">
  <sub>Pokémon Stock Radar · Projet indépendant · France</sub>
</div>

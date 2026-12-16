# Festi’Bask Impro Tiki 2027 — proposition de stories

Statut : découpage et recommandation d’archive validés par Patrice le 17 décembre 2026. Aucun développement ni publication engagés.

## Objectif

Annoncer le retour du festival en version Tiki les 1er et 2 mai 2027 à Bidart avec une page d’accueil minimale, dans la direction artistique actuelle, et conserver le site de l’édition 2026 consultable à `/2026/`, accessible depuis le pied de page. Ne pas inventer de salle, programme, artistes, tarifs ou billetterie.

## Story 1 — Conserver l’édition 2026 à une adresse dédiée

Fiche détaillée : [story 1 — archive 2026](../stories/2027-01-archive-2026.md).

**En tant que visiteur**, je peux consulter le site de l’édition 2026 depuis `/2026/` pour retrouver son contenu.

Critères d’acceptation :
- L’archive présente clairement l’édition 2026 et ses dates, sans la faire passer pour l’édition à venir.
- Le build produit `/2026/` avec les ressources nécessaires ; images, styles, scripts, liens internes et ancres utiles fonctionnent après build sur cette adresse.
- Les appels et liens vers des services externes ou actions datées (billetterie, formulaires, jauges, inscriptions) sont inventoriés ; leur traitement est décidé avant publication pour éviter de présenter une offre 2026 comme active.
- Les pages et services existants `/video/` et `/malix/` sont inventoriés ; leur devenir et les liens depuis l’archive sont explicités, sans casser silencieusement les URL existantes.
- Le périmètre de l’archive et sa source exacte sont arrêtés avant réalisation ; vérifier l’état effectivement publié, qui peut différer du dépôt local.

## Story 2 — Annoncer l’édition Tiki 2027

**En tant que visiteur**, je découvre dès l’accueil que le Festi’Bask Impro revient les 1er et 2 mai 2027 en version Tiki.

Critères d’acceptation :
- L’accueil `/` affiche le nom du festival, « Tiki », les dates et une courte annonce ; aucune information non confirmée n’est inventée.
- La page reprend la charte existante, est lisible sur mobile et ordinateur, et accessible au clavier.
- Un lien visible dans le pied de page mène à `/2026/` avec un libellé explicite ; c’est le CTA vers l’édition précédente.
- La proposition visuelle et les textes sont présentés pour validation avant leur mise en ligne.

## Story 3 — Préserver la découvrabilité et préparer la publication

**En tant que personne qui cherche le festival**, je trouve une page actuelle et une archive identifiée par les moteurs et lors du partage.

Critères d’acceptation :
- Titres, descriptions, canonical et métadonnées de partage distinguent l’accueil 2027 de `/2026/` ; les données structurées ne reprennent pas de lieu, offres ou dates 2026 pour l’événement 2027.
- Le sitemap et les liens internes reflètent les pages conservées ; les URL historiques et éventuelles redirections sont examinées en fonction des capacités réelles de GitHub Pages et Cloudflare. Pas de promesse de conservation automatique du référencement.
- La convention de cache du projet est appliquée aux ressources modifiées ; le build de production est vérifié, y compris les ressources de l’archive et PurgeCSS.
- Tester les liens, l’affichage mobile et ordinateur, les métadonnées et les URL conservées sur l’artefact construit ; documenter les vérifications et la recette humaine.
- Préparer la mise en ligne comme étape distincte : validation visuelle et autorisation de publication avant déploiement, puis vérification des URL et métadonnées en production.

## Ordre et dépendances

1. Inventaire de l’existant et cadrage des services 2026 (story 1).
2. Archive et teaser (stories 1 et 2), coordonnés sur les ressources et le build.
3. SEO, vérification de l’ensemble et préparation de publication (story 3). Les trois stories constituent un seul lot de publication : ne pas remplacer l’accueil avant que l’archive et son lien fonctionnent.

## Décisions à prendre avant réalisation

- **Archive :** décision validée : conserver l’apparence et les contenus 2026, signaler clairement l’archive et désactiver les actions d’achat ou d’inscription périmées après inventaire.
- **Autres pages :** conserver `/video/` et `/malix/` à leurs adresses existantes ; les constats et précautions sont détaillés dans la story 1. Le maintien de Malix ne présume pas sa reconduction en 2027.
- **Texte :** formulation exacte de l’annonce et éventuelle explication de « Tiki » à valider ; la commune de Bidart est confirmée, mais aucun lieu précis n’est connu à ce stade.
- **Publication :** décider du moment de bascule après recette ; la préparation des stories n’autorise pas à elle seule une mise en production.

## Hors périmètre à ce stade

Programme, lieu précis, artistes, billetterie 2027, formulaire d’inscription, nouvelle identité graphique et développement du site complet 2027. Leur cadrage viendra lorsque les informations seront connues.

## Documentation à actualiser pendant la réalisation

Mettre à jour `docs/SPEC.md`, `docs/DOMAIN.md` et `docs/ARCH.md` avant tout changement contradictoire du comportement ou de la structure ; suivre l’avancement dans `docs/PLAN.md` et consigner les limites réelles dans `docs/ISSUES.md`. La charte demeure inchangée sauf décision explicite.

# Story 3 — Référencement et préparation de publication

Statut : terminée localement et validée par Patrice ; publication non autorisée à ce stade.

## Objectif

Distinguer le teaser 2027 et l’archive 2026 pour les visiteurs, les partages et les moteurs, préserver les URL vidéo et Malix et préparer une publication du lot validé.

## Contrôles

- Accueil `/` : canonical propre, titre et descriptions 2027, Bidart et dates confirmées, aucune donnée structurée ou offre 2026.
- Archive `/2026/` : canonical propre et métadonnées de partage identifiant 2026 ; pas d’offres actives.
- `sitemap.xml` : accueil, archive, `/video/` et `/malix/` ; vidéo historique maintenue dans `sitemap-video.xml`.
- Les anciennes ancres racine ne peuvent être redirigées individuellement par le serveur : les fragments ne sont pas transmis aux serveurs. Les liens depuis `/video/` visent l’archive ; les autres liens externes historiques avec fragment devront être traités au cas par cas si besoin.
- Build de production et ressources vérifiés localement. Recette humaine déjà validée pour les stories 1 et 2 ; la publication reste une étape séparée, avec vérification en production après autorisation.

## Résultats des vérifications locales

Build réussi (génération d’images ignorée : aucune image source modifiée). XML des sitemaps valide ; quatre URL attendues présentes ; canonical et descriptions distincts ; liens de la page vidéo, ancres internes et fichiers principaux du jeu, de la vidéo et de l’archive vérifiés. Le sitemap répond en HTTPS via Tailscale. La vérification des moteurs, du partage réel et des services externes relève de l’après-publication.

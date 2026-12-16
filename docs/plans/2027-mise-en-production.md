# Mise en production — Festibask’Impro Tiki 2027

Statut : préparée, non autorisée et non exécutée.

## Périmètre

Publier ensemble le teaser 2027 validé (Bidart, 1 et 2 mai), l’archive 2026 validée sous `/2026/`, les métadonnées et le sitemap. Conserver `/video/` et `/malix/`.

## Avant la bascule

- Vérifier le commit local exact et que `origin/main` n’a pas avancé depuis la préparation.
- Vérifier le build complet et les fichiers produits ; conserver la pièce jointe non suivie hors publication.
- La chaîne `.github/workflows/pages.yml` déploie automatiquement après un push sur `main` : le push est donc la bascule de production. Il nécessite une autorisation explicite. Le workflow planifié republie aussi `origin/main`.

## Bascule après autorisation

1. Pousser uniquement le commit final validé et ses ancêtres sur `origin/main`.
2. Suivre le workflow GitHub Actions jusqu’au succès du déploiement Pages ; examiner une éventuelle protection d’environnement.
3. Contrôler en production `/`, `/2026/`, `/video/`, `/malix/`, `/sitemap.xml`, le lien archive, les ressources et les métadonnées ; distinguer la réponse HTTP de la recette visuelle.
4. Si nécessaire, examiner les caches navigateur et Cloudflare avant toute purge ciblée. Le CSS du teaser est versionné.

## Retour arrière

En cas de problème, un retour à l’état précédant la bascule demanderait une action de publication séparée : identifier le dernier commit réellement déployé, puis décider du mécanisme adapté et de ses effets ; ne pas réécrire l’historique ni déclencher de retour arrière sans accord.

## Limites

Les fragments des anciennes URL (`/#programme`, par exemple) ne sont pas transmis au serveur ; les signets externes peuvent arriver sur le teaser. L’indexation et les aperçus sur les plateformes tierces ne sont pas immédiats. La lecture de vidéo et le classement Malix dépendent de services externes à vérifier après bascule.

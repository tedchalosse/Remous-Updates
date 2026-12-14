# Remous — mises à jour Windows

Dépôt public de **distribution uniquement** pour les installeurs Remous (Microsoft Flight Simulator 2024).

Le code source est conservé dans le dépôt privé **tedchalosse/Remous**. Les binaires publiés restent toutefois analysables comme tout logiciel Electron.

## Canaux de publication

- **Test** : GitHub Releases marquées **Pre-release**, avec des versions de type `0.9.2-test.4` et leurs fichiers `test.yml`, `.exe` et `.blockmap`. Réservé aux pilotes ayant installé une version Test.
- **Public** : GitHub Releases stables (non préliminaires), avec versions `0.9.2`, `latest.yml`, `.exe` et `.blockmap`. Destiné aux pilotes ayant installé la version publique.

Aucune publication automatique à chaque changement de code : une nouvelle livraison doit être validée avant d'être mise en ligne.

## Première installation

Une version de Remous incorporant le mécanisme de mise à jour doit d'abord être installée manuellement. Les versions antérieures ne sont pas capables de se mettre à niveau toutes seules.

## Sécurité

Ne jamais placer de jeton GitHub, mot de passe, clé de signature ou source privée dans ce dépôt. Les versions destinées à être diffusées devraient être signées pour Windows. Les mises à jour ne sont pas actives tant qu'une Release contenant le programme **et** son manifeste n'est pas publiée et testée.

### Tester le déploiement

Vous pouvez tester le déploiement de votre épisode de podcast en déclenchant la mise à jour sur une copie du site qui est fait pour les tests. L'adresse de ce site de test est simplement : [https://dev.calvinballconsortium.fr](https://dev.calvinballconsortium.fr)

Pour cela :
- dans FileZilla, aller dans le dossier `generation_token` 
- créer un fichier qui s'appelle `test` (dans FileZilla, clic droit --> créer un nouveau fichier, puis rentrer dans la ligne de texte : `test`).
- attendez le prochain quart d'heure.
- vous devriez voir votre épisode apparaitre correctement s'il n'y a pas de problème.

**Si l'épisode est à paraitre dans le futur, il n'apparaitra pas dans la liste des épisodes ni dans le flux RSS avant sa date de parution. Sa page web sera tout de même générée, et en connaissant son URL vous pouvez y accéder.**

### Déployer sur le vrai site

Il suffit de créer un fichier avec le nom "token", et le reste est exactement pareil que pour le site de test.

Pour cela :
- dans FileZilla, aller dans le dossier `generation_token` 
- créer un fichier qui s'appelle `token` (dans FileZilla, clic droit --> créer un nouveau fichier, puis rentrer dans la ligne de texte : `token`).
- attendez le prochain quart d'heure.
- vous devriez voir votre épisode apparaitre correctement s'il n'y a pas de problème.

**Si l'épisode est à paraitre dans le futur, il n'apparaitra pas dans la liste des épisodes ni dans le flux RSS avant sa date de parution. Sa page web sera tout de même générée, et en connaissant son URL vous pouvez y accéder.**
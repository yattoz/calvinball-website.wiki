# Envoyer un épisode sur le serveur

## Fichiers à préparer

Pour envoyer un nouvel épisode de podcast, il vous faudra préparer au moins 3 fichiers :

- votre épisode au format MP3
- votre image d'épisode
- une "fiche d'épisode", c'est un fichier texte avec les informations de votre épisode.

Note à propos de l'image : vous pouvez uploader votre image en JPG, PNG, BMP, ce que vous voulez. **Si votre image n'est pas du JPG, le serveur la convertira automatiquement en JPG, et supprimera votre image d'origine.**

## Ecrire la fiche d'épisode

Un formulaire pour générer une fiche d'épisode valide est disponible ici :

[https://www.calvinballconsortium.fr/episode-webform.html](https://www.calvinballconsortium.fr/episode-webform.html). 

Il suffit de remplir les champs correctement, de cliquer sur "Générer", et si tout semble valide, de cliquer sur "Télécharger".

Parmi les choses que vous pourriez vouloir changer:
- Vous pouvez rajouter plus de gens dans les participants en rajoutant des couples `-name: ... key: ...`. Seuls les noms pour lesquels les pages web ont été créées sont valides pour le champ `key`. Le site vous dira les valeurs possibles. Sinon, vous pouvez utiliser:
  + `key: twitter=...` pour créer un lien vers le twitter de la personne, 
  + `key: site=http...` pour créer un lien vers le site web de la personne, 
  + `key: none` pour ne créer aucun lien.
- vous pouvez rentrer une date de publication dans le futur : le serveur se chargera de rendre votre podcast accessible à la date et heure donnée. Votre fuseau horaire est indiqué sur la page.

**Attention : ce formulaire web ne sert qu'à générer la fiche d'épisode ; il n'envoie rien sur le serveur. Les champs pour le fichier image et le fichier audio sont juste là pour compléter les noms des fichiers correctement. Il faudra que vous envoyiez ces fichiers vous-même comme indiqué plus loin sur cette documentation.**

Si vous voulez écrire vous-même votre fichier Markdown avec l'en-tête, vous pouvez [suivre la documentation "Ecrire manuellement une fiche d'épisode"](https://github.com/yattoz/calvinball-website/wiki/Ecrire-manuellement-une-fiche-d'%C3%A9pisode

## Mettre en forme la description

Le serveur utilise un format de fichier texte appelé **Markdown**. C'est un fichier texte qui lui permet de créer la page web automatiquement et l'élément dans le flux RSS aussi !

Pour un petit guide du Markdown, [cliquez ici.](https://github.com/yattoz/calvinball-website/wiki/Guide-du-Markdown)


## Envoyer les fichiers et mettre à jour le site

Connectez-vous au serveur avec FileZilla (voir page correpondante si vous ne savez pas faire). Allez dans le dossier `calvinball-website` qui s'affiche. Vous devez alors envoyer vos fichiers comme ceci :

- votre fichier audio doit aller dans le dossier `audio --> le nom-clé de votre podcast` et doit être en .MP3
- votre image d'épisode doit aller dans le dossier `images --> full`. Si elle n'est pas en JPG, elle sera convertie automatiquement.
- votre texte d'épisode doit aller dans le dossier `docs --> podcasts --> le nom-clé de votre podcast --> episodes`.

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
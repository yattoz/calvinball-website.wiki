# Envoyer un épisode sur le serveur

## Fichiers à préparer

Pour envoyer un nouvel épisode de podcast, il vous faudra préparer au moins 3 fichiers :

- votre épisode au format MP3
- votre image d'épisode
- une "fiche d'épisode", c'est un fichier texte avec les informations de votre épisode.

Note à propos de l'image : vous pouvez uploader votre image en JPG, PNG, BMP, ce que vous voulez. **Si votre image n'est pas du JPG, le serveur la convertira automatiquement en JPG, et supprimera votre image d'origine.**

Attention : Apple Podcast a des règles un peu strictes. Ils demandent que les images soient:
- **au format carré**
- **d'au moins 1000 x 1000 pixels.**

La plupart des gens uploadent une image de 1000 x 1000 pixels, parfois 1400 x 1400 pixels. 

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

Lorsque toutes les infos sont valides, vous pourrez télécharger une fichier Markdown (c'est un fichier texte), dont le contenu peut être prévisualisé en bas de la fenêtre de votre navigateur.

Note : le nom de ce fichier donnera l'URL de votre podcast sur le site web. Si vous avez déjà publié votre épisode, mis des liens sur Twitter et envoyé des liens à vos contacts, alors ne changez pas le nom de ce fichier ! Si vous le faites, les liens que vous avez envoyés pointeront toujours vers l'ancienne page, et vous ne voulez pas avoir deux pages différentes qui se baladent dans la nature.

## Mettre en forme la description

Le serveur utilise un format de fichier texte appelé **Markdown**. C'est un fichier texte qui lui permet de créer la page web automatiquement et l'élément dans le flux RSS aussi !

Pour un petit guide du Markdown, [cliquez ici.](https://github.com/yattoz/calvinball-website/wiki/Guide-du-Markdown)


## Envoyer les fichiers et mettre à jour le site

Connectez-vous au serveur avec FileZilla. Les informations à rentrer sont: 
- Protocole : **STFP - SSH File Protocol**
- Hôte : **calvinballconsortium.fr**
- Type d'authentification : **normale**
- Identifiant : votre nom d'utilisateur
- Mot de passe : votre mot de passe

Allez dans le dossier `calvinball-website` qui s'affiche. Vous devez alors envoyer vos fichiers comme ceci :

- votre fichier audio doit aller dans le dossier `audio --> le nom-clé de votre podcast` et doit être en .MP3
- votre image d'épisode doit aller dans le dossier `images --> full`. Si elle n'est pas en JPG, elle sera convertie automatiquement.
- votre texte d'épisode doit aller dans le dossier `docs --> podcasts --> le nom-clé de votre podcast --> episodes`.

### Tester le déploiement

Vous pouvez tester le déploiement de votre épisode de podcast en déclenchant la mise à jour sur une copie du site qui est fait pour les tests. L'adresse de ce site de test est simplement : [https://dev.calvinballconsortium.fr](https://dev.calvinballconsortium.fr)

Pour cela:

- Connectez vous avec vos identifiants sur le site [https://cockpit.calvinballconsortium.fr/](https://cockpit.calvinballconsortium.fr/)
- Dans la colonne de gauche, cliquez sur "Mise à jour du site"
- cliquez sur le bouton "Mettre à jour le site de test".


### Déployer sur le vrai site

Faire la mise à jour du vrai site va non seulement créer les pages web pour le site, mais aussi mettre à jour les flux RSS pour vos abonnés.

Pour cela, faites pareil que pour le site de dev, mais à la fin cliquez sur le bouton "Mettre à jour le site".

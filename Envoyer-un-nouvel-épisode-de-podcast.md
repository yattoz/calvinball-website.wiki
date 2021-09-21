# Envoyer un épisode sur le serveur

## Fichiers à préparer

Pour envoyer un nouvel épisode de podcast, il vous faudra préparer au moins 3 fichiers :

- votre épisode au format MP3
- votre image d'épisode
- un fichier texte qui contient les informations de votre épisode.
- [optionnel] des images supplémentaires si vous voulez en rajouter dans la description de votre épisode.

Note à propos de l'image : vous pouvez uploader votre image en JPG, PNG, BMP, ce que vous voulez. **Si votre image n'est pas du JPG, le serveur la convertira automatiquement en JPG, et supprimera votre image d'origine.**

## Ecrire le texte pour créer l'épisode

Il vous faut un éditeur de texte brut, ou un éditeur de texte pour Markdown.
- Si vous ne voulez vraiment rien télécharger, vous pouvez utiliser le Bloc-Notes (Notepad) de Windows. Mais ça n'est pas très pratique.
- Je vous conseille d'essayer l'éditeur **Mark Text**, il est fait pour ça et il est assez sympa. [Vous pouvez le télécharger en cliquant ici et en choisissant la version qui vous convient (Windows, macOS, Linux).](https://github.com/marktext/marktext/releases)

Copiez-collez ce texte dans un éditeur de texte, puis lisez le paragraphe suivant.


```markdown
---
main_title: "Ecrivez le titre de votre épisode ici, entre guillemets"
image: "/images/NOM_CLE_DU_PODCAST/thumbnail/NOM_DE_VOTRE_IMAGE.jpg"
episode_mp3: "/audio/NOM_DU_PODCAST/NOM_DE_VOTRE_EPISODE.mp3"
duration: "HH:MM:SS"
date: 2021-09-13T00:00:00+00:00

author: "Ecrivez ici les auteurs du podcast (invisible sur le site, mais nécessaire pour les flux RSS), entre guillemets"

people_link: 
  - name: "Le nom du 1er auteur, entre guillemets"
    key: AUTEUR_CLE_1
  - name: "Le nom du 2e auteur, entre guillemets"
    key: AUTEUR_CLE_2

is_explicit: false

guid: "Ecrivez ici une valeur unique, entre guillemets"
---

<PodcastHeader/>

<!-- ECRIRE LA DESCRIPTION DE L'EPISODE SOUS CETTE LIGNE -->

```

J'attire votre attention sur plusieurs points importants :

- `NOM_CLE_DU_PODCAST` pointe vers le dossier où vous mettez vos fichiers. Les seules valeurs acceptées sont : `calvinball, calweebball, capycast, ksdd, lappeldekathulu, lebestiairedesbesties, mjee, leretourdujeudi, lesfrancobelges, lesreglesdujeu, ludographie, recommande`
- `AUTEUR_CLE_...` permet de créer des liens vers les pages des podcasteurs sur le site (onglet "Les gens"). Les seules valeurs acceptées sont : `ashki, bob, capycec, jok, juuniper, kalkulmatriciel, lucile, lyonsbanner, mathieuxgoux, pegase, sonneper, yattoz, zalifalcam`. Vous pouvez dupliquer la paire "name...key..." autant de fois que vous le voulez.
- Ne changez que `NOM_DE_VOTRE_IMAGE` pour qu'il corresponde au nom de votre fichier image. **Ne changez pas le `.jpg`. Rappel : si votre image n'est pas uploadée en JPG, elle sera convertie en JPG par le serveur et votre image originale sera supprimée.**
- Ecrivez la durée de votre podcast au format "heures:minutes:secondes" avec 2 caractères (par ex. "01:04:27" pour 1 heure, 4 minutes, 27 secondes)
- Respectez le format de la date : `2021-09-13T00:00:00+00:00`. Il y a l'année, le mois, le jour, la lettre T, heures, minutes, secondes, le caractère +. L'heure n'est pas affichée sur le site, vous pouvez laisser T00:00:00+00:00, ça ne changera rien.
- Vous pouvez changer `is_explicit: true` si vous voulez signaler que votre épisode est réservé à un public averti.
- Le champ `guid` est un identifiant unique qui permet aux applications de podcasts d'identifier votre épisode. L'idée c'est que si vous changez le texte, ou le fichier MP3, ou l'image de votre épisode après qu'il est sorti, les applis de podcasts pourront retrouver l'épisode grâce à l'identifiant unique `guid` et changer ce qu'il faut. **Cet identifiant doit être unique pour chaque épisode, et une fois qu'il est mis, il ne doit jamais être changé sous aucun prétexte.** Pour remplir ce champ, je vous conseille d'aller sur le site UUID Generator, qui fournit des identifiants aléatoires : [https://www.uuidgenerator.net/](https://www.uuidgenerator.net/). Copiez-collez la valeur aléatoire donnée par le site, ça doit être quelque chose comme `0021212e-b65b-426e-abc6-4121a7bf4797` par exemple. Rappel : **utilisez des valeurs aléatoires différentes pour tous vos épisodes. Ne changez surtout pas cette valeur une fois que vous l'avez mise.**

Note : si vous observez le texte des autres épisodes sur le serveur, vous remarquerez que suivant les services la valeur `guid` peut être des chiffres (Capycast, Le Bestiaire des Besties...) ou parfois ça peut être l'adresse de l'épisode sur l'ancien site (Calweeb Ball, Le Retour du Jeudi...) **Même si la valeur est l'URL de l'épisode sur votre ancien site, ça ne veut rien dire, c'était juste une façon de faire un identifiant unique pour Wordpress et consorts. Ne changez EN AUCUN CAS les `guid` des épisodes.**. Je trouve que mettre l'URL de l'épisode en guid ça porte à confusion, donc mettez bien des valeurs uniques comme celles générées par le site [UUID Generator](https://www.uuidgenerator.net/). 

Pour info, c'est la ligne `<PodcastHeader/>` qui va générer automatiquement toute la tête de page avec votre titre, la date, le lecteur audio, etc. 

## Mettre en forme la description

Le serveur utilise un format de fichier texte appelé **Markdown**. C'est un fichier texte qui lui permet de créer la page web automatiquement.

Voici tout ce que vous pouvez écrire dans votre description

```markdown
Une barre horizontale 

---------------------------

### Un gros titre

### un titre plus petit

#### un titre encore plus petit

- Faire une liste
- avec des éléments
  + et des sous-listes
  + avec des sous-éléments

Rajoutez un lien : [Le texte du lien](https://www.un-super-lien-sur-lequel-cliquer.com)

Rajoutez une image qui vient d'un site extérieur : ![un texte qui s'affiche si l'image marche pas](https://thumbs.dreamstime.com/t/art-topiaire-de-renne-10497716.jpg)

**Texte écrit en gras**
*Texte écrit en italique*
Pour aller à la ligne, il faut absolument laisser une ligne blanche
entre les lignes
sinon ça ne va pas à la ligne

là ça va à la ligne.

|  un   |  tableau   |  à quatre   | colonnes    |
| --- | --- | --- | --- |
| A1    | B1    | C1    |  D1   |
| A2    | B2    | C2, pif paf pouf |  D2   |
| A3    | B3 bla bla bla | C3    |  D3   |
| A4    | B4    | C4    |  D4   |

```

Et le résultat que ça fait : 

Une barre horizontale 

---------------------------

### Un gros titre

#### un titre plus petit

##### un titre encore plus petit

- Faire une liste
- avec des éléments
  + et des sous-listes
  + avec des sous-éléments

Rajoutez un lien : [Le texte du lien](https://www.un-super-lien-sur-lequel-cliquer.com)

Rajoutez une image qui vient d'un site extérieur : ![un texte qui s'affiche si l'image marche pas](https://thumbs.dreamstime.com/t/art-topiaire-de-renne-10497716.jpg)

**Texte écrit en gras**
*Texte écrit en italique*
Pour aller à la ligne, il faut absolument laisser une ligne blanche
entre les lignes
sinon ça ne va pas à la ligne

là ça va à la ligne.

|  un   |  tableau   |  à quatre   | colonnes    |
| --- | --- | --- | --- |
| A1    | B1    | C1    |  D1   |
| A2    | B2    | C2, pif paf pouf |  D2   |
| A3    | B3 bla bla bla | C3    |  D3   |
| A4    | B4    | C4    |  D4   |

## Envoyer les fichiers et mettre à jour le site

Sauvegardez votre fichier texte sous l'extension `.md`. C'est important, un fichier `.txt` ne marchera pas. Mark Text sauvegarde automatiquement en `.md`.

Connectez-vous au serveur avec FileZilla (voir page correpondante si vous ne savez pas faire). Allez dans le dossier `calvinball-website` qui s'affiche. Vous devez alors envoyer vos fichiers comme ceci :

- votre fichier audio doit aller dans le dossier `audio --> le nom-clé de votre podcast` et doit être en .MP3
- votre image d'épisode doit aller dans le dossier `images --> full`. Si elle n'est pas en JPG, elle sera convertie automatiquement.
- votre texte d'épisode doit aller dans le dossier `docs --> podcasts --> le nom-clé de votre podcast --> episodes`.

Une fois que c'est fait, vous devez forcer la mise à jour du site et du flux RSS. Pour cela, il faut aller dans le dossier `generation_token` et créer un fichier qui s'appelle `token` (dans FileZilla, clic droit --> créer un nouveau fichier, puis rentrer dans la ligne de texte : `token`). Ce fichier indique au serveur qu'il doit se mettre à jour, et il sera supprimé dès que la mise à jour aura commencée. **Le serveur ne se met à jour que tous les quarts d'heure. Si vous avez créé le fichier "token" par exemple à 14h35, il commencera la mise à jour à 14h45. Désolé pour l'attente.**

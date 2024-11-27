# Envoyer des fichiers sur le serveur avec FileZilla

Pour vous connecter au serveur et envoyer vos fichiers, vous aurez besoin du logiciel FileZilla.

## Téléchargez et installez FileZilla

Téléchargez FileZilla : [https://filezilla-project.org/](https://filezilla-project.org/)

Choisissez **FileZilla Client** et ouvrez-le.

## Enregistrer le serveur

> [!TIP]
> Si vous utilisez votre mot de passe pour vous connectez, la procédure change !
> A présent, vous allez devoir utiliser un fichier qui va servir de mot de passe, à la place de votre mot de passe habituel. Pour récupérer ce fichier, c'est très simple :
>
> - Connectez-vous au serveur comme d'habitude.
> - Allez dans le dossier `.ssh` (1)
> - Téléchargez le fichier `id_rsa_lenomdevotrepodcast.ppk`.
>
> Ce fichier en .ppk s'appelle un **fichier de clé**. Il y a sur votre compte une "serrure" qui est installée et qui correspond exactement à cette "clé". Continuez la lecture pour changer votre mode de connexion et utiliser ce fichier de clé à la place de votre mot de passe.
> ![](./img/filezilla/get-ppk.png)

Avant toute chose, assurez-vous d'avoir le **fichier de clé** pour vous connecter au serveur.

Cliquez sur le bouton "Serveurs" en haut à gauche pour ouvrir la fenêtre de connexion.

![](./img/filezilla/connect-button.png)

Une nouvelle fenêtre s'ouvre.

1. Cliquez sur "Nouveau site."
2. Remplissez le nom que vous souhaitez pour le nouveau site.

Remplissez comme l'image les champs a, b, c, d, e, f.
- a. Protocole : **SFTP SSH File Transfer Protocol**
- b. Hôte : **calvinballconsortium.fr** (pas de https, pas de www)
- c. Port : Rentrez bien **le numéro de port indiqué sur la capture d'écran**.
- d. Type d'authentification : **Fichier de clef**
- e. Utilisateur : **le nom de votre compte / podcast**
- f. Fichier de clef : cliquez sur "Parcourir" et sélectionnez le **fichier de clef** en .ppk que vous avez reçu.

3. Cliquez sur OK pour valider et fermer cette fenêtre.

![](./img/filezilla/register-new-server.png)

## Se connecter au serveur et envoyer des fichiers

1. Cliquez sur la petite flèche à côté du bouton de servers.
2. Cliquez sur le nom de serveur que vous avez créé précédemment. La connexion doit alors s'établir, et les fichiers apparaîtront dans la partie droite.
3. Double-cliquez sur le dossier `calvinballconsortium`. Vous verrez alors les dossiers de stockage des podcasts.

![](./img/filezilla/first-connection.png)

> [!TIP]
> - votre fichier audio doit aller dans le dossier `audio --> le nom-clé de votre podcast` et doit être en .MP3
> - votre image d'épisode doit aller dans le dossier `images --> full`. Si elle n'est pas en JPG, elle sera convertie automatiquement.
> - votre texte d'épisode doit aller dans le dossier `docs --> podcasts --> le nom-clé de votre podcast --> episodes`.
# Envoyer des fichiers sur le serveur avec FileZilla

Pour vous connecter au serveur et envoyer vos fichiers, vous aurez besoin du logiciel FileZilla.

## Téléchargez et installez FileZilla

Téléchargez FileZilla : [https://filezilla-project.org/](https://filezilla-project.org/)

Choisissez **FileZilla Client** et ouvrez-le.

## Enregistrer le serveur

Cliquez sur le bouton "Serveurs" en haut à gauche pour ouvrir la fenêtre de connexion.

![](./img/filezilla/connect-button.png)

Une nouvelle fenêtre s'ouvre.

1. Cliquez sur "Nouveau site."
2. Remplissez le nom que vous souhaitez pour le nouveau site.

Remplissez comme l'image les champs a, b, c, d, e, f.
- Protocole : **SFTP SSH File Transfer Protocol**
- Hôte : **calvinballconsortium.fr** (pas de https, pas de www)
- Port : le port indiqué sur la capture d'écran.
- Type d'authentification : **Fichier de clef**
- Utilisateur : *le nom de votre compte / podcast*
- Fichier de clef : cliquez sur "Parcourir" et sélectionnez le fichier de clef que vous avez reçu.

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
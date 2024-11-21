
## Qu'est-ce que c'est, Mumble ?

Mumble est le logiciel utilisé par certains podcasts du Calvinball Consortium pour faire des enregistrements audio à distance.

Il permet de discuter en audio et de faire des enregistrements multipistes (c'est-à-dire que chaque personne a un fichier audio distinct). Très pratique pour faire l'édition audio après l'enregistrement !

1. Télécharger Mumble

Tout d'abord, téléchargez le pack Microsoft Redistributable C++ 2022: [https://aka.ms/vs/17/release/vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe). C'est un ensemble de sous-programmes faits par Microsoft, indispensables pour Mumble.

Puis téléchargez Mumble sur leur site officiel : [https://www.mumble.info/downloads/](https://www.mumble.info/downloads/)

> [!CAUTION]
> Si vous avez toujours installé une version 1.3.x de Mumble, il faut la désinstaller à la main, avant de réinstaller la nouvelle.

**Attention : le site officiel de Mumble est bien [https://www.mumble.info](https://www.mumble.info). Il existe d'autres sites comme `mumble.com` qui sont des contrefaçons.



Installez le logiciel et lancez-le. Vous aurez alors l'écran de première configuration.

## Ecran de première configuration de Mumble

Cliquez sur Suivant.

![](img/mumble/welcome-1.png)

Sélectionnez vos périphériques.

- Pour "Système Audio" pour Window, **sélectionnez bien WASAPI**. Pour macOS, le nom doit être différent, laissez le choix par défaut.
- Si vous gardez toujours votre casque et micro branchés, vous pouvez les sélectionner manuellement. Sinon, vous pouvez laisser "Périphérique par défaut".

![](img/mumble/welcome-2.png)

Réglez le délai de sortie. A moins que vous ayez un ordinateur d'avant 2010, réglez le au minimum, et vous ne devriez pas entendre de craquements ou d'interruptions.

![](img/mumble/welcome-2.5.png)

Réglez le volume. Vous pouvez suivre les instructions, mais si c'est un peu flou, faites ainsi:
- **Dans les paramètres de Windows (ou macOS)**, réglez le volume du micro au maximum, puis baissez-le jusqu'à ce qu'il n'y ait plus de sons parasites. S'il y a des sons parasites, vous verrez la barre colorée sautiller dans la fenêtre de Mumble.
- Ensuite, dans la fenêtre de Mumble, bougez la réglette à gauche jusqu'à ce que la barre colorée soit dans le vert quand vous parlez. Vous pouvez la mettre vraiment très très loin à gauche si votre micro n'a pas de parasites (comme sur le screenshot). Le but c'est que Mumble capte bien votre micro quand vous parlez !

![](img/mumble/welcome-3.png)

Réglez le seuil d'activité vocale.

En général, ceci marche bien:
- Cocher "Amplitude d'entrée" (si ça n'est pas déjà fait)
- Puis:
  + Avec la main gauche, tapez sur votre clavier pour faire du bruit,
  + Avec la main droite, bouger la réglette avec votre souris pour que le son du clavier soit toujours dans le rouge
- Enfin, vérifiez que le réglage capte bien votre voix : parlez dans votre micro pour vous assurer que le volume est toujours dans le vert quand vous parlez.


> [!TIP]
> Si le volume n'est pas dans le vert après ce réglage, n'hésitez pas à baissez encore la réglette vers la gauche pour capter plus de son. Mieux vaut capter plus de son, que moins de son ! Si vous parlez et que Mumble décide de couper votre micro parce qu'à un moment vous parlez trop faiblement, impossible de rattraper le coup. Donc n'hésitez pas à régler très très à gauche s'il le faut.

![](img/mumble/welcome-4.png)

Réglez la qualité et les notifications.

En général :
- Mettez la qualité sur **Haut**, sauf si votre connexion internet est *vraiment très très très mauvaise*, dans ce cas, vous pouvez mettre à **Normal**. Faites quelques essais, et si ça ne passe pas, vous pourrez régler à **Bas** éventuellement.
- Désactivez la synthèse vocale et utilisez des sons à la place. Sinon ça va vous gaver très vite.

![](img/mumble/welcome-5.png)

Vous pouvez choisir d'envoyer des statistiques ou non à l'équipe de développement.

![](img/mumble/welcome-6.png)


Félicitations, vous avez configuré le son avec Mumble !


> [!TIP]
> Vous pouvez retrouver tous ces réglages en cliquant sur l'icone en forme de roue dentée bleue dans la barre d'icones.



Vous allez ensuite activer ou non la mesure du Ping. Vous pouvez cliquer sur Non, puisque nous utilisons notre propre serveur personnel pour Mumble.

![](img/mumble/ping-consent.png)


Vous allez ensuite avoir le choix du serveur.

- Cliquez sur "Ajouter nouveau" (1). Une nouvelle fenêtre s'ouvre.
- Rentrez les informations suivantes (2) :
    + Adresse du serveur: mettez `calvinballconsortium.fr`,
    + Port : laissez le port par défaut, 64738
    + Nom d'utilisateur: mettez votre pseudo,
    + Nom: il s'agit du nom du serveur, mettez ce que vous voulez ou laissez tel quel.
- Valdez en cliquant sur OK (3). La fenêtre se ferme.
- Connectez-vous en cliquant sur Connexion (4).

Si vous voulez le modifier plus tard, vous retrouverez cette interface en cliquant sur l'icone planète (A)

![](img/mumble/server-config.png)

A ce moment Mumble va vous proposer de valider le certificat du serveur. Cliquez sur OK.

Puis Mumble va vous dire que le serveur nécessite un mot de passe pour se connecter. **Demandez le mot de passe de connexion aux membres de l'association sur Discord.**

![](img/mumble/password.png)

Vous serez alors connecté ! Il vous suffit de double-cliquer sur un salon pour le rejoindre.

## Enregistrer avec Mumble

Voyons la fenêtre pour faire les enregistrements.

- Cliquez sur l'icone en forme de rond rouge dans la barre d'icones (1). Une fenêtre s'ouvre.
- Sélectionnez le format audio pour l'enregistrement (2). Pour la voix dans Mumble, vous pouvez utiliser **ogg (Vorbis) - Compressé**. Il n'y aura aucune différence perceptible en qualité, et les fichiers seront petits.
- Sélectionnez le mode **Multicanal** (3).
- Séelctionnez le dossier où enregistrer vos pistes audio (4).
- Enfin, cliquez sur "Démarrer" pour lancer l'enregistrement (5).

![](img/mumble/record.png)


## Configuration avancée du micro dans Mumble.

Cliquez sur l'icone avec la roue crantée bleue dans la barre d'icones. La fenêtre des paramètres s'ouvre.

Vous trouverez ici 4 zones :

1. Sélection du périphérique : Vous pouvez vérifier ici que Mumble utilise bien le périphérique audio que vous voulez.
2. Transmission : ce sont les paramètres qui font que Mumble décide de capter le son de votre micro ou de l'ignorer. Réglez ici si Mumble vous coupe quand vous parlez trop faiblement.
3. Compression : ce sont les paramètres pour envoyer le son par internet.
  + Si votre connexion internet est **normale**, vous pouvez régler la qualité à **120kbps**, et ta taille de trame audio à 10ms (minimale).
  + Si votre connexion internet est mauvaise, vous pouvez régler la qualité **entre 40kbps et 60kbps**, et la taille de trame audio à **20ms**.
  + Si votre connexion internet est très mauvaise, vous pouvez régler la qualité à environ **30kbps** et la taille de trame audio à **40ms**. Vous aurez une légère latence mais le son sera mieux transmis.
4. Processeur audio: ce sont les réglages de filtrage du son. Vous pouvez:
  + Rajouter de l'amplification max si votre micro a un son vraiment trop faible, même réglé à volume maximal dans Windows,
  + Régler ou changer l'algorithme de suppression de bruit (mais le réglage par défaut est plutôt correct, en général.)

![](img/mumble/audio-setup.png)

Voilà, vous savez tout pour utiliser Mumble !
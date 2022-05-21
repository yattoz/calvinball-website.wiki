
## A propos du dossier `ressources`

Vous avez à votre disposition un stockage supplémentaire sur le serveur, le dossier `resources`. Il se situe au même endroit que les dossiers `audio` et `images`. Vous trouverez dedans un dossier pour chaque podcast. Chaque compte de podcast n'a le droit de modifier que le dossier de son podcast.

Dans ce dossier `resources` vous pouvez stocker des fichiers supplémentaires relatif à votre podcast, ou à vos épisodes. Pour certains podcasts, il y a déjà plein de dossiers créés dans le dossier `resources` : ils ont été créés automatiquement lors de la migration, et vous ne devez pas les toucher pour garder la cohérence des épisodes présents sur le site.

Pour les fichiers que vous envoyez vous-même dans votre dossier `resources`, vous pouvez les organiser comme bon vous semble. Par exemple : 

- vous pouvez envoyer plusieurs fichiers images `twitter.png`, `discord.png`, `patreon.png` directement dans votre dossier, pour ensuite les afficher en footer de tous vos épisodes.
- vous pouvez créer un dossier pour chaque épisode où vous voulez rajouter des images dans la description, ou un lien vers un PDF quelconque.

Une fois que vos fichiers sont envoyés dans votre dossier `resources`, vous pouvez y faire référence dans la description de vos épisodes.

## Faire référence à des ressources dans la description d'épisode

Si vous avez par exemple envoyé un fichier nommé `twitter.png` dans le dossier ressource de votre podcast qui s'appelle `votrepodcast`, vous pouvez afficher l'image en utilisant la syntaxe Markdown (voir ci-contre "Petit guide du Markdown" pour en savoir plus).

```markdown
![texte qui s'affiche si l'image ne charge pas ou si la personne est malvoyante](https://www.calvinballconsortium.fr/resources/votrepodcast/twitter.png)
```

De même, si vous voulez créer un lien vers un PDF nommé `texte_episode_14.pdf` que vous avez mis dans un dossier nommé `episode_14`, vous pouvez écrire un lien en syntaxe markdown:

```markdown
[texte du lien](https://www.calvinballconsortium.fr/resources/votrepodcast/episode_14/texte_episode_14.pdf)
```

## Détails et FAQ

**Si je veux voir les changement sur le site de test, est-ce que je dois remplacer les URL ci-dessus par `dev.calvinballconsortium.fr` ?**

- **Non, gardez en toutes circonstances les liens en `www.calvinballconsortium.fr` dans la description de votre épisode, comme indiqué ci-dessus.** Le dossier `resources`, au même titre que les dossiers `audio` et `images` sont communs à la fois au site de test `dev.calvinballconsortium.fr` et au site normal `www.calvinballconsortium.fr`. Ainsi, même avec une URL en `www.calvinball...` ils s'afficheront correctement dans le site de test.

**Est-ce que je dois envoyer mes ressources avant, en même temps, après la fiche d'épisode ?**

- Vous pouvez les envoyer quand vous voulez, mais **je vous conseille fortement de les envoyer avant d'écrire votre fiche d'épisode.** Si vous avez envoyé au préalable vos fichiers dans votre dossier `resources`, la prévisualisation dans le volet droit du générateur de fiche d'épisode devra fonctionner **immédiatement, sans même déclencher de mise à jour du site**. Vous pourrez alors prévisualiser dans le volet de droite que les images et les liens que vous écrivez fonctionnent correctement.

**Est-ce que mes données sont à l'abri dans le dossier `resources` ?**

- Le dossier `resources`, tout comme les dossiers `audio`, `images` et tous les dossiers des fiches d'épisodes sont sauvegardées quotidiennement sur un serveur tiers. Rien n'est sûr à 100%, mais "on a un backup".

**Pourquoi `resources` avec un seul S ?**

- `resources` s'écrit avec un seul S car il est d'usage d'utiliser l'anglais partout quand on développe.

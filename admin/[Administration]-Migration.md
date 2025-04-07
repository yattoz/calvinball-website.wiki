# Migration guide

## Migrate assets (episodes text, audio, covers)

How to migrate a podcast to a local storage on this website?

- Enable download assets in `scripts/podcast_resources.rb`:

e.g. 

```json
recommande = {
    :url => "https://recommande.duckdns.org/episodes.mp3.rss",
    :separator => "-",
    :usual_author => "Yattoz",
    :always_people => {"yattoz" => "Yattoz"},
    :podcast_key => "recommande",
    :location => Location::LOCAL,
    :cover_keep_orig => true,
    :audio_download => true,
    :resources_download => true
}
```

- clean and regenerate podcast resources with `ruby scripts/podcast_resources.rb --clean PODCASTKEY`. This will remove old pages. The new generated pages will have links that point locally instead of remotely (e.g. `/audio/thing.mp3` etc.)
- Change feed link in `docs/podcast/#{podcast}/README.md` with local link, like `feed: /podcasts/recommande/feed.rss`
- add line to `.gitignore` to **not ignore** the newly added podcast, e.g.: `!docs/**/recommande/**`
- set location of podcast as `Location::LOCAL` in `script/podcast_resources.rb`
- generate RSS link with `ruby scripts/generate_rss.rb` (run from top folder)


You should be good to go now for the server.
- set the new RSS feed link in iTunes, Spotify, etc.

## Create account and folder structure

- Create an account with `/usr/sbin/adduser podcastname` with a strong password
- login with SSH

<!-- 
- create symbolic links (and create folders if they don't exist):

````bash
# as user $PODCASTKEY
export PODCASTKEY=$USER

cp -a /calvinballconsortium/audio/$PODCASTKEY $HOME/"$PODCASTKEY"_audio
cp -a /calvinballconsortium/images/$PODCASTKEY/full $HOME/"$PODCASTKEY"_images
cp -a /calvinballconsortium/resources/$PODCASTKEY $HOME/"$PODCASTKEY"_resources
cp -a /calvinballconsortium/docs/podcasts/$PODCASTKEY/episodes $HOME/"$PODCASTKEY"_episodes

mkdir $HOME/generation_token
```

```bash
# as user developer for user $PODCASTKEY
rm -rf /calvinballconsortium/audio/$PODCASTKEY
ln -s /home/$PODCASTKEY/"$PODCASTKEY"_audio /calvinballconsortium/audio/$PODCASTKEY

rm -rf /calvinballconsortium/images/$PODCASTKEY/full
ln -s /home/$PODCASTKEY/"$PODCASTKEY"_images /calvinballconsortium/images/$PODCASTKEY/full

rm -rf /calvinballconsortium/resources/$PODCASTKEY
ln -s /home/$PODCASTKEY/"$PODCASTKEY"_resources /calvinballconsortium/resources/$PODCASTKEY

rm -rf /calvinballconsortium/docs/podcasts/$PODCASTKEY/episodes
ln -s /home/$PODCASTKEY/"$PODCASTKEY"_episodes /calvinballconsortium/docs/podcasts/$PODCASTKEY/episodes

```

-->

- change group ownership of the following directories to allow user `podcastname` to write on these only:
  - `audio/#{podcastname}`
  - `images/#{podcastname}`
  - `resources/#{podcastname}`
  - `docs/podcasts/#{podcastname}`

so in bash:

```bash
export PODCASTKEY=the_podcast_key
```

Create dirs and feed if they don't exist, as user yattoz (for feed.xml to be owned by user yattoz)
```bash
mkdir -p /calvinballconsortium/audio/$PODCASTKEY
mkdir -p /calvinballconsortium/images/$PODCASTKEY/full
mkdir -p /calvinballconsortium/images/$PODCASTKEY/thumbnail
mkdir -p /calvinballconsortium/resources/$PODCASTKEY
mkdir -p /calvinballconsortium/docs/podcasts/$PODCASTKEY
mkdir -p /calvinballconsortium/docs/.vuepress/public/podcasts/$PODCASTKEY/
touch /calvinballconsortium/docs/.vuepress/public/podcasts/$PODCASTKEY/feed.xml
```


Switch to root then you can just run this (using su)

```bash
/usr/sbin/adduser $PODCASTKEY
```


Then chmod/chown the folders so that the user can use them.

```bash
chown -R $PODCASTKEY:developer /calvinballconsortium/audio/$PODCASTKEY
chown -R $PODCASTKEY:developer /calvinballconsortium/images/$PODCASTKEY
chown -R $PODCASTKEY:developer /calvinballconsortium/resources/$PODCASTKEY
chown -R $PODCASTKEY:developer /calvinballconsortium/docs/podcasts/$PODCASTKEY
chmod 775 -R /calvinballconsortium/audio/$PODCASTKEY
chmod 775 -R /calvinballconsortium/images/$PODCASTKEY
chmod 775 -R /calvinballconsortium/resources/$PODCASTKEY
chmod 775 -R /calvinballconsortium/docs/podcasts/$PODCASTKEY
/usr/sbin/usermod -G podcasters $PODCASTKEY
ln -s /calvinballconsortium /home/$PODCASTKEY/calvinball-website
```


--------------------------

## Details

```bash
# as user $PODCASTKEY
export PODCASTKEY=$USER
su
```

```bash
# as root
chown -R $PODCASTKEY:developer /calvinballconsortium/audio/$PODCASTKEY
chown -R $PODCASTKEY:developer /calvinballconsortium/images/$PODCASTKEY
chown -R $PODCASTKEY:developer /calvinballconsortium/resources/$PODCASTKEY
chown -R $PODCASTKEY:developer /calvinballconsortium/docs/podcasts/$PODCASTKEY
```

This should allow user $PODCASTKEY to write on the directories they have access as a group.

Remember to chmod 775 these folders too (give RWX access to group!)

```bash
chmod 775 -R /calvinballconsortium/audio/$PODCASTKEY
chmod 775 -R /calvinballconsortium/images/$PODCASTKEY
chmod 775 -R /calvinballconsortium/resources/$PODCASTKEY
chmod 775 -R /calvinballconsortium/docs/podcasts/$PODCASTKEY
```

- from root account, add user to `podcasters` group to have access to `generation_token`:

```bash
/usr/sbin/usermod -G podcasters $PODCASTKEY
```


People with the account should now drop their files in the correct folders.

For ease of manipulation create a symlink to the calvinball-website folder in their home:

```bash
ln -s /calvinballconsortium /home/$PODCASTKEY/calvinball-website
```

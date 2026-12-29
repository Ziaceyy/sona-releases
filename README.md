<p align="center"><img src="images/icone-monochrome.png" width="112" alt=""></p>
<h1 align="center">Sona</h1>
<p align="center">Un lecteur de musique pour Windows. Apple Music et vos fichiers, au même endroit.</p>
<p align="center"><a href="https://github.com/Ziaceyy/sona-releases/releases/latest/download/Sona-setup.exe"><b>Télécharger Sona</b></a> · <a href="https://github.com/Ziaceyy/sona-releases/releases/latest">Nouveautés</a> · <a href="#toutes-les-options">Toutes les options</a></p>

![L’accueil de Sona](images/accueil.webp)

Connectez votre compte Apple Music, ajoutez vos dossiers de musique, ou les deux. La fenêtre prend les couleurs de la pochette en cours, et sa lumière suit les basses.

## Pourquoi Sona existe

Tout est parti de l’application Apple Music pour Windows. Elle a souvent des problèmes de serveur, et la musique peut rester indisponible pendant des heures. Sona est né pour avoir un lecteur sur lequel compter.

- **Ne pas dépendre d’une seule source.** Sona passe par le site d’Apple Music, pas par son application Windows. Et vos propres fichiers se lisent toujours, même si Apple est en panne.
- **Réunir les bonnes idées.** Chaque service de streaming garde ses options pour lui. Sona les rassemble : mélange façon DJ, pochettes animées, paroles mot par mot, égaliseur, statistiques d’écoute, récaps, radios, télécommande, statut Discord.
- **Être ouvert aux développeurs.** Une API locale et des extensions permettent de piloter Sona depuis un autre programme, ou de créer son propre overlay.
- **Rester léger.** Avec vos fichiers, sur un Ryzen 7 9700X, Sona prend environ 170 Mo de mémoire et 1 % du processeur pendant la lecture, fenêtre ouverte. Fermez la fenêtre : la musique continue, avec 16 Mo et 0,05 % du processeur. Avec Apple Music, la page d’Apple s’ajoute en arrière-plan : comptez environ 550 Mo, fenêtre ouverte. Elle se referme deux minutes après la dernière écoute.

![De la version 1.0.20 à la 1.0.36 : 273 puis 172 Mo de mémoire, 1,7 puis 0,9 % du processeur](images/performances.webp)

## Tout Apple Music, dans Sona

- **Découvrir** : les nouveautés, les catégories, les classements et les radios d’Apple Music, avec vos recommandations quand votre compte est connecté.
- **Chercher** (`Ctrl K`) : titres, artistes, albums, playlists et radios, même absents de votre bibliothèque. Un clic droit sur un résultat donne ses actions.
- **Pages d’artiste** : tous les morceaux, albums, singles et EP.
- **Vos playlists** : ajoutez un titre dans Sona, il l’est aussi sur votre compte Apple. Changez leur image, y compris avec un GIF ; elle reste dans Sona.
- **Partager** : copiez le lien Apple Music d’un titre, d’un album, d’un artiste ou d’une playlist.

## Les titres s’enchaînent vraiment

- **Aléatoire intelligent** : cliquez deux fois sur le bouton aléatoire, une petite étoile apparaît. Sona range alors les titres selon leur tempo, leur tonalité, leur énergie et leur style, puis les mélange comme un DJ. Chaque passage tombe sur une mesure et dure de 1 à 12 secondes selon les morceaux. Quand il le faut, l’ancien titre se resserre pour laisser la place au nouveau.
- **Fondu entre les titres** : la fin d’un titre et le début du suivant se superposent, avec Apple Music comme avec vos fichiers. Vous choisissez la durée, de 1 à 12 secondes.
- **Pochettes qui fusionnent** : pendant le mélange, une pochette se transforme en la suivante, et les couleurs de la fenêtre suivent.

Le mélange façon DJ se fait entre deux titres Apple Music, ou entre deux de vos fichiers.

## Ajouter ce que vous entendez

- **Reconnaître la musique** : un bouton écoute le son de votre PC, avec vos micros en renfort. Le titre trouvé rejoint la playlist « Mes sons Shazamés ». Seule une empreinte est envoyée à Shazam, jamais le son.
- **Ajouter un son depuis YouTube** : collez un lien dans la recherche (`Ctrl K`), ou passez par Fichiers locaux. Sona remplit le titre, l’artiste et la pochette, vous coupez le début ou la fin, et le MP3 rejoint votre bibliothèque. Il n’y a rien à installer : la première fois, Sona se prépare seule (25 Mo).
- **Pas de doublons** : quand vous ajoutez un titre à une playlist, Sona vous prévient s’il y est déjà. Vous pouvez annuler, ou l’ajouter quand même.

## Des radios pour chaque moment

Choisissez une ambiance : Sona réunit une cinquantaine de titres à partir de ce que vous aimez.

![Les radios par ambiance](images/radios.webp)

Un clic droit sur un titre, un album, un artiste ou une playlist crée aussi une radio du même style et du même tempo. Et en bas de vos playlists, Sona suggère cinq titres dans la même ambiance, à ajouter d’un clic.

## Votre récap, chaque mois et chaque année

Temps d’écoute, artiste, titre et album préférés, découvertes, jours d’affilée. Tout est calculé sur votre PC, à n’importe quel moment de l’année.

![Le récap du mois](images/recap.webp)
![Le détail du récap](images/recap-bas.webp)

Il se partage en image, au format story ou post. Un titre aussi.

<p align="center"><img src="images/recap-image.webp" width="300" alt="Le récap en image"></p>

## Quatre thèmes

Sona peut aussi passer du clair au sombre à vos horaires, ou selon le soleil. Le grain et les arrondis se règlent.

<table>
<tr>
<td width="50%"><img src="images/theme-nuit.webp" alt="Le thème Nuit"><br><b>Nuit</b> : sombre, porté par les couleurs de la pochette</td>
<td width="50%"><img src="images/theme-encre.webp" alt="Le thème Encre"><br><b>Encre</b> : presque noir, la couleur reste discrète</td>
</tr>
<tr>
<td><img src="images/theme-glace.webp" alt="Le thème Glace"><br><b>Glace</b> : du verre, qui laisse deviner votre fond d’écran. En <b>Glace noire</b>, il devient presque noir, en noir et blanc</td>
<td><img src="images/theme-jour.webp" alt="Le thème Jour"><br><b>Jour</b> : clair, avec des teintes douces</td>
</tr>
</table>

## Six couleurs

Safran, Argent, Rubis, et trois couleurs inspirées des applications de musique : Apple Music, Spotify et Deezer. Sona prend celle que vous avez choisie quand rien ne joue, ou tout le temps si vous coupez les couleurs de la pochette. Elle s’applique aussi à l’animation d’ouverture et à la télécommande. Le thème Glace garde la sienne, neutre.

<table>
<tr>
<td colspan="2"><img src="images/couleur-safran.webp" alt="La couleur Safran"><br><b>Safran</b>, par défaut</td>
</tr>
<tr>
<td width="50%"><img src="images/couleur-argent.webp" alt="La couleur Argent"><br><b>Argent</b></td>
<td width="50%"><img src="images/couleur-rubis.webp" alt="La couleur Rubis"><br><b>Rubis</b></td>
</tr>
</table>

## Les paroles suivent la musique

Elles défilent à côté de l’album, mot par mot quand Apple Music le propose, sinon ligne par ligne.

![Un album et ses paroles](images/album.webp)

Sous un titre étranger, Sona peut écrire la traduction française. Elle se fait sur votre PC, et s’active dans les réglages.

![Les paroles traduites, en plein écran](images/traduction.webp)

En plein écran, il ne reste que la pochette et les paroles, sur la pochette floutée qui tourne au tempo du titre. Sur un deuxième écran aussi.

![Le plein écran](images/plein-ecran.webp)

**Les paroles edit** vont plus loin : chaque mot entre en scène quand il est chanté, avec une police et des effets choisis selon la musique, aux couleurs de la pochette. En plein écran, tenez le bouton des paroles une seconde et demie, ou appuyez sur `E`. Il faut un titre calé mot par mot ; sur les autres, les paroles normales reviennent, et l’edit repart seul au prochain titre qui s’y prête.

## La barre de lecture où vous voulez

En bas avec une pochette petite, moyenne ou grande, ou en haut de la fenêtre. Le menu de gauche se réduit à ses icônes, et le volet de droite se ferme.

![La barre de lecture en haut](images/barre-en-haut.webp)

Le mini-lecteur reste au-dessus des autres fenêtres.

<p align="center"><img src="images/mini-lecteur.webp" width="400" alt="Le mini-lecteur"></p>

## Votre téléphone en télécommande

Scannez le QR code affiché par Sona, sur le même Wi-Fi. Il n’y a rien à installer sur le téléphone. Ajoutez la télécommande à l’écran d’accueil, et elle s’ouvre comme une application. Si le pare-feu de Windows la bloque, Sona vous le dit et propose de l’autoriser.

Elle ne fait pas que lire et passer les titres. Vous y réglez le PC : les fondus, l’égaliseur au doigt avec tous ses presets, le mode radio, le thème et les couleurs. Vous y triez vos playlists, le même choix des deux côtés, et vous y activez l’aléatoire intelligent. Le titre en cours devient aussi une image à publier, en story ou en post, avec ou sans vos statistiques.

<p align="center"><img src="images/telecommande.webp" width="260" alt="La télécommande"> &nbsp; <img src="images/telecommande-paroles.webp" width="260" alt="Les paroles sur la télécommande"></p>

## Le son à votre goût

24 presets d’égaliseur, et les vôtres : bougez un point de la courbe, puis enregistrez.

![L’égaliseur](images/egaliseur.webp)

Le **mode radio** donne à vos titres le son d’une station FM : un peu plus rapide, plus dense, plus percutant. Trois presets, Léger, Radio et Intense, ou vos propres réglages pour chacun des cinq effets.

## Ce que vous écoutez

Temps d’écoute, jours et heures, sur 7 jours, 30 jours, un an ou depuis le début. Importez tout votre historique Apple Music, depuis l’ouverture de votre compte, et retrouvez Apple Music Replay. Cet historique reste sur votre PC.

![La page Écoutes](images/ecoutes.webp)

## Vos données, en sécurité

Likes, écoutes, playlists, images et réglages tiennent dans un seul fichier, à exporter puis à importer sur un autre PC. Sona en fait aussi une copie chaque jour et garde les 7 dernières.

## Toutes les options

Tout se règle dans **Réglages**, en bas à gauche. Une recherche vous mène au bon réglage : tapez un mot, avec ou sans accents.

![Les réglages](images/reglages.webp)

<details open>
<summary><b>Général</b></summary>

| Option | Ce qu’elle fait |
|---|---|
| Langue | Français ou anglais |
| Notification à chaque titre | Une notification Windows au changement de titre |
| Lancer au démarrage de Windows | Sona s’ouvre avec le PC |
| Garder la musique quand la fenêtre est fermée | La lecture continue en arrière-plan |
| Libérer la mémoire de l’interface | Une fois la fenêtre fermée |
| Mises à jour automatiques | Activées par défaut ; Sona montre ensuite ce qui a changé |
| Notes de version | Ce qui a changé dans chaque version |
| Raccourcis | Lecture, suivant, précédent, volume, favori, mini-lecteur, ouvrir Sona : actifs dans tout Windows |

</details>

<details open>
<summary><b>Apparence et interface</b></summary>

| Option | Ce qu’elle fait |
|---|---|
| Thème | Nuit, Encre, Glace ou Jour |
| Glace noire | Avec le thème Glace : une vitre presque noire, en noir et blanc |
| Clair le jour, sombre la nuit | À vos horaires, ou selon le lever et le coucher du soleil |
| Couleur de thème | Safran, Argent, Rubis, Apple Music, Spotify ou Deezer, quand aucune pochette ne donne sa couleur |
| Couleurs de la pochette | La fenêtre suit la pochette en cours |
| Couleurs de la page affichée | Un album, un artiste ou une playlist ouverts donnent leur propre couleur |
| Fond au rythme de la musique | La pochette floutée tourne lentement et réagit aux basses |
| Arrondis | Forts, légers ou infimes, dans toute l’interface |
| Grain | Peu, normal ou beaucoup |
| Barre de lecture | En bas ou en haut |
| Pochette de la barre | Petite, moyenne ou grande, avec la barre en bas |
| Rubriques de la barre de gauche | Masquer celles qui ne vous servent pas |
| Pochettes animées d’Apple Music | Dans « À suivre », dans la barre de lecture, ou les deux |
| Mode performance | Coupe les animations et les recherches en arrière-plan |
| Réduire les animations | Des transitions plus sobres |
| Animation d’ouverture | À chaque lancement, ou seulement après une mise à jour |
| Son de l’animation d’ouverture | Coupé par défaut |

</details>

<details open>
<summary><b>Musique et son</b></summary>

| Option | Ce qu’elle fait |
|---|---|
| Fichiers : dossiers | Ajouter ou retirer des dossiers, suivre leurs changements, les relire |
| Apple Music : compte | Se connecter, se reconnecter, se déconnecter, synchroniser |
| Apple Music : nouveautés | Vérifier toutes les 15 minutes, toutes les heures, toutes les 6 heures ou une fois par jour |
| Sortie | Celle de Windows, ou un appareil précis |
| Même volume pour tous les titres | Pour vos fichiers |
| Égaliseur | Courbe, 24 presets, vos presets, préampli et limiteur contre la saturation |
| Fondu entre les titres | De 1 à 12 secondes, ou aucun. Avec l’aléatoire intelligent, Sona choisit la durée |
| Fondu quand vous passez un titre | De 0 à 2 secondes |
| Son mono | Le même son dans les deux oreilles |
| Mode radio | Coupé par défaut. Presets Léger, Radio, Intense et Personnalisé ; vitesse, basses et aigus, compression, compression par bande et saturation se règlent |

</details>

<details open>
<summary><b>Paroles</b></summary>

| Option | Ce qu’elle fait |
|---|---|
| Sources | Fichiers .lrc, paroles dans le morceau, Apple Music, LRCLIB : à activer et à classer |
| Chercher les paroles à l’avance | Pour toute la bibliothèque |
| Grand texte | Des paroles plus grandes |
| Traduire les paroles en français | Sous chaque ligne d’un titre étranger, coupé par défaut. La première fois, Sona télécharge 25 à 50 Mo par langue |
| Tout chercher à nouveau | Repartir de zéro |

</details>

<details open>
<summary><b>Télécommande, Discord et extensions</b></summary>

| Option | Ce qu’elle fait |
|---|---|
| Télécommande | L’autoriser sur le réseau local, ajouter un appareil, retirer un accès |
| API locale | Piloter Sona depuis un autre programme, avec un jeton et des permissions |
| Discord | Afficher ce que vous écoutez |
| Discord : votre profil | « Écoute Sona » ou « Écoute Apple Music » ; titre, artiste ou nom à côté du pseudo |
| Discord : détails | Pochette, album, progression, masquer en pause |
| Extensions | Ouvrir de petites fenêtres comme un overlay, ou créer la vôtre |

</details>

<details open>
<summary><b>Données</b></summary>

| Option | Ce qu’elle fait |
|---|---|
| Sauvegarde automatique | Une par jour, les 7 dernières sont gardées |
| Vos données Sona | Les exporter dans un fichier, ou en importer un |
| Garder l’historique d’écoute | Sur cet ordinateur uniquement |
| Historique et statistiques | Les effacer |
| Journaux techniques | Ouvrir leur dossier |
| Toutes les données de Sona | Tout effacer, sans toucher à vos fichiers musicaux. La désinstallation le propose aussi |

</details>

## Installer

1. Téléchargez [Sona-setup.exe](https://github.com/Ziaceyy/sona-releases/releases/latest/download/Sona-setup.exe) et ouvrez-le.
2. Windows peut afficher « Windows a protégé votre ordinateur », car l’installateur n’a pas de certificat payant. Cliquez sur **Informations complémentaires**, puis **Exécuter quand même**.
3. Laissez-vous guider : compte Apple Music, thème, Discord, fichiers.

![Le premier lancement](images/premier-lancement.webp)

Il faut Windows 11, et un abonnement Apple Music pour écouter Apple Music. Vos fichiers FLAC, MP3, AAC, ALAC, WAV et OGG se lisent sans compte.

## Bon à savoir

- **Votre mot de passe** : vous vous connectez sur la page d’Apple, Sona ne le voit pas.
- **Votre compte Apple Music** : la seule chose que Sona y change, c’est l’ajout d’un titre à une de vos playlists Apple Music, quand vous le demandez. Les favoris, les images et les playlists créés dans Sona restent dans Sona.
- **Vos données restent sur votre PC.** Il n’y a pas de serveur Sona. Pour trouver des paroles, Sona peut envoyer le titre, l’artiste et la durée à LRCLIB ; cela se coupe dans les réglages. Leur traduction se fait sur votre PC, avec le moteur de Firefox.
- **Pas d’écoute hors ligne ni de Lossless pour Apple Music** : le site d’Apple, par lequel passe Sona, ne le permet pas.
- **Si Apple change son site**, cette partie peut cesser de marcher le temps d’une mise à jour. Vos fichiers n’en dépendent pas.

<sub>Projet indépendant, sans lien avec Apple. Les artistes et albums des captures sont inventés. Leurs pochettes sont faites à partir de photos Unsplash de Rula Sibai, Zugr, Dietmar Becker, Vladimir Kramer, Steven Spassov, Christopher Sardegna, Maria Carrasco et Georgia Dixon.</sub>

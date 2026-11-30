# Tutorial 1: The Octo Project

## Description

The **Octo Project** was originally a concert program, for which several composers sent sets of samples. I have
kept the files that their authors placed under a Creative Commons license. Here are the sources of the files,
by group number:

3. Gilles Roussi
7. Diego Losa
11. Francis Valery
12. Alain Girardot
13. Jean-Jacques Girardot
20. Alain Girardot

Groups 0, 1 and 33 are variations of these, using a mix of the provided files.

The folder *GM-Octo-2024* holds:

| File or folder | Contents |
|---|---|
| `GM-Octo.RPP` | The REAPER project: the track "GAME PLAYER" (the Game Master), twelve tracks "Player" (FilePlayer), the tracks "Mixing", "Phone Mix" (headphones) and "Sensors" (MIDIduino) |
| `Data/WAVES/` | The sound files (FLAC) and `Clips.txt`, their list |
| `Data/Scripts/GM_mSL_ini.mSL` | The "Profile" of the Game Master: the clips, the play and space modes, the banks, the sensors and the Studio pad, in mSL |

## Installing

You need **REAPER** (v7.25 or later, <https://www.reaper.fm/download.php>) and **CMGS**, installed as explained in
its README (<https://github.com/jack461/CMGS#installation>): the folders **CMGS-effects** and **CMGS-data** go into
the folders *Effects* and *Data* of the REAPER resource folder.

Check first that REAPER recognizes your sound card (*Options > Settings… > Audio > Device*).

> [!IMPORTANT]
> Some settings stop the Game Master. In *Options > Settings… > Audio*, the two options *Close audio device when
> stopped…* must **not** be checked, and in *Audio > Playback*, *Run FX when stopped* must be checked.

1. Download the tutorials (on <https://github.com/jack461/CMGS-Tutorials>, click the green **Code** button, then
   **Download ZIP**), unzip the file, and put the folder *GM-Octo-2024* (in *Tuto-01*) wherever you like.
2. Double-click `GM-Octo.RPP`.
3. REAPER opens, but the "System Log" of the GamePlayer (track "GAME PLAYER") shows errors: the plugin still uses
   the paths of the computer on which the project was saved, and finds neither its initialization script
   (`Data/Scripts/GM_mSL_ini.mSL`, the "Profile") nor the samples (`Data/WAVES`). If the window of the GamePlayer
   is not shown, click the **FX** button of the track "GAME PLAYER".
4. Drag the file `GM-Octo.RPP` into the window of the GamePlayer: the plugin learns where the project is.
5. Save the project and quit REAPER.
6. Start REAPER again with the project. This time the Profile and the samples are found, and the last line of the
   System Log shows `** GAME MASTER / SESSION OCTO READY **`.

## Exploring

You can now try the automatic generation of sounds: click the grey cell **Auto-play** of the module "Play Control"
(top left of the window of the GamePlayer). It turns green, and you should hear something playing.

The output is in stereo. With a multichannel setup, you can listen in eight channels: click the **FX** button of
the MASTER track, and bypass the plugin `channels-folder.jsfx`.

To go further, read the manuals (PDF, in the folder *CMGS-docs* of CMGS):

- the general manual of CMGS, which describes this tutorial in § 3.1
  ([French](https://github.com/jack461/CMGS/blob/main/CMGS-docs/CMGS-Manuel.pdf),
  [English](https://github.com/jack461/CMGS/blob/main/CMGS-docs/CMGS-Manuel-EN.pdf));
- the manual of the Game Master, which starts from this project in its chapter 1
  ([French](https://github.com/jack461/CMGS/blob/main/CMGS-docs/GameMaster-Manuel.pdf)).

---

# Tutoriel 1 : le projet Octo

## Description

Le **Projet Octo** est à l'origine un programme de concert, pour lequel plusieurs compositeurs ont envoyé des
ensembles d'échantillons. J'ai conservé les fichiers que leurs auteurs ont placés sous licence Creative Commons.
Voici les sources des fichiers, par numéro de groupe :

3. Gilles Roussi
7. Diego Losa
11. Francis Valery
12. Alain Girardot
13. Jean-Jacques Girardot
20. Alain Girardot

Les groupes 0, 1 et 33 sont des variantes de ceux-ci, qui mélangent les fichiers fournis.

Le dossier *GM-Octo-2024* contient :

| Fichier ou dossier | Contenu |
|---|---|
| `GM-Octo.RPP` | Le projet REAPER : la piste « GAME PLAYER » (le Game Master), douze pistes « Player » (FilePlayer), les pistes « Mixing », « Phone Mix » (écoute au casque) et « Sensors » (MIDIduino) |
| `Data/WAVES/` | Les fichiers son (FLAC) et `Clips.txt`, leur liste |
| `Data/Scripts/GM_mSL_ini.mSL` | Le « Profile » du Game Master : les clips, les modes de jeu et d'espace, les banques, les capteurs et le pad Studio, en mSL |

## Installation

Il vous faut **REAPER** (v7.25 ou ultérieure, <https://www.reaper.fm/download.php>) et **CMGS**, installé comme
l'explique son README (<https://github.com/jack461/CMGS#installation>) : les dossiers **CMGS-effects** et
**CMGS-data** vont dans les dossiers *Effects* et *Data* du dossier des ressources de REAPER.

Vérifiez d'abord que REAPER reconnaît votre carte son (*Options > Préférences… > Audio > Périphérique*).

> [!IMPORTANT]
> Certains réglages arrêtent le Game Master. Dans *Options > Préférences… > Audio*, les deux options *Fermer le
> périphérique audio à l'arrêt…* ne doivent **pas** être cochées, et dans *Audio > Lecture*, *Exécuter les effets
> à l'arrêt* doit être cochée.

1. Téléchargez les tutoriels (sur <https://github.com/jack461/CMGS-Tutorials>, cliquez sur le bouton vert
   **Code**, puis sur **Download ZIP**), décompressez le fichier, et placez le dossier *GM-Octo-2024* (dans
   *Tuto-01*) où vous voulez.
2. Double-cliquez sur `GM-Octo.RPP`.
3. REAPER s'ouvre, mais le « System Log » du GamePlayer (piste « GAME PLAYER ») affiche des erreurs : le plug-in
   utilise encore les chemins de l'ordinateur sur lequel le projet a été enregistré, et ne trouve ni son script
   d'initialisation (`Data/Scripts/GM_mSL_ini.mSL`, le « Profile ») ni les échantillons (`Data/WAVES`). Si la
   fenêtre du GamePlayer n'est pas affichée, cliquez sur le bouton **FX** de la piste « GAME PLAYER ».
4. Faites glisser le fichier `GM-Octo.RPP` dans la fenêtre du GamePlayer : le plug-in apprend ainsi où se trouve
   le projet.
5. Enregistrez le projet et quittez REAPER.
6. Relancez REAPER avec le projet. Cette fois, le Profile et les échantillons sont trouvés, et la dernière ligne du
   System Log affiche `** GAME MASTER / SESSION OCTO READY **`.

## Exploration

Vous pouvez maintenant essayer la génération automatique de sons : cliquez sur la cellule grise **Auto-play** du
module « Play Control » (en haut à gauche de la fenêtre du GamePlayer). Elle passe au vert, et vous devriez entendre
quelque chose jouer.

La sortie est en stéréophonie. Avec une installation multicanal, vous pouvez écouter sur huit canaux : cliquez sur
le bouton **FX** de la piste MASTER, et désactivez (bypass) le plug-in `channels-folder.jsfx`.

Pour aller plus loin, lisez les manuels (PDF, dans le dossier *CMGS-docs* de CMGS) :

- le manuel général de CMGS, qui décrit ce tutoriel au § 3.1
  ([français](https://github.com/jack461/CMGS/blob/main/CMGS-docs/CMGS-Manuel.pdf),
  [anglais](https://github.com/jack461/CMGS/blob/main/CMGS-docs/CMGS-Manuel-EN.pdf)) ;
- le manuel du Game Master, qui part de ce projet dans son chapitre 1
  ([français](https://github.com/jack461/CMGS/blob/main/CMGS-docs/GameMaster-Manuel.pdf)).

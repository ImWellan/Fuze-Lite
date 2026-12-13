# Fuze Lite

[Français](#français) | [English](#english)

## Français

Fuze Lite, développé par ImWeLLaN, est un lecteur multimédia autonome pour Windows basé sur libmpv. Anciennement nommé Fuse Player, il privilégie la fiabilité de la lecture et la personnalisation de l'interface. Il ne comprend ni médiathèque, ni TMDB, ni compte, ni synchronisation du suivi de lecture. La file et les positions de reprise restent locales.

Pour l'autre édition Windows, voir [Fuze](https://github.com/ImWellan/Fuze).

### Installation et mise à jour

La version 1.0.2 a été publiée le 11 décembre 2026. Téléchargez et exécutez l'installateur Windows x64 depuis la [dernière publication officielle](https://github.com/ImWellan/Fuze-Lite/releases/latest), puis ouvrez Fuze Lite.

- [Installateur Windows x64](https://github.com/ImWellan/Fuze-Lite/releases/download/v1.0.2/Fuze-Lite-Setup-1.0.2-win-x64.exe)
- [Archive du code source](https://github.com/ImWellan/Fuze-Lite/releases/download/v1.0.2/Fuze-Lite-1.0.2-source.zip)
- [Sommes SHA-256 de la publication](https://github.com/ImWellan/Fuze-Lite/releases/download/v1.0.2/SHA256SUMS.txt)

L'installateur propose des options de raccourci Bureau, de démarrage à l'ouverture de session, d'épinglage et d'accès aux applications par défaut de Windows. Il inclut un chargeur Vulkan de secours. Lors d'une mise à jour, il est possible de conserver les réglages, la file et la reprise, ou de repartir avec un profil neuf en archivant l'ancien. L'ancien profil portable n'est pas importé automatiquement. L'installateur détecte les versions identiques ou plus récentes et peut proposer de fermer normalement le lecteur.

### Fonctionnalités

- Ouverture de fichiers, dossiers et lecteurs; file locale, historique et listes M3U/M3U8.
- Sélection des pistes audio et de sous-titres, navigation par chapitres, informations sur les médias et captures d'écran.
- Personnalisation de la barre inférieure, du volume, des raccourcis et des commandes à la souris, à la molette et au clavier.
- Skipper pour intros, récaps et génériques : noms de chapitres configurables, marquage manuel et détection audio facultative avec FFmpeg. Les sauts automatiques sont désactivés par défaut; les exclusions de chapitres s'appliquent aussi aux sauts audio correspondants, les scènes post-générique identifiées sont protégées et Précédent peut annuler le dernier saut pendant 30 secondes.
- Depuis la version 1.0.2, le Skipper peut reconnaître les génériques de fin sans chapitres en comparant l'audio de trois épisodes d'une même saison. Activez la détection audio et le saut des génériques. FFmpeg est requis pour la détection audio; le minimum de détection est de 25 secondes pour les intros et les génériques. En cas de correspondance ambiguë, la lecture continue normalement.
- Menu contextuel : vitesse, répétition, lecture aléatoire, Skipper et emplacement du fichier.
- Indication du préchargement sur la barre de progression, maintien facultatif du disque actif et journal local de diagnostic.
- Importation et exportation des réglages compatibles entre Fuze et Fuze Lite, sans remplacer les préférences propres à l'édition, la file, l'historique ou la reprise.
- Réglages de premier plan, couleur d'accent, info-bulles et affichage des commandes après un saut.
- Priorité configurable des sous-titres forcés et ajustement facultatif d'un fichier .srt à la vidéo ou de l'audio aux sous-titres déjà synchronisés, sans modifier les originaux.
- Plein écran sur le moniteur choisi, barre inférieure adaptative, améliorations des raccourcis Windows + M et Windows + D, conservation du zoom et du format d'image entre les fichiers.
- Récupération audio WASAPI : basculement possible sur la sortie Windows par défaut si la sortie choisie devient indisponible, sans oublier le choix enregistré; tentative de récupération sans recharger la vidéo.

Les détails figurent dans les [notes de publication 1.0.2](https://github.com/ImWellan/Fuze-Lite/releases/tag/v1.0.2) et les [notes historiques 1.0.1](https://github.com/ImWellan/Fuze-Lite/releases/tag/v1.0.1). Les éventuelles fonctions futures, comme le découpage simple de vidéo ou le suivi local enrichi, ne doivent pas compromettre la lecture ni transformer Fuze Lite en application d'enregistrement ou de conversion; elles ne sont pas annoncées comme disponibles ici.

### Sources, provenance et licences

Le code source associé à la publication est proposé dans l'archive ci-dessus. Pour les informations techniques et les limites de vérification, voir [SOURCE-CODE.md](SOURCE-CODE.md) et [BUILD-INFO.txt](BUILD-INFO.txt). La provenance native documentée du 31 août 2026 concerne la version 1.0.0; son applicabilité aux binaires des versions 1.0.1 et 1.0.2 reste à confirmer.

Le code et la documentation du projet sont copyright (c) 2026 ImWeLLaN, sous GNU GPL version 2 ou ultérieure, selon les avis du dépôt. Voir `LICENSE.txt` et `COPYING.txt`. Les composants tiers conservent leurs propres droits et licences. Le rapport FFmpeg historique indique GPL version 3 ou ultérieure; vérifier les composants effectivement distribués avec la version 1.0.2. Voir `THIRD-PARTY-NOTICES.txt` et les textes de licence dans le paquet source. Lors de la distribution, maintenir disponibles les sources correspondantes et les avis applicables aux binaires distribués.

[Projet](https://github.com/ImWellan/Fuze-Lite) | [Bugs et suggestions](https://github.com/ImWellan/Fuze-Lite/issues)

## English

Fuze Lite by ImWeLLaN is a standalone Windows media player built around libmpv. Previously named Fuse Player, it focuses on reliable playback and a configurable interface. It has no library, TMDB, account or synchronized watch tracking. The queue and resume positions remain local.

For the other Windows edition, see [Fuze](https://github.com/ImWellan/Fuze).

### Installation and updates

Version 1.0.2 was published on December 11, 2026. Download and run the Windows x64 installer from the [latest official release](https://github.com/ImWellan/Fuze-Lite/releases/latest), then open Fuze Lite.

- [Windows x64 installer](https://github.com/ImWellan/Fuze-Lite/releases/download/v1.0.2/Fuze-Lite-Setup-1.0.2-win-x64.exe)
- [Source archive](https://github.com/ImWellan/Fuze-Lite/releases/download/v1.0.2/Fuze-Lite-1.0.2-source.zip)
- [Release SHA-256 checksums](https://github.com/ImWellan/Fuze-Lite/releases/download/v1.0.2/SHA256SUMS.txt)

Setup offers desktop shortcut, launch at sign-in, pinning and Windows Default Apps options. It includes a fallback Vulkan loader. Updates can preserve settings, queue and resume positions, or archive the previous profile and start fresh. The legacy portable profile is not imported automatically. Setup detects identical or newer versions and can offer to close the player normally.

### Features

- Open files, folders and drives; local queue, history and M3U/M3U8 playlists.
- Audio and subtitle track selection, chapter navigation, media information and screenshots.
- Configurable bottom bar, volume display, shortcuts and mouse, wheel and keyboard controls.
- Skipper for intros, recaps and credits: configurable chapter names, manual marking and optional audio detection using FFmpeg. Automatic skips are disabled by default; chapter exclusions also block overlapping audio skips, identified post-credit scenes are protected and Previous can undo the last skip for 30 seconds.
- Since version 1.0.2, Skipper can recognize end credits without chapter markers by comparing audio across three episodes of a season. Enable audio detection and credit skipping. FFmpeg is required for audio detection; the minimum detection threshold is 25 seconds for intros and end credits. Ambiguous matches do not trigger a skip.
- Context menu for speed, repeat, shuffle, Skipper and file location.
- Read-ahead display on the seek bar, optional media drive keep-awake behavior and local diagnostic logging.
- Import and export compatible settings between Fuze and Fuze Lite without replacing edition-specific preferences, queue, history or resume positions.
- Always-on-top behavior, accent color, tooltips and controls after seeking.
- Configurable forced subtitle priority and optional .srt alignment with video or audio alignment with synchronized subtitles, without modifying originals.
- Fullscreen on the selected monitor, adaptive bottom bar, improved Windows + M and Windows + D handling, and persistent zoom and aspect ratio across files.
- WASAPI audio recovery: possible fallback to the Windows default device when the selected device is unavailable, while retaining the saved preference; audio recovery can be attempted without reloading video.

See the [1.0.2 release notes](https://github.com/ImWellan/Fuze-Lite/releases/tag/v1.0.2) and the [historical 1.0.1 release notes](https://github.com/ImWellan/Fuze-Lite/releases/tag/v1.0.1) for announced features and fixes. Potential future features such as simple video trimming or richer local playback tracking must not compromise playback or turn Fuze Lite into a recording or conversion application; they are not presented here as available features.

### Source, provenance and licenses

The release source archive is linked above. See [SOURCE-CODE.md](SOURCE-CODE.md) and [BUILD-INFO.txt](BUILD-INFO.txt) for technical records and verification limits. The documented native build provenance dated August 31, 2026 belongs to version 1.0.0; its applicability to the binaries of versions 1.0.1 and 1.0.2 remains unconfirmed.

Project code and documentation are copyright (c) 2026 ImWeLLaN and licensed under GNU GPL version 2 or later, according to the repository notices. See `LICENSE.txt` and `COPYING.txt`. Third-party components retain their respective copyrights and licenses. The historical FFmpeg report states GPL version 3 or later; verify the components actually distributed with version 1.0.2. See `THIRD-PARTY-NOTICES.txt` and the license texts in the source package. When distributing binaries, keep their corresponding sources and applicable notices available.

[Project](https://github.com/ImWellan/Fuze-Lite) | [Issues and feature requests](https://github.com/ImWellan/Fuze-Lite/issues)

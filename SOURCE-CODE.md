# Fuze Lite 1.0.1 | Sources correspondantes / Corresponding source

## Français

### Publication du 8 décembre 2026

L'[archive source Fuze-Lite-1.0.1-source.zip](https://github.com/ImWellan/Fuze-Lite/releases/download/v1.0.1/Fuze-Lite-1.0.1-source.zip) est présentée comme la source correspondante dans les [notes officielles](https://github.com/ImWellan/Fuze-Lite/releases/tag/v1.0.1). Elle est publiée avec l'installateur Windows x64 et le fichier SHA256SUMS.txt.

Le tag `v1.0.1` pointe vers `013e0b890bd4dde8f7467603da3a996a5fefa833`. Le tag et la présence de l'archive ne prouvent pas, à eux seuls, la correspondance exacte avec le binaire publié. Le contenu de l'archive, les versions natives, les empreintes des binaires internes et les journaux de compilation 1.0.1 restent à vérifier. Voir [BUILD-INFO.txt](BUILD-INFO.txt).

Les fichiers C#, XAML, projet et scripts constituent le code de l'application dans le dépôt. Le projet au tag 1.0.1 s'appelle `FusePlayer.csproj` et déclare l'assembly `Fuze`, WPF, `net10.0-windows` et `win-x64`. Il référence `Native/libmpv-2.dll`. Ces identifiants techniques ne doivent pas être renommés sur la seule base du changement de nom commercial.

### Conservation des sources et licences

Pour chaque binaire distribué, conserver les sources correspondantes exactes, les recettes de compilation, les correctifs locaux, les dépendances et les avis de licence applicables. Le code et la documentation du projet sont copyright (c) 2026 ImWeLLaN sous GNU GPL version 2 ou ultérieure, selon `LICENSE.txt` et `COPYING.txt`; les composants tiers conservent leurs propres licences. Vérifier la correspondance du paquet 1.0.1 et ses avis avant de déclarer la conformité de la distribution. Le lien de la publication doit rester disponible tant que les binaires correspondants sont distribués.

## English

### December 8, 2026 release

The [Fuze-Lite-1.0.1-source.zip source archive](https://github.com/ImWellan/Fuze-Lite/releases/download/v1.0.1/Fuze-Lite-1.0.1-source.zip) is identified as the corresponding source in the [official release notes](https://github.com/ImWellan/Fuze-Lite/releases/tag/v1.0.1). It is published alongside the Windows x64 installer and SHA256SUMS.txt.

Tag `v1.0.1` points to `013e0b890bd4dde8f7467603da3a996a5fefa833`. Neither the tag nor the presence of the archive alone establishes exact correspondence with the published binary. The archive contents, native versions, internal binary hashes and 1.0.1 build logs remain to be verified. See [BUILD-INFO.txt](BUILD-INFO.txt).

The C#, XAML, project and script files constitute the application source in the repository. The project at tag 1.0.1 is named `FusePlayer.csproj` and declares the `Fuze` assembly, WPF, `net10.0-windows` and `win-x64`. It references `Native/libmpv-2.dll`. These technical identifiers must not be renamed solely because the product name changed.

### Source and license preservation

For every distributed binary, retain the exact corresponding source, build recipes, local patches, dependencies and applicable license notices. Project code and documentation are copyright (c) 2026 ImWeLLaN under GNU GPL version 2 or later, according to `LICENSE.txt` and `COPYING.txt`; third-party components retain their own licenses. Verify the 1.0.1 package correspondence and notices before asserting distribution compliance. Keep the release source link available while its corresponding binaries are distributed.

## Historique / Historical record: Fuse Player V1.0.0 (2026-08-31)

Les renseignements suivants sont conservés du document original. Ils décrivent uniquement le composant natif documenté pour la version 1.0.0. Ils ne prouvent pas que le composant de la version 1.0.1 est identique.

The following information is retained from the original document. It describes only the documented native component for version 1.0.0. It does not establish that version 1.0.1 uses the identical component.

| Élément / Item | Valeur historique / Historical value |
| --- | --- |
| mpv/libmpv | `2ee0b2a04b60d9a76ff2be053ba149f935c57855` (`0.41.0-UNKNOWN`) |
| FFmpeg | `818cecc6e1afab932cf4d40ef0d7b8cd40311a17` |
| Build recipes | `mpv-winbuild-cmake` tag `20260814` |
| Target | `x86_64-w64-mingw32` |
| Native DLL SHA-256 | `F709C7CA8B183BEC76B8158BF0C45C53018C63366750729352612F228FF7BDEA` |

### Français : détails historiques

Les arborescences `Third-Party Source/mpv` et `Third-Party Source/ffmpeg` étaient les sources de référence de cette DLL. Les archives `mpv-7b8915bc1d-source.zip` et `ffmpeg-1d7b14f61-source.zip`, ainsi que `mpv-master` et `mpv-local-changes.patch`, étaient conservées à titre historique et ne devaient pas remplacer les sources exactes. Leur présence dans l'archive 1.0.1 reste à vérifier.

Le rapport de configuration mpv documentait FFmpeg, libplacebo, libass, libcurl, libarchive, LuaJIT, OpenAL, SDL2, Vulkan, shaderc, SPIR-V Cross, SubRandR, sixel, VapourSynth, rubberband et uchardet. La configuration FFmpeg activait `--enable-gpl` et `--enable-version3` et se terminait par `License: GPL version 3 or later`. Les objets FFmpeg étaient intégrés à libmpv, sans importation de DLL FFmpeg distincte. Le manifeste `THIRD-PARTY-SOURCE-MANIFEST.md` et le dossier `Licences Open` documentaient les dépendances et licences applicables.

Les recettes et sources historiques comprenaient des adaptations Windows pour OpenSSL, curl, ngtcp2, libvpl, libplacebo, SubRandR, libsixel ainsi que des corrections de chemins et de chaîne d'outils. Les journaux sont indexés dans `BUILD-INFO.txt`. Les sources et avis devaient être conservés avec la distribution et le paquet `Fuze Player Code V1.0.0`.

### English: historical details

The checked out `Third-Party Source/mpv` and `Third-Party Source/ffmpeg` trees were the authoritative sources for that DLL. The `mpv-7b8915bc1d-source.zip` and `ffmpeg-1d7b14f61-source.zip` archives, as well as `mpv-master` and `mpv-local-changes.patch`, were retained historical artifacts and were not substitutes for the exact source trees. Their presence in the 1.0.1 archive remains to be verified.

The mpv configuration report documented FFmpeg, libplacebo, libass, libcurl, libarchive, LuaJIT, OpenAL, SDL2, Vulkan, shaderc, SPIR-V Cross, SubRandR, sixel, VapourSynth, rubberband and uchardet support. FFmpeg configuration enabled `--enable-gpl` and `--enable-version3` and ended with `License: GPL version 3 or later`. FFmpeg objects were integrated into libmpv without separate FFmpeg DLL imports. `THIRD-PARTY-SOURCE-MANIFEST.md` and `Licences Open` documented the applicable dependencies and licenses.

The historical recipes and source trees included Windows compatibility changes for OpenSSL, curl, ngtcp2, libvpl, libplacebo, SubRandR and libsixel, plus path and toolchain fixes. The build log index is in `BUILD-INFO.txt`. Source and notice files were to be retained with distribution and the `Fuze Player Code V1.0.0` package.

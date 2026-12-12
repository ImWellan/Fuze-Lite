# Fuze Lite 1.0.1 | Liste de contrôle / Release checklist

Cette liste est un guide de préparation et de vérification, pas un avis juridique.
This checklist is packaging and verification guidance, not legal advice.

## Publication du 8 décembre 2026 / December 8, 2026 release

Source: [GitHub release v1.0.1](https://github.com/ImWellan/Fuze-Lite/releases/tag/v1.0.1).

### Confirmé par les métadonnées / Confirmed by release metadata

- [x] Publication stable, non brouillon et non préversion / Published release, neither draft nor prerelease.
- [x] Installateur Windows x64 publié / Windows x64 installer uploaded: `Fuze-Lite-Setup-1.0.1-win-x64.exe`.
- [x] Archive source publiée / Source archive uploaded: `Fuze-Lite-1.0.1-source.zip`.
- [x] Fichier de sommes de contrôle publié / Checksum file uploaded: `SHA256SUMS.txt`.
- [x] Notes de publication en français et en anglais / French and English release notes.

### À vérifier ou compléter / To verify or complete

Les cases non cochées indiquent une vérification non établie ici, pas nécessairement un échec ou une tâche jamais effectuée.
Unchecked items indicate verification not established here, not necessarily a failure or work never performed.

- [ ] Vérifier les téléchargements par recalcul SHA-256 et comparaison avec le fichier joint à la publication / Recompute downloaded asset SHA-256 hashes and compare with the attached checksum file.
- [ ] Confirmer la version interne de l'exécutable et la correspondance exacte entre sources et binaires 1.0.1 / Confirm internal executable version and exact correspondence between 1.0.1 sources and binaries.
- [ ] Consigner l'environnement, la commande effective de publication, les résultats et journaux de compilation et de packaging / Record actual build environment, publication command, build and packaging results and logs.
- [ ] Consigner les révisions mpv et FFmpeg, le tag des recettes, la cible, l'empreinte de la DLL et les rapports de configuration et de licence propres au composant natif distribué / Record mpv and FFmpeg revisions, recipe tag, target, DLL hash and configuration and license reports for the distributed native component.
- [ ] Inspecter l'archive source pour confirmer la présence des sources exactes, des recettes, correctifs, dépendances, avis et textes de licence applicables / Inspect the source archive for exact sources, recipes, patches, dependencies, applicable notices and license texts.
- [ ] Vérifier les composants supplémentaires de l'installateur, dont le chargeur Vulkan de secours et les avis correspondants / Verify additional installer components, including the fallback Vulkan loader and corresponding notices.
- [ ] Documenter les tests effectués, notamment installation, mise à jour, conservation ou archivage du profil, lancement et lecture / Document actual tests, including installation, updates, profile retention or archival, launch and playback.
- [ ] Harmoniser README.md, SOURCE-CODE.md, BUILD-INFO.txt et cette liste; vérifier les documents de licence et de provenance connexes / Align README.md, SOURCE-CODE.md, BUILD-INFO.txt and this checklist; review related license and provenance documents.
- [ ] Examiner `publish-win-x64.cmd` (version 1.0.0) et le `SHA256SUMS.txt` du dépôt (archives 1.0.0), distinct du fichier joint à la publication / Review `publish-win-x64.cmd` (version 1.0.0) and the repository `SHA256SUMS.txt` (1.0.0 archives), distinct from the release attachment.

## Règles permanentes / Ongoing requirements

- Maintenir disponibles les sources correspondantes et les avis applicables tant que les binaires sont distribués / Keep corresponding sources and applicable notices available while binaries are distributed.
- Ne pas remplacer une DLL native par une autre révision sans actualiser la provenance, les avis et les sources correspondantes / Do not replace a native DLL with a different revision without updating provenance, notices and corresponding source.
- Si les anciennes archives sources sont retirées ou remplacées, actualiser leur description / Update the description of historical source archives if removed or replaced.
- Si un paquet distribué change, recalculer les empreintes des fichiers concernés et mettre à jour les sommes de contrôle et archives nécessaires. Une correction documentaire de la branche ne justifie pas à elle seule la modification des empreintes d'archives inchangées / If a distributed package changes, recompute affected hashes and update the required checksums and archives. A branch documentation edit alone does not warrant changing hashes of unchanged archives.
- Préserver les droits accordés par la GPL; ne pas ajouter de restriction incompatible, notamment sur la rétro-ingénierie / Preserve GPL rights; do not add incompatible restrictions, including restrictions on reverse engineering.
- En cas d'offre écrite de sources plutôt que de publication conjointe, vérifier les conditions et la durée imposées par les licences et le mode de distribution. Le guide 1.0.0 mentionnait une offre d'au moins trois ans; cette mention n'est pas une validation juridique de la distribution 1.0.1 / If using a written source offer instead of accompanying source, verify the terms and duration required by the applicable licenses and distribution method. The 1.0.0 guidance mentioned an offer valid for at least three years; this does not establish legal compliance for the 1.0.1 distribution.

## Historique / Historical record: Fuse Player V1.0.0

Les éléments ci-dessous étaient déclarés accomplis dans l'espace de travail historique. Ils ne constituent pas une validation de la version 1.0.1.
The items below were recorded as completed in the historical workspace. They do not validate version 1.0.1.

- [x] Révisions mpv et FFmpeg consignées / Exact mpv and FFmpeg revisions recorded.
- [x] Tag des recettes, architecture et SHA-256 de la DLL consignés / Recipe tag, target architecture and DLL SHA-256 recorded.
- [x] Rapport FFmpeg GPL version 3 ou ultérieure et inventaire des bibliothèques préservés / FFmpeg GPL version 3 or later report and library inventory preserved.
- [x] Sources Fuse, arbres natifs, recettes, correctifs et licences tiers inclus dans le paquet Code / Fuse source, native trees, recipes, patches and third-party licenses included in the Code package.
- [x] Avis GPL/LGPL, OpenSSL, flag-icons et .NET inclus dans `Licences Open` / Core GPL/LGPL, OpenSSL, flag-icons and .NET notices included in `Licences Open`.
- [x] Avis, copyright, sources et compilation synchronisés entre les paquets / Runtime and source notices, copyright, source and build records synchronized.
- [x] Documents cohérents avec la provenance native historique / Documentation consistent with historical native provenance.

Le document original listait encore la publication de `Fuse Player Code V1.0.0` et du paquet runtime associé comme tâches à accomplir. Leur statut historique n'est pas réévalué ici; la présence des fichiers 1.0.1 ne démontre pas la publication des anciens paquets 1.0.0.
The original document still listed publication of `Fuse Player Code V1.0.0` and its matching runtime package as pending. Their historical status is not reassessed here; the presence of 1.0.1 assets does not establish publication of the older 1.0.0 packages.

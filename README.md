<p align="center"><img src="assets/novarium.svg" width="88" alt="Logo NOVARIUM"></p>

<h1 align="center">NOVARIUM</h1>
<p align="center"><strong>Explore Your Worlds</strong><br>Votre bibliothèque de films, séries, jeux vidéo et romans sur Windows.</p>
<p align="center"><a href="https://github.com/Light-x02/Novarium/releases/latest">Télécharger NOVARIUM</a> · <a href="#tutoriels-en-images">Tutoriels en images</a> · <a href="INSTALLATION.md">Guide d’installation</a> · <a href="ROADMAP.md">Feuille de route</a> · <a href="https://ko-fi.com/light_x02">Faire un don</a></p>

NOVARIUM est une application Windows gratuite et propriétaire. Organisez vos œuvres, retrouvez votre progression et partagez une collection ou sauvegardez un profil. Vos données sont conservées sur votre ordinateur.

![L’accueil de NOVARIUM avec Squadron 42 à la une, les collections épinglées et les favoris](assets/novarium-home.png)

**Version stable [0.54.0](https://github.com/Light-x02/Novarium/releases/tag/v0.54.0)** · **Windows 11 x64 testé** · [Prérequis et compatibilité](INSTALLATION.md#configuration-windows)

## Pour commencer

1. Téléchargez le ZIP depuis les [versions officielles](https://github.com/Light-x02/Novarium/releases/latest) et extrayez-le entièrement dans un dossier accessible en écriture.
2. Ouvrez `NOVARIUM.exe` depuis le dossier extrait. Gardez `_internal` et les autres ressources à côté du programme.
3. Créez un profil. Le **Guide de bienvenue et clés API** vous accompagne si vous souhaitez configurer les fournisseurs de métadonnées.

Vous utilisez déjà NOVARIUM ? Ouvrez **Paramètres → Mises à jour** pour rechercher la dernière version. Le [guide d’installation](INSTALLATION.md#mettre-à-jour) détaille le téléchargement, la migration et la vérification de signature.

## Tutoriels en images

<details>
<summary><strong>Afficher les tutoriels</strong></summary>

Cliquez sur un titre pour ouvrir ou refermer le tutoriel. Les captures illustrent des bibliothèques de démonstration.

### Romans

<details>
<summary><strong>Importer et synchroniser sa bibliothèque Calibre</strong></summary>

1. Dans **Romans → Mes romans**, cliquez sur **Synchroniser Calibre**, à gauche de **Recherche et tri**.
2. Au premier usage, sélectionnez le dossier Calibre qui contient `metadata.db`. Novarium importe les fiches, les couvertures, les séries et les étiquettes. Les romans sont marqués comme possédés. Les ebooks restent dans Calibre.
3. Dans le bilan, cliquez sur **Compléter les métadonnées** pour rechercher les notices des fiches créées ou modifiées. Vous pouvez aussi le faire plus tard depuis **Romans → Importer → Enrichir les romans sans notice**. Ce bouton retrouve les livres à compléter même si vous avez retiré leur brouillon.
4. Pour une fiche liée, l’ISBN que vous ajoutez ou confirmez dans Novarium est également enregistré dans Calibre. Pour retirer ces fiches de Novarium, ouvrez **Paramètres → Importation → Romans → Retirer les fiches Calibre…**. Les ebooks et le catalogue Calibre restent sur le disque.

Dans **Recherche et tri**, utilisez **Étiquette** ou **Sans couverture uniquement** pour retrouver les fiches à compléter.

![Les commandes Synchroniser Calibre, Étiquette et Sans couverture dans Mes romans](assets/tutoriels/romans-bibliotheque.webp)

![Le bilan Calibre propose de compléter les métadonnées des deux fiches créées ou modifiées](assets/tutoriels/romans-calibre.webp)

</details>

<details>
<summary><strong>Importer une bibliothèque Goodreads ou Babelio</strong></summary>

1. Dans **Romans → Importer**, ouvrez **Goodreads et Babelio → Importer un CSV** et sélectionnez votre export.
2. Vérifiez l’aperçu. Choisissez **CSV uniquement** pour importer hors ligne, ou sélectionnez **Automatique**, la **BnF**, **Google Books**, **Open Library** ou **Hardcover** pour compléter les fiches.
3. Avec une source en ligne, réglez **Traitement des notices** sur **Automatique** pour traiter d’abord les correspondances fiables, ou sur **Vérifier avant d’appliquer** pour garder la main sur chaque choix. Cliquez sur **Importer les romans**.
4. Pendant le traitement, **Retour** ou la croix réduit la fenêtre. Cliquez sur la barre en bas à droite pour retrouver le lot. Après avoir quitté Novarium, ouvrez **Romans → Importer → Imports de métadonnées à reprendre** dans le même profil.

![L’aperçu CSV Babelio avec la source et le traitement des notices](assets/tutoriels/romans-csv.webp)

</details>

<details>
<summary><strong>Choisir les bonnes notices dans un import groupé</strong></summary>

1. En mode manuel, choisissez la source et le réglage de couverture, puis cliquez sur **Rechercher les correspondances**. Un préfixe comme « 102 - » peut être écarté de la recherche. Le titre de votre fiche reste le vôtre.
2. Ouvrez **Éditions à confirmer**. Si le titre et l’auteur concordent mais que l’ISBN manque, la fiche explique pourquoi l’édition demande votre accord. **Accepter les notices uniques** sélectionne en une fois les romans pour lesquels une seule édition a été trouvée après vérification des pages suivantes.

![Une édition à confirmer, son ISBN et le bouton Accepter les notices uniques](assets/tutoriels/romans-notice-unique.webp)

3. Dans **À vérifier**, comparez les éditions par couverture, éditeur ou pagination. Pour le roman sélectionné, cliquez sur **Choisir cette notice**, corrigez le titre ou l’ISBN à rechercher, ou utilisez **Conserver la fiche actuelle** pour passer au suivant. Pour appliquer les notices sélectionnées, cliquez sur **Importer la sélection**.

![Deux éditions du même roman côte à côte dans l’onglet À vérifier](assets/tutoriels/romans-notices-a-verifier.webp)

</details>

<details>
<summary><strong>Renommer des romans et compléter une saga</strong></summary>

1. Dans **Titres proposés**, comparez le titre actuel à gauche au titre de la notice à droite. Cliquez sur **Renommer** pour une ligne, ou cochez plusieurs livres puis **Renommer la sélection**. Le nouveau titre est aussi reporté dans Calibre pour les fiches liées.

![Les titres actuels et proposés, avec les commandes de renommage individuel et groupé](assets/tutoriels/romans-titres-proposes.webp)

2. Quand des tomes sont identifiés, ouvrez **Sagas** et dépliez le nom de la saga. Vérifiez les titres et les numéros, puis choisissez **Créer la saga** ou **Rattacher à la saga existante**.
3. Après le rattachement, **Importer les tomes manquants comme non possédés** ouvre la sélection des autres livres. Utilisez **Sélectionner les tomes manquants** pour inclure les pages suivantes, décochez les exceptions et cliquez sur **Importer la sélection**. Leurs fiches sont marquées **non possédées**.

![Deux tomes identifiés dans l’onglet Sagas avant de valider la création de la saga](assets/tutoriels/romans-sagas-lot.webp)

</details>

<details>
<summary><strong>Compléter une fiche et suivre sa lecture</strong></summary>

1. Depuis **Romans → Importer → Importer un ebook**, vérifiez les informations extraites avant de créer ou de compléter une fiche. Le fichier reste à son emplacement.
2. Dans **Présentation**, cliquez sur **Importer des métadonnées**. Vérifiez la notice puis choisissez le titre et la couverture à conserver. Pour plusieurs fiches, sélectionnez-les dans **Mes romans** et utilisez **Importer les métadonnées** dans la barre de sélection.
3. Dans **Mes lectures**, renseignez la page actuelle ou le pourcentage, puis cliquez sur **Enregistrer la lecture**. Le bilan annuel est disponible dans **Statistiques → Romans**.

![Le choix du titre et de la couverture avant de confirmer l’actualisation](assets/tutoriels/romans-metadonnees.webp)

![L’onglet Mes lectures avec la pagination du roman et la progression enregistrée](assets/tutoriels/romans-lecture.webp)

</details>

### Films, séries et collections

<details>
<summary><strong>Ajouter une œuvre et choisir ses informations</strong></summary>

1. Cliquez sur **Ajouter une œuvre** depuis l’accueil ou une bibliothèque.
2. Choisissez **Film**, **Série**, **Jeu vidéo** ou **Roman**, puis recherchez le titre. Vous pouvez aussi utiliser **Ajout manuel**.
3. Ouvrez le bon résultat, vérifiez le titre, l’année et les informations proposées, puis enregistrez la fiche. Pour une série, les saisons et épisodes sont également importés lorsque leur récupération est activée et disponible.

![La recherche d’un film dans la fenêtre Ajouter une œuvre](assets/tutoriels/ajouter-une-oeuvre.webp)

</details>

<details>
<summary><strong>Suivre une série et retrouver ses plateformes de streaming</strong></summary>

1. Ouvrez une fiche dans **Séries**, puis l’onglet **Saisons et épisodes**. Choisissez une saison et indiquez les épisodes vus pour suivre votre progression.
2. Revenez dans **Présentation** pour consulter le synopsis, les notes et les disponibilités par plateforme lorsqu’elles sont fournies.
3. Dans **Paramètres → Services de streaming**, choisissez vos plateformes favorites et leur ordre. L’affiche privilégie la première plateforme favorite qui propose l’œuvre.

![La fiche de Stargate SG-1 avec les onglets, les notes et les offres de streaming](assets/tutoriels/fiche-serie.webp)

</details>

<details>
<summary><strong>Organiser ses collections et enregistrer une recherche</strong></summary>

1. Dans **Mes collections**, créez une collection. Depuis la fiche d’une œuvre, cliquez sur **Ajouter à la collection** pour l’y ranger.
2. Dans une bibliothèque, ouvrez **Recherche et tri**. Combinez le titre, les filtres et le tri qui vous intéressent.
3. Cliquez sur **Enregistrer cette recherche** pour retrouver ces critères dans **Recherches enregistrées**. Le résultat évolue avec la bibliothèque.

![Les commandes de recherche, de tri et de recherche enregistrée dans la bibliothèque Films](assets/tutoriels/recherche-et-tri.webp)

</details>

<details>
<summary><strong>Importer les films et séries d’un dossier du PC</strong></summary>

1. Ouvrez **Paramètres → Importation → Films et séries**, puis **Importer des dossiers vidéo**.
2. Choisissez la catégorie **Films** ou **Séries**, utilisez **Ajouter un dossier**, puis lancez l’analyse.
3. Contrôlez les titres trouvés et les correspondances proposées avant de valider. Une fois le fichier associé, vous pouvez le lire depuis sa fiche dans votre lecteur Windows.

NOVARIUM conserve l’association avec la vidéo à son emplacement d’origine. Utilisez **Importer une liste IMDb** dans le même onglet si vous partez d’un fichier CSV IMDb.

![L’onglet Films et séries des paramètres d’importation, avec les options pour les dossiers vidéo et les listes IMDb](assets/tutoriels/import-video.webp)

</details>

### Jeux vidéo et Steam

<details>
<summary><strong>Connecter Steam et importer sa bibliothèque</strong></summary>

1. Ouvrez **Paramètres → Importation → Jeux vidéo → Importer Steam**. **Comprendre la connexion Steam** détaille les données importées et les protections disponibles.
2. Cliquez sur **Connecter Steam**. Choisissez la protection de la session, puis connectez-vous via le **QR code Steam Guard** ou votre identifiant et votre mot de passe. Le coffre Windows protège la session, avec un renfort TPM facultatif sur un PC compatible.
3. Choisissez vos options d’import, dont la **liste de souhaits** si vous la voulez, puis lancez **Importer ma bibliothèque**. Utilisez **Synchroniser** pour les actualisations suivantes.

Les collections **Favoris Steam** et **Liste de souhaits Steam** suivent vos choix dans Steam.

![Le guide intégré Comprendre la connexion Steam et les données que Novarium peut importer](assets/tutoriels/connexion-steam.webp)

</details>

<details>
<summary><strong>Explorer la fiche d’un jeu, ses médias et ses DLC</strong></summary>

1. Dans **Jeux vidéo**, ouvrez une fiche. La bannière rassemble les commandes disponibles selon l’accès au jeu et son installation.
2. Parcourez **Succès**, **Mon activité**, **Médias** et **DLC**. Les informations disponibles dépendent du jeu et de la dernière synchronisation.
3. Pour une extension, choisissez **DLC** dans la bibliothèque. La fiche indique la possession et, quand Steam le fournit, le jeu de base requis. Le jeu de base sert à lancer le contenu.

![La fiche d’A Short Hike avec sa bannière, les évaluations Steam et les onglets du jeu](assets/tutoriels/fiche-jeu.webp)

</details>

<details>
<summary><strong>Consulter ses statistiques de jeu et de visionnage</strong></summary>

1. Cliquez sur l’icône **Statistiques personnelles** dans la barre du haut.
2. Ouvrez **Jeux vidéo** pour consulter **Vue d’ensemble**, **Temps de jeu**, **Succès** et **Bibliothèque**. Les relevés hebdomadaires et mensuels se constituent au fil des synchronisations Steam.
3. Dans les statistiques **Films et séries**, retrouvez votre suivi de visionnage, vos goûts, vos notes et votre activité.

![Le tableau de bord des statistiques de jeux, avec les filtres et les onglets dédiés au temps de jeu, aux succès et à la bibliothèque](assets/tutoriels/statistiques-jeux.webp)

</details>

### Accueil et données

<details>
<summary><strong>Personnaliser l’accueil et les œuvres à la une</strong></summary>

1. Cliquez sur **Personnaliser l’accueil** pour choisir les sections visibles et organiser vos collections épinglées.
2. Dans la bannière, ouvrez **Choisir la une**. Sélectionnez les œuvres, une bibliothèque ou les œuvres d’une collection.
3. Activez le mode aléatoire pour faire défiler la sélection. Une même œuvre revient après que les autres ont défilé.

![La fenêtre Personnaliser l’accueil avec les réglages À la une et l’aperçu en direct](assets/tutoriels/personnaliser-accueil.webp)

</details>

<details>
<summary><strong>Sauvegarder un profil ou exporter une collection</strong></summary>

1. Ouvrez **Paramètres → Données et sauvegardes → Créer et planifier**. Choisissez le contenu de la sauvegarde, puis cliquez sur **Sauvegarder maintenant** ou configurez la planification.
2. Retrouvez vos copies dans **Sauvegardes disponibles**. Cet écran permet de vérifier une copie ou de lancer sa restauration.
3. Pour changer de PC ou transférer une sélection, ouvrez **Importer / exporter** et choisissez **Profil complet** ou **Une ou plusieurs collections**. L’option des liens vidéo conserve les associations. Les fichiers vidéo restent sur le disque d’origine.

![L’onglet Créer et planifier, avec les réglages de sauvegarde manuelle et automatique](assets/tutoriels/sauvegardes.webp)

</details>

</details>

## Ce que NOVARIUM organise

| Bibliothèque | Fonctions principales |
| --- | --- |
| **Films** | Affiches, synopsis, distribution, notes, favoris, suivi, fichiers vidéo locaux et offres de streaming. |
| **Séries** | Saisons et épisodes, progression, distribution, notes et suivi des nouvelles saisons. |
| **Jeux vidéo** | Jeux et DLC, métadonnées Steam, synchronisation facultative, installations, captures, succès, statuts de jeu et statistiques. |
| **Romans** | Fiches de livres papier et numériques, couvertures, auteurs, sagas, possession et suivi de lecture. Imports Calibre, Goodreads, Babelio et métadonnées d’ebooks. |

Chaque profil dispose de son propre dossier de données et conserve ses collections, favoris et préférences. Les sauvegardes restent séparées et peuvent être restaurées depuis l’écran des profils. Une fois enregistrée, la bibliothèque est consultable hors ligne. La recherche de métadonnées, les visuels distants, les mises à jour et les synchronisations utilisent Internet. [Confidentialité](CONFIDENTIALITE.md) · [Conditions d’utilisation](MENTIONS_LEGALES.md)

## Nouveautés de la 0.54.0

- **Moins de romans à vérifier un par un.** L’import reconnaît mieux les titres numérotés et leurs auteurs. Acceptez les notices uniques en lot, comparez les éditions ambiguës et renommez les titres individuellement ou en groupe.
- **Un import que vous pouvez retrouver.** Continuez à utiliser Novarium pendant la recherche. Si vous avez supprimé le brouillon ou importé votre CSV hors ligne, retrouvez les fiches à compléter avec **Enrichir les romans sans notice**. Si Hardcover demande de patienter, les recherches différées reprennent automatiquement dès que le service répond.
- **Des sagas plus faciles à compléter.** Regroupez les tomes reconnus et choisissez les volumes manquants à ajouter comme non possédés.
- **Des fiches liées à Calibre.** L’ISBN confirmé dans Novarium est reporté dans Calibre. Vous pouvez aussi retirer les fiches de Novarium tout en conservant votre bibliothèque Calibre.

[Notes complètes de la 0.54.0](https://github.com/Light-x02/Novarium/releases/tag/v0.54.0) · [Correctif de la recherche groupée en 0.53.1](https://github.com/Light-x02/Novarium/releases/tag/v0.53.1)

<a id="nouveautés-de-la-0530"></a>

<details>
<summary><strong>Nouveautés de la 0.53.0</strong></summary>

- **Calibre et ebooks.** Importez les fiches et les couvertures d’une bibliothèque Calibre, avec ses sagas, ses genres personnalisés et ses étiquettes. Créez ou complétez aussi une fiche à partir d’un ebook.
- **Goodreads, Babelio et métadonnées.** Importez un CSV, choisissez vos sources et reprenez les lots interrompus. Le mode **Automatique** complète les champs manquants et permet de vérifier les correspondances incertaines.
- **Auteurs, sagas et lectures.** Retrouvez les romans d’un auteur, repérez le prochain tome à lire, filtrez les livres possédés ou sans couverture et suivez votre objectif annuel.
- **Traduction et quotas.** Choisissez **DeepL** ou **Google Traduction** pour les résumés. Dans **Quotas des API**, consultez l’utilisation de vos services et réglez vos limites.

[Notes complètes de la 0.53.0](https://github.com/Light-x02/Novarium/releases/tag/v0.53.0)

</details>

<details>
<summary><strong>Nouveautés de la 0.52.0</strong></summary>

- **Importer une liste de films et séries.** Dans **Paramètres → Importation → Films et séries**, collez le lien d’une liste publique TMDB ou Trakt. Choisissez le nom de la collection et la source des fiches (TMDB ou IMDb via OMDb). Le tri **Ordre personnel** retrouve l’ordre de la liste. L’import IMDb reste disponible à partir d’un fichier CSV.
- **Retrouver ses visionnages Trakt.** Ouvrez votre export ZIP et choisissez les collections, la liste à voir, les favoris, les notes ou l’historique. Un film vu avant son ajout à la bibliothèque retrouve son suivi. Réimporter le ZIP ajoute les nouveaux visionnages sans compter les précédents deux fois.
- **Agir sur plusieurs œuvres.** Sélectionnez une plage avec **Maj**, ou tous les résultats d’un filtre sur plusieurs pages. Vous pouvez notamment gérer leurs collections ou effacer leur historique de visionnage. Chaque profil peut désactiver sa corbeille. À la suppression d’une collection, ses œuvres sont conservées par défaut.
- **Choisir quoi regarder chez un acteur.** Triez sa filmographie TMDB par service de streaming. Le logo sur l’affiche indique le premier de vos services favoris qui propose l’œuvre en France.

[Notes complètes de la 0.52.0](https://github.com/Light-x02/Novarium/releases/tag/v0.52.0)

</details>

## Sources et crédits

**Films et séries** via TMDB et IMDb via OMDb. **Jeux** via Steam, avec IGDB en recherche complémentaire. **Romans** via la BnF, Google Books, Open Library et Hardcover, avec un mode automatique. **Traduction facultative des résumés** via DeepL ou Google Traduction. Les disponibilités en France reposent sur TMDB/JustWatch. Certains fournisseurs nécessitent vos propres identifiants API.

NOVARIUM utilise l’API TMDB et bénéficie des données et illustrations de fournisseurs tiers. Les marques et visuels appartiennent à leurs titulaires. La [page des crédits et composants tiers](TIERS.md) détaille leurs conditions et licences.

### Trakt

Novarium uses Trakt but is not endorsed or certified by Trakt.

## Aide et communauté

- Pour une question, consultez [Questions et aide](https://github.com/Light-x02/Novarium/discussions/categories/questions-et-aide).
- Pour une fonctionnalité, partagez votre proposition dans [Idées et suggestions](https://github.com/Light-x02/Novarium/discussions/categories/id%C3%A9es-et-suggestions).
- Pour un bug, [ouvrez un signalement](https://github.com/Light-x02/Novarium/issues/new) avec la version de NOVARIUM, la version de Windows et les étapes suivies. Anonymisez vos captures et gardez vos clés, jetons et sauvegardes privés.

Vous pouvez soutenir le développement depuis le lien **Soutenir NOVARIUM** dans l’application ou sur [Ko-fi](https://ko-fi.com/light_x02).

---

NOVARIUM · Créé par **Light_x02** · Logiciel propriétaire gratuit.

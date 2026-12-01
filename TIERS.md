# Crédits et composants tiers

NOVARIUM est propriétaire et gratuit. Il utilise des composants tiers qui conservent leurs propres licences. Les textes complets et l’inventaire des versions sont joints dans **`NOVARIUM/_internal/licenses/`** de l’archive distribuée ; ne pas retirer ce dossier.

L’inventaire précise les versions et licences des composants utilisés, notamment React, Motion, Lucide, Tailwind CSS, FastAPI, SQLAlchemy, Alembic, pywebview, Python, Pillow et pypdf. PyInstaller comporte une exception permettant de distribuer les applications assemblées sous leur propre licence ; cela ne modifie pas les obligations propres aux dépendances.

Les notices Python et Pillow couvrent également leurs composants natifs déclarés. Certifi est fourni sans modification sous MPL-2.0 ; les sources de la version précise figurant dans l’inventaire sont disponibles sur [PyPI](https://pypi.org/project/certifi/). Le SDK WebView2 conserve la notice Microsoft jointe ; le Runtime Evergreen est fourni séparément par Microsoft.

## Analyse des vidéos locales

FFprobe et trois bibliothèques FFmpeg sont fournis sous LGPL-2.1-or-later,
sans lecteur multimédia ni encodeur. Leurs sources exactes, la recette de
reconstruction et leurs licences sont incluses dans
`NOVARIUM/_internal/licenses/ffprobe/` de l’archive téléchargée, notamment
`FFmpeg-source.tar.gz`. Les bibliothèques restent remplaçables par une version
ABI compatible. [Projet FFmpeg et conditions](https://ffmpeg.org/legal.html).

## Services de métadonnées

- **TMDB** : NOVARIUM utilise l’API TMDB mais n’est ni approuvé ni certifié par TMDB. [Conditions](https://www.themoviedb.org/api-terms-of-use).
- **OMDb** : service indépendant fournissant des références et notes IMDb. Ce n’est pas l’API officielle IMDb. [Service et conditions](https://www.omdbapi.com/).
- **Trakt** fournit le contenu des listes publiques importées par lien. [Mention Trakt](README.md#trakt) · [Données échangées](CONFIDENTIALITE.md#import-de-listes-publiques-trakt).
- **Steam / Valve et éditeurs des jeux.** Métadonnées et illustrations du magasin. La connexion facultative à Steam permet de synchroniser les données prises en charge de votre bibliothèque. [Magasin Steam](https://store.steampowered.com/).
- **IGDB / Twitch.** Recherche complémentaire de jeux avec vos identifiants d’accès. [Documentation](https://api-docs.igdb.com/).
- **BnF, Google Books, Open Library et Hardcover** fournissent les notices bibliographiques. **Wikidata** peut fournir les informations d’une saga. [BnF](https://api.bnf.fr/fr/api-sru-catalogue-general) · [Google Books](https://developers.google.com/books) · [Open Library](https://openlibrary.org/developers/api) · [Hardcover](https://hardcover.app) · [Wikidata](https://www.wikidata.org/)
- **DeepL et Google Cloud Translation** proposent la traduction facultative des résumés avec votre propre accès. [Conditions DeepL](https://www.deepl.com/pro-license) · [Documentation Google Cloud Translation](https://cloud.google.com/translate/docs)
- **Calibre** gère la bibliothèque de livres numériques reliée à NOVARIUM. Son logo est crédité à Caleb Avery et Kamil Tatara. [Crédits de Calibre](https://calibre-ebook.com/about)
- **JustWatch** : données de disponibilités via TMDB, datées et distinctes des collections personnelles.

Les droits et restrictions d’utilisation des métadonnées et images restent applicables. Les téléchargements de NOVARIUM ne contiennent aucune bibliothèque personnelle. Les ressources graphiques de marque sont distinctes.

Les droits d’utilisation des services, leur éventuel coût et leurs quotas doivent être vérifiés pour chaque usage. Pour la diffusion publique ou un changement d’usage, le créateur doit confirmer les autorisations nécessaires ; la gratuité de NOVARIUM ne constitue pas à elle seule une autorisation de fournisseur.

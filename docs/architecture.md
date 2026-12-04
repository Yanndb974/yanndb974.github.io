# Architecture et décisions

## Constat initial (audit du 9 octobre 2026)

- Site Jekyll (thème *researcher*, GPL-3.0) publié par GitHub Pages en mode
  classique ; 4 pages en anglais ; aucune CI ; build impossible en local
  (ni `Gemfile` ni Ruby récent).
- Points forts conservés : typographie EB Garamond reprise du CV PDF, mise en
  page à colonne de dates, point rouge des événements à venir, HTML
  accessible (lien d'évitement, `aria-current`), mode sombre, aucun script.
- Problèmes corrigés : police chargée chez Google (transfert d'adresses IP,
  risque RGPD), aucun titre de page visible, ni `robots.txt` ni sitemap,
  « Resume » au lieu de « CV », aucune version française, pas de CSP.

## Décisions

| Décision | Raison | Alternative écartée |
|---|---|---|
| Rester sur Jekyll + GitHub Pages | site éditorial, déjà en ligne, gratuit ; un générateur statique suffit | migrer vers Astro ou Next : coût et risque sans gain pour un site de 9 pages |
| Bilingue sans plugin : `lang` + `ref` par page, libellés dans `_data/i18n.yml` | `jekyll-polyglot` n'est pas autorisé par GitHub Pages en mode classique | build par GitHub Actions : changerait le mode de déploiement |
| Anglais à la racine, français sous `/fr/` | conserve toutes les URL existantes (déjà indexées et partagées) | — |
| Police auto-hébergée, sous-ensemble latin (≈ 67 Ko) | plus aucune requête tierce ; le latin couvre le français | Google Fonts |
| CSP par `<meta>`, `script-src 'none'` | GitHub Pages n'envoie pas d'en-têtes personnalisés ; le site n'a besoin d'aucun script | — |
| `/resume/` redirigé vers `/cv/` | les anciens liens continuent de fonctionner | supprimer l'ancienne URL |
| Dépôt nommé `yanndb974.github.io` (27/11/2026) | GitHub Pages sert ce nom de dépôt à la racine du domaine : plus de `/site-yann-de-boisvilliers/` dans les adresses ; `robots.txt` et le sitemap deviennent lisibles par les moteurs | domaine personnel : payant, à renouveler, sans gain pour l'instant |
| Anciennes adresses `/site-yann-de-boisvilliers/…` redirigées page par page (`redirect_from`) | les liens déjà partagés (courriels, diapositives, moteurs) mènent à la bonne page ; les autres tombent sur la 404 bilingue, qui renvoie vers l'accueil, la recherche et le CV | les laisser casser |
| Encadrants cités avec un lien vers leur page (`_data/people.yml`) | le lecteur situe les encadrements ; une seule source pour chaque lien | liens écrits à la main dans chaque page |
| Pas d'onglet Publications ni Carnet | aucune publication évaluée ni stratégie éditoriale à ce jour : un onglet vide nuit à la crédibilité | à ouvrir dès la première publication |
| Laudisigram absent pour l'instant | n'est pas encore en ligne ; à présenter sur la page Recherche le jour de sa mise en ligne | — |

## Parcours et hypothèses UX

| Choix | Hypothèse | Mécanisme | Comment l'évaluer |
|---|---|---|---|
| Titre de page visible, petit, au-dessus de la phrase d'ouverture | on sait plus vite où l'on est sans perdre la phrase clé | repérage immédiat, plutôt que de déduire la page de l'onglet actif | test de 5 secondes : « sur quelle page êtes-vous ? » |
| Fiche « Laudisi » en lignes (chaînes, traitements, depuis, code) | un évaluateur juge plus vite le sérieux du projet avec des faits vérifiables qu'avec un paragraphe | lecture en diagonale, crédibilité fondée sur des faits vérifiables | temps pour retrouver la taille du corpus |
| ~~Trois liens sous l'introduction (Recherche, CV, courriel)~~ retirés le 27/11/2026 | ils répétaient le menu et le pied de page ; l'accueil gagne en sobriété | moins d'éléments à lire avant les actualités | — |
| Pas de menu « hamburger » sur mobile | quatre entrées tiennent sur une ligne ; les cacher coûte un geste de plus | reconnaissance plutôt que rappel | vérifié à 375 px |
| CV : téléchargement en tête de page | le comité veut souvent le PDF, pas la page | action principale visible tout de suite | — |

Ce sont des hypothèses, non des faits établis. Aucune mesure d'audience
n'est en place (choix de confidentialité).

## Objectifs de qualité

| Objectif | Cible | État au 09/10/2026 |
|---|---|---|
| Build de production | sans erreur | ✅ local (Jekyll 3.10, github-pages 232) |
| Liens internes | 0 cassé | ✅ html-proofer : 17 liens, 9 fichiers |
| Débordement horizontal à 375 px | aucun | ✅ vérifié sur Recherche, CV (FR) |
| Contraste du texte secondaire | ≥ 4,5:1 (WCAG AA) | ✅ 4,84:1 (clair), 6,91:1 (sombre) |
| Titres | un `h1` par page, ordre logique | ✅ 9 pages |
| Requêtes tierces | 0 | ✅ |
| Lighthouse / Core Web Vitals | ≥ 95 | ⏳ non mesuré, à faire sur la version en ligne |
| Lecteur d'écran (VoiceOver) | parcours complet | ⏳ contrôle manuel à faire |

## Refonte du 27 novembre 2026

- Adresse : le dépôt passe de `site-yann-de-boisvilliers` à
  `yanndb974.github.io` ; `baseurl` vide ; anciennes adresses redirigées.
- Contenu aligné sur le CV du 24/11 : l'Observatoire couvre quatre chaînes
  nationales et dix-sept antennes régionales, avec des séries comparables
  entre chaînes depuis octobre 2026 ; le mémoire de M2 porte sur la
  ressemblance entre médias d'information. Le « premier corpus » de mars 2026
  n'est plus cité.
- La page Recherche présente d'abord les questions (mémoires), puis
  l'instrument ; les traitements techniques tiennent en une ligne.
- Compétences reprises du CV (analyse de contenu assistée par ordinateur,
  statistique, codage manuel).

## Relecture du CV, 4 décembre 2026

- Plus de point rouge ni de mention « à venir » : le site n'est construit
  qu'au push, la mention restait affichée après la date. Les dates exactes
  suffisent ; les actualités sont formulées de façon neutre.
- Recherche et accueil partent du débat (homogénéisation de la sélection,
  divergence de la parole) ; les chaînes françaises sont le cas étudié.
- « Master’s theses » / « Mémoires de master » ; épreuve du mémoire de M2
  sur novembre 2026-janvier 2027 ; détail des statistiques retiré du CV.

## Limites connues

- La limite de l'ancienne page de projet (`robots.txt` ignoré hors de la
  racine du domaine) est levée depuis le changement de nom du dépôt.
- En-têtes HTTP non configurables (voir `SECURITY.md`).

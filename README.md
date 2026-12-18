# Ma bibliothèque en ligne

Site gratuit, léger et sans publicité, fait avec Hugo et hébergé sur GitHub Pages.
Fonctions : liste des textes, classement par auteur·e et par sujet, recherche, derniers ajouts, flux RSS, mode sombre automatique.

## Mettre le site en ligne (une seule fois)

1. Créez un compte gratuit sur https://github.com
2. Cliquez sur **New repository**, nommez-le `bibliotheque` (ou autre), laissez-le **Public**, validez.
3. Dans le dépôt, cliquez sur **uploading an existing file** et glissez-y **tout le contenu** de ce dossier (y compris le dossier caché `.github`). Si votre navigateur n'envoie pas `.github`, créez le fichier à la main : **Add file → Create new file**, nom `.github/workflows/hugo.yml`, puis collez le contenu du fichier fourni.
4. Cliquez sur **Commit changes**.
5. Allez dans **Settings → Pages**, et sous **Source** choisissez **GitHub Actions**.
6. Ouvrez l'onglet **Actions** : attendez la coche verte (1 à 3 minutes). Votre site est alors à l'adresse `https://VOTRE-NOM.github.io/bibliotheque/`.

## Ajouter un texte

Dans le dépôt, ouvrez le dossier `content/textes/`, puis **Add file → Create new file**. Nommez-le par exemple `mon-texte.md` et écrivez :

    ---
    title: "Titre du texte"
    date: 2026-12-18
    auteurs: ["Prénom Nom"]
    sujets: ["Économie politique"]
    source: "D'où vient le texte"
    ---

    Le texte commence ici, en Markdown.

Validez avec **Commit changes** : le site se met à jour tout seul en quelques minutes. Les pages d'auteur·e et de sujet se créent automatiquement. Écrivez toujours un nom d'auteur·e de la même façon pour que ses textes soient regroupés.

## Ajouter un·e auteur·e à la liste

Ouvrez `data/auteurs.yaml` et ajoutez un bloc de la même forme (nom, dates, note). L'auteur·e apparaît alors sur la page « Auteur·e·s », même sans texte. Pour rattacher un texte, écrivez le nom exactement pareil dans `auteurs: ["Karl Marx"]`.

## Personnaliser

- `hugo.toml` : titre du site, description, menu.
- `content/_index.md` : texte de la page d'accueil.
- `static/css/style.css` : couleurs et mise en page.

## Droits d'auteur

Ne publiez que des textes libres de droits ou dont vous avez l'autorisation. Attention : une traduction peut être protégée même si le texte original est dans le domaine public.

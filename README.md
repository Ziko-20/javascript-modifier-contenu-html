# Modifier le contenu

Petite application JavaScript qui permet de **modifier dynamiquement le contenu** d'une page web (titre et description) en cliquant sur des boutons.

## Aperçu

La page contient :

- un titre : « Bonjour ! » ;
- un paragraphe de description : « Ceci est le contenu initial. » ;
- deux boutons : **Changer le titre** et **Changer le texte**.

## Fonctionnalités

- Bouton **Changer le titre** : remplace le texte du titre par « BIENVENUE !!!!!!!!!!!!! » et le passe en bleu.
- Bouton **Changer le texte** : remplace le texte de la description par un nouveau contenu.

## Structure du projet

```
.
├── index.html   # Structure de la page (titre, description, boutons)
├── script.js    # Logique JavaScript (fonctions changerTitre() et changerDescription())
└── README.md
```

## Technologies utilisées

- HTML5
- JavaScript (vanilla), manipulation du DOM

## Fonctionnement du code

| Élément | Rôle |
| --- | --- |
| `changerTitre()` | Récupère l'élément `#titre`, applique `style.color = "blue"` et modifie son texte avec `innerText`. |
| `changerDescription()` | Récupère l'élément `#description` et modifie son texte avec `innerText`. |

Les boutons du fichier HTML appellent ces fonctions via l'attribut `onclick`.

## Auteur

**Zakaria Lemchaouri**

- GitHub : [Ziko-20](https://github.com/Ziko-20)
- Portfolio : [portfolio-zakaria-lemchaouri.vercel.app](https://portfolio-zakaria-lemchaouri.vercel.app)
- LinkedIn : [zakaria-lemchaouri](https://linkedin.com/in/zakaria-lemchaouri)

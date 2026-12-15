# Klivio – Version Tailwind CSS
 
Page d'accueil de **Klivio**, une plateforme de formations en ligne sur le développement personnel (prise de parole, gestion du stress, gestion du temps, leadership…).
 
Cette version est une intégration réalisée avec **Tailwind CSS**, avec une identité visuelle repensée (palette claire, coins arrondis, ombres, police de titre).
 
---
 
## 🔗 Voir le site en ligne
 
👉 **https://lemettre-clement.github.io/Klivio-Tailwind/**
 
---
 
## 🧩 Sections de la page
 
- **Header** : logo, lien vers les formations, barre de recherche, boutons Connexion / Inscription, menu burger sur mobile
- **Hero** : titre principal, slogan et bouton d'appel à l'action
- **Formations populaires** et **formations récentes** : cartes avec prix, formateur, note et description
- **Avis clients** : témoignages avec photo et note
- **Les avantages Klivio**
- **Créez vos formations avec Klivio** : section dédiée aux formateurs
- **À propos de Klivio**
- **Formulaire de contact**
- **Footer** : mentions légales, coordonnées, réseaux sociaux
 
---
 
## 📁 Structure
 
```
.
├── src/                  # Images et icônes du site
├── index.html            # Structure de la page et classes Tailwind
├── tailwind.config.js    # Couleurs et police personnalisées
└── README.md
```
 
---
 
## 🛠️ Technologies
 
- HTML5
- **Tailwind CSS** (via CDN) avec configuration personnalisée
- Police **Luckiest Guy** via Google Fonts
- Icônes en SVG
- Déploiement avec **GitHub Pages**
 
---
 
## 🎨 Configuration Tailwind
 
Les couleurs et la police sont définies dans `tailwind.config.js` :
 
| Nom | Valeur | Utilisation |
|---|---|---|
| `primary` | `#FAF8F5` | fond principal, texte sur fond foncé |
| `secondary` | `#FFFFFF` | texte de certains boutons |
| `tertiary` | `#F2EDE4` | voile sur l'image du hero, séparateurs |
| `fontprimary` | `#1E3A4C` | texte principal, fonds foncés, boutons |
| `font-font` | Luckiest Guy | police du site |
 
Elles s'utilisent comme n'importe quelle classe Tailwind : `bg-primary`, `text-fontprimary`, `border-tertiary`, `bg-tertiary/90`…
 
---
 
## ✅ Bonnes pratiques appliquées
 
**HTML et SEO**
- Balises sémantiques : `header`, `nav`, `main`, `section`, `footer`
- Hiérarchie des titres respectée (`h1` → `h2` → `h3`)
- Attribut `alt` sur toutes les images
- Balises `<title>` et `<meta name="description">` renseignées
 
**CSS**
- Aucun fichier CSS ni style inline : tout le style passe par les classes utilitaires Tailwind
- Mise en page avec Flexbox
- Couleurs et typographie cohérentes, définies une seule fois dans `tailwind.config.js`
 
**Responsive**
- Approche mobile first : les classes sans préfixe s'appliquent au mobile, le préfixe `lg:` à partir de 1024 px
- Menu burger sur petits écrans, réalisé en HTML avec `<details>` (sans JavaScript)
- Cartes et sections empilées sur mobile, en colonnes sur desktop
 
**Accessibilité**
- Contraste du texte principal (`#1E3A4C` sur `#FAF8F5`) de 11,2:1
- Champs du formulaire et de recherche avec `aria-label`
 
---
 
## ▶️ Lancer le projet en local
 
Aucune installation nécessaire : il suffit d'ouvrir `index.html` dans un navigateur.
Une connexion internet est requise pour charger Tailwind et la police Google Fonts.
 
---
 
## 👤 Auteur
 
**Clément Lemettre** – Epitech
 
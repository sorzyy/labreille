# 🚀 Guide de Déploiement - La Breille-les-Pins

## 📦 Structure du projet

```
code/
├── index.html              # Page d'accueil
├── css/
│   ├── style.css          # Styles originaux
│   └── style-enhanced.css # Styles optimisés (utiliser celui-ci)
├── pages/                 # Pages internes
│   ├── actualites.html
│   ├── services.html
│   ├── histoire.html
│   └── contact.html
├── js/                    # Scripts JavaScript
├── images/                # Images (à optimiser avant déploiement)
└── DEPLOY.md             # Ce fichier
```

## 🌐 Option 1 : Déploiement statique simple (Recommandé)

### Sur Netlify (Gratuit)
1. Créer un compte sur https://www.netlify.com
2. Glisser-déposer le dossier `code/` dans l'interface
3. Le site est live instantanément !

### Sur Vercel (Gratuit)
```bash
npm i -g vercel
vercel --prod
```

### Sur Cloudflare Pages (Gratuit)
1. Aller sur https://pages.cloudflare.com
2. Connecter le repo Git ou uploader le ZIP
3. Build command : `exit 0` (pas de build nécessaire)
4. Deploy !

## 🔧 Option 2 : Déploiement avec optimisation

### Prérequis
```bash
# Vérifier que tout est en place
cd /mnt/bigdata/agent-duo-projects/duo-0316-1214/code
ls -la
```

### Optimisation des images (si nouvelles images)
```bash
# Convertir en WebP pour de meilleures performances
# Utiliser : https://squoosh.app/ ou https://imageoptim.com/
```

### Minification CSS/JS (Optionnel)
```bash
# Si vous avez Node.js installé
npm install -g clean-css-cli uglify-js

# Minifier CSS
cleancss -o css/style.min.css css/style-enhanced.css

# Minifier JS (si vous avez des fichiers JS custom)
# uglifyjs js/main.js -o js/main.min.js
```

## 📋 Checklist avant déploiement

- [ ] Remplacer les images Unsplash par des photos réelles de la commune
- [ ] Vérifier tous les liens internes (../, ./)
- [ ] Tester sur mobile (Chrome DevTools)
- [ ] Vérifier le formulaire de contact (besoin d'un backend)
- [ ] Ajouter Google Analytics (optionnel)
- [ ] Configurer un domaine personnalisé (optionnel)

## 🔗 URLs importantes à mettre à jour

Dans `index.html` et toutes les pages :
- Remplacer `https://accent-rail-passion-surplus.trycloudflare.com` par votre domaine
- Vérifier les liens relatifs : `pages/actualites.html` → doivent rester relatifs

## 📧 Configuration du formulaire de contact

Le formulaire actuel utilise `alert()` (démo). Pour production :

### Option A : Formspree (Gratuit)
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

### Option B : Netlify Forms
Ajouter `netlify` attribut :
```html
<form name="contact" netlify>
```

### Option C : Backend custom
Voir dossier `api/` pour exemple Node.js/PHP

## 🗺️ Configuration Google Maps

Dans `pages/contact.html`, remplacer l'iframe par vos vraies coordonnées :
```html
<iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d...">
```

Générer ici : https://www.google.com/maps/embed

## 🔒 SEO - Métadonnées à compléter

Dans chaque page `<head>` :
```html
<title>La Breille-les-Pins | [Titre de la page]</title>
<meta name="description" content="[Description unique pour chaque page]">
<meta name="keywords" content="La Breille-les-Pins, Maine-et-Loire, commune, [mots-clés spécifiques]">

<!-- Open Graph pour Facebook -->
<meta property="og:title" content="...">
<meta property="og:description" content="...">
<meta property="og:image" content="https://votredomaine.com/images/og-image.jpg">

<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image">
```

## 📊 Analytics (Optionnel)

Ajouter dans le `<head>` :
```html
<!-- Google Analytics 4 -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

## 🆘 Support

Problèmes courants :
- **Liens cassés** : Vérifier les chemins relatifs (`./` vs `../`)
- **CSS non chargé** : Vérifier que `style-enhanced.css` est bien référencé
- **Images manquantes** : Vérifier que les images sont bien uploadées

---

**Dernière mise à jour** : 16/03/2025
**Version** : 5.0 - Production Ready
# Guide de déploiement rapide

## 1) Front-end (statique)
- Héberge sur Netlify, Vercel ou Firebase Hosting.

## 2) Server Node.js (Stripe)
- Déployez /server/server_example.js sur Render/Heroku.
- Configurer variables d'environnement STRIPE_SECRET_KEY, SMTP_...

## 3) Firebase
- Importez products.json to Firestore collection 'products' if desired.

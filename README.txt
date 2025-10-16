
Bois Ivoire — Pack complet (A à H)
Contenu du ZIP:
- index.html, about.html, shop.html : front-end moderne (TailwindCSS)
- assets/main_full.js : logique complète du site (produits, panier, checkout flows)
- assets/products.json : produits (chevrons, planches, bois de cadre) — modifiez les prix
- admin/index.html : tableau de bord local pour éditer produits (télécharger products.json modifié)
- server/server_example.js : Node/Express sample pour Stripe Checkout + envoi email via SMTP (nodemailer)
- firebase/* : firebase.json et règles Firestore (exemple)
- docs/* : privacy, terms, faq pages
- images/* : placeholder files (remplacez par vraies images)
- README.txt (ce fichier) + guide_deploy.md

Instructions rapides — à lire avant déploiement:
1) Remplacer les fichiers images dans /images par vos propres photos (hero.jpg, chevrons.jpg, planches.jpg, cadre.jpg).
2) Mettez à jour prices/labels dans assets/products.json.
3) Déployer front-end:
   - Option simple: héberger les fichiers statiques sur Netlify / Vercel / Firebase Hosting.
   - Option Firebase: init project, copy files to public/, deploy with `firebase deploy`.
4) Paiement Stripe (A — intégration complète):
   - Créez un compte Stripe et récupérez la clé secrète (STRIPE_SECRET_KEY).
   - Déployez le dossier /server (Node) sur un serveur (Render, Heroku, Railway) et définissez les variables d'environnement.
   - Le front-end appelle POST /server/create-checkout-session avec { order } pour créer une session Stripe.
   - Consultez server/server_example.js pour la logique de conversion FCFA->USD et création de session.
5) Envoi e-mail automatique (B):
   - Le server_example.js utilise nodemailer pour envoyer un email d'alerte au moment de la commande.
   - Configurez SMTP_HOST, SMTP_USER, SMTP_PASS, FROM_EMAIL, ADMIN_EMAIL.
   - Alternativement, utilisez EmailJS or Formspree: remplacez la partie send/email par leurs API dans assets/main_full.js.
6) Firebase (C):
   - Vous pouvez migrer products.json to Firestore collection 'products' and use Firebase SDK in assets to read/write in real time.
   - firebase/firestore.rules contient des règles exemple.
7) Design & pages (D, E):
   - Pages incluses: about.html, docs/privacy.html, docs/terms.html, docs/faq.html.
   - Modifiez les textes et la palette Tailwind dans les fichiers HTML selon vos goûts.
8) Admin (F):
   - admin/index.html fournit un panneau simple: téléchargez le products.json modifié pour appliquer.
   - Pour produire un admin complet, connectez admin to Firestore (auth) and implement CRUD server-side.
9) Images (G):
   - Placez vos images dans /images et gardez les mêmes noms (hero.jpg, chevrons.jpg, planches.jpg, cadre.jpg).
10) Autres (H):
   - Ce pack est livré prêt pour test local. Plusieurs fonctions (Stripe, Firebase, SMTP) nécessitent des clés et un serveur.
   - Lisez server/README et guide_deploy.md pour instructions pas-à-pas.

Guide rapide de déploiement (guide_deploy.md):
- Netlify: glissez & déposez le dossier public (le contenu du ZIP).
- Firebase Hosting: place files in public/ and run firebase deploy.
- Node server: npm install && export env vars && node server_example.js

Support:
Si tu veux, je peux:
- Préparer et configurer le serveur Node.js (fichiers .env exemples) dans le ZIP.
- Générer le code Firebase Functions prêt à deploy (je l'ai inclus en base).
- Personnaliser le design (couleurs, logo) si tu fournis un logo ou des images.

Indique moi si tu veux que j'inclue aussi une version prête à déployer sur Firebase Functions / Hosting combinés et je l'ajoute.

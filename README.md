# Wouash (Static site + Email backend)

Ce bundle contient :
- `index.html` : votre landing avec formulaire + reCAPTCHA v3 (client)
- `api/reservation.js` : fonction serverless (Vercel) qui vérifie reCAPTCHA et envoie l'email via **Brevo SMTP**
- `netlify/functions/reservation.js` : équivalent pour **Netlify**
- `package.json` : dépendances (nodemailer)
- `.env.example` : variables d'environnement à renseigner
- `vercel.json` : config Vercel facultative

## Déploiement sur **Vercel** (recommandé)
1. Importez ce dossier dans un repo Git (GitHub/GitLab) puis **Vercel → New Project**.
2. Dans **Project Settings → Environment Variables**, ajoutez :  
   - `RECAPTCHA_SECRET` (clé secrète Google reCAPTCHA v3)  
   - `RECAPTCHA_MIN_SCORE` (0.5)  
   - `BREVO_USERNAME` (email de connexion Brevo)  
   - `BREVO_SMTP_KEY` (clé SMTP générée dans Brevo → SMTP & API)  
   - `FROM_EMAIL` = `hello@wouash.fr`  
   - `TO_EMAIL` = `hello@wouash.fr`  
   - `SITE_URL` = `https://wouash.fr` (optionnel)
3. Déployez. Le formulaire poste sur `/api/reservation`.

## Déploiement **Netlify**
1. Placez `netlify/functions/reservation.js` dans votre repo.  
2. Netlify détecte les fonctions (ou précisez le chemin dans Paramètres).  
3. Variables d'environnement identiques à Vercel.  
4. Modifiez dans `index.html` l'URL de `fetch` en `/.netlify/functions/reservation` si vous ne mappez pas de redirect.

## Remarques sécurité
- Le champ honeypot `website` est présent côté client et vérifié côté serveur.
- reCAPTCHA v3 est vérifié côté serveur avec un score mini (par défaut 0.5).
- Pas de stockage en base par défaut (PII non conservées). Si besoin, ajoutez une DB sécurisée.

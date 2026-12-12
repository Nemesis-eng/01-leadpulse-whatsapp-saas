# LeadPulse — Moteur SaaS d'Acquisition, Qualification WhatsApp & Pilotage Mobile

**LeadPulse** est un prototype de mini-SaaS combinant automatisation (`n8n` + WhatsApp Business), backend (`Node.js` + `PostgreSQL`) et tableau de bord **Mobile-First / PWA** pour permettre aux dirigeants et équipes commerciales de suivre et traiter leurs prospects qualifiés depuis un téléphone ou un ordinateur.

## Problème business
Dans de nombreuses PME (immobilier, cliniques, écoles, commerce, services B2B), les campagnes publicitaires génèrent des contacts qui se refroidissent faute de réactivité, sans qualification préalable ni vision claire de ce qui convertit réellement. Le dirigeant manque souvent d'un outil simple, accessible sur mobile, pour savoir où en est son pipeline sans fouiller dans plusieurs onglets ou tableurs.

## Architecture globale
1. **Acquisition & Qualification (`n8n` + WhatsApp Business API)** : réception du prospect, prise de contact rapide, collecte des critères clés (besoin, budget, urgence), attribution d'un score (`Chaud`, `Tiède`, `Froid`) et envoi des données vers l'API.
2. **Stockage & Métriques (`Node.js` + `PostgreSQL`)** : centralisation des prospects, campagnes et interactions ; calcul des indicateurs clés.
3. **Dashboard Mobile-First / PWA (`HTML5` + `Tailwind CSS` + `JS` + `Chart.js`)** : lecture rapide des KPIs sur smartphone, accès direct aux leads chauds (appel / WhatsApp), graphiques de conversion et simulateur de lead pour démonstration.

## Structure du dépôt
- `README.md` : présentation du produit, architecture et prise en main
- `docs/business-case.md` : analyse métier, cibles, KPIs et modèle économique
- `automation-n8n/` : workflow de qualification (données et clés anonymisées)
- `backend/` : schéma SQL, script de données de démonstration et API Node.js
- `dashboard-frontend/` : interface responsive & PWA

## Démarrage rapide (mode démo)
1. Configurer la base de données avec `backend/schema.sql` et charger les données fictives via `backend/seed_demo_data.js`.
2. Lancer le serveur API (`backend/server.js`) et renseigner les variables d'environnement dans un fichier `.env` (non versionné).
3. Ouvrir le dashboard sur ordinateur ou mobile et utiliser le bouton de simulation pour tester le flux de bout en bout.

## Sécurité et confidentialité
Aucune clé API, jeton d'accès ou donnée personnelle réelle n'est incluse dans ce dépôt. Les exemples utilisent des données fictives à des fins de démonstration.

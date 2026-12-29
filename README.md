
# AutoPart Pro — déploiement gratuit sur GitHub Pages

Votre application est un **fichier unique** (`index.html`) : aucune base de données, aucun serveur, aucun build.
GitHub Pages l'héberge **gratuitement et sans limite de crédits** (contrairement à Netlify).

---

## 1. Mettre l'app en ligne sur GitHub Pages (5 minutes)

1. **Créez un compte** sur [github.com](https://github.com) (gratuit) si ce n'est pas déjà fait.
2. **Créez un dépôt** : bouton **« + »** (en haut à droite) → **New repository**.
   - Nom : `autopart-pro` (ou autre)
   - Visibilité : **Public** (obligatoire pour Pages gratuit)
   - Cochez « Add a README file » (pratique) → **Create repository**
3. **Envoyez l'application** : bouton **Add file → Upload files**, glissez-déposez le fichier
   `index.html` de ce dossier, puis **Commit changes**.
4. **Activez Pages** : onglet **Settings** → **Pages** (menu de gauche) →
   « Branch » : choisissez **main** et **/(root)** → **Save**.
5. Attendez 1 à 2 minutes : votre app est en ligne sur
   **`https://<votre-compte>.github.io/autopart-pro/`**
   (l'adresse exacte s'affiche dans Settings → Pages).

### Mettre à jour l'app plus tard
- **Méthode simple** : Add file → Upload files → remplacez `index.html` → Commit. C'est tout.
- **Méthode Git** (si vous installez Git) :
  ```bash
  git clone https://github.com/<votre-compte>/autopart-pro.git
  # remplacez index.html par la nouvelle version
  git add index.html && git commit -m "Mise à jour" && git push
  ```

## 2. Activer l'assistant IA réel (optionnel, gratuit)

Sans configuration, le chat utilise le **moteur de règles local** (hors-ligne, déjà complet).
Pour des réponses libres en langage naturel, branchez une vraie IA :

1. **Obtenez une clé gratuite** (au choix) :
   - **Groq** (recommandé) : [console.groq.com](https://console.groq.com) → connexion →
     **API Keys** → **Create API Key** → copiez la clé (`gsk_…`). Gratuit, sans carte bancaire,
     soumis à des quotas par modèle.
   - **OpenRouter** : [openrouter.ai](https://openrouter.ai) → **Keys** → créez une clé
     (`sk-or-…`). Les modèles marqués « free » sont gratuits (ex. alias `openrouter/free`).
2. **Dans l'app** : menu **⚙️ Réglages & IA** → carte **« 🤖 Assistant IA réel »** :
   - Fournisseur : **Groq** (ou OpenRouter) — l'endpoint et le modèle se remplissent automatiquement
   - Collez votre **clé API**
   - **💾 Enregistrer** puis **🔌 Tester l'IA**
   - Cochez **« Activer l'IA dans le chat »** → les questions du chat passent par le vrai modèle,
     avec le catalogue et les prix de votre boutique injectés dans le contexte.
3. En cas d'échec (clé invalide, quota atteint, réseau coupé), le chat **bascule
   automatiquement** sur le moteur de règles local : vous avez toujours une réponse.

**Sécurité** : la clé reste dans le `localStorage` de *votre* navigateur, elle n'est jamais
envoyée ailleurs qu'au fournisseur choisi. N'utilisez pas cette clé sur un ordinateur partagé.

## 3. Résilier Netlify (arrêter la consommation de crédits)

L'app GitHub Pages remplace le site Netlify. Une fois la nouvelle URL vérifiée :
Netlify → sélectionnez le site → **Site configuration** → **Delete site** (en bas de page).
Pensez à mettre à jour le lien que vous communiquez à vos clients.

## 4. Fonctionnalités embarquées dans cette version (v4.5.0)

- **Identification véhicule renforcée** :
  - VIN en bloc (`WVWZZZ1K4FW000123`) **et en groupes séparés** (`WVW ZZZ 1K4 FW0 00123`, carte grise/PDF/mail)
  - VIN et plaque tapés **dans le chat de l'assistant** : réponse immédiate, même quand l'IA est activée — véhicule du fichier clients reconnu et chargé en 1 clic, plaque inconnue = fiche partielle (année SIV estimée, département FNI), avertissement si lettres I/O/Q saisies (impossibles sur une plaque française)
  - VIN (NHTSA vPIC officielle + cache 30 j + correction de la clé ISO 3779 en 1 clic), plaque SIV/FNI, sélection manuelle pré-remplie depuis le VIN
- Assistant : moteur de règles local enrichi (29 diagnostics + blocs Contrôle / Coût / Gravité,
  44 questions d'entretien et services, codes OBD) **+ IA réelle optionnelle**
- Chat sans cartes de pièces (réponses texte uniquement, catalogue dans son module dédié)
- Catalogue/stock, CRM, devis & commandes, vues éclatées — données stockées sur l'appareil

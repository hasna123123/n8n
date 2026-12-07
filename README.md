# Générateur automatique de QCM à partir d'un cours (n8n + Gemini)

Dépôt d'un cours PDF dans un formulaire, génération de QCM par IA (Gemini), contrôles automatiques,
**relecture humaine**, puis export (Moodle GIFT, CSV, quiz HTML interactif, Markdown, JSON).

![Architecture](schema_architecture.png)

## 1. Contenu du dossier

| Fichier | Rôle |
|---|---|
| `workflow_qcm_n8n.json` | Le workflow n8n exporté (à importer) |
| `schema_architecture.png` | Schéma : déclencheur, traitement, IA, intégrations, résultat |
| `REGISTRE_CREDENTIALS.md` | Services, identifiants, droits, variables, étapes de création |
| `TEST_TRANSFERABILITE.md` | Protocole et grille du test avec un ami |
| `docker-compose.yml` | Environnement n8n reproductible (option Docker) |

## 2. Environnement technique

| Élément | Valeur |
|---|---|
| Outil d'automatisation | n8n **2.x** (workflow construit pour la version 2.x ; dernière version npm au 07/12/2026 : 2.50.7) |
| Installation | **Docker** (recommandé : `docker compose up -d`) ou **Node.js 22** + `npx n8n` |
| Système | Windows 10/11, macOS ou Linux ; navigateur récent |
| Réseau | Accès Internet vers `generativelanguage.googleapis.com` (et `api.telegram.org` si Telegram) |
| Python | **Non requis** (toute la logique est dans les nœuds n8n) |

> Remplacez `latest` dans `docker-compose.yml` par la version exacte avec laquelle vous avez testé le workflow.

## 3. Dépendances

- **n8n** (nœuds natifs uniquement : Form Trigger, Extract From File, Set, Code, Loop Over Items, HTTP Request, Wait, If, Telegram, No Operation). Aucun nœud communautaire à installer.
- **Compte Google AI Studio** (clé API Gemini, palier gratuit).
- **Telegram** (optionnel) : un bot créé avec @BotFather.
- **Un PDF avec texte sélectionnable** (les PDF scannés ne sont pas gérés : pas d'OCR).

## 4. Installation (≈ 10 minutes)

1. **Lancer n8n**
   - Docker : `docker compose up -d`, puis ouvrir http://localhost:5678 et créer le compte propriétaire.
   - ou Node.js : `npx n8n`, puis http://localhost:5678.
2. **Créer l'identifiant Gemini** : voir `REGISTRE_CREDENTIALS.md` (section 1).
3. **Importer le workflow** : menu « ⋯ » > *Import from file* > `workflow_qcm_n8n.json`.
4. **Relier l'identifiant** : ouvrir les nœuds « Gemini — modèle principal » et « Gemini — modèle de secours », choisir *Gemini API Key* dans *Credential*.
5. **Ajuster la configuration** : ouvrir le nœud **Configuration** (modèle, nombre de QCM par extrait, etc. : voir le registre).
6. (Optionnel) **Telegram** : créer l'identifiant, mettre `telegramActif` à `true` et renseigner `telegramChatId`.

## 5. Utilisation

1. Cliquer sur **Execute workflow** : ouvrir l'URL de test du nœud *Formulaire — dépôt du cours* (bouton « Test URL »).
2. Déposer le PDF du cours et valider. Le workflow génère les QCM (compter ~5 s par extrait).
3. **Relecture** : le workflow s'arrête sur le nœud *Relecture humaine (formulaire)*. Ouvrez l'URL du formulaire
   (affichée dans le panneau du nœud, ou envoyée par Telegram), lisez les QCM, saisissez les **numéros à rejeter**
   (ex. `2, 5`) ou laissez vide, puis envoyez.
4. **Résultat** : le nœud *Générer les exports* produit 5 fichiers (onglet *Binary* du nœud, ou reçus sur Telegram).
   Le fichier `.html` s'ouvre dans un navigateur ; le fichier `.gift` s'importe dans Moodle
   (*Banque de questions > Importer > GIFT*).

## 6. Ce que fait chaque étape

| Étape | Nœud(s) | IA ? |
|---|---|---|
| Dépôt du cours | Form Trigger | non |
| Extraction du texte | Extract From File | non |
| Configuration | Set | non |
| Nettoyage et découpage | Code | non (règles) |
| Génération des QCM | HTTP Request vers Gemini (JSON structuré), réessais + modèle de secours | **oui** |
| Contrôles automatiques | Code (4 options, 1 bonne réponse, extrait source présent dans le cours) | non (règles) |
| Relecture humaine | Wait (formulaire) | non |
| Exports | Code, Telegram (optionnel) | non |

## 7. Limites connues

- PDF scanné : arrêt avec un message d'erreur explicite (pas d'OCR).
- Les schémas, images et formules du cours ne sont pas lus.
- Les contrôles automatiques vérifient la **forme** et la présence de l'extrait source, pas la qualité pédagogique :
  d'où l'étape de relecture humaine.
- Les distracteurs peuvent rester faibles ; la qualité dépend du cours et du modèle.
- Palier gratuit Gemini : quotas limités et indisponibilités ponctuelles (erreur 503) gérées par réessais et modèle de secours.
  Sur le palier gratuit, Google peut utiliser les données envoyées : ne pas déposer de cours confidentiels.
- L'import des exports Moodle n'a pas été testé sur une vraie plateforme.

## 8. Problèmes fréquents

| Symptôme | Cause probable | Solution |
|---|---|---|
| « Credentials not set » sur un nœud Gemini | Identifiant non relié après l'import | Sélectionner *Gemini API Key* dans le nœud |
| Erreur 400/403 de Gemini | Clé invalide, ou nom de modèle inexistant | Vérifier la clé ; corriger `modele` / `modeleSecours` dans *Configuration* |
| Erreur 429 | Quota gratuit atteint | Attendre ; réduire `maxChunks` ou `qcmParChunk` |
| « Aucun texte extrait » | PDF scanné ou protégé | Utiliser un PDF avec texte sélectionnable |
| « Aucun extrait exploitable » | Extraits trop courts ou sections exclues | Baisser `minCaracteres` ; vider `sectionsExclues` |
| Le workflow reste « en attente » | Normal : il attend la relecture humaine | Ouvrir le formulaire de relecture |
| Telegram : « chat not found » | `telegramChatId` incorrect, ou le bot n'a jamais reçu de message | Envoyer `/start` au bot, relire le Chat ID |

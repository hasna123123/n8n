# Registre des credentials et des variables

> Ne partagez jamais une clé ou un token (ni dans une capture d'écran, ni dans un fichier JSON exporté).
> Le fichier `workflow_qcm_n8n.json` ne contient **aucun secret** : seulement des références à des identifiants à recréer.

## 1. Services et identifiants

| # | Service | Utilisé par | Type d'identifiant n8n | Contenu à fournir | Droits / portée | Obligatoire |
|---|---|---|---|---|---|---|
| 1 | **Google AI Studio (API Gemini)** | Nœuds *Gemini — modèle principal* et *modèle de secours* | **Header Auth** (nom : `Gemini API Key`) | Name : `x-goog-api-key` ; Value : la clé API | Clé API simple (pas de portée OAuth). Palier gratuit : quotas limités | **Oui** |
| 2 | **Telegram Bot API** | Nœuds *Telegram — lien de relecture* et *envoyer les fichiers* | **Telegram API** (nom : `Telegram Bot QCM`) | Access Token du bot | Le bot peut écrire uniquement aux conversations où l'utilisateur lui a écrit en premier | Non |
| 3 | **n8n (local)** | Formulaires (dépôt, relecture) | Aucun | — | Compte propriétaire créé au premier lancement | — |

## 2. Créer les connexions sur une nouvelle machine

### 2.1 Gemini (obligatoire)
1. Ouvrir https://aistudio.google.com, se connecter avec un compte Google.
2. **Get API key** > **Create API key** ; copier la clé.
3. Dans n8n : **Credentials** > **Create credential** > chercher **Header Auth**.
4. Renseigner : *Name* = `x-goog-api-key`, *Value* = la clé. Nommer l'identifiant **Gemini API Key**, enregistrer.
5. Ouvrir les deux nœuds Gemini du workflow et sélectionner cet identifiant.
6. Vérifier le nom des modèles dans le nœud **Configuration** (liste disponible dans AI Studio).

### 2.2 Telegram (optionnel)
1. Dans Telegram, ouvrir **@BotFather** > `/newbot` > choisir un nom et un identifiant ; copier le **token**.
2. Dans n8n : **Credentials** > **Telegram API** : coller le token, nommer l'identifiant **Telegram Bot QCM**.
3. Envoyer `/start` à votre bot depuis votre compte.
4. Récupérer votre **Chat ID** : ouvrir dans le navigateur `https://api.telegram.org/bot<TOKEN>/getUpdates` et lire `message.chat.id`
   (cette adresse contient le token : ne la partagez pas).
5. Dans le nœud **Configuration** : `telegramActif` = `true`, `telegramChatId` = votre Chat ID.
6. Relier l'identifiant aux deux nœuds Telegram.

## 3. Variables du workflow (nœud *Configuration*)

| Variable | Type | Valeur par défaut | Rôle | Quand la modifier |
|---|---|---|---|---|
| `modele` | texte | `gemini-3.8-flash` | Modèle Gemini principal | Si le modèle n'existe plus (erreur 404) |
| `modeleSecours` | texte | `gemini-2.5-flash` | Modèle utilisé si le principal échoue (429/503) | Idem |
| `qcmParChunk` | nombre | `2` | QCM demandés par extrait de cours | Pour plus ou moins de questions |
| `maxChunks` | nombre | `6` | Nombre maximal d'extraits traités (0 = tout le cours) | Passer à 0 une fois les tests finis |
| `minCaracteres` | nombre | `200` | Longueur minimale d'un extrait exploitable | Cours à pages très courtes |
| `sectionsExclues` | texte | `CADRAGE,C2PCT` | Sections ignorées (séparées par des virgules) | Adapter à chaque cours |
| `titreQuiz` | texte | `QCM — IA générative textuelle` | Titre des exports et nom des fichiers | Pour chaque cours |
| `telegramActif` | booléen | `false` | Active l'envoi Telegram | Après avoir créé le bot |
| `telegramChatId` | texte | (vide) | Destinataire Telegram | Idem |

## 4. Variables d'environnement n8n (optionnelles)

| Variable | Rôle |
|---|---|
| `GENERIC_TIMEZONE` / `TZ` | Fuseau horaire (déjà `Africa/Casablanca` dans `docker-compose.yml`) |
| `WEBHOOK_URL` | URL publique de n8n, nécessaire seulement si n8n n'est pas utilisé sur `localhost` (liens de formulaire envoyés à d'autres personnes) |

## 5. Bonnes pratiques de sécurité
- Une clé par projet ; la révoquer et la recréer si elle a été exposée (capture, message, dépôt Git).
- Ne pas exporter le workflow avec « Include credentials » ; vérifier le JSON avant partage.
- Palier gratuit Gemini : ne pas envoyer de données confidentielles.

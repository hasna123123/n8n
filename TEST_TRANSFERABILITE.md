# Test de transférabilité

Objectif : vérifier qu'une autre personne peut installer et utiliser l'automatisation **avec les seuls documents fournis**,
sans votre aide.

## Protocole
1. Choisir un ami qui n'a pas participé au projet. Lui donner **uniquement** le dossier : `README.md`, `REGISTRE_CREDENTIALS.md`,
   `workflow_qcm_n8n.json`, `schema_architecture.png`, `docker-compose.yml`, et un cours PDF de son choix.
2. Lui demander de réussir seul : installation de n8n, création de ses identifiants, import, exécution, relecture, récupération des fichiers.
3. **Ne pas l'aider.** Observer, chronométrer, noter chaque blocage et chaque question posée.
4. Ne pas partager vos propres clés : il crée les siennes.

## Grille d'observation (à remplir pendant le test)

| Étape | Réussie seul ? (oui / avec aide / non) | Temps | Blocage ou erreur rencontrée | Document à corriger |
|---|---|---|---|---|
| Installer n8n | | | | |
| Créer la clé Gemini | | | | |
| Créer l'identifiant dans n8n | | | | |
| Importer le workflow et relier l'identifiant | | | | |
| Adapter la configuration | | | | |
| Lancer le workflow et déposer le PDF | | | | |
| Relire les QCM et envoyer la relecture | | | | |
| Récupérer et ouvrir les fichiers exportés | | | | |

Informations générales : date, système de l'ami (Windows/macOS/Linux), cours utilisé, temps total, nombre de QCM générés / retenus.

## Questions pour la réflexion (réponses à rédiger après le test)
1. Qu'est-ce qui a fonctionné sans aucune aide ?
2. Où l'ami s'est-il bloqué, et pourquoi (documentation manquante, hypothèse implicite, différence de machine) ?
3. Quelles corrections avez-vous apportées au README, au registre ou au workflow après le test ?
4. Qu'est-ce qui dépend de **votre** environnement (clé, version de n8n, système, cours) et qu'il faut paramétrer ?
5. Le résultat était-il comparable au vôtre ? Pourquoi ?
6. Quel serait le niveau de difficulté pour un utilisateur non technique ? Que faudrait-il simplifier ?

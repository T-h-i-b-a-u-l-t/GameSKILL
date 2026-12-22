# GameSKILL · V0.14

[English website](https://t-h-i-b-a-u-l-t.github.io/GameSKILL/) · [Site français](https://t-h-i-b-a-u-l-t.github.io/GameSKILL/#fr) · [AI.md](AI.md) · [JSON](statistiques.json)
**Un fichier Markdown pour organiser un projet avec une IA, de la première idée au test de régression.**

Comment éviter de réexpliquer les décisions à chaque discussion ? GameSKILL propose de garder une trace courte des choix, de répartir les responsabilités et de définir comment vérifier le résultat. Conçu pour le jeu vidéo, il s’adapte aussi aux projets logiciels.

## Essayer sur une petite tâche
1. Ouvrez [GameSKILL-V0.14.md](GameSKILL-V0.14.md), téléchargez le fichier brut et joignez-le à une discussion avec votre assistant.
2. Choisissez le démarrage guidé (15 minutes maximum) ou copiez cette demande pour passer le questionnaire.
   
   > Lis GameSKILL en mode Barebone (testing). Je développe une API de réservation. Garde uniquement les rôles utiles. Propose un premier test pour empêcher une double réservation, précise les hypothèses et attends ma validation avant de modifier le code.
3. Vérifiez que le plan indique le résultat attendu, le contrôle à effectuer et la décision à conserver pour la prochaine session.

| Votre projet | Premier essai | Preuve recherchée |
|---|---|---|
| Application | Rétablir un brouillon après fermeture | Le texte est récupéré à la réouverture |
| API | Envoyer deux demandes concurrentes | Une seule réservation est enregistrée |
| Jeu | Réduire le coût d’une scène | Même scène et matériel, temps par image avant et après |

## Ce que vous pouvez adapter
- Sélection des profils métier, relecture indépendante et reprise des résultats insuffisants.
- Index et lecture ciblée pour limiter les répétitions. Conservation des décisions antérieures.
- Objectifs de performance définis sur votre matériel. Comparaison à qualité constante.
- Calculs locaux facultatifs avec Node.js. Examinez les scripts avant de les lancer.

Le fichier fonctionne comme un guide. La mémoire persistante, les agents, les outils et les compteurs dépendent de votre assistant. Sans ces fonctions, conservez un journal local et indiquez les mesures indisponibles.

**Version de test en français · Thibault · [Licence MIT](LICENSE)**

Pour signaler un problème, ouvrez une issue avec la version, un exemple minimal anonymisé, le résultat attendu et le résultat obtenu. Retirez les secrets et les informations privées.

La licence MIT couvre les contributions originales de GameSKILL. Les 39 références sont fournies pour consultation. Les ouvrages, guides, logiciels et conférences cités conservent leurs licences respectives.

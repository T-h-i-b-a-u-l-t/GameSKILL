# GameSKILL · V0.16

[English website](https://t-h-i-b-a-u-l-t.github.io/GameSKILL/) · [Site français](https://t-h-i-b-a-u-l-t.github.io/GameSKILL/#fr) · [AI.md](AI.md) · [JSON](statistiques.json)
**Un fichier Markdown pour organiser un projet avec une IA, de la première idée au test de régression.**

Un guide Markdown pour passer d’une idée de jeu à un premier test. Choisissez parmi 20 métiers et 8 spécialisations. Adaptez les contrôles au risque et confiez les tâches répétitives à des scripts locaux.

[Release v0.16](https://github.com/T-h-i-b-a-u-l-t/GameSKILL/releases/tag/v0.16) · [Téléchargement direct](https://raw.githubusercontent.com/T-h-i-b-a-u-l-t/GameSKILL/v0.16/GameSKILL-V0.16.md)

## Essayer sur une petite tâche
1. Ouvrez [GameSKILL-V0.16.md](GameSKILL-V0.16.md), téléchargez le fichier brut et joignez-le à une discussion avec votre assistant.
2. Choisissez le démarrage guidé (15 minutes maximum) ou copiez cette demande pour passer le questionnaire.
   
   > Lis GameSKILL en mode Barebone (testing). Je développe une API de réservation. Garde uniquement les rôles utiles. Propose un premier test pour empêcher une double réservation, précise les hypothèses et attends ma validation avant de modifier le code.
3. Vérifiez que le plan indique le résultat attendu, le contrôle à effectuer et la décision à conserver pour la prochaine session.

| Votre projet | Premier essai | Preuve recherchée |
|---|---|---|
| Application | Rétablir un brouillon après fermeture | Le texte est récupéré à la réouverture |
| API | Envoyer deux demandes concurrentes | Une seule réservation est enregistrée |
| Jeu | Réduire le coût d’une scène | Même scène et matériel, temps par image avant et après |

## Ce que vous pouvez adapter
- Quatre niveaux de contrôle et une alerte préalable si une opération risque de dépasser 3 % du forfait sur 5 h ou 7 jours. Cette estimation dépend des données disponibles.
- Sélection des profils métier, relecture indépendante et reprise des résultats insuffisants.
- Index et lecture ciblée pour limiter les répétitions. Conservation des décisions antérieures.
- Objectifs de performance définis sur votre matériel. Comparaison à qualité constante.
- Calculs locaux facultatifs avec Node.js. Examinez les scripts avant de les lancer.

Le fichier fonctionne comme un guide. La mémoire persistante, les agents, les outils et les compteurs dépendent de votre assistant. Sans ces fonctions, conservez un journal local et indiquez les mesures indisponibles.

**Version de test en français · Thibault · [Licence MIT](LICENSE)**

Pour signaler un problème, ouvrez une issue avec la version, un exemple minimal anonymisé, le résultat attendu et le résultat obtenu. Retirez les secrets et les informations privées.

La licence MIT couvre les contributions originales de GameSKILL. Les 39 références sont fournies pour consultation. Les ouvrages, guides, logiciels et conférences cités conservent leurs licences respectives.

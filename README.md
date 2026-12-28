# GameSKILL · V0.20

Relectures en contexte neuf, paquet de preuves ciblé, calcul local adapté au matériel et publication automatisée avec vérification du site.

[English website](https://t-h-i-b-a-u-l-t.github.io/GameSKILL/) · [Site français](https://t-h-i-b-a-u-l-t.github.io/GameSKILL/#fr) · [AI.md](AI.md) · [JSON](statistiques.json)
**Un fichier Markdown pour organiser un projet avec une IA, de la première idée au test de régression.**

Passez de l’idée au test jouable. Un seul assistant mobilise 20 compétences et 8 spécialisations, retrouve les règles utiles et vérifie le résultat. Son autocritique tient en une ligne.

[Release v0.20](https://github.com/T-h-i-b-a-u-l-t/GameSKILL/releases/tag/v0.20) · [Téléchargement direct](https://raw.githubusercontent.com/T-h-i-b-a-u-l-t/GameSKILL/v0.20/GameSKILL-V0.20.md)

## Essayer sur une petite tâche
1. Ouvrez [GameSKILL-V0.20.md](GameSKILL-V0.20.md), téléchargez le fichier brut et joignez-le à une discussion avec votre assistant.
2. Choisissez le démarrage guidé (15 minutes maximum) ou copiez cette demande pour passer le questionnaire.
   
   > Lis GameSKILL en mode Barebone (testing). Je développe une API de réservation. Garde uniquement les rôles utiles. Propose un premier test pour empêcher une double réservation, précise les hypothèses et attends ma validation avant de modifier le code.
3. Vérifiez que le plan indique le résultat attendu, le contrôle à effectuer et la décision à conserver pour la prochaine session.

| Votre projet | Premier essai | Preuve recherchée |
|---|---|---|
| Application | Rétablir un brouillon après fermeture | Le texte est récupéré à la réouverture |
| API | Envoyer deux demandes concurrentes | Une seule réservation est enregistrée |
| Jeu | Réduire le coût d’une scène | Même scène et matériel, temps par image avant et après |

## Un exemple de retour

> 🪞 Autocritique — Le test couvre la sauvegarde normale. Il reste à simuler une interruption pendant l’écriture.

L’assistant examine la qualité, le coût et la solidité de sa décision. Il signale uniquement le point le plus faible avec une correction concrète. Le bilan utilisateur est distinct et personnalisable.

## Ce que vous pouvez adapter
- Trois modes, Essential, Standard par défaut et Advanced. Une seule instance suffit aux tâches courantes. Les revues indépendantes restent obligatoires selon le risque.
- Recherche locale par sujet, dépendances, cache vérifié, reprise de projet et suivi privé par dizaines. Les outils ne donnent aucun accès automatique à votre compte.
- Quatre niveaux de contrôle et une alerte préalable si une opération risque de dépasser 5 % du forfait sur 5 h ou 7 jours. Cette estimation dépend des données disponibles.
- Sélection des profils métier, relecture indépendante et reprise des résultats insuffisants.
- Index et lecture ciblée pour limiter les répétitions. Conservation des décisions antérieures.
- Objectifs de performance définis sur votre matériel. Comparaison à qualité constante.
- Calculs locaux facultatifs avec Node.js. Examinez les scripts avant de les lancer.

Le fichier fonctionne comme un guide. La mémoire persistante, les agents, les outils et les compteurs dépendent de votre assistant. Sans ces fonctions, conservez un journal local et indiquez les mesures indisponibles.

**Version de test en français · Thibault · [Licence MIT](LICENSE)**

Pour signaler un problème, ouvrez une issue avec la version, un exemple minimal anonymisé, le résultat attendu et le résultat obtenu. Retirez les secrets et les informations privées.

La licence MIT couvre les contributions originales de GameSKILL. Les 39 références sont fournies pour consultation. Les ouvrages, guides, logiciels et conférences cités conservent leurs licences respectives.

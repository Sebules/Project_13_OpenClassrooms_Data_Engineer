[English](#moving-an-ai-system-from-poc-to-mvp)

# Passer un système IA du POC au MVP

## Projet Puls-Events

Ce dépôt présente l’étude de gestion de projet réalisée pour Puls-Events. Elle porte sur la conception d’un assistant de recommandation d’événements culturels, envisagé comme un MVP à construire après un POC RAG. Il s’agit d’une étude de conception, et non d’un produit déjà réalisé. Le MVP n’est pas encore développé.

Puls-Events propose de découvrir et de suivre des événements culturels en temps réel, selon le lieu, la période et les thèmes recherchés. Le POC a testé un chatbot sur plus de 10 000 événements parisiens issus notamment d’OpenAgenda. La recherche a retrouvé le bon événement pour 98 % de 50 questions synthétiques. Les réponses prenaient toutefois 10 à 20 secondes par API et plus d’une minute en local. Le POC ne conservait pas l’historique conversationnel.

## Objectifs et périmètre du MVP

Le projet vise un assistant plus robuste, évolutif et mesurable, intégré à la plateforme web. Il doit répondre aux demandes en langage naturel et recommander des événements pertinents et à jour selon le lieu et, avec consentement, la position. Le périmètre ajoute la mise à jour quotidienne du catalogue, des réponses sourcées, la recherche web si nécessaire, la mémoire conversationnelle et des préférences liées à un compte, ainsi que le consentement et l’effacement. Qualité, latence, coûts et retours utilisateurs seraient suivis. Ce sont des objectifs de conception, pas des fonctions déjà disponibles.

## Architecture et technologies proposées

L’architecture place l’API du chatbot comme seul point d’entrée public. Elle orchestre la recherche RAG, l’appel au modèle de langage et, si nécessaire, une recherche web. Les bases, scripts et traitements sont protégés dans un réseau privé. Les données personnelles sont séparées des données d’événements. Le rapport prévoit deux configurations possibles pour le modèle de langage, hébergé dans l’environnement cloud ou fourni par un service externe, avec des sorties contrôlées. Les choix restent à confirmer et à tester.

| Élément | Proposition de l’étude |
|-|-|
| RAG et données vectorielles | PostgreSQL avec pgvector, en remplacement des fichiers FAISS du POC, avec filtres de date et de lieu |
| Cloud | AWS, classé 3,85 sur 5, devant Azure à 3,80 dans une matrice qualitative |
| Calcul et livraison | Python dans des conteneurs Docker sur Amazon ECS avec Fargate, images dans Amazon ECR |
| IA | Amazon Bedrock pour le modèle de langage et les embeddings, avec Bedrock Guardrails |
| Ingestion | Import quotidien OpenAgenda, tests, nettoyage, vectorisation et orchestration par EventBridge Scheduler et Step Functions |
| Infrastructure et suivi | Terraform, GitHub Actions, CloudWatch, X-Ray et outils de suivi de sécurité et des coûts |

AWS est recommandé sans exclusivité future. Le score serré dépend de la pondération et de la connaissance supposée de l’équipe. Docker, PostgreSQL et Terraform limiteraient la dépendance. OVHcloud reste une alternative si le budget ou la souveraineté devient prioritaire.

## Planning prévisionnel

Le plan prévoit huit sprints successifs, du 4 janvier au 28 avril 2027. Le calendrier est indicatif et peut être recalé selon l’avancement. Les jalons, tous indiqués « À venir » dans le rapport, sont le socle technique prêt le 20 janvier, le MVP fonctionnel le 4 mars, la conformité RGPD validée le 8 avril et la mise en production le 28 avril 2027. Le MVP fonctionnel est visé à la fin du sprint 4. Les fonctions de conformité et de suppression sont associées au sprint 6, et la mise en production aux fonctionnalités MUST-HAVE du sprint 8.

## Budget estimatif et arbitrages

L’estimation complète est de 124 183 € HT pour le build et de 2 546 € HT par mois au lancement pour l’exploitation. La version optimisée ramène ces montants à 102 647 € HT et 1 797 € HT par mois. Ce sont des estimations de conception, non des dépenses constatées.

L’optimisation reporte le multilingue et l’analyse des tendances, réduit le pilotage de 15 % à 10 % et la réserve pour imprévus de 15 % à 10 %. Le MVP serait donc en français seulement, avec un suivi moins régulier et moins de marge face aux erreurs. Pour l’OPEX, un modèle moins coûteux et des échanges plus courts réduisent la dépense estimée, au risque de réponses moins précises. La qualité et les dépenses réelles devront être vérifiées en exploitation.

## Sécurité, risques et limites

La conception prévoit le consentement, l’effacement des données et préférences, des accès selon le moindre privilège, la gestion séparée des données personnelles, le chiffrement, des secrets hors du code, des sauvegardes et une région AWS à Paris. Le rapport souligne que le choix d’un fournisseur européen ne suffit pas à établir la conformité RGPD. Les mesures restent proposées et doivent être mises en œuvre et validées.

Les principaux risques relevés sont la latence, les coûts liés au volume et aux appels au modèle, la qualité ou la fraîcheur des sources, les hallucinations, les recherches web externes, les données personnelles dans les journaux et les refus de géolocalisation. Restent aussi à confirmer les performances avec le modèle réellement retenu, les compétences de l’équipe sur AWS, la disponibilité régionale des services et les hypothèses de trafic. Les coûts reposent sur des hypothèses d’usage, et non sur une exploitation observée.

## Contenu du rapport

Le rapport couvre les besoins, les cas d’usage et storyboards, le plan, le backlog, l’architecture, les fournisseurs cloud et les coûts. Ses annexes rassemblent les sources, définitions, acronymes et détails de comparaison et de chiffrage.

[Français](#passer-un-système-ia-du-poc-au-mvp)
# Moving an AI system from POC to MVP

## Puls-Events project

This repository presents the project management study prepared for Puls-Events. It covers the proposed design of a cultural events recommendation assistant, conceived as an MVP to follow a RAG proof of concept. This is a design study, not a completed product. The MVP has not yet been developed.

Puls-Events aims to help people discover and follow cultural events in real time, using location, date range and topic. The proof of concept tested a chatbot against more than 10,000 Paris events, including data from OpenAgenda. Its search retrieved the right event for 98% of 50 synthetic test questions. Responses nevertheless took 10 to 20 seconds through the API and more than a minute locally. The proof of concept did not retain conversation history.

## MVP goals and scope

The proposed project would turn the proof of concept into a more robust, scalable and measurable assistant integrated with the web platform. It is intended to accept natural language requests, find relevant and current events, and take location into account, including a user’s position when consent is given. The planned scope adds a daily catalogue refresh, answers that cite their sources, real-time web search when the catalogue is insufficient, conversational memory, account-linked preferences, and consent and deletion controls. Quality, latency, cost and user feedback are also to be monitored. These are design goals, not features already delivered.

## Proposed architecture and technology

The design makes the chatbot API the only public entry point. It coordinates RAG retrieval, the language model call and, when needed, a web search. Databases, scripts and processing tasks sit behind a private network boundary. Personal data is kept separate from event data. The report considers two language model configurations, hosted within the cloud environment or supplied by an external service, with controlled outbound traffic. These choices remain subject to confirmation and testing.

| Area | Study proposal |
|-|-|
| RAG and vector data | PostgreSQL with pgvector, replacing the proof of concept’s FAISS files, with date and location filters |
| Cloud | AWS, scoring 3.85 out of 5 in a qualitative matrix, narrowly ahead of Azure at 3.80 |
| Compute and delivery | Python in Docker containers on Amazon ECS with Fargate, with images stored in Amazon ECR |
| AI | Amazon Bedrock for the language model and embeddings, with Bedrock Guardrails |
| Ingestion | Daily OpenAgenda import, testing, cleaning and vectorisation, orchestrated by EventBridge Scheduler and Step Functions |
| Infrastructure and monitoring | Terraform, GitHub Actions, CloudWatch, X-Ray, and security and cost monitoring tools |

AWS is the recommended option, without a commitment to remain exclusive in future. Its lead is narrow and depends in part on the weighting of criteria and the team’s presumed familiarity with the provider. Docker, PostgreSQL and Terraform are presented as ways to limit reliance on AWS. OVHcloud is identified as an alternative if cost or data sovereignty becomes the priority.

## Proposed schedule

The plan contains eight consecutive sprints, from 4 January through 28 April 2027. Dates are provisional and may be adjusted as work progresses. The milestones, each marked “Upcoming” in the report, are technical foundation ready on 20 January, functional MVP on 4 March, GDPR compliance validated on 8 April, and production launch on 28 April 2027. The functional MVP is targeted for the end of sprint 4. Compliance and deletion capabilities are associated with sprint 6, while production launch covers the MUST-HAVE features planned for sprint 8.

## Estimated budget and trade-offs

The full estimate is €124,183 excluding tax for the build, plus €2,546 per month excluding tax for operating costs at launch. The optimised option lowers these estimates to €102,647 and €1,797 per month. These are design estimates, not observed expenditure.

The build optimisation postpones multilingual support and trend analysis until after the MVP, reduces project management from 15% to 10%, and cuts the contingency reserve from 15% to 10%. In return, the initial MVP would support French only, project oversight would be less frequent, and there would be less room to absorb errors. For operating costs, a less expensive model and shorter exchanges lower the estimate but may make answers less precise and less detailed. The optimised scenario also assumes lower monthly maintenance. Response quality and actual costs would need to be checked in operation.

## Security, risks and limitations

The design includes consent, deletion of personal data and preferences, least-privilege access, separation of personal data, encryption, secrets kept out of source code, backups and an AWS region in Paris. The report cautions that choosing a European provider does not by itself establish GDPR compliance. These controls are proposals that still need implementation and validation.

The main risks identified include latency, costs that vary with usage and model calls, source quality and freshness, hallucinations, reliance on external web search, personal information appearing in logs, and users declining location access. Performance using the final chosen model, the team’s AWS skills, regional service availability and traffic assumptions also remain to be confirmed. Cost figures rely on usage assumptions rather than measured operation.

## Report contents

The report covers requirements, target users and use cases, storyboards, project schedule and milestones, the backlog, architecture, cloud provider comparison, and cost estimates with optimisation options. Its appendices include sources, definitions, acronyms, and detailed comparison and costing material.


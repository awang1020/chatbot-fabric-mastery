---
title: Power BI : du rapport à l'app, sur le même modèle sémantique
url: https://blog.antoinewang-tech.com/p/power-bi-rapport-fabric-apps
date: 2026-12-08
author: Antoine Wang
source: substack
---

# Power BI : du rapport à l'app, sur le même modèle sémantique

Hello les masters Fabric 👋

Merci d’être toujours plus nombreux à nous rejoindre ! Ça fait plaisir de vous retrouver pour parler Power BI et Fabric.

Aujourd’hui, j’aimerais partir d’une question : vous avez déjà un rapport Power BI, vos mesures sont en place… alors pourquoi créer une app sur le même modèle ?

Si vous voulez explorer vos chiffres et partager les résultats, le rapport fait son travail. Mais quand vous voulez aussi saisir un objectif, laisser un commentaire ou faire valider une décision, où est-ce que ça se passe ? Dans le rapport, ou dans un fichier ouvert juste à côté ?

C’est là que **Fabric apps** devient intéressant. Vous gardez le modèle et ses mesures, et vous construisez autour une interface pour ces actions. Le rapport ne disparaît pas : vous lui ajoutez un autre usage.

Ce que je vous propose aujourd’hui, c’est de regarder où cette app peut vous être utile, et ce qu’elle ne fera pas à votre place.

## ⚡ En 30 secondes

> * **Votre modèle reste le socle.** Rapport et app réutilisent les mesures existantes ; l’app interroge le modèle avec l’identité de l’utilisateur et sa RLS applicable. L’IA ne remplace pas la définition de vos indicateurs.
> * **L’IA aide à construire, pas à décider du besoin.** Vous pouvez lui demander une interface, des filtres ou un formulaire. À votre équipe de cadrer l’usage métier et de valider le code, les chiffres et les droits.
> * **Le rapport garde sa place.** Il reste le plus rapide pour explorer et partager, avec des outils pour examiner les performances des visuels et leurs requêtes DAX. L’app complète ce parcours quand il faut saisir, commenter ou valider.

## **À l’ère agentique, votre modèle sémantique reste le socle**

Avec les apps et les agents, on parle beaucoup de ce qu’on peut créer en langage naturel. Mais avant de demander une nouvelle interface, j’aimerais vous poser une question : **votre modèle explique-t-il clairement ce que vos chiffres veulent dire ?**

Dans les usages Power BI dont on parle ici, **le socle de l’ère agentique, c’est le modèle sémantique**. C’est là que vous définissez vos mesures, les relations entre vos données et les règles de lecture. Un rapport, une app ou un agent qui interroge ce modèle doit s’appuyer sur ces mêmes définitions, pas en proposer une nouvelle version à chaque demande.

Si vous avez déjà investi dans ce modèle, ce travail reste utile au-delà du rapport. Vous donnez aussi aux nouvelles interfaces une base métier commune. Et le rôle de l’équipe BI reste essentiel : c’est elle qui rend cette base compréhensible et fiable.

Alors, avant de travailler sur l’app, ouvrez votre modèle et regardez-le comme quelqu’un qui le découvre. Est-ce qu’on comprend les noms ? Le sens des mesures ? Les unités affichées ?

Voici les points que je vous conseille de reprendre :

* **Noms métier clairs** : des tables, colonnes et mesures compréhensibles sans décoder une convention technique.
* **Schéma en étoile** : des faits et des dimensions dont le rôle et le grain sont identifiables.
* **Relations simples** : des chemins de filtrage explicites, sans ambiguïté inutile.
* **Descriptions sur les colonnes et les mesures** : préciser le sens, le périmètre et les exceptions utiles.
* **Formats définis** : devise, pourcentage, date, unité… une valeur doit conserver son sens d’un visuel à l’autre.
* **Colonnes techniques masquées** : ne pas encombrer l’expérience avec des clés et des champs qui ne servent pas à l’analyse.

L’objectif n’est pas de tout refaire : c’est de laisser moins de place à l’interprétation. Cette préparation aide à limiter les ambiguïtés, sans garantir que chaque requête générée sera juste. Et gardez la distinction : masquer une colonne améliore la lisibilité, **ce n’est pas une règle de sécurité**.

## **Rayfin, Fabric apps, Desktop : qu’est-ce que l’IA vous permet de construire ?**

Depuis **Ignite 2026, Rayfin et Fabric apps sont disponibles en version finale**. Mais derrière ces noms, qu’est-ce que vous pouvez réellement faire ?

Imaginez que vous vouliez une page avec vos indicateurs, un filtre par activité et un espace pour commenter les résultats. Plutôt que de décrire chaque composant technique, vous pouvez expliquer ce besoin à un agent de développement, comme GitHub Copilot. Il vous aide à écrire le code de l’interface et les requêtes qui alimentent les visuels, puis à modifier le résultat au fil de vos demandes.

**Rayfin** fournit les outils et le SDK sur lesquels ce code s’appuie : connexion aux données, stockage des saisies, règles d’accès et logique de l’app. **Fabric apps** est l’environnement managé dans Microsoft Fabric où vous déployez cette application pour que vos utilisateurs puissent l’ouvrir.

Concrètement, vous pouvez demander des cartes d’indicateurs, des graphiques interactifs, un tableau filtrable ou un formulaire de saisie. Une interface plus spécifique reste possible, il suffit simplement de itérer des prompts au fur et à mesure en demandant davantage de développement et de tests par l’agent.

Pas besoin d'un long prompt pour commencer. Dites à l'agent à qui s'adresse l'app, quels indicateurs afficher et ce que l'utilisateur doit pouvoir faire. Voici un guide à adapter :

> ```
> Public : [utilisateurs concernés].
> Objectif : crée une Fabric app pour [besoin métier], sur le modèle sémantique connecté.
> Contenu : affiche les mesures [KPI 1], [KPI 2] et [KPI N]. Ajoute des filtres sur [nom de colonne] et [nom de colonne].
> Action : permets de [action attendue].
> ```

Par exemple, dans un contexte retail fictif :

```
Public : responsables de magasin.
Objectif : crée une Fabric app pour suivre les ventes du magasin, sur le modèle sémantique connecté.
Contenu : affiche les mesures Chiffre d'affaires, Marge et Quantité vendue. Ajoute des filtres sur Magasin et Date, et un détail par catégorie de produits.
Action : permets de sélectionner une catégorie pour explorer ses résultats.
```

Vous décrivez le résultat attendu ; l’agent vous aide à le construire. **Le prompt est le début du travail, pas la preuve que l’app est prête.**

## **Et cette création arrive aussi dans Power BI Desktop !**

Avec **Power BI Desktop for Apps**, vous choisissez un modèle sémantique publié, vous décrivez l’app en langage naturel, puis vous affinez le résultat avec l’agent et les outils d’édition avant de le publier dans Fabric.

C’est là que l’IA générative intervient dans ce parcours : **elle aide à produire et à faire évoluer l’application**, pas seulement à répondre à une question. Une app construite avec l’IA n’est pas pour autant un chatbot. Si vous voulez aussi une conversation ou des réponses générées à l’intérieur de l’app, cette intégration est un besoin supplémentaire à développer et à sécuriser.

L’expérience Desktop reste **en préversion**. Dans [l’annonce du 17 novembre](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/power-bi-at-ignite-building-on-the-momentum/5422974), Microsoft prévoit son arrivée pour **Power BI Pro dans les prochaines semaines**, puis pour **Premium Per User dans les mois suivants**. La plateforme Rayfin / Fabric apps est donc GA, mais cette nouvelle voie de création n’est pas encore disponible pour tous.

## **Alors, quelle place reste-t-il au rapport Power BI ?**

Cela me fait penser à une autre question : « Avec Power BI, a-t-on encore besoin d’Excel ? » Vous utilisez peut-être les deux aujourd’hui, selon ce que vous avez à faire. On peut même [analyser les données d’un modèle Power BI dans Excel](https://learn.microsoft.com/en-us/power-bi/collaborate-share/office-integration/service-analyze-in-excel). Les outils se complètent plutôt qu’ils ne s’excluent.

Je vois les Fabric apps de la même façon. **Vous avez une possibilité de plus, pas un outil de moins.**

Votre rapport Power BI reste important pour retrouver vos indicateurs, explorer un écart et partager une analyse avec votre équipe. Si ce parcours répond déjà à votre besoin, continuez à vous appuyer dessus. Le travail que vous avez fait sur le modèle et le reporting garde toute sa valeur.

Vous gardez aussi des outils pour comprendre ce qui se passe derrière les visuels. Avec [Performance Analyzer](https://learn.microsoft.com/en-us/power-bi/create-reports/performance-analyzer), vous pouvez examiner les temps de chargement et récupérer les requêtes DAX. Et si vous avez besoin d’un calcul métier spécifique, sa définition dans le modèle servira aussi bien au rapport qu’à l’app.

L’app ouvre un autre parcours : saisir un objectif, commenter les résultats ou faire valider une proposition au même endroit. L’agent vous aide à construire une première version à partir de votre description.

**Ce qui m’intéresse, c’est ce que vos utilisateurs pourront faire avec**. Est-ce qu’ils retrouvent les informations utiles ? Est-ce qu’ils savent quelle action prendre ? Qu’est-ce qui leur manque encore pour le faire ? Vos échanges avec eux servent à ajuster l’app : vous apportez la connaissance du métier et vous vérifiez que le résultat répond au besoin.

L’IA peut vous aider à concrétiser ces idées. Vous apportez la connaissance du métier, vous choisissez les indicateurs utiles et vous vérifiez que le résultat répond au besoin. C’est cette combinaison qui donne de la valeur à l’app.

Alors, rapport ou app ? Partez de votre usage. Vous pouvez explorer dans un rapport, approfondir dans Excel et agir dans une app, tout en réutilisant le même modèle sémantique. **Vous ne repartez pas de zéro : vous élargissez ce que votre équipe peut faire avec ses données.**

Dans votre équipe, quel usage aimeriez-vous ajouter autour de vos rapports actuels ?

Répondez simplement à cet email ou ce post, je lis tous vos messages.

À la semaine prochaine pour continuer à explorer ensemble les entrailles de Fabric !

---

## **🔗 À lire dans Fabric Mastery**

* [Rayfin + Fabric Apps : de l’idée à une app testable par vos équipes](https://blog.antoinewang-tech.com/p/rayfin-fabric-apps-demo) — le premier parcours de création ; pour les statuts de disponibilité, retenez les annonces Ignite citées ici.
* [Bonnes pratiques pour optimiser Copilot dans Power BI — Prep Data for AI](https://blog.antoinewang-tech.com/p/microsoft-fabric-copilot-in-powerbi-desktop-prep-data-for-ai) — préparer le contexte métier du modèle.

## **📚 Ressources pour aller plus loin**

* [What is Rayfin? — Microsoft Learn](https://learn.microsoft.com/en-us/fabric/apps/rayfin-overview) — rôles du SDK, des outils et du backend.
* [Create an app connected to a semantic model — Microsoft Learn](https://learn.microsoft.com/en-us/fabric/apps/data-apps-template) — prérequis, template, connexion et contrôles de déploiement.
* [Power BI at Ignite: Building on the momentum](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/power-bi-at-ignite-building-on-the-momentum/5422974) — préversion de Desktop for Apps, calendrier Pro/PPU et complémentarité avec les rapports.
* [Build governed data apps with Microsoft Fabric Apps — Generally Available](https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/build-governed-data-apps-with-microsoft-fabric-apps-generally-available/5423011) — GA de Rayfin et Fabric apps, réutilisation des mesures et décisions dans OneLake.
* [Connect Fabric Apps to Fabric data — Microsoft Learn](https://learn.microsoft.com/en-us/fabric/apps/connectors) — identité déléguée du connecteur sémantique et séparation des opérations de lecture et d’écriture.
* [Prepare your data for AI — Microsoft Learn](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-prepare-data-ai) — préparation du contexte et limites des résultats générés.

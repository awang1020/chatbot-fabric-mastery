---
title: Où mettre son instruction pour l'agent - Data Agent vs Prep data for AI
url: https://blog.antoinewang-tech.com/p/instructions-agent-prep-data-ai-bi
date: 2026-12-15
author: Antoine Wang
source: substack
---

# Où mettre son instruction pour l'agent - Data Agent vs Prep data for AI

Hello les masters Fabric 👋

Merci d’être toujours plus nombreux à nous rejoindre ! Ça fait plaisir de vous retrouver pour parler Power BI et Fabric.

Quand vous connectez un modèle Power BI à un data agent dans Microsoft Fabric, une question devient vite concrète : **où écrire les règles métier pour qu’elles servent réellement à construire la réponse ?**

Imaginez une enseigne de retail. La direction demande : « Quels magasins ont réalisé le plus de CA le mois dernier ? »

Dans le modèle, plusieurs indicateurs coexistent : ventes brutes, CA net après retours, montants TTC. Vous avez pourtant écrit dans les instructions du Data agent : « Pour le CA, utilisez toujours le CA net HT. »

**Cela suffit-il pour que la requête DAX utilise la bonne mesure ?**

Non : les instructions générales du data agent ne sont pas transmises à son outil de génération DAX. Pour guider cet outil sur un modèle sémantique Power BI, les règles doivent être placées dans **Prep data for AI**, au niveau du modèle.

Voyons comment répartir ces consignes, avec un même fil rouge : les ventes et les stocks d’une enseigne fictive.

## ⚡ En 30 secondes

> **Ce qu’il faut retenir :**
>
> * **Data agent instructions** : orienter vers la bonne source et cadrer la présentation de la réponse.
> * **Prep data for AI** : préparer le modèle Power BI, sélectionner les objets pertinents et expliquer quelles mesures utiliser. Les instructions générales de l’agent ne guident pas la génération DAX.
> * **Une instruction n’est pas une garantie.** Vérifiez la source choisie, la requête générée et son résultat face à une référence métier.

---

## 1. Deux niveaux, deux responsabilités

**Prep data for AI n’est pas un autre agent.** C’est une préparation attachée au modèle sémantique Power BI. Elle comprend notamment les **AI data schemas**, les **AI instructions** et les **Verified answers**.

Le **Data agent**, lui, reçoit la question, choisit une source, s’appuie sur un outil de génération de requêtes puis présente le résultat.

> **Les instructions du Data agent guident le routage et la restitution ; celles du modèle guident la génération DAX.**

Pour une source Power BI, retenez cette séparation :

1. **Choisir le modèle pertinent** : instructions du Data agent.
2. **Construire le DAX avec les bons objets et le bon contexte métier** : métadonnées du modèle et configuration Prep data for AI.
3. **Présenter le résultat** : instructions du Data agent.

C’est le point documenté par Microsoft dans les [bonnes pratiques des modèles sémantiques pour Data agent](https://learn.microsoft.com/en-us/fabric/data-science/semantic-model-best-practices#prep-for-ai-make-semantic-model-ai-ready).

Ce n’est donc pas une question de priorité entre deux prompts contradictoires. **La consigne générale de l’agent n’arrive pas à l’outil DAX.**

Quelques exemples :

* **« Pour les indicateurs commerciaux, choisissez le modèle RetailSales. »**  
  Data agent instructions
* **« Répondez en français, avec une synthèse puis un tableau. »**  
  Data agent instructions
* **« CA désigne la mesure** `[CA net HT]`**. »**  
  Prep data for AI → Add AI instructions
* **« Pour le taux de marge, utilisez** `[Marge brute %]`**. »**  
  Prep data for AI → Add AI instructions
* **« Privilégiez les mesures métier utiles aux questions commerciales. »**  
  Prep data for AI → Simplify data schema
* **« Le stock quotidien est une photographie, pas un flux à cumuler. »**  
  Data source instructions de la source Warehouse contenant les stocks

La dernière ligne est importante : **les sources SQL ont leurs propres instructions de source**. Un modèle sémantique ne propose pas les mêmes réglages dans le Data agent.

## 2. Dans le Data agent : choisir entre plusieurs sources

Notre scénario utilise deux sources fictives :

* **RetailSales**, un modèle sémantique Power BI avec les mesures commerciales validées ;
* **RetailStock**, un Warehouse avec des photographies quotidiennes du stock.

Dans l’éditeur du Data agent, ouvrez **Data agent instructions**. Voici un exemple de consignes générales :

```
Objectif
Aider les équipes retail à analyser les ventes et les stocks.

Choix des sources
- Utiliser RetailSales pour le CA, la marge et les classements commerciaux.
- Utiliser RetailStock pour les quantités disponibles à une date donnée.
- Si la demande nécessite les deux sources, distinguer leurs résultats
  et leurs dates de référence.

Présentation
- Répondre en français.
- Commencer par une synthèse courte, puis présenter un tableau si utile.
- Indiquer la période analysée et les unités.
- Signaler les données manquantes et les limites de comparaison.
```

Ici, on ne décrit pas le calcul du CA net. On explique **à quelle source confier la question** et **comment restituer le résultat**.

Une demande de classement par CA doit être orientée vers RetailSales. Une demande de quantité disponible doit être orientée vers RetailStock. C’est le comportement à contrôler, pas une promesse que ce texte suffit à l’obtenir.

La [documentation de configuration du Data agent](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-configurations#data-agent-instructions) décrit ce rôle des instructions générales.

## 3. Dans Prep data for AI : expliquer les notions métiers

Passons au modèle **RetailSales**.

**Prérequis de cet exemple :** les mesures citées existent déjà et leur calcul a été validé. Les noms et les conventions ci-dessous sont fictifs, à adapter à votre modèle.

### D’abord, rendre les bons objets identifiables

Dans Power BI Desktop : **Home → Prep data for AI → Simplify data schema**.

Ou dans le service Power BI : ouvrez le modèle sémantique, puis **Prep data for AI** dans son ruban.

Sélectionnez les tables, colonnes et mesures utiles aux questions visées : calendrier, magasins, produits, CA net et marge, par exemple. Incluez les dépendances nécessaires et évitez les doublons ambigus.

Lors de l’ajout du modèle au Data agent, alignez sa sélection de tables avec ce périmètre.

### Ensuite, écrire les conventions du modèle

Dans **Prep data for AI → Add AI instructions**, ajoutez des règles ciblées :

```
Indicateurs
- Sans autre précision, "CA", "ventes" et "chiffre d'affaires"
  désignent la mesure [CA net HT].
- [CA net HT] est exprimée en euros, après remises et retours,
  hors taxes et hors commandes annulées.
- Si la demande mentionne explicitement le CA brut, utiliser [CA brut HT].
- Pour un taux de marge brute, utiliser [Marge brute %].
  Ne pas faire la moyenne des pourcentages de marge des lignes de vente.

Dates
- Pour les ventes, utiliser 'Calendrier'[Date], reliée à la date de vente.
- "Le mois dernier" désigne le mois civil complet précédent,
  pas les trente derniers jours.

Ambiguïtés
- Si "meilleur magasin" ou "performance" ne précise aucun indicateur,
  demander s'il faut comparer le CA net, la marge ou une autre mesure.
```

Sélectionnez **Apply**.

Ce texte fait trois choses : il relie le vocabulaire aux mesures, explicite une convention temporelle et indique quand demander une précision.

Il **ne crée pas** la mesure `[CA net HT]` et ne corrige pas un calcul erroné. Si la mesure inclut encore les commandes annulées, écrire le contraire dans un prompt ne répare pas le modèle.

### Et si la mesure n’existe pas encore ?

**Pour un KPI récurrent ou partagé, créez d’abord une mesure DAX explicite dans le modèle interrogé par le Data agent.** C’est aussi la recommandation de Microsoft pour les [calculs que les utilisateurs doivent pouvoir interroger](https://learn.microsoft.com/en-us/fabric/data-science/semantic-model-best-practices#common-pitfalls-to-avoid).

Il n’est pas nécessaire de l’afficher dans un rapport. En revanche, un calcul présent uniquement dans un visuel n’est pas une mesure partagée du modèle.

**Attention au mot « précalculer » :** créer une mesure enregistre sa définition, pas un résultat figé. Une mesure DAX est évaluée à la demande, dans le contexte des filtres. Ses résultats ne sont pas précalculés ni stockés sur disque, contrairement aux résultats d’une colonne calculée. Microsoft détaille cette distinction dans les [options de calcul de Power BI](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-calculations-options).

Voici l’arbitrage que je recommande :

* **Indicateur métier de référence** : implémentez et testez la mesure dans le modèle, documentez ses conventions, puis rendez-la disponible dans l’AI data schema avec ses dépendances.
* **Analyse ponctuelle ou exploratoire** : un calcul dans la requête DAX peut suffire si les données nécessaires sont accessibles. Vérifiez la formule, les filtres et le résultat ; ne traitez pas automatiquement cette réponse comme un nouveau KPI officiel.
* **Instruction** : utilisez-la pour préciser le sens métier et orienter vers une mesure validée. Une formule décrite dans le texte peut guider la génération, mais ne crée ni mesure persistante ni garantie de calcul.

**Exemple retail : le panier moyen net HT.**

Supposons que cet indicateur manque. Avant de le confier à l’agent, validez sa définition : CA net HT divisé par le nombre distinct de tickets de vente, selon les conventions retenues. Une ligne de produit n’est pas un ticket ; le traitement des annulations et des retours doit être explicite.

Créez ensuite `[Panier moyen net HT]` dans le modèle et contrôlez le résultat par magasin, par mois et au total. Dans Prep data for AI, une instruction peut alors préciser : « Pour le panier moyen net HT, utilisez la mesure `[Panier moyen net HT]`. »

Si une donnée nécessaire manque, intégrez-la d’abord : une consigne ne l’invente pas. Si vous n’avez pas les droits de modification du modèle, faites valider l’ajout par son propriétaire ; gardez le calcul exploratoire comme tel en attendant.

**La règle terrain :** le modèle porte le calcul de référence ; l’instruction explique quand l’utiliser ; la requête peut porter une exploration ponctuelle.

Ces instructions sont enregistrées **sur le modèle**, pas sur un rapport particulier. La préparation peut ainsi servir à Copilot et aux Data agents qui utilisent ce modèle, pour les capacités concernées.

La procédure et les limites sont décrites dans la [documentation des AI instructions](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-prepare-data-ai-instructions).

### Et pour une question qui revient chaque semaine ?

Prenons : « Quel est le CA net par région ? »

Si un visuel Power BI validé répond déjà à cette question, une **Verified answer** peut être plus adaptée qu’une longue consigne. Elle associe des formulations de question à une réponse préparée depuis un visuel.

**Nuance côté Data agent : il ne renvoie pas le visuel Power BI lui-même.** Il utilise la question et les propriétés du visuel, notamment ses mesures et filtres, pour guider la génération DAX.

Évitez donc de promettre le même rendu graphique dans Copilot et dans un Data agent. Microsoft précise cette différence dans la [section Verified answers pour Data agent](https://learn.microsoft.com/en-us/fabric/data-science/semantic-model-best-practices#verified-answers).

## 4. Pour le Warehouse : expliquer le grain du stock

Dans notre source fictive **RetailStock**, la table `StockSnapshots` contient une ligne par date, magasin et référence produit.

Le stock de lundi et celui de mardi ne sont pas deux ventes à additionner. Ce sont deux états successifs.

Cette règle appartient aux **Data source instructions** du Warehouse, dans la configuration de cette source :

```
Table StockSnapshots
- Grain : une ligne par SnapshotDate, StoreId et SkuId.
- AvailableQty est la quantité disponible, en unités,
  à la clôture du jour SnapshotDate.
- Pour une demande à une date donnée, filtrer SnapshotDate sur cette date.
- Ne pas additionner AvailableQty sur plusieurs dates pour annoncer un stock.
- Si aucune date n'est précisée, demander la date souhaitée.
- Si la photographie demandée est absente, signaler son absence ;
  ne pas la remplacer silencieusement par une autre date.
```

Le routage reste dans les instructions générales de l’agent. Le grain et la logique de requête restent au niveau de la source SQL.

**Ne transposez pas ce réglage au modèle Power BI :** pour les modèles sémantiques, les instructions de source et les paires question/requête dans l’éditeur du Data agent ne sont pas prises en charge. La préparation se fait côté Power BI.

La [matrice de configuration par type de source](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-add-datasources#configure-your-data-source) permet de vérifier cette différence.

## 5. Vérifier la requête, pas seulement la qualité du français

Une réponse claire peut reposer sur la mauvaise mesure.

Préparez quelques questions avec un résultat de référence, calculé dans un rapport ou une requête validée. Voici un jeu de contrôle pour notre scénario :

* **« Donnez le CA par magasin en octobre 2026. »**  
  Source RetailSales, mesure `[CA net HT]`, période du 1er au 31 octobre.
* **« Donnez le CA brut HT par magasin en octobre 2026. »**  
  La demande explicite utilise `[CA brut HT]`, pas la mesure nette par défaut.
* **« Quel stock était disponible pour la référence SKU-042 le 31 octobre 2026 ? »**  
  Source RetailStock, filtre sur une seule date et sur le produit demandé.

Pour chaque réponse du Data agent, inspectez la requête générée et rapprochez le résultat de votre référence. Une mesure correcte avec un mauvais filtre de date reste une réponse incorrecte.

⚠️ **Ces réglages restent des guides pour l’IA.** Microsoft ne garantit pas le respect exact des instructions ni une réponse identique à chaque exécution. Répétez les tests avec plusieurs formulations et conservez les échecs.

---

## 🥇 La Règle d’Or

**Si tu dois retenir une chose : l’agent choisit la source ; le modèle porte les conventions qui guident son DAX. Une règle de CA écrite uniquement dans les instructions générales de l’agent n’est pas transmise à l’outil DAX.**

Avant d’allonger vos prompts, identifiez l’erreur : mauvaise source, mauvaise mesure ou mauvaise présentation. Vous saurez alors où agir.

Dans vos modèles, quel terme faudrait-il clarifier en premier ?

Répondez simplement à cet email ou ce post, je lis tous vos messages.

À la semaine prochaine pour continuer à explorer ensemble les entrailles de Fabric !

---

## 🔗 À lire dans Fabric Mastery

* [Bonnes pratiques pour optimiser Copilot dans Power BI — Prep Data for AI](https://blog.antoinewang-tech.com/p/microsoft-fabric-copilot-in-powerbi-desktop-prep-data-for-ai) — pour reprendre la préparation du modèle avant les instructions.
* [Fabric Data Agent vs Copilot](https://blog.antoinewang-tech.com/p/microsoft-fabric-data-agent-copilot) — pour replacer les deux expériences dans leurs usages.

## 📚 Ressources pour aller plus loin

* [Semantic model best practices for data agent](https://learn.microsoft.com/en-us/fabric/data-science/semantic-model-best-practices) — la séparation entre instructions de l’agent et génération DAX, ainsi que l’usage des Verified answers.
* [Configure your data agent](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-configurations) — les rôles des instructions générales et des instructions de source.
* [Add and configure data sources](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-add-datasources) — les configurations prises en charge selon le type de source.
* [Prepare your data for AI: AI instructions](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-prepare-data-ai-instructions) — la configuration, les tests et les limites des instructions du modèle.
* [Prepare your data for AI: AI data schemas](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-prepare-data-ai-data-schema) — la sélection des objets utiles et ses limites selon les capacités Copilot.
* [Prepare your data for AI](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-prepare-data-ai) — la vue d’ensemble, les prérequis et le statut Preview.
* [Fabric data agent: end-to-end tutorial](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-end-to-end-tutorial) — l’accès au bouton Data agent instructions, les tests et la publication après validation.

---
title: Créer votre première app Rayfin dans VS Code avec GitHub Copilot
url: https://blog.antoinewang-tech.com/p/microsoft-fabric-apps-rayfin-vscode
date: 2026-12-22
author: Antoine Wang
source: substack
---

# Créer votre première app Rayfin dans VS Code avec GitHub Copilot

Hello les masters Fabric 👋

Merci d’être toujours plus nombreux à nous rejoindre ! Ça fait plaisir de vous retrouver pour parler Power BI et Fabric.

Aujourd’hui, j’aimerais partir d’une question : avez-vous déjà mis en place une application Fabric ?

Une fois les prérequis en place, le plus intéressant commence : construire une application qui permet à quelqu’un de faire quelque chose avec ses données.

Ce qui change pour moi, c’est la manière de passer de l’idée à une première version : je peux décrire ce que je souhaite à GitHub Copilot, regarder sa proposition, puis lui demander de l’ajuster. La discussion porte plus vite sur ce que l’app doit permettre de faire.

Je vous propose deux exemples : explorer des ventes et piloter un réseau bancaire à partir d’une carte. Pas pour refaire une documentation, mais pour voir ce que cette manière de construire ouvre comme possibilités — et ce qu’elle nous laisse à décider.

## ⚡ En 30 secondes

> * **Savoir écrire tout le code n’est plus le même ticket d’entrée.** Avec GitHub Copilot, je peux commencer par décrire une app et faire évoluer une première proposition par la conversation.
> * **L’agent peut proposer plus que ce que j’ai demandé.** Un export, un accès au Data agent, un autre parcours… parfois utile, parfois superflu. Ces propositions sont une matière à discuter, pas des besoins automatiquement validés.
> * **La difficulté se déplace vers le besoin et le jugement.** Choisir les bons indicateurs, vérifier les chiffres et les droits, décider de ce qui aide réellement l’utilisateur : le code généré ne fait pas ce travail à notre place.

---

## 1. Créer une app avec GitHub Copilot : partir du besoin

Pendant longtemps, développer une application demandait d’abord de maîtriser un langage, un framework, les échanges avec une base de données… Des compétences que l’on pouvait acquérir en école, dans d’autres formations ou en autodidacte. Avant de montrer son idée, il fallait déjà savoir la traduire en code.

Aujourd’hui, **pour commencer à prototyper, je peux davantage partir de mes instructions que de ma maîtrise de la syntaxe**. Cela ne fait pas disparaître le travail technique nécessaire à une application fiable. En revanche, cela change le moment où l’on peut essayer une idée et la rendre concrète.

Le socle reste à préparer : un projet Rayfin dans VS Code, les outils et accès Fabric nécessaires, et un compte autorisé à utiliser GitHub Copilot. Une fois le projet ouvert, le mode **Agent** permet de lui demander de travailler sur les fichiers et les commandes, avec les validations nécessaires. Les permissions sur les données ne sont pas créées par le prompt.

Pour essayer, commencez par poser ces quatre questions :

* **à qui sert l’app ?**
* **quelle question elle doit aider à traiter ?**
* **quelles données elle utilise ?**
* **et quel parcours vous imaginez** ?

### Premier exemple : explorer les ventes autrement

Voici une formulation à essayer, inspirée de ma demande initiale. Les noms de ressources sont ceux de cet exemple, à adapter à votre environnement :

> Crée-moi une application Rayfin Fabric à partir du Lakehouse [lakehouse name] dans le Workspace [workspace\_name]. Je veux explorer les ventes sur plusieurs années : CA total, évolution mensuelle, panier moyen, principaux produits, clients et régions. Aide-moi aussi à repérer des relations à examiner dans les données. Réutilise les définitions métier validées ; si une définition manque, demande-la plutôt que de l’inventer. Prévois en bas à droite un accès au Data agent existant pour poursuivre l’exploration en langage naturel.

Dans l’essai qui m’a servi de point de départ, Copilot m’a proposé en plus **un bouton Exporter** et **un bouton pour ouvrir le Data agent du Workspace**, afin de continuer à poser des questions sur les données.

**Ce que cela apporte en plus :** la proposition ne se limite plus à afficher des indicateurs. Elle ouvre un chemin pour récupérer une sélection ou approfondir une question. Et, de mon côté, je peux réagir à quelque chose de concret : cet export est-il utile ? Quelles données faut-il autoriser à sortir ? À quel moment le passage vers le Data agent aide-t-il vraiment ?

Je ne prends pas chaque ajout comme une fonctionnalité à conserver. **Un bouton qui ouvre un Data agent n’est pas encore un chat intégré dans l’app**, et sa présence ne prouve pas que tous les accès fonctionnent. C’est une proposition de parcours à vérifier, pas une intégration à supposer terminée.

### Deuxième exemple : commencer par une carte plutôt que par un tableau

Cette fois, le besoin n’est pas seulement d’afficher des chiffres. Je veux que l’utilisateur sache où porter son attention, puis puisse descendre jusqu’à une action :

> Crée-moi une application Rayfin Fabric pour explorer la performance d’un réseau bancaire à partir des données accessibles dans le projet. La carte de France est le point d’entrée : France → Région → Agence → Anomalie → Clients concernés → Action. Je veux une page Brief avec les principaux KPI, une carte aux couleurs pastel montrant les écarts aux objectifs, et un résumé exécutif généré par un LLM à partir des données si cette intégration est configurée. L’app doit aider à comprendre la performance globale, les écarts régionaux, leurs indicateurs explicatifs et les points d’attention du jour.

**Ce que cela apporte en plus :** on ne raisonne plus seulement en liste de visuels, mais en parcours de lecture. La carte donne un point d’entrée, la région apporte du contexte, puis l’agence et l’anomalie permettent de préciser ce qu’il faudrait examiner. Ce chemin peut devenir un support de discussion avec les équipes avant même de décider de la version à retenir.

Dans mes essais, l’agent m’a aussi ajouté un objectif de pilotage exprimé en pourcentage. Là aussi, il me propose davantage d’informations que nécessaire. **Un objectif apparu dans l’interface ne devient pas pour autant un objectif métier validé.** Il faut le retirer ou le remplacer par une valeur fournie et comprise par le métier.

C’est là que je retrouve mon rôle : juger ce qui aide, corriger ce qui est faux, simplifier ce qui encombre. Le prototype rend la conversation plus concrète ; il ne décide pas à la place du client.

**Mon conseil :** ne cherchez pas le prompt parfait. Décrivez un premier besoin, essayez la proposition, puis précisez : « cette information manque », « ce parcours est trop long », « ce bouton ne sert pas », « ce chiffre ne correspond pas à notre définition ».

**La boucle devient : décrire → regarder → questionner → ajuster.**

Le code reste présent, mais il n’est plus forcément le premier obstacle entre une idée et un prototype. La question suivante devient plus vite : **est-ce bien l’application dont nous avons besoin ?**

## Et les limites : peut-on construire des apps beaucoup plus créatives ?

Comme nous venons de voir, on peut explorer des interfaces bien plus variées qu’un tableau. Cependant, conclure que tout est pris en charge n’est pas automatique.

Une Fabric app reste une application web : les idées suivantes sont des développements possibles à étudier, pas un catalogue de fonctionnalités Rayfin prêtes à l’emploi. Voici quelques pistes d’idées que j’ai testé :

* **Des interactions ou des jeux** : déplacer des objets, faire un quiz ou construire une expérience pédagogique. S’amuser à un jeu directement depuis l’app, sympa ! :)
* **Des projections et simulations** : déplacer un curseur pour comparer des scénarios de demande, de stock ou de capacité.
* **Un suivi de livraison avec écriture** : qualifier un incident ou confirmer une réception et cela modifie directement la base de données.
* **Une carte de l’espace ou une scène 3D** : explorer des positions, des trajectoires ou un jeu de données.
* **Une image d’usine avec son process** : cliquer sur un poste pour afficher ses indicateurs, ses incidents ou une consigne.

On peut demander à un agent de produire et faire évoluer beaucoup de code. **Mais produire une interface, comprendre un processus métier et exploiter une application sont trois travaux différents.**

> Pour résumer :
>
> Le changement n’est pas seulement que davantage de personnes peuvent créer une application. C’est qu’elles peuvent rendre une idée tangible plus tôt, puis la confronter aux autres. Mais lorsque produire une interface devient plus accessible, le discernement devient encore plus précieux : comprendre le besoin, choisir ce qui compte et retirer ce qui n’aide pas. La connaissance métier ne devient pas secondaire. Elle devient ce qui distingue une application générée d’un produit qui mérite d’être utilisé.

---

## 🔗 À lire dans Fabric Mastery

* [Rayfin + Fabric Apps : de l’idée à une app testable par vos équipes](https://blog.antoinewang-tech.com/p/rayfin-fabric-apps-demo) — pour replacer l’atelier dans la démarche de prototypage.
* [Microsoft Fabric en production : la checklist avant le Go Live](https://blog.antoinewang-tech.com/p/microsoft-fabric-mise-en-production-checklist) — pour préparer la suite, au-delà de la démonstration.

## 📚 Ressources pour aller plus loin

Documentation consultée le **23 novembre 2026** :

1. [Create a Fabric app in Visual Studio Code](https://learn.microsoft.com/en-us/fabric/apps/create-app-with-vs-code) — création du projet, GitHub Copilot Agent, déploiement et aperçu local.
2. [Define data models for Fabric Apps](https://learn.microsoft.com/en-us/fabric/apps/data-models) — activation de Data, entités, types et champs texte bornés.
3. [Read and write data with GraphQL](https://learn.microsoft.com/en-us/fabric/apps/read-write-data-graphql) — lecture, création, modification et limites de concurrence.
4. [Define data permissions](https://learn.microsoft.com/en-us/fabric/apps/data-permissions) — autorisations serveur et isolation des lignes par utilisateur.
5. [Choose a licensing option for Fabric Apps](https://learn.microsoft.com/en-us/fabric/apps/licensing) — différences entre les offres et fonctions disponibles.
6. [Connect Fabric Apps to Fabric data](https://learn.microsoft.com/en-us/fabric/apps/connectors) — opérations prises en charge et identité utilisée sur les sources.
7. [What are Fabric Apps?](https://learn.microsoft.com/en-us/fabric/apps/overview) — services, authentification, responsabilités et cas moins adaptés.
8. [Pricing for Fabric apps on capacity](https://learn.microsoft.com/en-us/fabric/apps/pricing) — consommation des services dans le parcours avec Capacity.

---
title: Fabric multi-région : Shortcuts ou modèle sémantique partagé ?
url: https://blog.antoinewang-tech.com/p/fabric-multi-region-shortcuts-modele-partage
date: 2026-12-01
author: Antoine Wang
source: substack
---

# Fabric multi-région : Shortcuts ou modèle sémantique partagé ?

Hello les masters Fabric 👋

Merci d’être toujours plus nombreux à nous rejoindre ! Ça fait plaisir de vous retrouver pour parler Power BI et Fabric.

Vos équipes travaillent dans plusieurs régions, mais elles ont besoin des mêmes données. **OneLake peut leur servir de socle commun dans Microsoft Fabric**, sans que chaque métier reconstruise son propre stockage.

Commun ne veut pas dire centralisé dans une seule région : OneLake est un espace logique partagé, et les données conservent leur emplacement physique. Les Shortcuts permettent de les référencer depuis d’autres Workspaces sans dupliquer les fichiers sources.

Mais avant le premier Shortcut, une question mérite d’être posée : **voulez-vous donner aux métiers des tables pour construire leurs modèles, ou un modèle déjà préparé pour créer leurs rapports ?**

C’est le choix que je vous propose d’examiner à partir d’un test de partage interrégion. La création du modèle a échoué sur le parcours OneLake, puis a fonctionné en Direct Lake sur SQL. Ce résultat est utile, mais il ne répond pas à lui seul à la question de l’architecture à retenir.

Mon objectif aujourd’hui : vous aider à choisir **où placer l’autonomie, qui porte la sécurité et qui assume les coûts**. La gouvernance d’abord ; les Shortcuts et le mode de connexion ensuite.

## ⚡ En 30 secondes

> **Ce qu’il faut retenir :**
>
> * **Ouvrir les tables donne une autonomie de construction.** Les métiers peuvent créer leurs modèles, mais doivent en assumer les définitions et l’exploitation.
> * **Partager le modèle mutualise les règles métier.** L’autonomie porte sur les rapports ; limiter réellement l’accès au modèle exige aussi une configuration adaptée de la connexion.
> * **Le choix de gouvernance vient avant le choix technique.** Dans mon test, Direct Lake sur SQL a fonctionné après une erreur sur le parcours OneLake. Cela ne fait pas du SQL une obligation universelle en multi-région.

---

## 1. Deux façons de partager, deux formes d’autonomie

Pour rendre ce choix concret, reprenons le scénario du test : **France Central en A** pour la source, **Korea Central en B** pour l’équipe consommatrice. Ces régions illustrent le trajet ; ce n’est pas un benchmark.

### Approche 1 : vous ouvrez les tables, les métiers construisent

Vous sélectionnez des tables préparées en A. L’équipe B dispose de son Workspace, crée un Lakehouse avec des Shortcuts vers ces tables, puis construit son propre modèle sémantique.

**Le trajet :** tables Delta en A → Shortcuts dans le Lakehouse en B → modèle et calcul DAX en B.

**Ce que vous gagnez :** l’équipe peut créer ses relations, ses mesures et croiser les tables partagées avec ses données locales. Avec une capacité distincte en B, vous séparez aussi sa charge DAX de celle du modèle central.

**Ce que vous acceptez :** un modèle supplémentaire à maintenir, des règles de sécurité à gérer et, potentiellement, plusieurs définitions d’un même indicateur. Partager la table des ventes ne garantit pas que tout le monde calcule le même chiffre d’affaires.

Je retiendrais cette approche si vos métiers ont un véritable besoin de modélisation et les compétences pour l’assumer. L’équipe source reste responsable de la qualité et du schéma des tables ; l’équipe consommatrice devient responsable de son modèle. Un Shortcut ne transporte pas les mesures DAX d’un modèle central.

### Approche 2 : vous préparez le modèle, les métiers créent les rapports

Vous gardez les tables et le modèle sémantique en A. Les rapports créés en B utilisent ce modèle en **connexion active**, sans modèle local supplémentaire. Un modèle composite construit sur un modèle distant serait une autre architecture.

**Le trajet :** rapport en B → modèle et calcul DAX en A → lecture des tables en A → résultats vers le rapport.

**Ce que vous gagnez :** vos rapports réutilisent les mêmes relations, les mêmes mesures et les mêmes règles de sécurité. Les métiers gardent la main sur leurs rapports sans reconstruire le modèle.

**Ce que vous acceptez :** une nouvelle mesure partagée ou une évolution de structure passe par l’équipe propriétaire du modèle. La charge DAX reste en A : les rapports supplémentaires ne répartissent pas automatiquement le calcul entre régions.

**Je privilégierais cette approche si votre priorité est de partager les mêmes indicateurs.** Mais elle suppose que l’équipe qui maintient le modèle puisse accompagner les besoins métier. Sinon, le socle commun risque de devenir un point d’attente.

## 2. Donner de l’autonomie, sans ouvrir plus que nécessaire

Pour moi, c’est ici que le choix devient concret. « Vous avez accès aux données » est trop vague. **Est-ce un accès aux tables pour construire, ou un accès au modèle pour analyser ?** Les permissions doivent traduire cette différence.

**Si vous ouvrez les tables :** l’équipe métier peut être Contributor dans son Workspace B, pour créer son Lakehouse, ses Shortcuts et son modèle. Cela ne lui donne aucun droit dans le Workspace A. Côté source, accordez la lecture sur les tables sélectionnées via les rôles OneLake appropriés, avec le droit Read sur l’élément.

Ne donnez pas Contributor en A uniquement pour débloquer un Shortcut : ce rôle ouvre bien davantage que les tables souhaitées. De même, ReadAll n’est pas une permission limitée à une seule table. Le constructeur doit pouvoir écrire dans le Lakehouse qui porte le Shortcut et lire sa cible.

**Si vous partagez le modèle :** donnez Read et Build aux auteurs qui créent leurs rapports. Ils peuvent être Contributor dans leur Workspace de rapports B sans recevoir de droit d’édition sur le modèle en A. Pour un lecteur, Read sur le rapport et le modèle suffit côté contenu ; Build n’est pas nécessaire pour consulter.

Build permet de créer de nouvelles analyses, pas de modifier les relations ou mesures du modèle partagé. Ce n’est donc ni un droit d’édition du modèle, ni une restriction à quelques visuels prédéfinis.

**Le point à ne pas manquer avec Direct Lake :** si vous voulez que les métiers n’accèdent qu’au modèle, utilisez une connexion à **identité fixe, avec SSO désactivé**, et ne leur donnez pas de droits sur la source. Sur le parcours SQL, cette identité doit disposer de Read sur l’élément source et de SELECT sur les tables nécessaires. Le propriétaire du modèle doit aussi conserver les droits requis pour son actualisation.

Avec SSO activé, chaque utilisateur doit au contraire être autorisé sur la source. Et, sur le parcours Direct Lake sur SQL avec des Shortcuts internes, le propriétaire du Lakehouse qui les porte doit pouvoir lire la cible. Ce sont plusieurs responsabilités à vérifier, pas un seul bouton de partage.

Concernant la sécurité, vous pouvez filtrer les lignes avec la **RLS** et protéger des tables ou colonnes avec l’**OLS** du modèle. Attention : la RLS du modèle ne s’applique pas aux Admin, Member ou Contributor du Workspace qui l’héberge. Un lecteur avec Build reste, lui, soumis à cette RLS.

**La règle terrain :** si vous ouvrez aussi les tables à un utilisateur, ne comptez pas sur la sécurité du modèle pour protéger ses autres chemins d’accès. Les deux approches peuvent coexister, mais le contrat doit être clair.

Enfin, laisser les métiers créer leur Workspace ne leur donne pas un budget de calcul illimité. La création dépend des règles du tenant ; l’affectation à une capacité dépend d’autres droits. Convenez d’un propriétaire et d’un budget, en plus des licences Power BI applicables.

## 3. Le test : une erreur sur le parcours OneLake, un succès sur SQL

Dans le Lakehouse qui exposait les tables par Shortcuts, j’ai lancé la création d’un modèle sémantique depuis l’interface du Lakehouse, par le parcours OneLake. Résultat : **« Query Evaluation »**.

* En passant ensuite par le **SQL analytics endpoint du même Lakehouse** et en choisissant **Direct Lake sur SQL**, la création a fonctionné.

**Le modèle qui a fonctionné dans ce test est donc en Direct Lake sur SQL, pas en Direct Lake sur OneLake.** Pour autant, je n’en déduis pas que la variante OneLake est incompatible avec tous les Shortcuts inter-région. L’erreur ne suffit pas à en identifier la cause.

Un point mérite d’être clarifié : « sur SQL » ne veut pas dire que toutes vos requêtes passent par le moteur SQL. L’endpoint sert à découvrir les tables et à contrôler les permissions. Tant que la requête reste en Direct Lake, les colonnes sont chargées depuis OneLake et le DAX est calculé dans le modèle.

Des vues SQL ou une sécurité au niveau des lignes définie dans SQL peuvent provoquer un repli DirectQuery, s’il est autorisé. Vous ne mesurez alors plus le même chemin. Une sécurité définie dans le modèle est une autre couche.

Microsoft documente une limite régionale : le modèle ne peut pas être créé directement dans une autre région que son Workspace source. Le contournement décrit côté SQL consiste à **créer le Lakehouse en B, y placer les Shortcuts vers A, puis créer le modèle sur ce Lakehouse local**. C’est la différence entre l’emplacement présenté au modèle et celui des fichiers.

Ce que je vous invite à retenir de ce retour : vérifiez la variante réellement créée et testez avec un compte lecteur. Un succès avec vos droits d’administrateur ne valide ni les accès des métiers, ni le coût, ni les performances en production.

## 4. Sans copie ne veut pas dire sans coût

Le Shortcut évite de dupliquer les fichiers sources. Il ne rend pas gratuits la lecture, la mémoire et le calcul. C’est la distinction que je vous conseille de garder en tête au moment de chiffrer votre architecture.

**Avec un modèle local en B**, le stockage source reste en A, mais les lectures via les Shortcuts et le calcul DAX consomment les ressources de B. Plusieurs modèles peuvent charger les mêmes colonnes chacun dans leur mémoire.

**Avec le modèle partagé en A**, vous mutualisez les mesures et la mémoire du modèle, mais aussi sa charge : les nouveaux rapports sollicitent toujours la capacité A. Placer un rapport en B ne déplace pas son moteur DAX.

Les **Capacity Units (CU)** mesurent la consommation de calcul. Plus de CU consommées sur une capacité déjà achetée ne signifie pas automatiquement une facture supplémentaire. En revanche, une nouvelle capacité, un changement de taille ou des dépassements payants activés peuvent modifier votre budget.

Et **le réseau** ? la page tarifaire Fabric annonce encore une facturation réseau à venir, avec un préavis d’au moins 90 jours. Ne transformez pas cela en promesse de gratuité permanente : revérifiez la rubrique Networking au moment de chiffrer.

Regardez ensuite les consommations de A et B dans Capacity Metrics, puis les montants réellement facturés dans Azure Cost Management.

## 5. Le vrai choix : quelle complexité voulez-vous laisser aux métiers ?

Ce test m’a amené à une question plus utile que « quel bouton fonctionne ? » : **que voulez-vous permettre à vos équipes de faire sans dépendre de vous ?**

Si elles veulent analyser les mêmes indicateurs, leur demander de reconstruire les relations et les mesures n’est pas forcément leur rendre service. Un modèle préparé leur laisse l’autonomie sur les rapports, sans leur transférer toute la mécanique.

Si elles doivent inventer une nouvelle analyse ou croiser des données locales, un modèle central peut au contraire devenir une dépendance. L’accès aux tables prend alors du sens, avec des responsabilités et un budget assumés.

**Ma conviction : une bonne plateforme ne montre pas toute sa complexité. Elle donne à chacun la liberté dont il a besoin, au bon niveau.**

OneLake rapproche les données. Il ne décide pas à votre place qui garantit le chiffre d’affaires, qui maintient les modèles et qui paie le calcul. Vous pouvez éviter les copies de fichiers tout en multipliant les définitions métier et le temps passé à rapprocher deux rapports.

Le coût complet ne s’arrête donc pas à la capacité : ajoutez les licences, la maintenance, le support et les évolutions. Centraliser peut mutualiser ce travail ; tout centraliser peut aussi ralentir les équipes. Aucun des deux choix n’est gagnant par défaut.

**Derrière chaque choix technologique, votre modèle de gouvernance détermine le mode de consommation à privilégier.** Commencez par savoir qui décide, qui construit et qui assume. Choisissez ensuite la technique qui rend cette organisation viable.

---

## 🔗 À lire dans Fabric Mastery

* [Direct Lake en production : configuration, performance et limites](https://blog.antoinewang-tech.com/p/direct-lake-voici-ce-que-cest-vraiment) — pour reprendre le fonctionnement du moteur et le risque de repli.
* [Maintenance des tables Delta dans Microsoft Fabric](https://blog.antoinewang-tech.com/p/maintenance-table-delta-lakehouse-fabric) — pour travailler l’organisation des fichiers sources.
* [Fabric Chargeback vs Capacity Metrics : refacturer les CU](https://blog.antoinewang-tech.com/p/fabric-chargeback-vs-capacity-metrics) — pour distinguer consommation, répartition interne et facture.

## 📚 Ressources pour aller plus loin

Pour vérifier ces choix dans votre environnement, les références officielles utiles, consultées le 24 novembre 2026 :

* [OneLake](https://learn.microsoft.com/en-us/fabric/onelake/onelake-overview) et [sécurité des Shortcuts](https://learn.microsoft.com/fabric/onelake/onelake-shortcut-security) — socle logique, droits et identités.
* [Sécurité Direct Lake](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-security-integration) — identité fixe, SSO et permissions sources.
* [Rôles des Workspaces](https://learn.microsoft.com/fabric/fundamentals/roles-workspaces) et [RLS Power BI](https://learn.microsoft.com/fabric/security/service-admin-row-level-security) — distinguer auteurs, lecteurs et droits d’édition.
* [Direct Lake overview](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-overview) — variantes et limites régionales.
* [Consommation OneLake](https://learn.microsoft.com/en-us/fabric/onelake/onelake-capacity-consumption) et [tarification Fabric](https://azure.microsoft.com/en-us/pricing/details/microsoft-fabric/) — attribution des ressources et statut de la facturation réseau.
* [Gestion des Capacities](https://learn.microsoft.com/fabric/admin/capacity-settings) — délégation et affectation des Workspaces.

---
title: 'Partie 2 : observations dans le cadre de la définition de la portée du projet'
description: Découvrez la stratégie de contenu, les couches E/S, les types de ressources et la segmentation d’audience dans AEM Screens. Découvrez les parties de la journée, les exigences des opérations métier et les considérations de préparation du site.
contentOwner: jsyal
content-type: reference
topic-tags: digital-signage-networks-basics
products: SG_EXPERIENCEMANAGER/6.5/SCREENS
docset: aem65
feature: Overview
role: User, Developer
level: Beginner
exl-id: 7814ee96-9220-45b6-b56e-b48a9da9a319
TQID: 'https://experienceleague.adobe.com/KlRNE9SBHb1VaJJX2noHY-qzGoEOqFLKD22L3vDJ1K8'
product_v2:
  - id: a27b4747-2f72-4fb7-9936-be5d11dd2c4a
    internal-label: Experience Manager Screens
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ae478996-b206-4712-9b0c-dc78a2644453
    internal-label: Integrations
  - id: f18e6c98-d21a-4444-b84b-f327ce464de4
    internal-label: Integrations
  - id: b844878e-e10f-4719-b9dc-dd9b362335de
    internal-label: Configuration and administration
subfeature_v2:
  - id: d60b52d2-425a-4695-8bae-976f27c4fef5
    internal-label: Overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: fc314d1d-7cb9-4a38-8dbd-8f9b6478f40d
    internal-label: Content strategy
  - id: ff2b9b37-92e0-45fc-b853-379d44c08c89
    internal-label: Audience segmentation
source-git-commit: 6da8abce615318ac06ac4f2cf1c8c4576a3818dc
workflow-type: tm+mt
source-wordcount: '704'
ht-degree: 92%
---
# Partie 2 : observations dans le cadre de la définition de la portée du projet {#part-considerations-as-projects-are-scoped}

>[!IMPORTANT]
>Ce contenu est valide pour AEM on-premise/AMS (AEM 6.5LTS et AEM 6.5). Pour le contenu AEM as a Cloud Service Screens, reportez-vous au guide [AEM as a Cloud Service](https://experienceleague.adobe.com/fr/docs/experience-manager-cloud-service/content/screens-as-cloud-service/overview/introduction).

Cette page présente le deuxième volet d’une série en cinq parties conçue pour aider les membres de l’équipe à mieux comprendre les aspects d’avant-vente liés à la mise en œuvre réussie de déploiements AEM Screens.

## Vue d’ensemble {#overview}

Le tutoriel suivant couvre les éléments qui doivent être identifiés lors de la phase de découverte du projet. Il couvre également les contributions des parties prenantes pour évaluer le projet et les préparatifs nécessaires à une conception appropriée.

Les principaux composants d’un programme de signalétique numérique requis pour réussir un déploiement sont les suivants :

* Stratégie de contenu
* Exigences opérationnelles
* Découverte de l’environnement informatique et réseau
* Exigences audiovisuelles
* Spécifications de l’équipement
* Préparation du site

>[!NOTE]
>
>Définissez une stratégie de contenu qui prend en compte la manière dont l’application utilise les ressources logicielles, matérielles et de connectivité pour fournir la valeur prévue.

## Résumé des points à prendre en compte dans un projet de signalétique numérique {#summary-of-project-considerations-in-a-digital-signage}

Lors de l’élaboration d’une stratégie de contenu, plusieurs points sont à prendre en compte, dont les exigences en matière de couches d’E/S, de types de ressources, de segments d’audience et de planification des tranches horaires.

### Couches d’E/S {#i-o-layers}

Les E/S permettent la lecture conditionnelle de contenu en fonction de la perception de la proximité de l’audience. Par exemple, lorsqu’un capteur détecte la proximité, la lecture du contenu peut passer d’un contenu « d’attraction » ou passif à un contenu « d’engagement » ou à une lecture interactive. Cette fonctionnalité s’avère particulièrement utile dans les applications où l’on souhaite diffuser du contenu basé sur les caractéristiques de l’audience.

### Types de ressources de contenu {#content-asset-types}

Pour vous aider à comprendre l’intention de la clientèle finale concernant les ressources de contenu, tenez compte des points suivants :

* Le contenu est-il adapté aux campagnes papier, télévisées ou web ?
* Le contenu est-il constitué d’images statiques ou de modèles incorporant des composants alimentés dynamiquement ?
* Les animations sont-elles lues en tant que programmes vidéo ou HTML ?
* Existe-t-il des intégrations tierces à partir de services d’abonnement à des contenus, de réseaux sociaux, d’agrégation RSS ou d’appels d’API ?
* Quelles sont les exigences de résolution d’image ?
* Les écrans ont-ils des proportions 16:9 standard ou sont-ils personnalisés ? Portrait ou Paysage ?
* Des murs vidéo multiécrans sont-ils requis ? Dans ce cas, quelles sont les configurations ?
* Le contenu est-il lié aux revenus d’exploitation ou de publicité et nécessite-t-il des stratégies de basculement pour éviter les temps d’inactivité ?

### Segmentation d’audience, tranches horaires {#audience-segmentation-day-parts}

L’inclusion de stratégies de tranches horaires peut permettre aux clientes et clients finaux de segmenter leur contenu. Cela peut vous aider à cibler les messages vers la bonne audience au bon moment. Cette fonctionnalité s’avère particulièrement efficace pour les réseaux de publicité ou de vente au détail où de nombreux contributeurs et contributrices de contenu constituent l’ensemble d’une playlist.

### Exigences opérationnelles {#business-operations-requirements}

Il est également important de définir les opérations commerciales durant les conversations sur la stratégie de contenu. La formalisation des besoins d’assistance de la clientèle finale permet de gérer les attentes après le déploiement, en veillant à ce que les efforts d’assistance soient mesurés de manière appropriée.

### Exigences audiovisuelles {#a-v-requirements}

Les scénarios de montage doivent également être définis, tout comme les considérations relatives à l’accès aux appareils pour l’entretien de l’équipement. Cela a une incidence non seulement sur les recommandations initiales en matière de main-d’œuvre et d’équipement d’installation, mais aussi sur les besoins permanents en matière de service et d’assistance.

### Préparation du site {#site-readiness}

La dernière étape du processus d’avant-vente consiste à déterminer l’état de préparation du site. La préparation peut être facilitée par des relevés sur site qui capturent les détails du site, du projet et de l’avancement. L’état de préparation du site capture essentiellement l’état actuel d’un emplacement avant l’installation, en reprenant tous les éléments que la clientèle doit préparer ou prévoir de traiter avant l’arrivée d’un technicien ou d’une technicienne. En général, cette liste de contrôle comprend des éléments tels que l’électricité, les données, l’enlèvement des meubles et l’élimination de la poussière.

## Partie 2 : tutoriel vidéo sur les observations dans le cadre de la définition de la portée du projet {#part-video-tutorial-on-considerations-as-projects-are-scoped}

Suivez le tutoriel ci-dessous pour en savoir plus sur la stratégie de contenu, les couches d’E/S, les types de ressources et la segmentation d’audience. Découvrez les tranches horaires, les besoins opérationnels et les considérations de préparation du site.

### Considérations relatives à la définition de la portée du projet

>[!VIDEO](https://video.tv.adobe.com/v/3507212?captions=fre_fr)

*Découvrez la stratégie de contenu, les couches d’E/S, les types de ressources et la segmentation d’audience. Découvrez les tranches horaires, les exigences opérationnelles et les considérations de préparation du site.*

## Étape suivante {#the-next-step}

Comprenez les éléments qui sont identifiés lors de la découverte du projet, ainsi que les contributions des parties prenantes pour évaluer le projet et préparer une conception appropriée. Découvrez les principaux termes utilisés dans un plan de projet global. Ces termes comprennent le cycle du projet, les actions entourant les tests matériels, la preuve de concept, les pilotes et les déploiements.

Pour plus d’informations, consultez **[Tests, PDV, pilotes et déploiements](testing-pocs-pilots-rollouts.md)**.


---
layout: page
abstract_page: true
title: "Operational Research and Machine Learning applied to the long-term planning of the global upstream Supply Chain at Renault"
permalink: /abstracts/2026/12-11-mathis-brichet/
---

**Speaker:** Mathis Brichet  
**Date:** Friday 11 December 2026

## Abstract

This thesis stems from Renault's worldwide inbound supply chain, where hundreds of thousands of part flows travel from suppliers to plants through a network of consolidation platforms. Transportation planning and network design decisions arise there at a scale that prevents the application of standard optimization methods. We jointly develop models, algorithms and software tools that remain applicable at this scale.

We first introduce a shipper-oriented transportation planning problem integrating routing, bin-packing consolidation and regularity. A formulation on two coupled time-expanded graphs is exploited by an Iterated Local Search whose high-performance implementation is part of the method. Deployed in production at Renault, this approach is generalized in the open-source library `TransportationPlanningOptimization.jl`.

We then study network design under demand uncertainty, through a two-stage stochastic model selecting platforms and coherent supplier districts. Scenarios are learned from industrial data. To coordinate them, we use learning as dimensionality reduction within a decomposition–coordination algorithm whose oracle is a large neighborhood search.

Finally, we generalize this construction into a simple architecture that improves combinatorial heuristics by learning only a small number of parameters.

## Résumé

Cette thèse trouve son origine dans la chaîne logistique amont mondiale de Renault, où des centaines de milliers de flux de pièces transitent des fournisseurs vers les usines via un réseau de plateformes de consolidation. Les décisions de planification du transport et de conception du réseau s'y posent à une échelle qui empêche l'application des méthodes classiques d'optimisation. Nous développons conjointement des modèles, des algorithmes et des outils logiciels qui restent applicables à cette échelle.

Nous introduisons d'abord un problème de planification du transport du point de vue du chargeur, intégrant acheminement, consolidation par bin packing et régularité. Une formulation sur deux graphes espace-temps couplés est exploitée par une recherche locale itérée dont l'implémentation haute performance fait partie de la méthode. Déployée en production chez Renault, cette approche est généralisée dans la bibliothèque open source TransportationPlanningOptimization.jl.

Nous étudions ensuite la conception du réseau sous incertitude de la demande, via un modèle stochastique à deux étapes sélectionnant plateformes et districts de fournisseurs cohérents. Les scénarios sont appris à partir de données industrielles. Pour les coordonner, nous utilisons l'apprentissage comme réduction de dimension, au sein d'un algorithme de décomposition–coordination dont l'oracle est une recherche à grand voisinage.

Enfin, nous généralisons cette construction en une architecture simple qui améliore des heuristiques combinatoires en n'apprenant qu'un petit nombre de paramètres.

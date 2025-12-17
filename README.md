# HackTonApp@2025

Bienvenue dans ce hackathon.  
- Cinq heures trente.
- Trente et un cerveaux.
- Une IA.
- Et un plan de transport qui n’attend que vous.

---

## 🎯 Objectif

Concevoir **un calculateur d’itinéraires multi-modal** (marche, bus, tram, train, etc.)  
en s’appuyant sur **OpenTripPlanner (OTP)**,  
**avec l’intelligence artificielle comme principal levier de conception et de développement**.

Ce hackathon n’est **pas** un test technique.  
C’est une **expérience collective** pour :

- Lever les freins à l’usage de l’IA dans le développement informatique
- Montrer que l’IA peut aider **tous les métiers**, pas seulement les devs
- Explorer de nouvelles manières de concevoir un produit digital

---

## 🧠 Principe fondamental

> **L’IA est votre copilote.**  
> Elle peut conduire, lire la carte, traduire le GPS…  
> Mais VOUS décidez de la destination.

Vous pouvez l’utiliser pour :
- Comprendre ce qu’est OpenTripPlanner
- Explorer les possibilités de son API
- Générer du code, du pseudo-code ou des schémas
- Créer une interface (ou expliquer comment elle devrait fonctionner)
- Reformuler une idée métier en logique technique
- Débloquer un problème que vous ne comprenez pas

Vous pouvez :
- Écrire du code ... mais ce n'est pas le but
- Ne pas en écrire
- Copier, adapter, jeter, recommencer

Tout est autorisé, sauf rester bloqué.

---

## 🧰 Outils mis à disposition

Aucun outil n’est imposé.  
Mais pour vous faire gagner du temps (et éviter de réinventer la roue carrée), voici quelques points d’entrée utiles.

### 🧑‍💻 Antigravity — IDE Google (IA-first)
Antigravity est un IDE en ligne orienté **développement assisté par IA**.  
Il permet de prototyper rapidement, poser des questions sur le code, explorer des APIs et itérer sans friction.

👉 Page de téléchargement / accès :  
https://antigravity.dev/

Utilisable par :
- profils techniques
- profils non techniques
- curieux pressés
- explorateurs méthodiques

---

### 🗺️ OpenTripPlanner (OTP)
OpenTripPlanner est le moteur de calcul d’itinéraires utilisé dans ce hackathon.  
Il permet de calculer des trajets multi-modaux à partir de données de transport public et de mobilité douce.

👉 Documentation officielle :  
https://docs.opentripplanner.org/

Vous y trouverez notamment :
- les concepts clés d’OTP
- la structure des requêtes
- les formats de réponse
- des exemples d’API (REST / GraphQL selon configuration)

⚠️ **Important**  
Vous n’avez pas besoin de tout comprendre pour avancer.  
L’IA est parfaitement capable de vous aider à lire, interpréter et exploiter cette documentation.

---

Les projets de ce hackathon auront besoin de **visualiser des itinéraires sur une carte**.  
Pour cela, nous recommandons l’usage du duo **MapLibre + MapTiler**.

Ce choix permet :
- une cartographie moderne et performante
- une intégration simple (même en prototype)
- une compatibilité parfaite avec des données d’itinéraires (OTP)
- une solution ouverte, sans dépendance à Google Maps

---

### 🔍 MapLibre, c’est quoi ?

**MapLibre** est une librairie open-source de cartographie interactive pour le web.

Concrètement, elle permet :
- d’afficher une carte interactive dans une page web
- d’ajouter des marqueurs, lignes, polylines (itinéraires)
- de zoomer, déplacer, styliser la carte
- d’afficher des données de transport ou de géolocalisation

👉 Site officiel :  
https://maplibre.org/

MapLibre est **la “visionneuse”**.  
Elle a besoin de données cartographiques pour fonctionner.

---

### 🌍 MapTiler, c’est quoi ?

**MapTiler** fournit :
- les **fonds de carte**
- les **styles visuels**
- les **services de géocodage** (recherche d’adresses)
- une infrastructure prête à l’emploi

👉 Site officiel :  
https://www.maptiler.com/

MapTiler est **la source de données cartographiques** utilisée par MapLibre.

---

### 🔑 Créer un compte MapTiler et obtenir une clé API

Pour utiliser MapTiler, une **clé API** est nécessaire.  
Bonne nouvelle : la création de compte est rapide et gratuite.

#### Étapes :

1. Rendez-vous sur :  
   https://www.maptiler.com/cloud/

2. Cliquez sur **Create account**  
   (email ou compte Google possible)

3. Une fois connecté :
   - accédez au **Dashboard**
   - repérez votre **API Key**

4. Copiez cette clé  
   → elle sera utilisée dans votre code pour afficher la carte

💡 Le plan gratuit est largement suffisant pour un hackathon.

---

### 🧠 Comment l’utiliser pendant le hackathon

Vous pouvez demander à l’IA :
- comment initialiser une carte MapLibre
- comment utiliser une clé MapTiler
- comment afficher un itinéraire sur une carte
- comment placer des marqueurs (départ, arrivée, arrêts)
- comment styliser une carte simplement

Exemples de questions utiles à poser à l’IA :
- *« Montre-moi un exemple simple de carte MapLibre avec MapTiler »*
- *« Comment afficher une polyline d’itinéraire sur une carte ? »*
- *« Explique-moi ce code comme si je n’étais pas développeur »*

---

### ⚠️ Rappel important

Vous **n’avez pas besoin** de :
- maîtriser la cartographie
- comprendre tous les concepts géographiques
- optimiser quoi que ce soit

L’objectif est :
> **voir un itinéraire sur une carte, même de manière imparfaite.**

Le reste est du bonus.

---

💡 **Rappel**  
Ces outils sont des **facilitateurs**, pas des obligations.  
Si vous préférez vos outils habituels, un autre IDE : c’est parfaitement valide.

## ⏱️ Déroulé de la journée

### 🕘 9h → 9h30 — Mise en place
- Constitution libre des équipes (solo ou groupe)
- Lecture de ce README
- Premier échange avec votre IA

### 🕘 9h30 → 12h30 — Hackathon (partie 1)
- Idéation
- Exploration
- Premiers essais
- Premiers détours imprévus (c’est normal)

### 🕑 14h → 15h — Hackathon (partie 2)
- Consolidation
- Ajustements
- Préparation de la présentation

### 🕒 15h → 16h — Présentation des projets
- Démo ou explication
- Le chemin parcouru compte autant que le résultat

---

## 🗺️ Le sujet (volontairement minimal)

> **Développer un calculateur d’itinéraires multi-modal basé sur OpenTripPlanner (OTP).**

Vous trouverez les URL des instances OTP ci-dessous :

- Normandie : https://otp-nor.maasify.io/
- Auvergne Rhône-Alpes : https://otp-ara.maasify.io/
- Île-de-France : https://otp-idf.maasify.io/
- Bourgogne-Franche-Comté : https://otp-bfc.maasify.io/
- Haut de France : https://otp-hdf.maasify.io/
- Pays-de-la-Loire : https://otp-pdl.maasify.io/
- Centre-Val de Loire : https://otp-cvl.maasify.io/
- Provence-Alpes-Côte d'Azur : https://otp-paca.maasify.io/
- Occitanie : https://otp-occ.maasify.io/
- Nouvelle-Aquitaine : https://otp-naq.maasify.io/
- Bretagne : https://otp-bre.maasify.io/
- Grand Est : https://otp-ges.maasify.io/
- Corse : https://otp-cor.maasify.io/


Rien de plus.  
À vous d’inventer la suite.

---

## 🛠️ Liberté totale

### Fonctionnalités possibles (exemples)
- Calcul d’itinéraires simples ou multiples
- Comparaison de modes de transport
- Visualisation cartographique
- Interface conversationnelle
- API
- ...

### Technologies
- Front, back, mobile, script, no-code, low-code
- JavaScript, TypeScript, Python, PHP, autre
- Framework ou zéro framework

**Aucune stack imposée.  
Aucune stack interdite.**

---

## 🧭 Guide / Aide (si vous ne savez pas par où commencer)

Ce hackathon a volontairement peu de consignes.  
Voici **un chemin possible**, pas une obligation.

### 1️⃣ Comprendre le problème (avec l’IA)
Commencez par demander à l’IA :
- Ce qu’est OpenTripPlanner
- À quoi ressemble une requête OTP
- Ce que signifie “calcul d’itinéraires multi-modal”
- Quels types de données sont renvoyés (temps, étapes, modes…)

Objectif : **comprendre le terrain avant de tracer la route**.

---

### 2️⃣ Explorer l’API OTP
Avec l’IA :
- Analysez une requête type (REST ou GraphQL selon l’instance)
- Identifiez les paramètres clés :
  - Point de départ / arrivée
  - Date et heure
  - Modes de transport
  - Nombre d’itinéraires
- Regardez la structure de la réponse

Objectif : **savoir ce que vous pouvez exploiter**, même sans tout comprendre.

---

### 3️⃣ Choisir une ambition réaliste
Posez-vous une seule question :
> *« Qu’est-ce que je veux être capable de montrer dans 5h30 ? »*

Par exemple :
- Un itinéraire affiché sur une carte
- Une liste d’itinéraires lisible
- Une timeline textuelle
- Un prototype fonctionnel mais moche
- Un concept très clair mais partiellement implémenté

Objectif : **finir quelque chose**, même petit.

---

### 4️⃣ Construire avec l’IA (vraiment)
L’IA peut :
- Générer une page HTML complète
- Expliquer ligne par ligne un script
- Transformer une réponse OTP en affichage compréhensible
- Décoder une géométrie d’itinéraire
- Proposer une architecture simple

N’hésitez pas à lui dire :
- “Explique-moi ce code”
- “Simplifie”
- “Fais comme si je n’étais pas développeur”
- “Propose une alternative plus simple”

Objectif : **avancer sans rester bloqué par la technique**.

---

### 5️⃣ Accepter l’imparfait
Votre projet peut être :
- Fragile
- Partiel
- Peu optimisé
- Très verbeux

Ce n’est pas grave.

Ce hackathon n’évalue pas :
- La propreté du code
- La performance
- La complétude fonctionnelle

Il valorise :
> **la compréhension, l’expérimentation et l’apprentissage.**

---

## 📦 Livrable attendu

À la fin du hackathon, vous devez avoir :
- Du code
- Un prototype (ou pas)
- Des prompts
- Des captures
- Des schémas
- Un README enrichi expliquant :
  - L’idée de départ
  - Ce que vous avez réalisé
  - Le rôle de l’IA
  - Ce que vous feriez avec plus de temps

Tout format est acceptable.

---

## 🎤 Présentation (15h → 16h)

Lors de votre passage, essayez de répondre à :
1. Quelle était l’idée initiale ?
2. Pourquoi ce choix ?
3. Comment l’IA vous a aidé (ou pas) ?
4. Ce qui a été simple
5. Ce qui a été difficile
6. Ce que vous avez appris

Il n’y a :
- Pas de classement
- Pas de gagnant
- Pas de perdant

Seulement des équipes qui repartent avec **moins de freins qu’en arrivant**.

---

## 🚀 Dernier rappel

Ce hackathon n’est pas là pour prouver que l’IA est magique.  
Il est là pour montrer qu’elle est **utilisable, imparfaite, mais puissante**.

Essayez.  
Ratez.  
Comprenez.  
Recommencez.

Bon hackathon.

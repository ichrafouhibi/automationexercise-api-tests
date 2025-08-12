# 🔌 Projet QA – Tests Manuels API : AutomationExercise.com

---

## 🧾 Présentation

Ce projet a pour but de tester manuellement l’API REST fournie par le site de démonstration [AutomationExercise.com](https://automationexercise.com).  
L’objectif est de pratiquer les tests d’API à l’aide de **Postman**, en analysant les réponses, les statuts et les comportements fonctionnels.

---

## 🧰 Outils utilisés

- **Postman** : pour exécuter et valider les requêtes API  
- **Newman** : exécution automatisée de la collection Postman en ligne de commande  
- **Node.js et npm** : environnement pour Newman et ses plugins  
- **CSV** : documentation des cas de test  
- **Git & GitHub** : versionnement et partage du projet  

---

## 🌐 Base URL de l’API
https://automationexercise.com/api

---

## 📂 Structure du projet

| Dossier / Fichier             | Description                                           |
|------------------------------|-----------------------------------------------------|
| `test-cases-api.csv`          | Cas de test manuels pour chaque endpoint             |
| `postman_collection.json`     | Export de la collection Postman                      |
| `postman_environment.json`    | Fichier environnement avec variable `base_url`      |
| `bug-reports/`                | Rapports de bugs rencontrés lors des tests           |
| `README.md`                   | Ce fichier de documentation                          |
---

## 🔍 Endpoints testés

| Méthode | Endpoint             | Description                            |
|---------|----------------------|----------------------------------------|
| GET     | `/productsList`      | Récupère tous les produits             |
| GET     | `/brandsList`        | Récupère toutes les marques            |
| GET     | `/searchProduct`     | Recherche de produit par mot-clé       |
| POST    | `/createAccount`     | Création d’un nouveau compte utilisateur |
| DELETE  | `/deleteAccount`     | Suppression d’un compte utilisateur    |

---



## ✅ Statut du projet

- [x] Cas de test documentés
- [x] Requêtes exécutées via Postman
- [x] Export collection Postman
- [ ] Captures d’écran (facultatif)
- [ ] Rapport final (à venir)

---

## 🚀 Exécution automatisée avec Newman

### Prérequis

- Node.js installé (v12 ou supérieur recommandé)  
- npm installé (livré avec Node.js)

### Installation des dépendances

Dans le dossier du projet, lancez les commandes suivantes :

```bash
npm init -y
npm install newman newman-reporter-html --save-dev

--- 

### Lancer la collection
### Exécution simple (avec affichage dans la console) :

```bash
npx newman run postman_collection.json -e postman_environment.json
Exécution avec génération d’un rapport HTML (rapport.html) :

```bash
bash
Copier
Modifier
npx newman run postman_collection.json -e postman_environment.json -r cli,html --reporter-html-export rapport.html

## 🙋‍♀️ Réalisé par

**Ichraf Ouhibi** – Testeuse QA manuelle & API  
📫 [linkedin.com/in/ouhibi-ichraf](https://www.linkedin.com/in/ouhibi-ichraf/)



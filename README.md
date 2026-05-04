# Projet Python PFA - Analyse de données

## Description

Script Python permettant d’automatiser l’analyse des données de ventes d’une entreprise e-commerce.  
Il lit un fichier CSV, effectue les calculs financiers (CA Brut, CA Net, TVA), affiche un résumé et exporte les résultats dans un nouveau fichier.

---

## Prérequis

- Python 3.10+ installé
- VS Code
- Git

---

## Installation

### 1. Création de l’environnement virtuel

Sous VS Code, ouvrez le terminal intégré et tapez :

python -m venv .venv

---

### 2. Activation et sélection de l’interpréteur

Appuyez sur Ctrl + Shift + P (Palette de commandes)  
Recherchez : Python: Select Interpreter  
Sélectionnez l’interpréteur qui pointe vers le dossier .venv  

Une fois sélectionné, l’environnement apparaît en bas à droite dans VS Code.

---

### 3. Installation des dépendances

pip install pandas matplotlib

---

### 4. Sauvegarde des dépendances

pip freeze > requirements.txt

---

## Utilisation

### 1. Générer les données

python data_generator.py

---

### 2. Lancer l’analyse

python main.py

---

## Bonus : Lecture dynamique

Le programme peut lire un fichier CSV saisi par l’utilisateur :

taper le nom du fichier csv : ventes.csv

---

### Exemple de résultat

Fichier chargé avec succès  
CA total : 138.0  
ID max : 103  

---

## Formules utilisées

CA Brut = Prix × Quantité  
CA Net = CA Brut × (1 - Remise / 100)  
TVA (20%) = CA Net × 0.20  

---

## Fichiers du projet

data_generator.py : génère le fichier ventes.csv  
main.py : analyse les données  
ventes.csv : fichier de données  
resultats_final.csv : résultats générés  
requirements.txt : dépendances  
README.md : documentation  
.gitignore : fichiers ignorés  

---

## Ordre d’exécution

python data_generator.py  
python main.py  

---

## Mise en place du dépôt Git et GitHub

git init  
git add .  
git commit -m "Initial commit"  
git remote add origin URL_DU_REPO  
git branch -M main  
git push -u origin main  

---

## Auteur

ghodhbani ghofrane   

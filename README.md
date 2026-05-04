Projet Python PFA - Analyse de données
## Description
Script Python qui automatise l'analyse des données de ventes d'une entreprise e-commerce.
Il lit un fichier CSV, effectue tous les calculs financiers (CA Brut, CA Net, TVA), affiche un résumé et exporte les
résultats. 


## sructure du projet  
pfa_ventes/
 ventes.py              # Script principal
├── ventes.csv             # Données de ventes (généré automatiquement)
├── resultats_final.csv    # Résultats exportés (généré à l'exécution)
├── graphiques_ventes.png  # Graphiques Matplotlib (bonus)
├── requirements.txt       # Dépendances Python
└── README.md 
    ventes_dynamique.py             # C'est pour la lecture dynamique 
## Installation & Configuration
1. Prérequis

Python 3.10+ installé sur votre machine
VS Code installé
Git installé
2. Créer l’environnement virtuel
       Dans le terminal intégré VS Code :
                   python -m venv .venv
3. Installer les dépendances
    pip install pandas matplotlib

4. Sauvegarder les dépendances
      pip freeze > requirements.txt    

## Utilisation 
   lancer  data_generator.py automatiquement


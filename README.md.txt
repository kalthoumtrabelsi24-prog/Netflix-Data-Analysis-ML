#  Analyse Netflix avec Pandas et Machine Learning

## Description du projet

Ce projet consiste à analyser un dataset contenant des films et séries disponibles sur Netflix.

L’objectif est de pratiquer :
- Le nettoyage des données avec Pandas
- L’analyse exploratoire des données
- La visualisation graphique
- Une introduction au Machine Learning
- L’export des résultats vers Excel

##  Dataset utilisé

Le dataset utilisé est `netflix_titles.csv`.

Il contient des informations comme :
- Titre
- Type : Film ou Série
- Pays
- Date d’ajout sur Netflix
- Durée
- Genre
- Rating
- Réalisateur
- Casting

##  Technologies utilisées

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Openpyxl
- VS Code

##  Analyses réalisées

Les analyses principales sont :

- Répartition Films vs Séries
- Top des pays producteurs
- Top des genres les plus fréquents
- Évolution du catalogue Netflix par année
- Analyse des ratings
- Machine Learning pour prédire Film ou Série

##  Machine Learning

Un modèle `RandomForestClassifier` a été utilisé pour prédire si un contenu est un film ou une série.

Variables utilisées :
- Durée
- Année d’ajout
- Pays
- Rating

##  Export Excel

Les résultats sont exportés dans le fichier :

```text
Netflix_Analysis.xlsx
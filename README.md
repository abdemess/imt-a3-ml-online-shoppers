# Prédire les achats en ligne à partir de la navigation

Projet d’apprentissage automatique · IMT Atlantique · 2026–2027

Peut-on repérer les visites qui se terminent par un achat à partir des informations de navigation ?

| Notebook | Contenu | Exécution |
| --- | --- | --- |
| [Étude principale](notebooks/online_shoppers.ipynb) | Exploration, comparaison des modèles, réglage des hyperparamètres et conclusion | [Ouvrir dans Colab](https://colab.research.google.com/github/abdemess/imt-a3-ml-online-shoppers/blob/main/notebooks/online_shoppers.ipynb) |
| [Essais non concluants](notebooks/failed_experiments.ipynb) | Limites de l’exactitude, surapprentissage et compromis entre classement et détection | [Ouvrir dans Colab](https://colab.research.google.com/github/abdemess/imt-a3-ml-online-shoppers/blob/main/notebooks/failed_experiments.ipynb) |

Les deux notebooks s’exécutent indépendamment. Dans Colab, choisir **Exécution → Tout exécuter**. Le [fichier CSV](data/online_shoppers_intention.csv) est chargé directement depuis ce dépôt.

Nous avons utilisé scikit-learn 1.8.0 et pandas 2.2.3. Les deux notebooks utilisent la graine 42. La répartition des groupes peut changer selon la version de scikit-learn.

Source des données • [Online Shoppers Purchasing Intention, UCI](https://archive.ics.uci.edu/dataset/468/online)

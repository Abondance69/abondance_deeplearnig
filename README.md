# Bureau d'Analyse Terrestre - Détection des Canulars d'OVNI

Ce projet contient les scripts et le rapport d'analyse pour le Bureau d'Analyse Terrestre concernant la détection automatique de canulars dans les relevés d'OVNI.

## Contenu du dépôt
* `analyse.py` : Script principal effectuant le chargement, le nettoyage, le preprocessing et l'entraînement du modèle (Phases 1 à 12).
* `partie3.py` : Module complémentaire gérant les analyses d'impact financier, de calibration, d'explicabilité et de dérive (Phases 13 à 18).
* `RAPPORT.md` : Rapport complet et détaillé destiné au Conseil.
* `canulars_par_annee.png` : Graphique d'évolution historique des canulars généré automatiquement.

## Lancement
Pour exécuter l'ensemble de l'analyse et régénérer le rapport ainsi que les graphiques, lancez simplement :
```bash
python analyse.py
```
Les dépendances requises sont `pandas`, `scikit-learn`, `numpy` et `matplotlib`.

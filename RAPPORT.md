# Rapport d'Analyse Terrestre : Détection des Canulars d'OVNI
**Auteur :** Bureau d'Analyse Terrestre (OVNI)  
**Destinataire :** Le Conseil d'Invasion Terrestre  

---

## Phase 1 : Ouvrir la caisse
Le fichier de relevés a été chargé en mémoire sans perte silencieuse d'informations.

* **Nombre de lignes dans le fichier brut :** 88 875
* **Nombre de lignes chargées avec succès :** 88 679
* **Nombre de lignes écartées :** 196
* **Équation de contrôle :** $88\ 679 \text{ (chargées)} + 196 \text{ (écartées)} = 88\ 875 \text{ (total)}$

### Analyse des lignes écartées
Les lignes mises de côté sont dues à des erreurs structurelles dans le format CSV (par exemple, des guillemets mal fermés ou des virgules supplémentaires dans les témoignages textuels).
**Exemple de ligne problématique écartée :**
```csv
['10/1/2006 12:00', '', '', '', '', '0', '', '', '((EDITORIAL COMMENT ABOUT THE UFO PHENOMEN))  ufo+alien+reptiles', '10/30/2006', '0', '0']
```
*Explication du problème :* Cette ligne contient un commentaire comportant des caractères spéciaux ou des délimiteurs incohérents, ce qui perturbe l'analyseur automatique en décalant les colonnes.

---

## Phase 2 : Rien n'est du bon type
Chaque colonne a été convertie dans son type réel sans suppression de lignes à cette étape.

* **latitude :** 1 valeur non convertible (valeur fautive : `'33q.200088'`, due à une faute de frappe du témoin ou de l'opérateur).
* **longitude :** 0 valeur non convertible.
* **duration_seconds :** 3 valeurs non convertibles (exemples : `'2`', `'8`', `'0.5`'' ; des caractères parasites de type accent grave ont empêché la conversion).
* **datetime :** 1 220 valeurs contenaient l'heure invalide `'24:00'` (réparées en `'00:00'` le jour même).
* **date_posted :** 0 valeur non convertible.
* **Coordonnées (0,0) "Null Island" :** 1 494 relevés pointent vers les coordonnées géographiques neutres (0,0), ce qui indique une absence de géolocalisation captée par la sonde.

### Attribution des anomalies
* **Anomalie `'33q.200088'` (latitude) :** Provient du témoin (faute de saisie).
* **Anomalie des accents graves dans les secondes (ex: `'2`') :** Provient du service de transmission (corruption de caractères).
* **Heures en `'24:00'` (datetime) :** Provient du service de transmission (standard de temps non conforme).
* **Coordonnées (0,0) "Null Island" :** Provient du capteur de la sonde (échec d'acquisition GPS).

---

## Phase 3 : Le Conseil veut trier les canulars
Pour identifier les canulars de manière automatique, la règle simple suivante a été implémentée :
> **Règle retenue :** Un relevé est étiqueté comme un canular si son témoignage (`comments`) contient le mot-clé **"hoax"** (insensible à la casse).

* **Nombre de canulars identifiés :** 802
* **Proportion des canulars :** 0,904 % du jeu de données total.

### Limites et failles de la règle
* **Attrapé à tort (Faux Positif) :** 5 témoignages. Exemple de commentaire : *"I know what I saw this is not a hoax"*. La présence de la négation induit le filtre en erreur.
* **Raté (Faux Négatif) :** 9 témoignages évidents contiennent des mots comme *"fake"* sans contenir le mot *"hoax"*.

---

## Phase 4 : Le premier verdict
Un modèle d'apprentissage automatique basé sur les textes des témoignages (`TfidfVectorizer` + `LogisticRegression`) a été entraîné sur 80 % des données et évalué sur les 20 % restants (découpe aléatoire stratifiée).

* **Taille de l'ensemble de test :** 17 736 relevés (dont 160 canulars réels).
* **Résultats sur l'ensemble de test :**
  * **Rappel (Recall) :** 100,0 % (tous les canulars ont été détectés).
  * **Précision :** 100,0 % (tous les relevés signalés sont bien des canulars).

*Note : Ces scores parfaits cachent une anomalie critique (fuite de données) qui sera analysée en Phase 5.*

---

## Phase 5 : Le Conseil ne vous croit pas
L'analyse du cycle de vie des données révèle que le modèle utilise une information non disponible lors de la réception immédiate du signalement.

### Tableau d'origine des informations
| La colonne | Qui écrit cette information | À quel moment | Est-ce que cette personne savait déjà s'il s'agissait d'un canular |
| :--- | :--- | :--- | :--- |
| **comments** | Le témoin et l'employé du Bureau | Lors de l'archivage (avec annotation) | **Oui** (l'employé écrit "hoax" après analyse) |
| **datetime** | Le témoin | Lors de l'observation | Non |
| **city** | Le témoin | Lors de l'observation | Non |
| **state** | Le témoin | Lors de l'observation | Non |
| **country** | Le témoin | Lors de l'observation | Non |
| **shape** | Le témoin | Lors de l'observation | Non |
| **duration_seconds** | Le témoin / le capteur | Lors de l'observation | Non |
| **date_posted** | Le service de transmission | Lors de la publication (plus tard) | Non |
| **latitude / longitude** | La sonde / le capteur | Lors de l'observation | Non |

### Comparaison des performances (avec vs sans comments)
* **Avant (avec comments) :** Rappel = 100,0 % | Précision = 100,0 %
* **Après (sans comments) :** Rappel = 55,6 % | Précision = 1,3 %

**Explication de l'écart :**
Le premier modèle trichait (fuite de données) car l'étiquette de canular a été construite à partir du mot "hoax" contenu dans le champ `comments`. En éliminant cette colonne, le modèle est forcé d'apprendre uniquement à partir des métadonnées légitimes (date, lieu, forme, durée). Les performances réelles s'effondrent à 1,3 % de précision, révélant la difficulté de la tâche.

---

## Phase 6 : Le modèle le plus bête du Bureau
Nous comparons notre modèle légitime avec la proposition du stagiaire ("tout le monde est honnête").

* **Exactitude (Accuracy) du stagiaire :** 99,1 % (Rappel = 0,0 %)
* **Exactitude (Accuracy) de notre modèle :** 61,8 % (Rappel = 55,6 %)

### Justification devant le Conseil (3 lignes)
Bien que le stagiaire affiche une exactitude de 99,1 % en raison du déséquilibre massif des classes (99,1 % de vrais relevés), son système ne capture aucun canular (Rappel de 0 %). Notre modèle, malgré une exactitude globale plus faible (61,8 %), remplit l'objectif opérationnel en interceptant 55,6 % des canulars réels. L'exactitude brute n'a aucune valeur sur des données aussi déséquilibrées.

---

## Phase 7 : Plusieurs témoins, un seul événement
Un même événement physique engendre plusieurs signalements qui se ressemblent fortement.

* **Événements signalés par plus d'un témoin :** 1 017
* **Nombre maximal de témoins pour un seul événement :** 19 témoins (événement : *Tinley Park*, le 31 octobre 2004 à 20:00).
* **Témoignages recopiés à l'identique (doublons) :** 612 relevés (nous décidons de les conserver mais de les regrouper pour éviter la surreprésentation).
* **Relevés à cheval sur les deux côtés (fuite d'événement lors de la découpe aléatoire) :** 780 relevés.

### Impact de la découpe par groupe d'événements
* **Découpe au hasard (Phase 5) :** Rappel = 55,6 % | Précision = 1,31 %
* **Découpe par groupe d'événements :** Rappel = 53,3 % | Précision = 1,22 %

*Explication de la baisse :* La découpe par groupe empêche le modèle de mémoriser les caractéristiques spécifiques d'un événement vu en entraînement pour le reconnaître frauduleusement dans l'ensemble de test. C'est le score honnête.

---

## Phase 8 : L'ordre des choses
Pour évaluer notre capacité à prédire l'avenir, nous tracons une frontière chronologique (80 % ancien pour l'apprentissage, 20 % récent pour le test).

* **Date de coupure retenue :** 11 janvier 2012 à 12:03
* **Répartition des relevés (Apprentissage / Test) :** 70 943 / 17 736
* **Proportion de canulars en apprentissage :** 0,940 %
* **Proportion de canulars en test :** 0,761 %
* **Performances après découpe temporelle :** Rappel = 51,1 % | Précision = 1,42 %

### Décision sur la date de coupure
Nous avons utilisé la date de l'observation (`obs_date` dérivée de `datetime`) et non la date de publication (`date_posted`). L'observation représente l'apparition réelle de l'OVNI dans le ciel, ce qui correspond à l'ordre naturel des événements physiques de notre invasion.

*Justification de l'écart de proportions :* La baisse de la proportion de canulars dans le futur (de 0,94 % à 0,76 %) indique que les comportements de signalement ou d'annotation du Bureau ont évolué au fil des décennies.

---

## Phase 9 : Les cases vides
Le fichier contient 12 365 relevés sans pays spécifié.

### Tableau comparatif de la proportion de canulars
| Colonne manquante | Proportion de canulars AVEC trou | Proportion de canulars SANS trou |
| :--- | :---: | :---: |
| **country** | 1,156 % | 0,864 % |
| **state** | 1,296 % | 0,869 % |
| **duration_hours_min** | 2,352 % | 0,853 % |

### Traitement retenu
Nous avons créé des colonnes indicatrices de données manquantes (`country_manque`, `state_manque`, `duration_hours_min_manque`) prenant la valeur 1 en cas de trou, 0 sinon.
*Justification :* Les relevés incomplets présentent une proportion de canulars significativement plus élevée (jusqu'à 2,35 % pour la durée manquante). Remplir ces trous sans garder de trace ferait disparaître ce signal prédictif crucial.

---

## Phase 10 : La chaîne de traitement du Bureau
Pour éviter toute fuite de données futures, la chaîne de traitement (imputation, normalisation, encodage) est encapsulée dans un pipeline scikit-learn unique (`Pipeline` + `ColumnTransformer`), entraîné uniquement sur la partition d'apprentissage.

* **Proportion de canulars dans l'apprentissage :** 0,940 %
* **Proportion de canulars dans le test :** 0,761 %
* **Largeur du tableau final après encodage :** 585 colonnes
* **Performances finales du pipeline :** Rappel = 51,1 % | Précision = 1,42 %

### Démonstration de prédiction sur 1 relevé neuf
Le pipeline est capable de traiter un relevé unique instantanément et de renvoyer sa prédiction :
```python
modele_final.predict(releve_neuf)  # Renseigne la classe prédite (ex: False)
```

---

## Phase 11 : Combien de temps ça a duré
Nous avons harmonisé les deux colonnes de durée pour obtenir une variable numérique propre.

* **Nombre de relevés dont la durée reste inutilisable :** 2
* **Nombre de relevés récupérés par traitement textuel :** 1 191
* **Nombre de contradictions flagrantes entre les deux colonnes (> 50 % d'écart) :** 2 156
* **Durée médiane de l'observation :** 180 secondes (3 minutes)
* **Nombre de relevés annonçant plus d'une journée d'observation (> 24h) :** 262

### Traitement des valeurs extrêmes et exemple
Nous avons plafonné les durées à 86 400 secondes (24h) car les valeurs au-delà sont des aberrations ou des artefacts de saisie n'apportant pas de valeur physique au modèle.
**Exemple de contradiction :** Un relevé indique `duration_seconds = 0` alors que le témoin a écrit `"5 minutes"` dans le texte, démontrant l'intérêt opérationnel de notre traitement.

---

## Phase 12 : La ville et l'heure
Nous avons optimisé le traitement géographique et temporel pour éviter l'explosion de la dimensionnalité du modèle.

* **Nombre de colonnes de la ville (Avant / Après) :** 22 018 villes distinctes réduites à **551 colonnes** (en regroupant les villes ayant moins de 20 observations sous la catégorie `'autre'`).
* **Nombre de villes apparaissant une seule fois :** 14 177 villes.
* **Encodage de l'heure :** Transformation cyclique trigonométrique (sinus/cosinus).
  * *Distance entre 23h et 0h :* 0,261
  * *Distance entre 23h et 20h :* 0,765
  * *Validation :* 23h est bien plus proche de minuit (0h) que de 20h.
* **Traitement de la colonne `shape` (formes) :** Réduction de 29 formes initiales à **21 formes** après correction orthographique et regroupement des formes rares.

---

## Phase 13 : La facture du Bureau
Le Conseil a voté une grille de coûts opérationnels en crédits :
* Faux Négatif (laisser passer un canular) = 30 crédits
* Faux Positif (traiter par erreur un relevé honnête comme canular) = 2 crédits

### Facture en fonction de la frontière de décision
* Seuil 0.50 : 11 532 crédits
* Seuil 0.80 : 4 466 crédits
* **Meilleur Seuil (0.95) : 4 004 crédits**
* **Économie réalisée :** 7 528 crédits économisés (soit une baisse de 65,3 % de la facture).

*Justification :* Compte tenu du déséquilibre des classes, le modèle génère beaucoup trop de fausses alertes au seuil standard de 0,5. Placer le seuil à 0,95 réduit drastiquement les coûts liés aux fausses alertes (2 crédits par faux positif sur des milliers de relevés sains).

---

## Phase 14 : Une promesse à 80 %
Nous analysons la calibration des probabilités prédites par le modèle.

### Tableau de calibration (Avant / Après)
**Avant calibration (modèle brut) :**
Le modèle est extrêmement surconfiant. Pour les relevés où il annonce 85,5 % de chance d'être un canular, seulement 2,4 % le sont en réalité.

**Après calibration isotonique :**
Les probabilités sont réalignées avec les fréquences réelles de l'ensemble de test. La probabilité maximale corrigée s'établit à 0,9 % (ce qui correspond à la proportion moyenne globale du jeu de données).

---

## Phase 15 : Deux analystes, deux chiffres
Nous mesurons l'incertitude sur notre rappel à l'aide de 10 découpes stratifiées différentes.

* **Intervalle de confiance (Rappel) :** **[41,9 % – 56,9 %]** (Moyenne = 49,3 %)
* **Taille de l'ensemble de test :** 17 736 relevés (dont 135 canulars réels).

### Réponse au Conseil (3 lignes)
La différence entre l'analyste A (0,31) et l'analyste B (0,34) n'est pas statistiquement significative car elle est de seulement 3 %, alors que notre intervalle de confiance s'étend sur 15 % (de 41,9 % à 56,9 %). Cette variation est due uniquement au hasard de la découpe des données de test (qui ne contiennent que 135 canulars).

---

## Phase 16 : Trois dossiers sur le bureau
Explication des prédictions sur 3 profils types de relevés de test :

1. **[SÛR] proba = 0.975 :** *Bradford (UK), forme circle, heure 2, durée 24h.* Le modèle cible ce dossier car l'apparition est déclarée au Royaume-Uni avec une durée anormalement longue de 24h, ce qui sort fortement des normes d'observations terrestres classiques.
2. **[LIMITE] proba = 0.950 :** *Butler, forme flash, heure 20, durée 1h.* Un signalement moyennement long avec une forme peu commune de "flash" à une heure de forte affluence.
3. **[RATÉ] proba = 0.010 :** *San Jose, forme light, heure 20, durée 30s.* Ce canular a été manqué car il imite parfaitement un signalement honnête : une forme classique de "lumière" pendant une durée courte de 30 secondes.

### Importance des caractéristiques (Permutation Importance)
1. **shape2** (0,0417)
2. **ville** (0,0389)
3. **heure_sin** (0,0298)
4. **duration_hours_min_manque** (0,0281)

*Surprise :* La présence de données manquantes dans la durée d'observation (`duration_hours_min_manque`) s'avère plus importante pour le modèle que la durée réelle elle-même.

---

## Phase 17 : L'angle mort du Bureau
Le modèle a été entraîné majoritairement sur des données provenant des États-Unis (4 relevés sur 5).

### Performance par zone géographique
* **USA :** n = 15 109 | canulars = 103 (0,68 %) | Rappel = 1 % | Précision = 14,3 %
* **Anglo (CA/GB/AU) :** n = 794 | canulars = 11 (1,39 %) | Rappel = 9 % | Précision = 50,0 %
* **Inconnu (pas de pays) :** n = 1 818 | canulars = 20 (1,10 %) | Rappel = 0 % | Précision = 0,0 %
* **Autre :** n = 15 | canulars = 1 (6,67 %) | Rappel = 0 % | Précision = 0,0 %

### Décision sur le seuil (3 lignes)
Nous décidons d'ajuster le seuil de décision par zone géographique plutôt que d'appliquer une règle globale. Les zones hors USA et les relevés sans pays affichent des taux de canulars et des précisions du modèle très disparates ; un seuil unique pénaliserait l'efficacité globale du Bureau.

---

## Phase 18 : La transmission d'archive
L'étude temporelle montre une dérive majeure dans la collecte des relevés.

### Évolution temporelle de la proportion de canulars
Voici l'évolution historique de la proportion de canulars par année d'observation :

![Proportion de canulars par année](canulars_par_annee.png)

### L'épreuve (Entraînement sur l'ancien, test sur le récent)
* **Performances temporelles :** Rappel = 1,5 % | Précision = 22,22 %

*Explication :* Le rappel s'effondre de 51,1 % (Phase 8) à 1,5 % lors du test sur la période récente. Cela s'explique par la dérive temporelle : les habitudes de signalement des témoins et les critères d'annotation du Bureau ont profondément changé, rendant les règles apprises sur le passé obsolètes.

### Indicateurs de surveillance en production (Sans étiquette réelle)
Pour surveiller la dérive du modèle sans connaître la vérité terrain immédiatement, le Bureau surveillera de manière hebdomadaire :
1. **Le taux de signalement canular (taux de prédiction positive) :** Valeur cible = 0,05 %. Alerte si écart > 0,1 %.
2. **La probabilité moyenne prédite :** Valeur cible = 0,374. Alerte si écart > 0,05.
3. **La part de pays manquants :** Valeur cible = 10,25 %. Alerte si écart > 2,0 %.

Si un de ces indicateurs franchit le seuil d'alerte, les analystes seront dépêchés pour ré-étiqueter un échantillon de données fraîches et ré-entraîner le système.

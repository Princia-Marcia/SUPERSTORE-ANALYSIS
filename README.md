# 📊 Analyse des Performances Commerciales — Superstore
Analyse statistique non paramétrique des interactions entre produits, performances régionales et marges pour optimiser la stratégie commerciale.
Source du dataset : https://www.kaggle.com/datasets/vivek468/superstore-dataset-final/data

## 🎯 Objectif

Comprendre les facteurs qui influencent la profitabilité d'une entreprise de distribution en explorant les relations entre :
- Les **variables qualitatives** (Région, Catégorie, Segment, Mode de livraison)
- Les **variables quantitatives** (Profit, Sales, Discount, Quantité)

## 🔬 Méthodologie

Les données ne suivant pas une distribution normale, des **tests non paramétriques** ont été appliqués :

| Type de relation | Test utilisé | Usage |
|---|---|---|
| Quali × Quali | **Khi-deux χ²** | Lien entre deux variables catégorielles |
| Quali × Quanti | **Kruskal-Wallis** | Effet d'une variable catégorielle sur une variable continue |
| Quanti × Quanti | **Spearman ρ** | Corrélation entre deux variables continues |

## 📈 Résultats clés

### Tests Khi-deux χ²
| Variables | χ² | p-value | Conclusion |
|---|---|---|---|
| Région × Catégorie | 3,66 | 0,7223 | Non significatif |
| Segment × Ship Mode | 28,10 | 0,0001 | Lien significatif |

### Tests Kruskal-Wallis
| Variables | H | p-value | Conclusion |
|---|---|---|---|
| Région → Profit | 227,90 | < 0,05 | Effet significatif |
| Catégorie → Profit | 445,90 | < 0,05 | Effet significatif |
| Segment → Profit | 4,37 | 0,1123 | Non significatif |

### Corrélations de Spearman
| Variables | ρ | Conclusion |
|---|---|---|
| Discount → Profit | **−0,54** | Corrélation négative modérée-forte |
| Sales → Profit | **+0,51** | Corrélation positive modérée |
| Quantité → Profit | **+0,23** | Corrélation positive faible |


## 💡 Enseignements principaux

1. **La politique de remise est le principal destructeur de marge** (ρ = −0,54) — les remises excessives ne sont pas compensées par le volume.
2. **La catégorie de produit est le facteur le plus discriminant** (H = 445,90) — toutes les catégories n'ont pas la même rentabilité.
3. **La région influence fortement le profit** (H = 227,90) — des disparités géographiques structurelles existent.
4. **Le segment client n'est pas un bon prédicteur du profit** (p = 0,11) — la segmentation actuelle n'est pas discriminante sur la marge.
5. **Le volume seul ne garantit pas la rentabilité** (ρ quantité = +0,23 seulement).


## ✅ Recommandations stratégiques

| Priorité | Action |
|---|---|
| 🔴 Urgente | Plafonner les remises, surtout sur les catégories à faible marge |
| 🔴 Urgente | Identifier et repositionner les catégories déficitaires |
| 🟡 Importante | Analyser les causes des écarts de rentabilité régionaux |
| 🟡 Importante | Optimiser la politique de livraison par segment |
| 🟢 Moyen terme | Cibler les ventes à fort volume sans remise |
| ⚪ À explorer | Repenser la segmentation client autour de la rentabilité |


## 🛠️ Technologies Utilisées

- **Jupyter Notebook**
- `pandas` — manipulation des données
- `scipy.stats` — tests statistiques (chi2_contingency, kruskal, spearmanr)
- `seaborn` / `matplotlib` — visualisations


## 👩‍💻 Auteure

**Princesse Marcelle Sen Seck**
Étudiante M2 MIAGE — Systèmes Intelligents Décisionnels | Université de Douala
[GitHub](https://github.com/Princia-Marcia) • [LinkedIn](https://www.linkedin.com/in/princesse-marcelle-sen)


## 📄 Licence

Ce projet est réalisé dans le cadre d'un projet personnel — Douala-Cameroun, 2025–2026.

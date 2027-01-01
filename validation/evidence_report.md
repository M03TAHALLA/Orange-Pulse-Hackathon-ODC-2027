# Rapport de preuves — Validation Orange Pulse (M6)

## 1. Métriques mesurées
- **Statut :** En attente des sorties gelées de l'équipe (baseline + modèle).
- **Cibles suivies :** macro-F1, rappel par classe, taux d'abstention, taux de correction humaine, latence p95 (< 2 s hors IA).
- **Source des résultats :** `validation/comparison_template.csv` (cas `C001` à `C010`).

## 2. Échecs, limites et cas non couverts
- **Cas négatifs / limites :** doublon (`C006`), informations manquantes (`C005`), ambiguïté (`C004`), blocage sécurité (`C009`), repli manuel (`C010`).
- **Limite actuelle :** pas d'accès au code backend ni aux données de production ; évaluation limitée aux cas synthétiques.

## 3. Rejeu sur données fictives / synthétiques
- **Périmètre :** prototype étudiant Fibre résidentiel Casablanca.
- **Protocole :** rejeu manuel ou scripté des cas de `validation/hold_out_cases.csv` une fois les noms de classes alignés avec l'équipe.

## 4. Conditions préalables avant tout usage réel
- Confirmation des formats d'entrée/sortie et des règles de la baseline.
- Vérification de l'absence de fuite inter-clients et du basculement propre en traitement manuel.
- Validation explicite des seuils de performance et de sécurité par l'équipe avant ouverture d'une Pull Request.

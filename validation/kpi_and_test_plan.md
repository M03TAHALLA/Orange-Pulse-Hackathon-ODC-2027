# Orange Pulse — Plan de validation et KPIs (M6)

- **Périmètre :** Prototype étudiant Fibre résidentiel Casablanca (données fictives / synthétiques uniquement ; pas d'accès production).
- **Rôle :** Évaluation indépendante (définition des KPIs, jeux de test isolés, vérification des limites et rapport de preuves).

## 1. KPIs cibles
- **Classification (Triage) :** macro-F1, rappel par classe, taux d'abstention, taux de correction (comparés à une règle simple).
- **Regroupement et alertes (Incident) :** précision/rappel des liens, faux positifs par jour simulé, délai de détection.
- **Performance démo (cible de revue) :** soumission p95 < 2 s (hors IA) à 10 utilisateurs simultanés sur machine déclarée.
- **Sécurité et gouvernance :** aucune fuite inter-clients, approbation humaine enregistrée avant publication, traçabilité d'audit.

## 2. Scénarios négatifs obligatoires
- Soumission en double (idempotence)
- Symptômes voisins non liés
- Données clairsemées / zone peu couverte
- Classification incertaine / champs manquants
- Service Triage indisponible (repli manuel)
- Service Incident indisponible (suivi individuel conservé)
- Identifiants invalides / accès non autorisé
- Suggestion rejetée (cas non clôturés)
- Publication répétée (pas de doublon)
- Symptômes persistants après résolution (réouverture)

## 3. Points à confirmer avec l'équipe
- Formats exacts des fixtures/sorties (Hiba, Chaimae, Mohammed)
- Définitions affichées dans le tableau de bord (Fatima)
- Seuils d'acceptation figés avant l'évaluation sur l'ensemble non vu

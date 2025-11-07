# 🧭 DESIGN DOC TEMPLATE — UNIVERSAL PROJECT FRAMEWORK  
**Auteur :** [Ton nom]  
**Date :** [AAAA-MM-JJ]  
**Statut :** Draft / Review / Validé  
**Relecteurs :** [Liste des reviewers]  
**Lien doc :** `docs/designs/[project-name].md`  

---

## 1️⃣ Résumé exécutif
> En 3 à 5 lignes, résume :
> - Quel problème ce projet résout.  
> - Pour qui il est destiné.  
> - Pourquoi il est important maintenant.  
> - Quelles métriques définiront le succès.

---

## 2️⃣ Contexte & Problème
- Décris la situation actuelle ou la douleur utilisateur.  
- Pourquoi la solution actuelle (ou l’absence de solution) est problématique.  
- Quelle est l’opportunité concrète (temps gagné, coût réduit, efficacité augmentée).  

---

## 3️⃣ Objectifs & Métriques de succès
| Objectif | KPI / SLO | Cible | Méthode de mesure |
|-----------|------------|--------|-------------------|
| Exemple : Réduire le temps de création d’une facture | Temps moyen par action | < 5 s | Logs |
| Exemple : Augmenter le taux de conversion | Utilisateurs payants / actifs | > 15 % | Analytics |
| Exemple : Améliorer la satisfaction client | NPS / feedback | > 4.5/5 | Enquêtes |

---

## 4️⃣ Requêtes client (si applicable)
> Détaille les besoins, objectifs, et contraintes fournis par le client.  
> Indique les livrables attendus et les critères de satisfaction.  
> 
> Exemple :
> - Le client veut une app SaaS de facturation IA avec authentification et génération automatique de PDF.
> - Livrables : MVP fonctionnel + documentation utilisateur.
> - Contraintes : budget < 5 000 $, délai 4 semaines.

---

## 5️⃣ Portée du projet
### ✅ In scope  
- Liste les fonctionnalités, cas d’usage et livrables inclus.

### ❌ Out of scope  
- Liste les éléments non inclus (pour éviter l’ambiguïté ou le scope creep).

---

## 6️⃣ Modèle conceptuel & flux utilisateur
> Décris les entités et leurs relations, ainsi que les flux critiques utilisateur.

---

## 7️⃣ Contraintes non fonctionnelles
| Catégorie | Exigence |
|------------|-----------|
| Performance | Latence < 2s sur 95e percentile |
| Sécurité | TLS, gestion des secrets |
| RGPD | Export, suppression, anonymisation |
| Observabilité | Logs, alertes, métriques |
| Scalabilité | 1k → 100k utilisateurs |
| Maintenabilité | Tests unitaires, documentation |
| Disponibilité | SLA 99.9 % |

---

## 8️⃣ Options d’architecture
| Option | Description | Avantages | Inconvénients |
|--------|--------------|------------|----------------|
| A | [Stack principale envisagée] | ... | ... |
| B | [Alternative] | ... | ... |

---

## 9️⃣ Analyse comparative et choix final
| Critère | Poids | Option A | Option B |
|----------|------:|----------:|----------:|
| Time-to-market | 30% | 5 | 3 |
| Scalabilité | 25% | 4 | 5 |
| Coût infra | 20% | 4 | 4 |
| Sécurité / conformité | 15% | 4 | 5 |
| DX / Recrutement | 10% | 5 | 3 |
| **Score final** | 100% | **4.5** | 4.2 |

> **Décision :** [Stack choisie]

---

## 🔟 Plan d’implémentation (convertible en fichier JSON)
| Epic | Tâches principales | Responsable | Estimation |
|------|--------------------|-------------|-------------|
| Auth & Users | Implémenter Supabase Auth | [Nom] | 2 j |
| Facturation Core | CRUD, PDF, validations | [Nom] | 5 j |
| IA Layer | Prompts, parsing, actions | [Nom] | 3 j |
| Stripe Integration | Checkout, Webhooks | [Nom] | 3 j |
| Observabilité | Logs, alertes | [Nom] | 2 j |

---

## 11️⃣ Estimation & Roadmap
| Phase | Durée | Livrables |
|--------|--------|------------|
| MVP | 3 semaines | Auth + CRUD + Stripe |
| IA | 2 semaines | Agent IA |
| Observabilité | 1 semaine | Monitoring |

---

## 12️⃣ Post-mortem & apprentissages
> Ce qui a bien fonctionné / à améliorer.

---

# 🧭 DESIGN DOC — Générateur Automatique de Design Docs (Next.js + shadcn/ui + OpenAI)  
**Auteur :** Gabriel Nadon  
**Date :** 2025-11-07  
**Statut :** Draft v2 (UI incluse)  
**Relecteurs :** [Tech lead, Product lead, Design]  
**Lien doc :** `docs/designs/design-doc-generator.md`  

---

## 1️⃣ Résumé exécutif
Construire un **générateur de Design Docs** avec **interface web** (Next.js + **shadcn/ui**), capable de produire un document complet conforme au **template universel** et de générer automatiquement un **fichier JSON des tâches** à partir de la section “Plan d’implémentation”.  
Le système s’appuie sur **OpenAI** (assisté par des prompts structurés) pour préremplir les sections à partir d’un **brief** ou d’un **prompt utilisateur**, tout en gardant un contrôle déterministe (post-processing, validations).

**Livrables** :  
- App Web (Next.js) avec UI shadcn/ui.  
- Génération Markdown + export `.md`.  
- Extraction automatique du tableau des tâches → export `.json` (conforme à `tasks.schema.json`).

---

## 2️⃣ Contexte & Problème
- La rédaction manuelle des Design Docs est longue, inconstante et sujette à l’oubli de sections critiques (PRR, risques, SLO).  
- Les PM/ingénieurs répètent les mêmes structures sans outillage.  
- Les tâches ne sont pas “machine-readable” : pas de JSON structurel.  

**Opportunité** : une UI simple qui **guide** la saisie (ou prend un brief), **génère** le doc complet, et **structure** les tâches pour intégration aux workflows (Linear/Jira/Notion importables via JSON).

---

## 3️⃣ Objectifs & Métriques de succès
| Objectif | KPI / SLO | Cible | Méthode |
|-----------|------------|--------|----------|
| Temps de génération (UI → MD) | Latence per request | < 3 s (sans appel IA) / < 10 s (avec IA) | métriques API |
| Conformité template | Sections présentes & ordre | 100 % | test snapshot |
| Qualité auto-remplissage | Score relecteur (1–5) | ≥ 4.5 | feedback |
| Export JSON valide | Taux de validation schema | 100 % | Ajv |

---

## 4️⃣ Portée du projet
### ✅ In scope  
- **UI Next.js + shadcn/ui** : formulaires guidés, éditeur, preview live.  
- **Intégration OpenAI** : completion ciblée par section (facultative, toggle).  
- **Génération Markdown** selon le template universel (ordre et sections verrouillés).  
- **Extraction des tâches** depuis le tableau “Plan d’implémentation” → **JSON** conforme au schema.  
- **Exports** : `.md`, `.json`, `.zip` (MD + JSON + schema).  
- **Mode offline** (sans OpenAI) : tout champ reste éditable manuellement.

### ❌ Out of scope (v1)  
- Auth multi-tenants, partage en équipe.  
- Persistences avancées (DB).  
- Intégrations directes Jira/Linear/Notion.  
- Génération PDF.

---

## 5️⃣ Modèle conceptuel & flux
```
User (brief/prompt) → UI (forms) → Section Builder → Markdown Composer → File(.md)
                                                    ↘ Task Table Parser → JSON(.json)
[optionnel] OpenAI Helper → propose du contenu par section → validation humaine
```
**Entités :**
- `ProjectMetadata` (auteur, date, reviewers, statut)  
- `Section` (id, label, content, required)  
- `Task` (epic, title, assignee, estimate, status, priority, deps)

---

## 6️⃣ Contraintes non fonctionnelles
| Catégorie | Exigence |
|------------|-----------|
| UI Performance | TTI < 2s, interactions instantanées |
| Sécurité | Aucune PII envoyée à l’API sans consentement explicite |
| Confidentialité | Option “No-Cloud” : IA off, tout en local |
| Observabilité | Logs client minimal + errors Sentry (option) |
| DX | Code FSD, fichiers < 350 lignes, composants réutilisables |

---

## 7️⃣ Options d’architecture
| Option | Description | Avantages | Inconvénients |
|--------|------------|-----------|----------------|
| **A** | Next.js (App Router) + shadcn/ui + OpenAI API | DX rapide, UI moderne, SSR/ISR | Dépendance API externe |
| **B** | Next.js + UI custom + sans IA | 100% offline | Perte d’assistance IA |
| **C** | Electron desktop + IA locale | Offline total | Poids app, complexité distribution |

**Décision : A.**

---

## 8️⃣ Architecture proposée
```
apps/web (Next.js, App Router)
 ├─ app/
 │   ├─ page.tsx (Landing + wizard)
 │   ├─ /generator
 │   │   ├─ page.tsx (Form + Preview)
 │   │   └─ actions.ts (server actions: composeMD, extractTasks)
 │   └─ api/openai/route.ts (proxy sécurisé → OpenAI, rate-limit)
 ├─ components/
 │   ├─ ui/* (shadcn/ui re-export: Button, Input, Textarea, Tabs, Accordion, Dialog, Sheet)
 │   ├─ DocEditor.tsx (éditeur Markdown light)
 │   ├─ SectionForm.tsx (form par section + validation Zod)
 │   ├─ TaskTable.tsx (tableau “Plan d’implémentation” + CSV import)
 │   └─ PreviewPane.tsx (render Markdown → preview)
 ├─ lib/
 │   ├─ template.ts (sections et ordre canoniques)
 │   ├─ markdown.ts (composeurs + guards de conformité)
 │   ├─ tasks.ts (parser table → JSON conforme schema)
 │   ├─ openai.ts (helper prompt par section, deterministic mode)
 │   └─ schema/
 │       └─ tasks.schema.json
 ├─ styles/ (shadcn + tailwind)
 └─ package.json
```
**UI** : shadcn/ui (Button, Input, Textarea, Tabs, Accordion, Dialog, Sheet, Toast).  
**IA** : OpenAI `gpt-4.1`/`gpt-4o` (ou version récente), appels sectionnalisés, température basse (0.2), **instructions système verrouillées** (ne pas modifier l’ordre/les titres).

---

## 9️⃣ Design UI (maquettes fonctionnelles)
### Pages & composants
- **/ (Landing/Wizard)** : choix “Brief rapide” vs “Remplissage guidé”, import d’un JSON/MD existant.  
- **/generator** :  
  - **Tabs** : _Brief_ | _Sections_ | _Plan d’implémentation_ | _Preview & Export_.  
  - **SectionForm** : accordéon par section (Résumé, Contexte, Objectifs, Portée, Modèle, Contraintes, Options, Choix, Archi, Flux, Risques, Tests, Déploiement, PRR, Implémentation, Roadmap, Post-mortem, Annexes).  
  - **TaskTable** : tableau éditable (shadcn `Table`) avec ajout ligne, import CSV, validation inline.  
  - **PreviewPane** : rendu Markdown live (remark) + bouton **Exporter (.md, .json, .zip)**.  
  - **OpenAI Assist (toggle)** : bouton “Proposer un contenu” par section → montre un diff, l’utilisateur accepte/édite.

### Lignes directrices UX
- Sauvegarde locale (localStorage) + bouton “Reset”.  
- Indication de complétude (progress bar basée sur sections requises).  
- Validation “conformité template” (toutes les sections présentes, ordre respecté).

---

## 🔟 Intégration OpenAI
- **Mode assisté par section** : envoyer uniquement le **brief + champs saisis + contraintes** et demander un brouillon **pour une section** (pas tout le document) → réduit la verbosité et facilite le contrôle.  
- **Guardrails** : post-processing qui :  
  1) **Interdit** d’ajouter/supprimer des sections.  
  2) **Normalise** tables (Objectifs, Roadmap, Implémentation).  
  3) **Tronque** toute PII détectée si “No-Cloud” activé.  
- **Proxy API** : route Next.js `/api/openai` qui gère la clé (jamais exposée côté client), **rate-limit** et logs.

---

## 1️⃣1️⃣ Sécurité & conformité
- **Clé OpenAI** côté serveur uniquement.  
- **No-Cloud Mode** (toggle global) : pas d’appel OpenAI, toutes les sections sont 100% manuelles.  
- Pas de stockage serveur en v1 (toutes les données restent côté client).  
- CSP restrictive, désactivation `dangerouslySetInnerHTML` (renderer Markdown safe).

---

## 1️⃣2️⃣ Plan de tests
| Type | Objectif | Outil |
|------|-----------|-------|
| Unit | `template.ts`, `markdown.ts`, `tasks.ts` | Vitest |
| Integration | `actions.ts` (composeMD/extractTasks) | Vitest |
| E2E | Flot complet UI (Brief → Export) | Playwright |
| Snapshot | Conformité titres/ordre sections | Vitest |
| Schema | Validation JSON des tâches | Ajv |

---

## 1️⃣3️⃣ Déploiement & packaging
- **Dev** : Vercel Preview.  
- **Prod** : Vercel (Edge/Node selon route).  
- **Exports** :  
  - `.md` (Design Doc)  
  - `.json` (tâches conformes `tasks.schema.json`)  
  - `.zip` (MD + JSON + schema)  
- **Rollback** : N-1 via Vercel.  

---

## 1️⃣4️⃣ Production Readiness Review (PRR)
| Élément | Statut |
|----------|--------|
| Monitoring basique (console/error boundary) | ✅ |
| Rate limiting proxy OpenAI | ✅ |
| Conformité template (validator) | ✅ |
| Tests E2E critiques | 🔜 |
| Runbook incidents | 🔜 |

---

## 1️⃣5️⃣ Plan d’implémentation (UI incluse)
| Epic | Tâches principales | Responsable | Estimation |
|------|--------------------|-------------|-----------|
| **UI Foundation** | Installer shadcn/ui, config Tailwind, thèmes | Gabriel | 1 j |
| **Wizard & Routing** | Pages `/` et `/generator`, Tabs & Accordions | Gabriel | 1 j |
| **Section Engine** | `template.ts`, `SectionForm`, validations Zod | Gabriel | 2 j |
| **Markdown Composer** | `markdown.ts`, preview live, export `.md` | Gabriel | 1 j |
| **Task Parser** | `tasks.ts` (table → JSON), export `.json`, schema | Gabriel | 1 j |
| **OpenAI Assist** | `/api/openai`, prompts par section, diff UI | Gabriel | 2 j |
| **Packaging** | Export `.zip` (MD+JSON+schema), tests & docs | Gabriel | 1 j |

---

## 1️⃣6️⃣ Estimation & Roadmap
| Phase | Durée | Livrables |
|------|-------|-----------|
| P1 (MVP sans IA) | 3 jours | UI + MD + JSON |
| P2 (IA assistée) | 3 jours | OpenAI + proxy + guardrails |
| P3 (Qualité) | 2 jours | Tests E2E + docs + polish |

---

## 1️⃣7️⃣ Annexes
- `tasks.schema.json` (validation).  
- Maquettes UI (liens Figma si dispo).  
- Exemples de prompts “par section” (système + user).  

---

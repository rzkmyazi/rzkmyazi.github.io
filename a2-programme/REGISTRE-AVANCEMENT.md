# REGISTRE D'AVANCEMENT — Parcours A2.1 (TIC MASTER)

> Registre de suivi de l'intégration. Une ligne = un pas réellement exécuté
> et vérifié. On n'inscrit ici que ce qui a été **testé**, jamais ce qui est
> prévu. Pour reprendre le travail, lire « Dernier pas » et « À reprendre ».

* Branche de livraison : `arena/9facba9d-rzkmyazi-github-io` (dépôt portail).
* Dossier du paquet : `a2-programme/` (dans ce dépôt).
* Application cible : dépôt `rzkmyazi/ticmaster` (branche `main`), **non
  modifiée depuis cette session** — voir « Livraison ».

---

## 1. État d'avancement

| Étape | État | Preuve |
|---|---|---|
| Analyse du manuel (6 PDF numérisés, OCR) | ✅ terminé | sommaire des 14 unités récupéré, OCR `/tmp/a2ocr/` |
| Architecture de référence A1 relevée | ✅ terminé | `app/blueprints/a1.py`, `app/a1_*`, `app/templates/allemagne/a1/` |
| Contenu : 14 unités (`u01`–`u14`) | ✅ terminé | `app/a2_contenu/u01.py` … `u14.py` |
| Contenu : 4 stations (`st1`–`st4`) | ✅ terminé | `app/a2_contenu/stations.py` |
| Contenu : HÖREN UND AUSSPRACHE | ✅ terminé | `app/a2_contenu/phonetique.py` |
| 19 évaluations (14 unités + 4 stations + 1 bilan global) | ✅ terminé | `EVALUATIONS` dans `a2_contenu` |
| Modèles de données `a2_*` | ✅ terminé | `app/a2_models.py` |
| Garde d'accès par niveau | ✅ terminé | `app/a2_acces.py` |
| Chargeur idempotent | ✅ terminé | `app/a2_chargement.py` |
| Blueprint `/allemagne/a2` | ✅ terminé | `app/blueprints/a2.py` |
| 15 gabarits | ✅ terminé | `app/templates/allemagne/a2/` |
| CSS + JS | ✅ terminé | `app/static/css/a2.css`, `app/static/js/a2.js` |
| Contrôle de cohérence du contenu | ✅ terminé | `verifier() == []` |
| Contrôle de complétude (16 formats/unité) | ✅ terminé | `verifier_contenu()["complet"] == True` |
| Tests d'intégration (90) | ✅ terminé | `tests/test_a2_1060.py` → `90 passed` |
| Script de vérification globale | ✅ terminé | `verifier_integration.py` → `VERDICT OK` |
| Correctifs d'intégration (3 fichiers) | ✅ terminé | `app/patches/appliquer_patches.py` |
| Application des correctifs **sur le dépôt ticmaster** | ⬜ **à faire** | nécessite une session sur `rzkmyazi/ticmaster` |

---

## 2. Compteurs (relevés le 2026-12-17)

```
modules      19   (14 unités + 4 stations + 1 phonétique)
leçons       57   (3 par module)
exercices   304   (16 par module)
évaluations  19   (14 d'unité + 4 de station + 1 bilan global)
formats      16   par module, les 16 attendus
paliers       3   découverte 4 · entraînement 7 · consolidation 5, par module
clés          uniques, stables : u01-l01, u01-l01-ex01, u01-eval, st1 …
```

| Module | Genre | Leçons | Exercices | Formats | Évaluation |
|---|---|---|---|---|---|
| `u01` | unité | 3 | 16 | 16 | `u01-eval` |
| `u02` | unité | 3 | 16 | 16 | `u02-eval` |
| `u03` | unité | 3 | 16 | 16 | `u03-eval` |
| `u04` | unité | 3 | 16 | 16 | `u04-eval` |
| `u05` | unité | 3 | 16 | 16 | `u05-eval` |
| `u06` | unité | 3 | 16 | 16 | `u06-eval` |
| `u07` | unité | 3 | 16 | 16 | `u07-eval` |
| `u08` | unité | 3 | 16 | 16 | `u08-eval` |
| `u09` | unité | 3 | 16 | 16 | `u09-eval` |
| `u10` | unité | 3 | 16 | 16 | `u10-eval` |
| `u11` | unité | 3 | 16 | 16 | `u11-eval` |
| `u12` | unité | 3 | 16 | 16 | `u12-eval` |
| `u13` | unité | 3 | 16 | 16 | `u13-eval` |
| `u14` | unité | 3 | 16 | 16 | `u14-eval` |
| `st1` | station | 3 | 16 | 16 | `st1-eval` |
| `st2` | station | 3 | 16 | 16 | `st2-eval` |
| `st3` | station | 3 | 16 | 16 | `st3-eval` |
| `st4` | station | 3 | 16 | 16 | `st4-eval` |
| `phonetique` | phonétique | 3 | 16 | 16 | — |
| **bilan global** | — | — | — | — | `global-a2-1` |

---

## 3. Correctifs d'intégration (applicables sur `ticmaster`)

| Fichier de l'application | Correctif | Ancre |
|---|---|---|
| `app/__init__.py` | enregistrer `a2_bp` après `a1_bp` | bloc `from .blueprints.a1 import bp as a1_bp` |
| `app/__init__.py` | graine `charger_programme` A2 après la graine A1 | bloc `from .a1_chargement import …` |
| `app/blueprints/allemagne.py` | `mes_cours()` fournit `acces_a2` | fonction `mes_cours` |
| `app/templates/allemagne/cours.html` | charge `css/a2.css` | balise `<link>` `a1.css` |
| `app/templates/allemagne/cours.html` | carte d'entrée A2.1 | carte `a1-entree` |

Application : après avoir copié le paquet dans `app/`, lancer
`python3 app/patches/appliquer_patches.py` (à la racine de `ticmaster`). Le
script est **ancré** et **idempotent** : il refuse d'écrire si l'ancre a changé,
et ne double rien au rechargement. Il retrouve tout seul la racine de
l'application.

---

## 4. Dernier pas

Dernier pas exécuté : normalisation des compétences (`HOERN` → `HOREN`) dans
`u09`–`u14`, re-synchronisation de la copie de test, **90 tests passés**,
avertissement `Query.get()` levé.

Dernier résultat : `python3 verifier_integration.py` → `VERDICT OK`
(conservation : aucune table existante modifiée ; rechargement identique ;
accès A1/B1/B2 = 403, A2/admin = 200 sur 400 pages et 4 API).

## 5. Déploiement Render — état au 2026-12-17

| Élément | Valeur |
|---|---|
| Cible | `rzkmyazi/ticmaster`, branche `main` |
| Base du commit | `5bda71865e955ff60fae14b994351581d6c881e1` |
| Commit prêt | `fd7a7c65b0e5e9d1b88d207b9d10c9fe29323c47` |
| Pré-vol | `pytest tests/test_a2_1060.py` → 90 passed ; `verifier_a2.py` → VERDICT OK |
| Poussé | **non** — `git push` refusé (403) |

**Blocage** : le jeton GitHub de cette session écrit dans
`rzkmyazi.github.io` mais **pas** dans `rzkmyazi/ticmaster`
(`403 Resource not accessible by integration`, testé sur `git push` et sur
l'API contents). Le commit est prêt localement ; il ne demande qu'à être poussé.

**Pour débloquer** : reconnecter GitHub dans Arena avec un jeton ayant accès
à `rzkmyazi/ticmaster` (ou ajouter ce dépôt au jeton existant), puis repousser
`fd7a7c6` sur `main`. Render redéploie automatiquement.

## 6. À reprendre

1. **Livraison** : copier `a2-programme/app/…` dans `rzkmyazi/ticmaster`,
   appliquer `appliquer_patches.py`, relancer le serveur, vérifier
   `verifier_contenu()["complet"]`.
2. **Attestation** : la page « Évaluations » porte déjà la mention
   « attestation interne TIC MASTER — pas un certificat officiel ». Aucun
   document PDF n'est généré (non demandé, non testé).
3. **Audio** : la section HÖREN UND AUSSPRACHE ne contient aucun bouton audio
   factice. Si des fichiers audio libres de droits sont fournis plus tard,
   ajouter un champ `audio` aux dialogues et un `<audio controls>` conditionnel.
4. **Production** : penser à sauvegarder la base avant le premier démarrage
   (les tables `a2_*` sont créées par `db.create_all()`, jamais supprimées).

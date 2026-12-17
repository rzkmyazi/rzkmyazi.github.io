# Parcours d'allemand A2.1 — paquet d'intégration TIC MASTER

Programme complet **A2.1** « Leben in Deutschland » (référence : Pluspunkt
Deutsch, Kursbuch Teilband 1, Jin / Schote, Cornelsen), conçu pour l'espace
**Aller en Allemagne → Cours → Niveau A2** de TIC MASTER
(`/allemagne/a2`).

## Contenu du paquet

| Dossier / fichier | Rôle |
|---|---|
| `app/a2_contenu/` | tout le contenu : `u01.py`…`u14.py`, `stations.py`, `phonetique.py`, `_util.py` |
| `app/a2_models.py` | tables `a2_*` (modules, leçons, exercices, évaluations, progression, favoris, versions) |
| `app/a2_acces.py` | garde d'accès par niveau (A2 uniquement, admins conservés) |
| `app/a2_chargement.py` | chargeur idempotent + `verifier_contenu()` |
| `app/blueprints/a2.py` | les 15 routes du parcours |
| `app/templates/allemagne/a2/` | les 15 gabarits (LEÇON et EXERCICE séparés) |
| `app/static/css/a2.css`, `app/static/js/a2.js` | habillage et interactions |
| `app/patches/` | correctifs d'intégration à appliquer dans `ticmaster` |
| `tests/test_a2_1060.py` | 90 tests (contenu, accès, conservation, idempotence) |
| `verifier_integration.py` | vérification globale en base en mémoire |
| `REGISTRE-AVANCEMENT.md` | registre d'avancement |
| `RAPPORT-A2.md` | rapport complet (compteurs, accès, conservation, limites) |

## Chiffres

19 modules · 57 leçons · 304 exercices · 19 évaluations · 16 formats par module
· 3 paliers (découverte / entraînement / consolidation).

## Intégration

Voir `app/patches/README.md` et `RAPPORT-A2.md` §7. En bref, dans
`rzkmyazi/ticmaster` : copier le paquet, appliquer
`app/patches/appliquer_patches.py`, lancer les tests, relancer le serveur.

## Garanties

* **Non destructeur** : tables propres `a2_*`, jamais de suppression, jamais de
  migration manuelle ; les données existantes ne sont pas touchées.
* **Idempotent** : deux chargements donnent le même bilan, aucun doublon.
* **Accès serveur** : A1 / B1 / B2 → 403 sur toutes les pages et API.
* **Correction serveur** : les bonnes réponses n'arrivent qu'après l'envoi.
* **Contenu original** : aucun texte, dialogue ou exercice du manuel n'est
  reproduit.

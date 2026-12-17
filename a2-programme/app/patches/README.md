# Correctifs d'intégration — parcours A2.1

Ces correctifs s'appliquent dans le dépôt **`rzkmyazi/ticmaster`**, pas dans ce
dépôt portail. Ils sont déjà inclus dans la copie de test utilisée pour la
vérification (`.scratch/ticmaster`), mais **le dépôt ticmaster n'est pas
modifié par cette session**.

## Application

```bash
# 1. copier le contenu du paquet dans l'application
#    (a2-programme/app/*  →  ticmaster/app/)
# 2. à la racine de rzkmyazi/ticmaster
python3 app/patches/appliquer_patches.py
```

Le script retrouve tout seul la racine de l'application (le dossier qui
contient `app/__init__.py`) ; il peut aussi être lancé depuis un dossier
`a2-programme/app/patches/` resté à la racine.

Le script est **ancré** (il refuse d'écrire si le texte attendu a changé) et
**idempotent** (le relancer ne double rien). Il applique cinq remplacements :

| # | Fichier | Remplacement |
|---|---|---|
| 1 | `app/__init__.py` | enregistre `a2_bp` après `a1_bp` |
| 2 | `app/__init__.py` | graine `charger_programme` A2 après la graine A1 |
| 3 | `app/blueprints/allemagne.py` | `mes_cours()` fournit `acces_a2` |
| 4 | `app/templates/allemagne/cours.html` | charge en plus `css/a2.css` |
| 5 | `app/templates/allemagne/cours.html` | carte d'entrée « Parcours A2.1 » |

## Fichiers

| Fichier | Rôle |
|---|---|
| `appliquer_patches.py` | le script ancré + idempotent (à exécuter) |
| `cours-a2-entree.html` | le détail du remplacement de `cours.html` |
| `allemagne_bp.py` | le détail du remplacement de `mes_cours()` |

## Vérification après application

```bash
python3 -m pytest tests/test_a2_1060.py -q
python3 a2-programme/verifier_integration.py
```

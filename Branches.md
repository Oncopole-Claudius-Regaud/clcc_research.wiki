# 🌿 Branches

Cette page décrit le processus complet de création et gestion des branches dans le projet **clcc_research**.

---

## Principes fondamentaux

- `main` est la branche **stable et protégée** — aucun push direct autorisé
- Chaque feature ou expérimentation vit dans sa **propre branche isolée**
- Une branche de feature ne partage **ni historique ni fichiers** avec `main`
- Chaque branche de feature doit avoir sa **page de documentation** dans ce Wiki

---

## Convention de nommage des branches

````
feature/LLM-<description>   → pour les prompts LLM
feature/Dev-<description>   → pour le code / développement
````

**Exemples :**

````
feature/LLM-oncopole-radio-torax
feature/LLM-prompt-classification-inria
feature/Dev-export-resultats-clcc
feature/Dev-pipeline-preprocessing
````

> 📖 Voir [[Convention de Nommage]] pour les règles complètes.

---

## Afficher toutes les branches

````bash
# Branches locales uniquement
git branch

# Branches distantes uniquement
git branch -r

# Toutes les branches (local + remote)
git branch -a

# Mettre à jour depuis le remote
git fetch --all
````

---

## Template de documentation d'une feature

> 📋 **Copier ce template** pour créer une nouvelle page Wiki à chaque nouvelle branche de feature.

---

````markdown
# 🔬 FEAT-XXX — Nom de la feature

## Informations

| Champ | Valeur |
|---|---|
| **Nom de la branche** | feature/<nom> |
| **Tag de version stable** | vX.X-<nom> |
| **Auteur** | @github-username |
| **Date de création** | JJ/MM/AAAA |
| **Statut** | 🟡 En cours / ✅ Stable / ❌ Abandonnée |

---

## Objectif

Décrire en quelques lignes l'objectif de cette feature,
le contexte scientifique ou technique, et ce qu'elle apporte au projet.

---

## Fichiers principaux

| Fichier | Description |
|---|---|
| `nom_du_fichier.py` | Description du rôle du fichier |

---

## Historique des versions

| Tag | Date | Description |
|---|---|---|
| `vX.X-<nom>` | JJ/MM/AAAA | Description de la version stable |

---

## Commandes clés

### Taguer une version stable

```bash
git tag vX.X-<nom>

git push origin --tags
```

---

## Pages de features existantes

| ID | Branche | Tag stable | Statut |
|---|---|---|---|
| [[FEAT-001 — LLM Oncopole Radio Torax]] | feature/LLM-oncopole-radio-torax | v1.0-LLM-oncopole-radio-torax | ✅ Stable |
````
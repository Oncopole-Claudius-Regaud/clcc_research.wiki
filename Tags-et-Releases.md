# 🏷️ Tags et Validation

---

## Convention de nommage des tags

```
v<majeur>.<mineur>-<nom-de-la-feature>
```

**Exemples :**
```
v1.0-llm-oncopole-radio-torax
v1.1-llm-oncopole-radio-torax   ← après retours cliniques
v2.0-llm-oncopole-radio-torax   ← refonte majeure
```

> 🔖 Le numéro de version dans le tag **doit correspondre** au numéro reporté dans la page Wiki de la feature (colonne "Tag de version stable" dans le tableau [[Branches#pages-de-features-existantes]]).

---

## Quand créer un tag ?

Un tag marque une **version stable et validée** du code. Il doit être créé :

- ✅ Après validation scientifique ou clinique d'un prompt / algorithme
- ✅ Avant d'ouvrir la Pull Request vers `main`
- ❌ Pas sur du code en cours de développement

---

## Créer et pousser un tag

```bash
# Créer le tag sur le commit stable
git tag v1.0-LLM-oncopole-radio-torax

# Pousser le tag sur le remote
git push origin --tags
```

---

## Fin du GitFlow — Validation de la Pull Request

Le GitFlow se termine lorsque le maintainer **valide la Pull Request** sur `main`.

### Vérification obligatoire avant approbation

> ✅ Le numéro de tag du commit doit correspondre exactement au numéro documenté dans la page Wiki de la feature.

```
Tag du commit      →   v1.0-LLM-oncopole-radio-torax
Page Wiki FEAT-001 →   Tag de version stable : v1.0-LLM-oncopole-radio-torax
                                               ✅ Identiques → approbation autorisée
                                               ❌ Différents → PR refusée
```

### Processus de validation

```
Contributeur ouvre une PR (feature/LLM-xxx → main)
        ↓
Maintainer reçoit une notification email
        ↓
Maintainer vérifie que le tag = numéro Wiki
        ↓
✅ Approbation → merge sur main
```
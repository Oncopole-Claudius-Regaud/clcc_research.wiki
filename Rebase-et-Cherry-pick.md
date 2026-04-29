# 🔀 Rebase et Cherry-pick

---

## Cherry-pick — Intégrer un commit stable vers main

Le cherry-pick permet de **prendre uniquement un commit précis** d'une branche de feature et de l'appliquer sur `main`, sans ramener tout l'historique.

### Processus complet

```bash
# 1. Récupérer le hash du commit stable sur la feature
git log feature/<nom> --oneline -1

# 2. Aller sur main
git checkout main

# 3. Appliquer le commit
git cherry-pick <hash-du-commit>

# 4. Taguer ce commit sur main
git tag v1.0-<nom-feature>

# 5. Pousser main et le tag
git push origin main
git push origin --tags
```

### Résultat visuel

```
Avant :
  feature  * d353f08  (commit stable)
  main     * effac9c

Après cherry-pick :
  main     * xxxxxxx  (tag: v1.0-feature) ← copie du commit
           * effac9c
  feature  * d353f08  ← inchangée
```

---

## Résoudre un conflit lors du cherry-pick

```bash
# Voir les fichiers en conflit
git status

# Option 1 — Garder le fichier de la feature
git add <fichier>
git cherry-pick --continue

# Option 2 — Supprimer le fichier
git rm <fichier>
git cherry-pick --continue

# Option 3 — Annuler complètement
git cherry-pick --abort
```

---

## Rebase --onto (déplacer un commit précis)

```bash
git rebase --onto <nouvelle-base> <ancien-parent> <branche>
```

**Exemple :**
```bash
# Trouver le parent du commit à déplacer
git log --oneline feature/ma-feature

# Rebaser après le dernier commit de develop
git rebase --onto effac9c abc1234 feature/ma-feature
```

---

## Force push après rebase

```bash
git push origin <ma-branche> --force
```

> ⚠️ À utiliser uniquement si vous êtes **seul sur la branche**.
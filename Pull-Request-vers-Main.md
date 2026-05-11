# 🔀 Pull Request

---

## Ouvrir une Pull Request via GitHub

Une fois le tag créé et poussé sur la branche, la PR peut être ouverte depuis l'interface GitHub.

### Étapes

1. Aller sur le dépôt GitHub
2. Cliquer sur l'onglet **Pull requests**
3. Cliquer sur **New pull request**
4. Sélectionner :
   - **base** : `main`
   - **compare** : `feature/<nom-de-la-feature>`
5. Remplir le titre et la description de la PR
6. Cliquer sur **Create pull request**

---

## Validation par l'admin

Une fois la PR ouverte, l'admin reçoit une notification et procède aux vérifications suivantes avant d'approuver :

- ✅ Le tag de version a bien été créé sur la branche
- ✅ Le tag correspond exactement à celui documenté dans la page Wiki de la feature (colonne "Tag de version stable")

```
Tag du commit      →   v1.0-LLM-oncopole-radio-torax
Page Wiki FEAT-001 →   Tag de version stable : v1.0-LLM-oncopole-radio-torax
                                               ✅ Identiques → approbation autorisée
                                               ❌ Différents → PR refusée
```

> ⚠️ Toute PR dont le tag est absent ou ne correspond pas à la documentation sera **refusée**.
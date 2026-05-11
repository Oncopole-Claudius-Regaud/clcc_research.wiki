# 🏷️ Tags

## Convention de nommage

v<majeur>.<mineur>-<nom-de-la-feature>

**Exemples :**

v1.0-llm-oncopole-radio-torax
v1.1-llm-oncopole-radio-torax   ← après retours cliniques
v2.0-llm-oncopole-radio-torax   ← refonte majeure

---

## Créer et pousser un tag sur une branche

```bash
# Créer le tag sur le commit stable
git tag v1.0-LLM-oncopole-radio-torax

# Pousser le tag sur le remote
git push origin --tags
```
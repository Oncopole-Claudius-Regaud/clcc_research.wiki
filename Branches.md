<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌿 Branches</h1>
<p>Cette page décrit le processus complet de création et gestion des branches dans le projet <strong>clcc_research</strong>.</p>
<hr>
<h2>Principes fondamentaux</h2>
<ul>
<li><code>main</code> est la branche <strong>stable et protégée</strong> — aucun push direct autorisé</li>
<li>Chaque feature ou expérimentation vit dans sa <strong>propre branche isolée</strong></li>
<li>Une branche de feature ne partage <strong>ni historique ni fichiers</strong> avec <code>main</code></li>
<li>Chaque branche de feature doit avoir sa <strong>page de documentation</strong> dans ce Wiki</li>
</ul>
<hr>
<h2>Créer une branche de feature isolée</h2>
<p>Les branches de feature sont créées <strong>sans historique</strong> pour rester totalement indépendantes de <code>main</code>.</p>
<pre><code class="language-bash"># 1. Se placer sur main
git checkout main

# 2. Créer la branche orpheline (sans historique)
git checkout --orphan feature/&lt;nom-de-la-feature&gt;

# 3. Vider le staging
git rm -rf .

# 4. Ajouter vos fichiers et faire le premier commit
git add .
git commit -m "init: feature/LLM-&lt;nom&gt; [FEAT-XXX]"
# ou
git commit -m "init: feature/Dev-&lt;nom&gt; [FEAT-XXX]"

# 5. Pousser sur le remote
git push -u origin feature/&lt;nom-de-la-feature&gt;
</code></pre>
<blockquote>
<p>🔖 <code>[FEAT-XXX]</code> est le <strong>numéro de traçabilité</strong> qui doit correspondre au tag et à la page Wiki (ex: <code>FEAT-001</code>).</p>
</blockquote>
<hr>
<h2>Convention de nommage des branches</h2>
<pre><code>feature/LLM-&lt;description&gt;   → pour les prompts LLM
feature/Dev-&lt;description&gt;   → pour le code / développement
</code></pre>
<p><strong>Exemples :</strong></p>
<pre><code>feature/LLM-oncopole-radio-torax
feature/LLM-prompt-classification-inria
feature/Dev-export-resultats-clcc
feature/Dev-pipeline-preprocessing
</code></pre>
<blockquote>
<p>📖 Voir [[Convention de Nommage]] pour les règles complètes.</p>
</blockquote>
<hr>
<h2>Afficher toutes les branches</h2>
<pre><code class="language-bash"># Branches locales uniquement
git branch

# Branches distantes uniquement
git branch -r

# Toutes les branches (local + remote)
git branch -a

# Mettre à jour depuis le remote
git fetch --all
</code></pre>
<hr>
<h2>Template de documentation d'une feature</h2>
<blockquote>
<p>📋 <strong>Copier ce template</strong> pour créer une nouvelle page Wiki à chaque nouvelle branche de feature.</p>
</blockquote>
<hr>
<pre><code class="language-markdown"># 🔬 FEAT-XXX — Nom de la feature

## Informations

| Champ | Valeur |
|---|---|
| **ID Traçabilité** | FEAT-XXX |
| **Nom de la branche** | feature/&lt;nom&gt; |
| **Tag de version stable** | vX.X-&lt;nom&gt; |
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
| `vX.X-&lt;nom&gt;` | JJ/MM/AAAA | Description de la version stable |

---

## Commandes clés

### Créer la branche
\```bash
git checkout --orphan feature/&lt;nom&gt;
git rm -rf .
git commit -m "init: feature/&lt;nom&gt; [FEAT-XXX]"
git push -u origin feature/&lt;nom&gt;
\```

### Taguer une version stable
\```bash
git tag vX.X-&lt;nom&gt;
git push origin --tags
\```

### Cherry-pick vers main
\```bash
git checkout main
git cherry-pick &lt;hash-du-commit&gt;
git push origin main
\```

---

## Notes et observations

_Ajouter ici les observations, résultats intermédiaires,
décisions techniques ou liens vers des documents externes._
</code></pre>
<hr>
<h2>Pages de features existantes</h2>

ID | Branche | Tag stable | Statut
-- | -- | -- | --
[[FEAT-001 — LLM Oncopole Radio Torax]] | feature/LLM-oncopole-radio-torax | v1.0-LLM-oncopole-radio-torax | ✅ Stable

</body></html><!--EndFragment-->
</body>
</html>
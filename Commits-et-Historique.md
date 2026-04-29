<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📝 Commits et Historique</h1>
<hr>
<h2>Convention des messages de commit</h2>
<p>Chaque message de commit doit suivre ce format :</p>
<pre><code>&lt;type&gt;: &lt;description courte&gt; [FEAT-XXX]
</code></pre>
<h3>Types de commit</h3>

Type | Usage
-- | --
init | Premier commit d'une branche
feat | Nouvelle fonctionnalité
fix | Correction de bug
refactor | Amélioration du code sans nouvelle fonctionnalité
docs | Documentation uniquement
test | Ajout ou modification de tests
chore | Maintenance, config, dépendances


<h3>Exemples</h3>
<pre><code class="language-bash">git commit -m "init: feature/llm-radio-torax [FEAT-001]"
git commit -m "feat: ajout prompt classification nodules [FEAT-001]"
git commit -m "fix: correction parsing compte-rendu [FEAT-001]"
git commit -m "docs: mise à jour wiki FEAT-001"
</code></pre>
<blockquote>
<p>🔖 Le <code>[FEAT-XXX]</code> en fin de message permet de <strong>tracer chaque commit</strong> vers sa page Wiki et son tag de version.</p>
</blockquote>
<hr>
<h2>Afficher l'historique</h2>
<h3>Arbre complet de toutes les branches</h3>
<pre><code class="language-bash">git log --oneline --graph --all --decorate
</code></pre>
<h3>Dernier commit d'une branche</h3>
<pre><code class="language-bash">git log &lt;nom-branche&gt; --oneline -1
</code></pre>
<h3>Commits en avance sur le remote</h3>
<pre><code class="language-bash">git log origin/main..HEAD --oneline
</code></pre>
<h3>Alias pratique</h3>
<pre><code class="language-bash">git config --global alias.tree "log --oneline --graph --decorate --all"
git tree
</code></pre>
<hr>
<h2>Vérifier l'état du repo</h2>
<pre><code class="language-bash">git status
git fetch --all
git branch -a
</code></pre></body></html><!--EndFragment-->
</body>
</html>
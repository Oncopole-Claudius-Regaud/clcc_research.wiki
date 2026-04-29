<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📝 Commits et Historique</h1>
<hr>
<h2>Convention des messages de commit</h2>
<p>Chaque message de commit doit suivre ce format :</p>
<pre><code>&lt;type&gt;: &lt;description courte&gt; [FEAT-XXX]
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
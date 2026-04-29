<html>
<body>
<!--StartFragment--><html><head></head><body><h1>👥 Rôles GitHub</h1>
<hr>
<h2>Tableau des rôles</h2>

Rôle | Niveau | Usage dans ce projet
-- | -- | --
Read | 👁️ Lecture seule | Chercheur qui consulte
Triage | 🏷️ Gestion issues/PR | —
Write | ✏️ Contribution active | Chercheur qui développe
Maintain | 🔧 Gestion du repo | Responsable de projet
Admin | 👑 Accès total | Administrateur technique


<hr>
<h2>Write — Contributeur</h2>
<p>Peut :</p>
<ul>
<li>Pusher sur les branches de feature</li>
<li>Ouvrir des Pull Requests vers main</li>
<li>Commenter et fermer des issues</li>
<li>Créer des tags et releases</li>
</ul>
<p>Ne peut <strong>pas</strong> :</p>
<ul>
<li>Pusher directement sur <code>main</code> (protégée)</li>
<li>Modifier les Settings du repo</li>
<li>Gérer les membres</li>
</ul>
<hr>
<h2>Maintain — Responsable</h2>
<p>Tout ce que fait <strong>Write</strong>, plus :</p>
<ul>
<li>Modifier la description du repo</li>
<li>Gérer les branches protégées</li>
<li>Archiver le repo</li>
</ul>
<p>Ne peut <strong>pas</strong> :</p>
<ul>
<li>Accéder aux secrets et webhooks</li>
<li>Supprimer le repo</li>
</ul>
<hr>
<h2>Admin — Administrateur</h2>
<p>Accès complet, including :</p>
<ul>
<li>Gestion des membres et rôles</li>
<li>Configuration des Rulesets</li>
<li>Secrets et webhooks</li>
<li>Suppression du repo</li>
</ul>
<hr>
<h2>Configuration recommandée</h2>
<pre><code>Chercheur contributeur   → Write
Responsable scientifique → Maintain
Admin technique          → Admin
Partenaire externe INRIA → Read ou Write selon besoin
</code></pre>
<hr>
<h2>Activer les notifications de Pull Request</h2>
<p>Pour recevoir un email à chaque PR ouverte vers <code>main</code> :</p>
<pre><code>github.com → Settings → Notifications
→ Pull requests ✅
→ Email activé ✅
</code></pre>
<p>Et dans le repo :</p>
<pre><code>Repo → Watch → All Activity
</code></pre>
<blockquote>
<p>Le fichier <code>.github/CODEOWNERS</code> permet d'être automatiquement ajouté comme <strong>reviewer requis</strong> sur toutes les PR.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>
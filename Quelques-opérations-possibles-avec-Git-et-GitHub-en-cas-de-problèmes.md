<h1>ATTENTION, toutes ces opérations sont irréversibles !</h1>
<strong><br>Pour réaliser les commandes suivantes, il faut d'abord :</strong><br>
En local, avec l'explorateur de fichier Windows (donc pas dans une fenêtre de commandes) allez dans le dossier du projet, clic droit (dans une zone blanche de la fenêtre= > Git Bash Here.


<h1>Quelques commandes possibles :</h1>
<strong>Toutes les informations entre crochets ("[...]") doivent être remplacées par des valeurs (en enlevant les crochets).</strong><br>
<br>
<br>Pour supprimer en local le dernier commit :
<pre><code>git reset --soft HEAD^</code></pre>
<br>
<br>Pour supprimer en local tous les commits à partir d'un numéro précis :
<pre><code>git reset --hard [numéro commit]</code></pre>
<br>
<br>Pour mettre à jour Github par rapport aux commit de git local :
<pre><code>git push origin +master --force</code></pre>
<br>
<br>Pour supprimer un fichier de tous les dépôts en local sur git :
<pre><code>git filter-branch -f --tree-filter "rm -rf [chemin du fichier]" --prune-empty -- --all</code></pre>
Exemple :
<pre><code>git filter-branch -f --tree-filter "rm -rf public/images/visites/image.jpg" --prune-empty -- --all</code></pre>
<br>
<br>Pour supprimer une branche :
<pre><code>git branch -D [nom_de_la_branche]</code></pre>
<br>
<br>Pour supprimer aussi la branche sur github :
<pre><code>git push origin --delete [nom_de_la_branche]</code></pre>
<br>
<br>Pour changer le message du dernier commit :
<pre><code>git commit --amend -m "New commit message."</code></pre>
Si le commit a déjà été poussé, il faut faire un push force : voir plus haut.<br>
<br>
<br>Pour créer une branche sur un ancien commit :
en local :
<pre><code>git branch [nom_de_la_branche] [numéro_commit]</code></pre>
puis pousser vers github :
<pre><code>git push -u origin [nom_de_la_branche]</code></pre>
puis pour switcher dans la branche, dans Netbeans :
clic droit sur le nom du projet > Git > Branch/Tag > Switch To Branch > sélectionner la branche > Switch<br>


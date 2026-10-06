Échéance | Tâches associées
-- | --
02/10 | Étude des spécifications fonctionnelles, copie du board sur le repo d'équipe, brainstorm avec le PO, Planning Poker.
week-end | Révisions théoriques : MPA (comparaison avec SPA/Hybrid), CSR, Web Components.
05/10 | Terminer les estimations (Slices), définir l'ordre de priorité (métier/logique) sur le board, définir le tracking des issues techniques, identifier et répartir les issues transversales, choix de la 1ère feature end-to-end par membre.
À suivre | Choix d'un outil commun de maquettage (zoning, wireframe), stratégie de branches Git, étude des données API REST (Countries & World Bank), Dictionnaire des données, MERISE.


<h2 data-heading="Découpage des Tâches et Méthodologie">Découpage des Tâches et Méthodologie</h2>
<ul>
<li><strong>Répartition des tâches :</strong> Une fiche prioritaire par membre du groupe. Chaque développeur prend la responsabilité d'une feature de bout en bout (y compris la conception BDD spécifique à cette feature, sans faire de conception globale en amont).</li>
<li><strong>Gestion des issues :</strong> Ne pas multiplier les issues inutilement (ex: pas d'issue dédiée à un seul fichier CSS). Regrouper les tâches sous forme de checklists dans les issues. Avoir une méthode de suivi uniforme.</li>
<li><strong>Priorisation métier :</strong> Epic sprint par sprint. Donner la priorité à la création de ressources (ex : création des indicateurs et cibles) plutôt qu'à leur modification ou suppression. L'application démarre vide, l'utilisateur saisit la donnée (pas d'API ou d'import prévu pour la World Bank).</li>
<li><strong>Tâches transversales :</strong> Ne pas se mettre à trois sur des tâches comme la charte graphique ; une seule personne suffit.</li>
<li><strong>Cycle de vie strict :</strong> Gestion de projet ➔ Analyse du besoin (aucune ligne de code avant d'avoir compris) ➔ Implémentation ➔ Test ➔ Déploiement.</li>
</ul>
<h2 data-heading="Contraintes Techniques et Stack">Contraintes Techniques et Stack</h2>
<ul>
<li><strong>Front-end :</strong> JavaScript natif (sans framework), utilisation de Modules et Web Components. Approche MPA (Multi-Page Application) et CSR (Client-Side Rendering).
<ul>
<li><em>UI :</em> En anglais, utilisation stricte de Bootstrap, Bootstrap Icons et Google Fonts (dernières versions).</li>
</ul>
</li>
<li><strong>Back-end :</strong> Java LTS, Spring Boot, Maven (+ starters nécessaires). Respect de l'architecture RESTful.</li>
<li><strong>Base de Données :</strong> PostgreSQL 18, création via scripts SQL.
<ul>
<li><em>Modélisation :</em> Looping (modèle MERISE).</li>
</ul>
</li>
<li><strong>Déploiement :</strong> Sur VPS via scripts Bash (environnement de staging).</li>
<li><strong>Outils de l'équipe :</strong> IntelliJ IDEA Community (Back), VS Code (Front), Looping (BDD), Postman (Tests avec collections/variables).</li>
</ul>
<h2 data-heading="Versioning et Collaboration (Git / GitHub)">Versioning et Collaboration (Git / GitHub)</h2>
<ul>
<li><strong>Règles de base :</strong> Micro-commits, respect des conventions de nommage et de la structure des branches.</li>
<li><strong>Stratégie de branches (Minimum 3) :</strong>
<ul>
<li><code>develop</code> : Pour pousser régulièrement et partager le code.</li>
<li><code>integration</code> : Fusionnée depuis <code>develop</code> pour le déploiement en "staging" et les tests E2E.</li>
<li><code>main</code> : Fusionnée depuis <code>integration</code> une fois la feature testée et validée (prête pour la production).</li>
</ul>
</li>
<li><strong>Processus de validation :</strong>
<ul>
<li>Pull Requests obligatoires avant de merge sur <code>integration</code> avec une véritable Code Review constructive.</li>
<li>Informer le PO dès qu'une feature est sur l'environnement de staging. Le PO effectuera des tests métier et pourra vérifier la BDD en SQL directement sur le VPS.</li>
</ul>
</li>
</ul>
<h2 data-heading="Sécurité et Qualité de Code">Sécurité et Qualité de Code</h2>
<ul>
<li>Validation stricte des inputs utilisateurs.</li>
<li>Intégrité des données garantie par la modélisation BDD et l'ajout de contraintes SQL.</li>
<li>La documentation technique (schémas, wireframes, conventions) est requise par le Lead Dev (Frank).</li>
</ul>
<h2 data-heading="Questions en attente pour le PO (Frank)">Questions en attente pour le PO (Frank)</h2>
<ol>
<li><strong>Liste des pays :</strong> Est-ce qu'il faut prévoir l'implémentation d'un filtre pour cette liste ?</li>
<li><strong>Gestion des données manquantes :</strong> L'énoncé précise <em>"The application must handle the situation where insufficient environmental data is available"</em>. Quel est le comportement précis attendu par le métier dans ce cas de figure ?</li>
</ol><!--EndFragment-->
</body>
</html>
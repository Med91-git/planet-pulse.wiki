## 🛠️️ Outils & Environnement
- IntelliJ IDEA Community Edition : Java Spring Boot

- Visual Studio Code : Javascript

- Looping : Modélisation BDD

- Postman : Collections et Variables pour organiser et configurer les requêtes

- Excalidraw : Schémas et tableaux blancs collaboratifs

## 🔄 Workflow & Structure des issues

1. **Issue Métier (Product Owner)** : Définit le besoin fonctionnel.
2. **Issue Technique (Dev)** : Chaque issue métier est liée à une issue technique.
3. **Sous-issues techniques** : L'issue dev est découpée en sous-issues plus fines.
* Les **commits** se font uniquement sur ces sous-issues.
* Elles sont catégorisées par sections (`Front`, `Back`, `BDD`) et contiennent les tâches accompagnées des checkboxes .

---

## 💬 Commits & Conventions

* **Micro-commits** : Commiter régulièrement de petits blocs de code fonctionnels.
* **Conventions de message** : Respecter les préfixes standard (`feat:`, `fix:`).

```bash
git commit -m "feat: description closes #12"   # ferme la sous-issue au merge
git commit -m "feat: description #12"          # lien simple sans fermer

```

---

## 🌿 Stratégie & Nommage des branches

### Branches principales (minimum 3)

* **`develop`** : Branche de travail au quotidien pour push souvent et partager le code entre devs.
* **`integration`** : Branche de tests (staging). On y merge depuis `develop` quand un déploiement en environnement de recette est requis.
* **`main`** : Branche de production. héberge le code stable et livré/livrable.

---

## 🔀 Pull Requests & Code Review

* **Revue entre développeurs** : La PR se fait conjointement avec un autre développeur du projet avant tout merge sur `integration`. Il faut une vraie **code review constructive**.
* **Mise à jour Staging** : Informer systématiquement le PO dès qu'une mise à jour est déployée sur l'environnement d'intégration.
* **Recette par le PO** :
* Le PO teste la feature sur l'environnement de staging à la recherche de bugs et de comportements inattendus.
* *À garder en tête* : le PO maîtrise le SQL et possède un accès direct à la BDD sur le VPS pour vérifier l'intégrité des données.



---

## 📁 Nommage des repos GitHub

* Tout en **lowercase**
* Des **tirets** pour séparer les mots
* **Court mais descriptif**
* Pas de `camelCase`, pas d'`underscores`
* Pas de noms d'équipe ou de promotion

```text
✅ mon-projet-web
✅ api-countries
❌ MonProjetWeb
❌ groupe3_projet_final

```
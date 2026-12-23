# Test CI/CD

Premier projet de mise en place d'un pipeline **CI/CD** (Continuous Integration / Continuous Deployment) avec **GitHub Actions** et **pytest**.

## 🎯 Objectif

Ce dépôt a pour but de démontrer la mise en place d'une **intégration continue** simple :

- À chaque `git push`, GitHub Actions se déclenche automatiquement
- Les tests Python sont exécutés avec `pytest`
- Le résultat (✅ succès / ❌ échec) est visible dans l'onglet **Actions**

## 📁 Structure du projet
test-CI-CD/
├── .github/
│ └── workflows/
│ └── ci.yml # Configuration du workflow CI
├── test_main.py # Fichier de tests pytest
└── README.md # Ce fichier
text


## ⚙️ Comment ça fonctionne

### Le workflow CI (`.github/workflows/ci.yml`)

```yaml
name: CI

on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install pytest
      - run: pytest

Ce fichier définit ce que GitHub Actions doit faire à chaque push :

    Récupérer le code du dépôt (checkout)

    Installer Python 3.12 (setup-python)

    Installer pytest (pip install pytest)

    Lancer les tests (pytest)

Les tests (test_main.py)
python

def test_addition():
    assert 2 + 3 == 5

def test_soustraction():
    assert 5 - 3 == 2

pytest découvre automatiquement les fonctions préfixées par test_ et les exécute.
🚀 Utilisation
En local
bash

# Cloner le dépôt
git clone https://github.com/Stephanie-VanSchoor/test-CI-CD.git
cd test-CI-CD

# Installer pytest
pip install pytest

# Lancer les tests
pytest -v

Sur GitHub

    Faire un git push sur la branche main

    Aller dans l'onglet Actions du dépôt

    Consulter le résultat du dernier run

📊 Résultat attendu

Chaque push déclenche un run visible dans l'onglet Actions :

    🟢 Vert : tous les tests passent

    🔴 Rouge : au moins un test échoue

🛠️ Technologies utilisées
Outil	Rôle
Python 3.12	Langage
pytest	Framework de tests
GitHub Actions	Plateforme CI/CD
Git / GitHub	Versionnage et hébergement
📚 Ce que ce projet m'a appris

    Créer un fichier de configuration YAML pour GitHub Actions

    Écrire et organiser des tests unitaires avec pytest

    Comprendre la différence entre CI (tests automatiques) et CD (déploiement automatique)

    Respecter les conventions pytest (test_*.py, fonctions test_*)

    Déboguer un pipeline CI (les erreurs exit code 5 m'ont appris que pytest ne trouve rien sans fichier de test)

🔗 Liens utiles

    Documentation GitHub Actions

    Documentation pytest

    Guide des workflows

👤 Auteur

Stéphanie Van Schoor
GitHub : @Stephanie-VanSchoor

Projet réalisé dans le cadre de mon apprentissage du développement logiciel et des pratiques d'ingénierie.
text


---

## 🛠️ Comment l'ajouter sur GitHub

### Méthode 1 — Directement sur GitHub (le plus simple)

1. Va sur ton dépôt : `https://github.com/Stephanie-VanSchoor/test-CI-CD`
2. Clique sur **« Add file »** → **« Create new file »**
3. Nom du fichier : `README.md`
4. Copie-colle le contenu ci-dessus
5. **« Commit new file »**

### Méthode 2 — En local

```bash
cd test-CI-CD
# Crée le fichier README.md avec le contenu
git add README.md
git commit -m "Ajout du README"
git push




Veux-tu que j'adapte le README (par exemple pour ajouter une section sur le code bancaire, ou pour le mettre en anglais) ?

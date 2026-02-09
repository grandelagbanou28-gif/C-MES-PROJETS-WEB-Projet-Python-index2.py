# 📝 Gestionnaire de Tâches Avancé (Python & Tkinter)

Un gestionnaire de tâches (To-Do List) robuste développé en Python. Cette application permet de gérer ses priorités quotidiennes avec une interface graphique intuitive et une sauvegarde automatique des données.

## 🚀 Fonctionnalités

- **Opérations CRUD complet :** Création, lecture, mise à jour et suppression de tâches.
- **Gestion des Priorités :** Classement des tâches par importance (Basse, Moyenne, Haute).
- **Interface Graphique (GUI) :** Conçue avec Tkinter pour une expérience utilisateur fluide.
- **Persistance des Données :** Sauvegarde automatique dans un fichier `tasks.json` pour ne jamais perdre ses informations.
- **Visualisation par Tableau :** Utilisation d'un `Treeview` pour une lecture organisée des tâches.

## 🛠️ Technologies Utilisées

* **Langage :** Python 3.x
* **Interface :** Tkinter (Bibliothèque standard)
* **Stockage :** JSON (Format d'échange de données léger)

## 📁 Structure du Projet

```text
.
├── main.py           # Point d'entrée de l'application (Interface & Logique)
├── tasks.json        # Fichier de stockage des données (généré automatiquement)
└── README.md         # Documentation du projet

# Lab 8 — Threads, AsyncTask & Handler
**Cours : Programmation Mobile — Android avec Java**

---

## Aperçu

Application Android démontrant l'exécution de tâches longues en arrière-plan sans bloquer l'interface utilisateur, à l'aide de `Thread`, `Handler` et `AsyncTask`.

---

## Démonstration

▶️ [Voir la démo vidéo](Demo/demo_lab8.mp4)

---

## Fonctionnalités

| Bouton | Mécanisme | Description |
|---|---|---|
| Charger image | `Thread` + `Handler.post()` | Charge une image en arrière-plan |
| Calcul lourd | `AsyncTask` | Calcul intensif avec suivi de progression |
| Afficher Toast | UI Thread | Vérifie que l'UI reste réactive |

---

## Concepts clés

- **UI Thread** — seul thread autorisé à modifier l'interface
- **Worker Thread** — exécute les tâches longues en arrière-plan
- **Handler** — pont de retour vers le UI Thread
- **AsyncTask** — gestion automatique des threads avec callbacks (`onPreExecute`, `doInBackground`, `onProgressUpdate`, `onPostExecute`)

---

## Structure du projet

```
app/
├── src/main/
│   ├── java/com/example/labthreadsasynctask/
│   │   └── MainActivity.java
│   ├── res/
│   │   ├── layout/
│   │   │   └── activity_main.xml
│   │   └── drawable/
│   │       ├── bg_card.xml
│   │       ├── bg_btn_primary.xml
│   │       └── bg_btn_secondary.xml
│   └── AndroidManifest.xml
└── Demo/
    └── demo_lab8.mp4
```



*Lab réalisé dans le cadre du cours de Programmation Mobile — Android avec Java*
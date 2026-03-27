# Todo List

Une application Flutter pour gérer une liste de tâches, structurée selon l'architecture MVVM.

## Architecture MVVM

- **Models** : Représentent les données (ex: `Todo`).
- **ViewModels** : Gèrent la logique métier et l'état (ex: `TodoViewModel`).
- **Views** : Les interfaces utilisateur (ex: `HomeView`, `AddTodoView`).

## Fonctionnalités

- Ajouter une nouvelle tâche
- Marquer une tâche comme terminée
- Supprimer une tâche (appui long)

## Démarrage

1. Installer les dépendances : `flutter pub get`
2. Lancer l'application : `flutter run`

## Structure du projet

```
lib/
├── models/
│   └── todo.dart
├── viewmodels/
│   └── todo_viewmodel.dart
├── views/
│   ├── home_view.dart
│   └── add_todo_view.dart
└── main.dart
```

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

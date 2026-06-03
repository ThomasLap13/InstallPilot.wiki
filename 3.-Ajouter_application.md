# Ajouter une application

InstallPilot permet d’ajouter facilement de nouvelles applications via le fichier `app_config.json`.  
Cette page explique comment structurer correctement une entrée et comment la tester.

---

## 📁 Structure d’une entrée

Chaque application est définie dans `app_config.json` sous la forme suivante :

```json
{
  "id": "vscode",
  "name": "Visual Studio Code",
  "source": "store",
  "store_id": "Microsoft.VisualStudioCode",
  "exe_url": null,
  "silent_args": "/S",
  "category": "Développement"
}
```

---

## 🏷️ Description des champs

| Champ        | Description |
|--------------|-------------|
| **id**       | Identifiant interne unique (utilisé par InstallPilot) |
| **name**     | Nom affiché dans l’interface |
| **source**   | `store` ou `exe` |
| **store_id** | ID Microsoft Store (si source = store) |
| **exe_url**  | URL de téléchargement direct (si source = exe) |
| **silent_args** | Arguments d’installation silencieuse |
| **category** | Catégorie d’affichage dans l’interface |

---

## 🧪 Tester une nouvelle application

1. Lancer `main.py`
2. Vérifier que l’application apparaît dans la liste
3. Vérifier la détection (installée / non installée)
4. Tester l’installation
5. Vérifier l’affichage dans l’interface

---

## 📌 Bonnes pratiques

- Toujours fournir une installation silencieuse (`/S`, `/quiet`, etc.)
- Vérifier que l’URL EXE est stable
- Classer correctement l’application dans une catégorie existante
- Utiliser un `id` court et unique

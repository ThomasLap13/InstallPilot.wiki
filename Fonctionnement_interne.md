# Fonctionnement interne

Cette page décrit comment InstallPilot fonctionne en coulisses.

---

## 🔍 Détection des logiciels

La détection repose sur plusieurs méthodes :

- `winget list`
- Vérification de chemins connus
- Lecture du registre Windows (si nécessaire)
- Analyse des entrées dans `app_config.json`

Module concerné : `detection.py`

---

## 🏪 Installation via Microsoft Store

InstallPilot utilise :

- `winget install <id>`
- Suivi en temps réel dans l’interface
- Gestion des erreurs et codes retour

Module : `installer_utils.py`

---

## 📦 Installation via EXE

Processus :

1. Téléchargement depuis l’URL définie dans `app_config.json`
2. Exécution silencieuse (si arguments fournis)
3. Vérification du code retour
4. Mise à jour de l’état dans l’UI

---

## 🧠 Gestion de l’état

- `settings.py` : préférences utilisateur
- `installer_window.py` : affichage dynamique
- `wizard.py` : assistant de configuration
- `config.py` : chargement / sauvegarde de configuration

---

## 🔄 Cycle complet

1. L’utilisateur sélectionne ses applications
2. InstallPilot détecte celles déjà présentes
3. Les installations manquantes sont lancées
4. L’interface affiche l’avancement en temps réel
5. Un résumé final est présenté

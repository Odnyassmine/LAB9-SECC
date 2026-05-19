# Lab — Audit Défensif Android avec Drozer

## 📌 Présentation

Ce laboratoire a pour objectif de réaliser une **analyse défensive de sécurité d’une application Android** à l’aide de l’outil **Drozer**, dans un environnement contrôlé.

L’objectif est d’identifier les composants Android exposés (Activities, Services, Receivers, Content Providers), d’évaluer les risques liés à leur configuration, puis de proposer des remédiations conformes aux standards de sécurité mobile OWASP MASVS.

---

## 🎯 Objectifs pédagogiques

À la fin de ce laboratoire, l’apprenant sera capable de :

- Maîtriser l’utilisation de Drozer pour l’audit d’applications Android
- Identifier les composants Android exposés
- Analyser les vulnérabilités de configuration
- Évaluer les risques de sécurité
- Documenter méthodiquement un audit
- Proposer des remédiations adaptées selon OWASP MASVS

---

## 🧰 Prérequis

Avant de commencer, l’environnement suivant doit être préparé :

- Windows / Linux / macOS
- Android Studio installé
- Émulateur Android (API 28–30 recommandé)
- ADB fonctionnel
- Drozer installé
- Drozer Agent APK
- Application vulnérable de test (`VulnerableApp.apk`)

---

## ✅ Vérification de l’environnement

### Vérifier ADB

```bash
adb version
```

### Vérifier l’émulateur

```bash
adb devices
```

### Vérifier Drozer

```bash
drozer
```

---

## ⚖️ Contexte & périmètre

Ce laboratoire s’inscrit dans un cadre :

- strictement pédagogique
- défensif
- légal
- autorisé

### Scope autorisé

- Émulateur Android local
- Application de test vulnérable
- Analyse passive et non destructive

### Interdit

- Exploitation offensive
- Extraction de données réelles
- Tests sur applications non autorisées

---

## 🧪 Étapes du laboratoire

---

## Étape 1 — Configuration de l’environnement

### Actions réalisées

- Lancement de l’émulateur Android
- Installation de Drozer Agent
- Installation de l’application vulnérable
- Activation du serveur Drozer
- Configuration du port forwarding

### Commandes

```bash
adb install drozer-agent.apk
adb install VulnerableApp.apk
adb forward tcp:31415 tcp:31415
```

---

## Étape 2 — Connexion Drozer

Connexion à la console :

```bash
drozer console connect
```

Commandes de validation :

```bash
dz> device
dz> list
dz> run information.device
```

---

## Étape 3 — Cartographie des composants

Analyse des composants exposés :

```bash
dz> run app.package.list
dz> run app.package.list -f vulnerable
dz> run app.package.info -a com.example.vulnerableapp
dz> run app.activity.info -a com.example.vulnerableapp
dz> run app.service.info -a com.example.vulnerableapp
dz> run app.broadcast.info -a com.example.vulnerableapp
dz> run app.provider.info -a com.example.vulnerableapp
```

---

## Étape 4 — Vérification des protections

Analyse du manifeste :

```bash
dz> run app.package.manifest com.example.vulnerableapp
dz> run app.activity.info -a com.example.vulnerableapp -i
dz> run app.provider.info -a com.example.vulnerableapp -p
dz> run scanner.provider.finduris -a com.example.vulnerableapp
```

---

## Étape 5 — Analyse des risques

Risques identifiés :

### Activities exportées

- accès non autorisé
- contournement d’authentification

### Services exportés

- exécution de fonctionnalités sensibles
- actions privilégiées

### Broadcast Receivers

- déclenchement d’actions non autorisées

### Content Providers

- lecture ou modification de données

---

## Étape 6 — Collecte de preuves

Structure du dossier :

```text
preuves/
├── activities/
├── services/
├── receivers/
├── providers/
└── manifest/
```

Chaque preuve contient :

- nom du composant
- état d’exposition
- protections
- risques
- recommandations

---

## 🔐 Remédiations proposées

### Activities

- désactiver `android:exported="true"` si inutile

### Services

- protéger par permissions

### Providers

- restreindre l’accès
- valider les URI

### Receivers

- ajouter permissions explicites

### Permissions

- utiliser permissions custom `signature`

---

## 📚 Références sécurité

Ce laboratoire s’appuie sur :

- OWASP MASVS
- OWASP MASTG
- Android Security Best Practices

---

## 📋 Résultats attendus

À la fin du lab :

- cartographie complète
- identification des composants exposés
- analyse des risques
- collecte de preuves
- recommandations de remédiation

---

# 📸 Screenshots

Ajoute ici tes captures d’écran :

## 1. Drozer sur émulateur

```markdown
![Drozer Emulator](./1.png)
```

---

## 2. Console Drozer

```markdown
![Drozer Console](./2.png)
```

---

## 3. Analyse des composants

```markdown
![Components Analysis](./3.png)
```

---

## 4. Résultats finaux

```markdown
![Final Results](./4.png)
```




# 🔐 LAB 16 — Désactivation du SSL Pinning Android avec Objection & Burp Suite

---

## 🧾 Informations générales

| Champ | Détail |
|-------|--------|
| Application cible | InsecureBankv2 (`com.android.insecurebankv2`) |
| Outils principaux | Objection + Burp Suite |
| Type d'analyse | Analyse dynamique — interception HTTPS |
| Environnement | Windows 11 + Android Emulator 9 |

---

## 🎯 Objectifs du LAB

- Installer et configurer **Frida** et **Objection**
- Préparer un émulateur Android pour l'analyse dynamique
- Désactiver le **SSL Pinning** d'une application Android
- Intercepter le trafic HTTPS avec **Burp Suite**
- Analyser les requêtes réseau de **InsecureBankv2**

---

## 🧰 Environnement de travail

| Outil | Version |
|-------|---------|
| Windows 11 | OS principal |
| Android Emulator | Android 9 |
| Frida | 17.9.1 |
| Objection | 1.12.4 |
| Burp Suite | Community Edition |
| ADB | Android Debug Bridge |

---

## ⚙️ Étape 1 — Vérification de l'environnement

Contrôle des outils avant de démarrer :

```bash
adb devices
frida --version
objection version
```

| Commande | Résultat attendu |
|----------|-----------------|
| `adb devices` | Émulateur listé (`emulator-5556`) |
| `frida --version` | `17.9.1` |
| `objection version` | `1.12.4` |


<img width="701" height="282" alt="image" src="https://github.com/user-attachments/assets/73a3e6cc-1647-4b46-9a5d-e3f9e243db3e" />

---

## 🧠 Étape 2 — Désactivation du SSL Pinning avec Objection

Application ciblée :

```
com.android.insecurebankv2
```

Commande de lancement avec bypass SSL au démarrage :

```bash
objection -g com.android.insecurebankv2 explore --startup-command "android sslpinning disable"
```

### Hooks injectés automatiquement par Objection

| Hook | Description |
|------|-------------|
| `Custom TrustManager ready` | TrustManager remplacé par une version permissive |
| `verifyChain() overridden` | Vérification de la chaîne de certificats neutralisée |
| `checkTrustedRecursive() overridden` | Validation récursive des certificats contournée |

> ✅ Ces 3 confirmations indiquent que le SSL Pinning a été désactivé avec succès

<img width="1426" height="638" alt="image" src="https://github.com/user-attachments/assets/3d721c24-5680-47b1-860d-2785b51031ee" />


---

## 📡 Étape 3 — Interception du trafic avec Burp Suite

Après désactivation du SSL Pinning :

- L'application **ne rejette plus** le certificat Burp
- Les requêtes HTTPS sont **déchiffrées et visibles** dans Burp
- Le trafic peut être **analysé, modifié ou rejoué**



---

## 🔄 Comparaison LAB 15 vs LAB 16

| Critère | LAB 15 (Frida script) | LAB 16 (Objection) |
|---------|----------------------|-------------------|
| Outil | Frida + script `.js` manuel | Objection (interface Frida) |
| Commande | `frida -U -f ... -l bypass.js` | `objection ... --startup-command` |
| Personnalisation | ✅ Script custom complet | ❌ Bypass générique |
| Facilité | 🟡 Intermédiaire | 🟢 Simple |
| Logs détaillés | ✅ Oui (par script) | ✅ Oui (hooks listés) |

---

## ✅ Résultats obtenus

| Étape | Résultat |
|-------|----------|
| Frida et Objection configurés | ✅ Versions vérifiées |
| Émulateur Android connecté | ✅ Détecté via ADB |
| SSL Pinning désactivé | ✅ 3 hooks confirmés |
| Certificat Burp accepté | ✅ Plus de blocage TLS |
| Trafic HTTPS intercepté | ✅ Requêtes visibles dans Burp |

---

## 🛡️ Recommandations

**1. Renforcer le SSL Pinning avec vérification multi-niveaux :**
```java
// OkHttp avec épinglage par hash de clé publique
CertificatePinner pinner = new CertificatePinner.Builder()
    .add("api.monserveur.com", "sha256/HASH_CLE_PUBLIQUE==")
    .build();
```

**2. Détecter la présence d'Objection / Frida :**
- Scanner les ports Frida (`27042`)
- Vérifier `/proc/maps` pour détecter `frida-agent`

**3. Implémenter le pinning en code natif (NDK)** pour résister aux hooks Java

**4. Combiner avec une détection root** pour bloquer l'exécution en environnement compromis

---

## 🧠 Conclusion

Ce LAB montre qu'**Objection** simplifie considérablement le bypass du SSL Pinning en automatisant l'injection des hooks Frida nécessaires, sans écrire de script personnalisé.

| Niveau de protection | Résistance à Objection |
|---------------------|----------------------|
| Pas de SSL Pinning | 🔴 Aucune résistance |
| SSL Pinning Java uniquement | 🔴 Bypassé en 1 commande |
| SSL Pinning natif (NDK) | 🟠 Nécessite un effort supplémentaire |
| NDK + Anti-Frida + Root detection | 🟢 Protection robuste |

> 👉 Objection rend le bypass SSL trivial — seule une **approche multicouche** côté développeur peut y résister efficacement.

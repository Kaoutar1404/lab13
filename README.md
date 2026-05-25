# Bypass Root Detection Android avec Objection

## Introduction
Ce projet montre comment utiliser Objection et Frida pour contourner les mécanismes de détection de root sur une application Android.

Objectifs :
- Installer Objection
- Configurer Frida
- Injecter des hooks Java
- Neutraliser les vérifications root
- Tester le comportement d’une application Android protégée

---

# Étape 1 — Installer Objection

## Installation avec pipx (recommandé)

bash
pip install --user pipx


bash
pipx ensurepath


bash
pipx install objection


---

## Installation avec pip

bash
pip install --upgrade objection


---

## Vérifier l’installation

bash
objection --version


bash
objection --help


---

## Conseil Windows

Si la commande objection n’est pas reconnue :

Ajouter le dossier Python Scripts au PATH :

bash
%USERPROFILE%\AppData\Roaming\Python\Python311\Scripts


---

# Étape 2 — Préparer l’appareil Android et Frida

## Vérifier l’architecture CPU

bash
adb shell getprop ro.product.cpu.abi


---

## Pousser frida-server

bash
adb push frida-server /data/local/tmp/


---

## Donner les permissions

bash
adb shell chmod 755 /data/local/tmp/frida-server


---

## Lancer frida-server

bash
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"


---

## Redirection des ports

bash
adb forward tcp:27042 tcp:27042


bash
adb forward tcp:27043 tcp:27043


---

## Vérifier la connexion Frida

bash
frida-ps -Uai


Résultat attendu :
- Liste des applications Android

---

# Étape 3 — Démarrer Objection

## Injection dès le lancement (spawn)

bash
objection -g com.example.rootcheck explore --startup-command "android root disable"


---

## Attacher à une application déjà ouverte

Lancer d’abord l’application normalement sur le téléphone puis :

bash
objection -g com.example.rootcheck explore


Dans la console Objection :

bash
android root disable


---

# Étape 4 — Fonctionnement du bypass root

La commande :

bash
android root disable


installe des hooks Java avec Frida.

---

## Vérifications neutralisées

### Build.TAGS

bash
release-keys


---

### File.exists()

Masque :
bash
/system/xbin/su
/system/bin/su
busybox


---

### Runtime.exec()

Bloque :
bash
su
which su


---

### RootBeer

Neutralise :
bash
isRooted()


---

# Étape 5 — Validation du bypass

## Sans Objection
- L’application détecte le root
- Certaines fonctionnalités sont bloquées

---

## Avec Objection

L’application :
- Affiche "Not rooted"
- Fonctionne normalement
- Ne bloque plus l’accès

---

## Logs attendus

bash
Build.TAGS -> release-keys


bash
Blocked Runtime.exec: su


bash
File.exists bypass for /system/xbin/su


---

# Étape 6 — Commandes utiles Objection

## Rechercher des classes root

bash
android hooking search classes root


---

## Rechercher des méthodes

bash
android hooking search methods isRoot


---

## Lancer une activité Android

bash
android intent launch_activity <ActivityName>


---

# Étape 7 — Automatiser plusieurs commandes

## Injection avec plusieurs hooks

bash
objection -g com.example.rootcheck explore \
  --startup-command "android root disable" \
  --startup-command "android sslpinning disable" \
  --startup-command "android hooking search classes root"


---

# Étape 8 — Vérifications natives (C/C++)

Objection agit principalement sur la couche Java.

Certaines applications utilisent des vérifications natives :

- open()
- openat()
- access()
- stat()

---

## Option A — Hook Java

bash
android hooking watch class com.example.RootCheck


bash
android hooking set return_value com.example.RootCheck isRooted false


---

## Option B — Utiliser Frida directement

bash
frida -U -n "NomDuProcessus" -l bypass_native.js


---

## Option C — Utiliser frida-trace

bash
frida-trace -U -i open -i access -i stat -i openat com.example.rootcheck


---

# Dépannage

## Objection ne détecte pas l’appareil

Vérifier :

bash
adb devices


---

## Vérifier frida-server

bash
adb shell ps | grep frida


---

## Mettre à jour Frida

bash
pip install -U frida frida-tools


---

## L’application crash

Essayer :
bash
attach


au lieu de :
bash
spawn


---

## Détection de Frida

Certaines applications détectent :
- Les ports Frida
- Les hooks
- Les chaînes "frida"

Solutions :
- Utiliser des hooks anti-Frida
- Désactiver certains modules
- Hooker progressivement

---

# Structure du projet

bash
/project/
 ├── scripts/
 │    ├── bypass_native.js
 │    └── anti_frida.js
 │
 ├── preuves/
 │    ├── screenshots/
 │    └── logs/
 │
 └── README.md


---

# Outils utilisés

| Outil | Description |
|---|---|
| Objection | Framework d’exploitation Android basé sur Frida |
| Frida | Instrumentation dynamique |
| ADB | Android Debug Bridge |
| frida-server | Service Frida Android |
| RootBeer | Détection root Android |

---

# Conclusion

Cette méthode permet :
- De contourner les vérifications root Android
- D’instrumenter dynamiquement une application
- D’étudier les protections Android
- De comprendre les hooks Java avec Objection et Frida
- De tester la sécurité des applications Android

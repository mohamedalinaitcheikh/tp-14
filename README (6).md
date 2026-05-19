# tp---14

# Bypass Root Detection sur Android avec Frida, Objection et Hooks Natifs




#  Démarrer frida-server


```bash
adb devices
```


```bash
adb push frida-server /data/local/tmp/
```


```bash
adb shell
```


```bash
su
```

## Donner les permissions

```bash
chmod +x /data/local/tmp/frida-server
```

## Démarrer frida-server

```bash
/data/local/tmp/frida-server &
```

## Vérifier la connexion

```bash
frida-ps -U
```

---

# Étape 3 — Comprendre Frida

Frida permet :

- d’injecter du code JavaScript
- d’intercepter des fonctions
- de modifier le comportement d’une application en temps réel

---

# Exemple simple Frida

## Créer un script

```bash
nano hook.js
```

## Contenu du script

```javascript
Java.perform(function() {
    console.log("Frida Hook Loaded");
});
```

## Injection

```bash
frida -U -f com.example.app -l hook.js
```

---

# Bypass Root Detection avec Frida

## Exemple de bypass simple

```javascript
Java.perform(function() {

    var RootPackages = [
        "com.topjohnwu.magisk",
        "eu.chainfire.supersu"
    ];

    var PackageManager = Java.use("android.app.ApplicationPackageManager");

    PackageManager.getPackageInfo.overload(
        'java.lang.String',
        'int'
    ).implementation = function(pkg, flag) {

        if (RootPackages.indexOf(pkg) >= 0) {
            console.log("Bypass package: " + pkg);
            pkg = "fake.package.name";
        }

        return this.getPackageInfo(pkg, flag);
    };

});
```

---

# Lancer le bypass

```bash
frida -U -f com.example.app -l bypass.js
```
<img width="1918" height="999" alt="Screenshot 2026-04-26 185110" src="https://github.com/user-attachments/assets/f984205a-fe71-4df8-ad68-12b40c5abb75" />

---

#  Utiliser Objection

## Lancer Objection

```bash
objection -g com.example.app explore

```


## Désactiver la détection root

```bash
android root disable
```

## Désactiver SSL Pinning

```bash
android sslpinning disable
```

---


## Contenu

```bash
android root disable
android sslpinning disable
```

## Exécution automatique

```bash
objection -g com.example.app explore --startup-command-file startup.txt
```

---


## Cloner Medusa

```bash
git clone https://github.com/Ch0pin/medusa.git
```

## Installer

```bash
cd medusa
pip install -r requirements.txt
```

---



# Hooks natifs 


---
=

## Créer script.js

```bash
nano script.js
```

## Contenu

```javascript
Interceptor.attach(Module.findExportByName(null, "fopen"), {

    onEnter: function(args) {
        console.log("Native fopen called");
    }

});
```

## Injection

```bash
frida -U -f com.example.app -l script.js
```

---
<img width="1918" height="999" alt="Screenshot 2026-04-26 185110" src="https://github.com/user-attachments/assets/5e9aae58-bc4b-46d3-af19-d3bc93222d96" />


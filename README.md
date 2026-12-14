# 🪟 Windows 11 — Créer un compte local en ligne de commande

Travaux pratiques autour de l'installation de Windows 11, de la création d'un compte local, de la préparation d'une machine virtuelle et de l'enregistrement d'une image Master.

---

## 📑 Sommaire

1. [Installation de Windows 11](#-1-installation-de-windows-11)
2. [Ouvrir l'invite de commandes](#-2-ouvrir-linvite-de-commandes)
3. [Créer un compte local](#-3-créer-un-compte-local)
4. [Préparer la machine virtuelle](#-4-préparer-la-machine-virtuelle)
5. [Enregistrer l'image Master](#-5-enregistrer-limage-master)
6. [Accéder aux fichiers de l'image](#-6-accéder-aux-fichiers-de-limage)
7. [Sysprep et points de vigilance](#-7-sysprep-et-points-de-vigilance)

---

## 💿 1. Installation de Windows 11

Démarrer l'installation de Windows 11 dans la machine virtuelle et suivre l'assistant de configuration.

Pendant la configuration initiale (OOBE), le laboratoire prévoit de créer un **compte local** plutôt que de connecter immédiatement un compte Microsoft.

---

## ⌨️ 2. Ouvrir l'invite de commandes

Lorsque l'assistant arrive à l'étape de configuration réseau :

1. Appuyer sur **Maj + F10** (*Shift + F10*) pour ouvrir l'invite de commandes.
2. Saisir la commande suivante :

```cmd
OOBE\BYPASSNRO
```

3. Valider avec **Entrée**.
4. L'ordinateur redémarre ; reprendre ensuite l'assistant de configuration.

<p align="center"><img src="https://github.com/user-attachments/assets/63d2b4c0-3eaa-4995-b4f6-fd60c2fcb596" width="620" alt="Invite de commandes pendant l'installation de Windows 11"/></p>

> ℹ️ Cette commande est une méthode utilisée dans certaines versions de Windows 11. Son comportement peut varier selon la version de l'image d'installation.

---

## 👤 3. Créer un compte local

Après le redémarrage :

1. Revenir à l'assistant de configuration de Windows 11.
2. Suivre les étapes proposées.
3. Lorsque l'option est disponible, choisir la poursuite de la configuration sans connexion Internet.
4. Créer le compte local demandé par l'assistant.
5. Terminer la configuration de Windows.

<p align="center"><img src="https://github.com/user-attachments/assets/2430ede9-7070-418b-bd55-52c302b2cc01" width="460" alt="Étape de configuration de Windows 11"/></p>

<p align="center"><img src="https://github.com/user-attachments/assets/753806ac-2342-45f0-9cfd-86f023445bff" width="680" alt="Configuration du compte local"/></p>

---

## 🖥️ 4. Préparer la machine virtuelle

Une fois Windows installé, préparer la machine virtuelle pour le laboratoire.

### Ajouter un disque virtuel

- Ajouter un disque virtuel de **200 Go** à la machine virtuelle.
- Vérifier que le disque est bien attaché à la VM.

### Accéder au firmware de la machine virtuelle

Dans VMware :

1. Arrêter la machine virtuelle si elle est en cours d'exécution.
2. Faire un clic droit sur la machine virtuelle.
3. Ouvrir **Alimentation (Power)**.
4. Choisir **Mettre sous tension avec le firmware** (*Power On to Firmware*), si cette option est nécessaire pour le TP.

> 💡 Le firmware permet d'accéder aux paramètres de démarrage de la machine virtuelle. Ne modifier l'ordre de démarrage que si le scénario du laboratoire le demande.

---

## 💾 5. Enregistrer l'image Master

Lorsque la préparation de Windows est terminée, enregistrer l'image de référence selon la procédure du laboratoire.

<p align="center"><img src="https://github.com/user-attachments/assets/a70d2fa4-3baa-4d1a-9a50-cfac5cc579ff" width="650" alt="Enregistrement de l'image Master"/></p>

Cette image Master servira de base à la suite du travail. Avant de l'enregistrer, vérifier que les logiciels et paramètres nécessaires sont présents.

---

## 📂 6. Accéder aux fichiers de l'image

Une fois l'opération terminée :

1. Ouvrir le Bloc-notes avec la commande **notepad**, si nécessaire.
2. Dans le Bloc-notes, ouvrir **Fichier → Ouvrir**.
3. Sélectionner **Ce PC**.
4. Ouvrir le lecteur **Master (M:)**.
5. Dans le sélecteur de fichiers, modifier le filtre pour afficher **Tous les fichiers (*.*)**.

<p align="center"><img src="https://github.com/user-attachments/assets/9d6772ce-3291-471b-b112-29f1a8e706fb" width="700" alt="Exploration du lecteur Master et affichage de tous les fichiers"/></p>

---

## 🧰 7. Sysprep et points de vigilance

**Sysprep** (*System Preparation Tool*) permet de préparer une installation Windows avant sa généralisation et son déploiement sur d'autres machines.

Dans ce TP, Sysprep est mentionné comme étape de préparation de l'image Master. Les options exactes à utiliser dépendent de la méthode de déploiement prévue ; elles ne sont pas précisées dans les notes d'origine.

### 🧠 À retenir

- **Compte local :** compte créé directement sur la machine, sans être lié à un compte Microsoft.
- **Maj + F10 :** raccourci permettant d'ouvrir l'invite de commandes pendant certaines étapes de l'installation.
- **OOBE :** expérience de première configuration de Windows (*Out-of-Box Experience*).
- **Disque virtuel de 200 Go :** disque ajouté à la machine virtuelle pour le laboratoire.
- **Firmware :** interface de démarrage de la machine virtuelle.
- **Image Master :** image de référence préparée pour servir de base à d'autres installations.
- **Sysprep :** outil Windows de préparation et de généralisation d'une installation.

### ⚠️ Points de vigilance

- La commande OOBE\BYPASSNRO peut ne pas être disponible ou fonctionner différemment sur certaines versions récentes de Windows 11.
- Les options de création d'un compte local évoluent selon les versions de Windows et les éditions.
- Vérifier que le disque de 200 Go est bien ajouté à la bonne machine virtuelle.
- Ne pas généraliser une image avec Sysprep avant d'avoir terminé les personnalisations nécessaires et vérifié la procédure de déploiement.
- Conserver une copie de l'image Master avant toute modification importante.

---

*Notes de laboratoire réorganisées pour faciliter la lecture et la révision. Les captures d'écran d'origine ont été conservées.*

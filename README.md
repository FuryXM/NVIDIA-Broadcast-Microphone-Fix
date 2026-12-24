# Solution to the NVIDIA Broadcast Microphone Volume Reset Issue

Hi everyone!

After searching for a solution for several months, I finally came up with my own solution, which is currently working for me.

Simply follow the steps below and this should hopefully fix the issue. I will be publishing both an EN and an FR version of this solution. Here is the English version first.

First, let's briefly go over the issue:

Every time you start your PC, NVIDIA Broadcast resets the volume of your currently active primary microphone to 0. This affects both NVIDIA ShadowPlay and your actual microphone volume.

The solution is to create a PowerShell script that automatically sets your microphone volume a few seconds after your PC starts.

Here's how to do it:

# **Step 1 - Install the audio module**

1. Right-click the Start menu.
2. Open PowerShell or Terminal (Administrator) - (Or just `Win + R`, write `powershell` then `Enter`).
3. Run the following command:

```powershell
Install-Module -Name AudioDeviceCmdlets -Scope CurrentUser -Force
```

Accept the installation of the additional NuGet package. This is required to create a task that will automatically run when your PC starts later on.

# **Step 2 - Create the folder**

1. Open File Explorer.
2. Navigate to `C:\`.
3. Create a folder named `Scripts`.

Resulting path: `C:\Scripts`

# **Step 3 - Create the PowerShell script**

1. Open Notepad (or a new text editor document).
2. Paste the following code:

```powershell
Import-Module AudioDeviceCmdlets

# Wait for Windows audio initialization
Start-Sleep -Seconds 5

# Set microphone volume to 78%
# Repeat the operation for 30 seconds
for ($i = 1; $i -le 15; $i++) {
    try {
        Set-AudioDevice -RecordingVolume 78
    }
    catch {
        # Retry on the next iteration
    }

    Start-Sleep -Seconds 2
}
```

3. Save the file as `C:\Scripts\Micro78.ps1`.

The filename itself doesn't matter at all. However, keep this name for the following steps, or remember to change it wherever necessary if you decide to use a different name.

### About the script:

1. **`$i -le 15`** determines how many times the script will repeat the operation. This helps ensure that your microphone volume is properly set.
2. **`-RecordingVolume 78`** determines the volume level your microphone will be set to when the script runs. You can change this value to suit your preferences, from 1 to 100.
3. **`Start-Sleep -Seconds 5`** determines how long the script waits before starting. If your PC takes longer to boot and initialize its audio devices, you can increase this delay. You can go up to 60 seconds or even longer, but I haven't tested those durations.

# **Step 4 - Create the launcher**

1. Open a new Notepad window.
2. Paste the following code:

```vbscript
Set WshShell = CreateObject("WScript.Shell")

WshShell.Run "powershell.exe -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File ""C:\Scripts\Micro78.ps1""", 0, False
```

3. Save the file as `C:\Scripts\LancerMicro.vbs`.

Your `Scripts` folder, located on your C: drive, should now contain:

- `Micro78.ps1`
- `LancerMicro.vbs`

# **Step 5 - Open Task Scheduler**

1. Press `Win + R`.
2. Type `taskschd.msc`.
3. Press Enter.
4. Click on **Create Task**.

# **Step 6 - Configure the task**

In the **General** tab:

- Name: `Automatic Microphone Volume Adjustment`
- Select **Run only when user is logged on**.

# **Step 7 - Configure the trigger**

In the **Triggers** tab:

1. Click **New**.
2. Select **At log on**.
3. Select your user account if necessary.
4. Click **OK**.

# **Step 8 - Configure the launcher**

In the **Actions** tab:

1. Click **New**.
2. Select **Start a program**.
3. Fill in the following fields:

| Field | Value |
|---|---|
| Program/script | `wscript.exe` |
| Add arguments | `"C:\Scripts\LancerMicro.vbs"` |
| Start in | `C:\Scripts` |

# **Step 9 - Finish and test**

1. Click **OK**.
2. If your microphone is already set to the same volume as the one specified in the script, temporarily change its volume.
3. Find the task `Automatic Microphone Volume Adjustment` in the **Task Scheduler Library**.
4. Right-click it.
5. Click **Run**.
6. Wait a few seconds and check your microphone volume level.
7. Test it again by simply restarting your PC. The issue should now be fixed!

---

I hope this solution works for you as well!


Now the FR version : 


# Solution au problème de réinitialisation du volume du microphone par NVIDIA Broadcast

Salut tout le monde !

Après avoir cherché une solution pendant plusieurs mois, j'ai finalement créé ma propre solution, qui fonctionne actuellement chez moi.

Il suffit de suivre les étapes que je partage ici et cela devrait résoudre le problème. Je vais publier une version EN et une version FR de cette solution. Voici d'abord la version française.

Pour commencer, voici un rappel du problème :

À chaque démarrage de votre PC, NVIDIA Broadcast remet le volume du microphone principal actif à 0. Cela affecte à la fois NVIDIA ShadowPlay et le volume actuel de votre microphone.

La solution consiste donc à créer un script PowerShell qui règle automatiquement le volume du microphone quelques secondes après le démarrage du PC.

Voici comment procéder :

# **Étape 1 - Installer le module audio**

1. Faites un clic droit sur le menu Démarrer.
2. Ouvrez PowerShell ou Terminal (administrateur) - (Ou juste `Win + R`, écrivez `powershell` puis `Enter`).
3. Exécutez la commande suivante :

```powershell
Install-Module -Name AudioDeviceCmdlets -Scope CurrentUser -Force
```

Acceptez l'installation du module complémentaire NuGet. C'est nécessaire pour pouvoir créer une tâche qui se lancera automatiquement au démarrage du PC par la suite.

# **Étape 2 - Créer le dossier**

1. Ouvrez l'Explorateur de fichiers.
2. Rendez-vous dans `C:\`.
3. Créez un dossier nommé `Scripts`.

Chemin obtenu : `C:\Scripts`

# **Étape 3 - Créer le script PowerShell**

1. Ouvrez le Bloc-notes (ou un nouvel éditeur de texte).
2. Collez le code suivant :

```powershell
Import-Module AudioDeviceCmdlets

# Attendre l'initialisation audio de Windows
Start-Sleep -Seconds 5

# Régler le volume du microphone à 78 %
# Répéter l'opération pendant 30 secondes
for ($i = 1; $i -le 15; $i++) {
    try {
        Set-AudioDevice -RecordingVolume 78
    }
    catch {
        # Réessayer à la prochaine répétition
    }

    Start-Sleep -Seconds 2
}
```

3. Enregistrez le fichier sous `C:\Scripts\Micro78.ps1`.

Le nom du fichier n'a absolument aucune importance. Cependant, conservez-le pour les étapes suivantes ou pensez à le modifier à chaque étape si vous souhaitez vraiment utiliser un autre nom.

### À propos du script :

1. **`$i -le 15`** correspond au nombre de répétitions du script. Cela permet de s'assurer que le volume de votre microphone est correctement réglé.
2. **`-RecordingVolume 78`** correspond au niveau sonore auquel le microphone sera réglé lors de l'exécution du script. Vous pouvez modifier cette valeur selon vos préférences, de 1 à 100.
3. **`Start-Sleep -Seconds 5`** correspond au délai d'attente avant le lancement du script. Si votre PC met plus de temps à démarrer et à initialiser ses périphériques audio, vous pouvez augmenter ce délai. Vous pouvez aller jusqu'à 60 secondes, voire davantage, mais je n'ai pas testé ces durées.

# **Étape 4 - Créer le lanceur**

1. Ouvrez une nouvelle fenêtre du Bloc-notes.
2. Collez le code suivant :

```vbscript
Set WshShell = CreateObject("WScript.Shell")

WshShell.Run "powershell.exe -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File ""C:\Scripts\Micro78.ps1""", 0, False
```

3. Enregistrez le fichier sous `C:\Scripts\LancerMicro.vbs`.

Votre dossier `Scripts`, situé dans le lecteur C:, doit maintenant contenir :

- `Micro78.ps1`
- `LancerMicro.vbs`

# **Étape 5 - Ouvrir le Planificateur de tâches**

1. Appuyez sur `Win + R`.
2. Tapez `taskschd.msc`.
3. Appuyez sur Entrée.
4. Cliquez sur **Créer une tâche**.

# **Étape 6 - Configurer la tâche**

Dans l'onglet **Général** :

- Nom : `Réglage automatique du microphone`
- Sélectionnez **Exécuter uniquement si l'utilisateur a ouvert une session**.

# **Étape 7 - Configurer le déclencheur**

Dans l'onglet **Déclencheurs** :

1. Cliquez sur **Nouveau**.
2. Sélectionnez **À l'ouverture de session**.
3. Sélectionnez votre compte utilisateur si nécessaire.
4. Cliquez sur **OK**.

# **Étape 8 - Configurer le lanceur**

Dans l'onglet **Actions** :

1. Cliquez sur **Nouveau**.
2. Sélectionnez **Démarrer un programme**.
3. Renseignez les champs suivants :

| Champ | Valeur |
|---|---|
| Programme/script | `wscript.exe` |
| Ajouter des arguments | `"C:\Scripts\LancerMicro.vbs"` |
| Commencer dans | `C:\Scripts` |

# **Étape 9 - Terminer et tester**

1. Cliquez sur **OK**.
2. Si votre microphone est déjà réglé sur la même valeur que celle définie dans le script, modifiez temporairement son volume.
3. Retrouvez la tâche `Réglage automatique du microphone` dans la **Bibliothèque du Planificateur de tâches**.
4. Faites un clic droit dessus.
5. Cliquez sur **Exécuter**.
6. Attendez quelques secondes et vérifiez le niveau sonore de votre microphone.
7. Faites un nouvel essai en redémarrant simplement votre PC : normalement, le problème devrait être résolu !

---

J'espère que cette solution fonctionnera également chez vous !

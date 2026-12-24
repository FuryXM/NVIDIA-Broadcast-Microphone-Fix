# Solution to the NVIDIA Broadcast Microphone Volume Reset Issue

Hi guys, after searching for a solution for the past months, I made my own solution that is working for me rn. Just follow the steps that I'm sharing here and it should clear the problem. I will make an EN and a FR version of this solution, first EN.\
\
Just to confirm the problem : at each launch of your pc, NVidia Broadcast is putting the main active mic at 0, it affects Nvidia Shadowplay AND your current mic volume to 0. So the solution is to create a script from Powershell to set up the mic volume some secs after the pc launch, here is how to do it :&#x20;

# **Step 1 - Install the audio module**

1. Right-click the Start menu.
2. Open PowerShell or Terminal (Admin).
3. Run:&#x20;
```
Install-Module -Name AudioDeviceCmdlets -Scope CurrentUser -Force
```

Accept the intalation of NuGet plugin, that's the only way to create a task at the launch of pc later.\


# **Step 2 - Create the folder**

1. Open File Explorer.
2. Navigate to `C:\`.
3. Create a folder named `Scripts`.

Resulting path: `C:\Scripts`



# **Step 3 - Create the PowerShell script**

1. Open Notepad or a new Memo.
2. Paste the following code:

\
Import-Module AudioDeviceCmdlets\
\
\# Wait for Windows audio initialization\
Start-Sleep -Seconds 5\
\
\# Set microphone volume to 78 %\
\# Repeat for 30 seconds\
for ($i = 1; $i -le 15; $i++) {\
&#x20;   try {\
&#x20;       Set-AudioDevice -RecordingVolume 78\
&#x20;   }\
&#x20;   catch {\
&#x20;       \# Retry on next iteration\
&#x20;   }\
\
&#x20;   Start-Sleep -Seconds 2\
}\


3. Save the file as `C:\Scripts\Micro78.ps1`.

The file name has no impact at all, but keep it for the next parts or remember to change it at every step if you really want to.



About the script :&#x20;

1. The : $i -le 15 is the number of repetitions of the script to ensure that your volume is well setted.
2. The : -RecordingVolume 78 is the volume setted at the launch with the script. Change the value by anything you want if you need to, from 1 to 100.
3. The : Start-Sleep -Seconds 5 is the seconds needed to start the script. If you want to take more time if your PC is struggling at the start, then add some time, you can go to 60 secs if you want to, even more but not tested.



# **Step 4 - Create the launcher**

1. Open a new Notepad window.
2. Paste this code:

\
Set WshShell = CreateObject("WScript.Shell")\
\
WshShell.Run "powershell.exe -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File ""C:\Scripts\Micro78.ps1""", 0, False\


3. Save it as `C:\Scripts\LancerMicro.vbs`.

Your Scripts in C: folder should contain:

- `Micro78.ps1`
- `LancerMicro.vbs`



# **Step 5 - Open Task Scheduler**

1. Press `Win + R`.
2. Type `taskschd.msc`.
3. Press Enter.
4. Click **Create Task**.



# **Step 6 - Configure the task**

Under the **General** tab:

- Name: `Automatic microphone adjustment`
- Select **Run only when user is logged on**.



# **Step 7 - Configure the trigger**

Under **Triggers**:

1. Click New.
2. Select **At log on**.
3. Select your user account if necessary.
4. Click OK.



# **Step 8 - Configure the launcher**

Under **Actions**:

1. Click New.
2. Select **Start a program**.
3. Enter:

| Program/script | `wscript.exe`                  |
| -------------- | ------------------------------ |
| Add arguments  | `"C:\Scripts\LancerMicro.vbs"` |
| Start in       | `C:\Scripts`                   |



# **Step 9 - Finish and test**

1. Click OK.
2. Change the volume if you're already to the same value as the script's one.
3. Find your task in Task Scheduler Library.
4. Right-click it.
5. Click **Run**.
6. Wait a few seconds and check your microphone level.
7. Try again by just restarting your PC, and it should be done!

Now the FR version : 

# Solution au problème de réinitialisation du volume du microphone par NVIDIA Broadcast

Salut tout le monde !

Après avoir cherché une solution pendant plusieurs mois, j'ai finalement créé ma propre solution, qui fonctionne actuellement chez moi.

Il suffit de suivre les étapes que je partage ici et cela devrait résoudre le problème. Je vais publier une version EN et une version FR de cette solution. Voici d'abord la version française.

Pour commencer, voici un rappel du problème :

À chaque démarrage de votre PC, NVIDIA Broadcast remet le volume du microphone principal actif à 0. Cela affecte à la fois NVIDIA ShadowPlay et le volume actuel de votre microphone.

La solution consiste donc à créer un script PowerShell qui règle automatiquement le volume du microphone quelques secondes après le démarrage du PC.

Voici comment procéder :

# **Étape 1 — Installer le module audio**

1. Faites un clic droit sur le menu Démarrer.
2. Ouvrez PowerShell ou Terminal (administrateur).
3. Exécutez la commande suivante :

```powershell
Install-Module -Name AudioDeviceCmdlets -Scope CurrentUser -Force
```

Acceptez l'installation du module complémentaire NuGet. C'est nécessaire pour pouvoir créer une tâche qui se lancera automatiquement au démarrage du PC par la suite.

# **Étape 2 — Créer le dossier**

1. Ouvrez l'Explorateur de fichiers.
2. Rendez-vous dans `C:\`.
3. Créez un dossier nommé `Scripts`.

Chemin obtenu : `C:\Scripts`

# **Étape 3 — Créer le script PowerShell**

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

# **Étape 4 — Créer le lanceur**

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

# **Étape 5 — Ouvrir le Planificateur de tâches**

1. Appuyez sur `Win + R`.
2. Tapez `taskschd.msc`.
3. Appuyez sur Entrée.
4. Cliquez sur **Créer une tâche**.

# **Étape 6 — Configurer la tâche**

Dans l'onglet **Général** :

- Nom : `Réglage automatique du microphone`
- Sélectionnez **Exécuter uniquement si l'utilisateur a ouvert une session**.

# **Étape 7 — Configurer le déclencheur**

Dans l'onglet **Déclencheurs** :

1. Cliquez sur **Nouveau**.
2. Sélectionnez **À l'ouverture de session**.
3. Sélectionnez votre compte utilisateur si nécessaire.
4. Cliquez sur **OK**.

# **Étape 8 — Configurer le lanceur**

Dans l'onglet **Actions** :

1. Cliquez sur **Nouveau**.
2. Sélectionnez **Démarrer un programme**.
3. Renseignez les champs suivants :

| Champ | Valeur |
|---|---|
| Programme/script | `wscript.exe` |
| Ajouter des arguments | `"C:\Scripts\LancerMicro.vbs"` |
| Commencer dans | `C:\Scripts` |

# **Étape 9 — Terminer et tester**

1. Cliquez sur **OK**.
2. Si votre microphone est déjà réglé sur la même valeur que celle définie dans le script, modifiez temporairement son volume.
3. Retrouvez votre tâche dans la **Bibliothèque du Planificateur de tâches**.
4. Faites un clic droit dessus.
5. Cliquez sur **Exécuter**.
6. Attendez quelques secondes et vérifiez le niveau sonore de votre microphone.
7. Faites un nouvel essai en redémarrant simplement votre PC : normalement, le problème devrait être résolu !

---

J'espère que cette solution fonctionnera également chez vous !

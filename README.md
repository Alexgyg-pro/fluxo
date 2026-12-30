# Fluxo

Application de bureau Windows (WPF/.NET 10) de gestion de budget personnel.

Fluxo s'appelait à l'origine **alxBudgetDesktop** : le port desktop d'alxBudget,
une application web (Node/Express + React/TypeScript) plus ancienne du même
auteur, pour le même besoin. Voir `PROMPT.md` pour le contexte complet du
portage et `AIPLAN.md` (non commité) pour le suivi de l'avancement — ces
deux documents, ainsi que `BACKLOG.md`, gardent volontairement l'ancien nom
dans leurs entrées passées : ce sont des journaux de ce qui s'est réellement
passé, pas des documents à réécrire après coup.

## Lancer l'application

```powershell
dotnet run --project src\Fluxo.App\Fluxo.App.csproj
```

## Lancer les tests du domaine métier

```powershell
dotnet test tests\Fluxo.Domain.Tests\Fluxo.Domain.Tests.csproj
```

## Données

Par défaut, l'application lit/écrit dans un dossier `sample-data\` (données
synthétiques, aucun risque). Le dossier utilisé peut être changé via la
variable d'environnement `FLUXO_DATA_DIR`.

**Ne jamais pointer l'application sur un dossier de données réelles** avant
validation explicite à l'usage.

## Développeur

Créer la version de prod dans `publish\` (un seul `Fluxo.exe` 64 bits avec le
runtime .NET intégré, plus `README.txt`) :

```powershell
dotnet publish src\Fluxo.App\Fluxo.App.csproj -p:PublishProfile=win-x64
```

Les réglages sont dans
`src\Fluxo.App\Properties\PublishProfiles\win-x64.pubxml`. La publication ne
vide pas `publish\` : le supprimer avant pour ne pas garder d'anciens fichiers.

Copier `publish\` vers Programmes (x86) (terminal `cmd` en administrateur — clic
droit → "Exécuter en tant qu'administrateur", et vérifier que l'appli est
fermée avant). La première commande vide le dossier d'installation, les données
de `%LOCALAPPDATA%\Fluxo\` ne sont pas touchées :

```bat
del /Q "C:\Program Files (x86)\Fluxo\*"
xcopy "publish\*" "C:\Program Files (x86)\Fluxo\" /Y /E
```

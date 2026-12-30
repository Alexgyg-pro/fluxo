# Backlog — alxBudgetDesktop

> Méthode : socle livré en mode classique (phases), puis itérations agiles.
> Les nouveaux éléments s'ajoutent **en tête** de leur section.

---

## En cours

### US-014 — Solde cumulé (Épargne/Tickets Restaurant) sur l'année en cours uniquement
**En tant qu'**utilisateur, **je veux** que les soldes d'épargne et de tickets restaurant affichés dans l'onglet Budget ne portent que sur l'année en cours
**afin de** avoir une vision plus directement utile, plutôt qu'un cumul sur tout l'historique.

**Contexte :** Comportement actuel hérité fidèlement du port d'alxBudget : ces soldes sont cumulés sur **toutes** les années confondues, pas seulement l'année affichée (décision documentée à l'origine du projet). Le PO souhaite maintenant s'écarter de ce comportement d'origine — décision produit assumée, pas une fidélité à préserver à tout prix.

**Impact à anticiper :** changement dans `BudgetService` (Domain) ; le thème "Onglet Budget" de l'aide en ligne (qui documente actuellement le comportement "cumulé sur tout l'historique") devra être corrigé en même temps.

**Conditions de réussite (à affiner à la reprise) :**
- [ ] Décision PO confirmée sur le périmètre exact ("année en cours" = achats de l'année affichée uniquement).
- [ ] `BudgetService` et l'aide en ligne mis à jour ensemble.

---

### US-013 — Exclure certaines opérations ponctuelles de la projection budgétaire
**En tant qu'**utilisateur, **je veux** pouvoir marquer une dépense ou une recette comme "à ne pas projeter"
**afin de** éviter qu'une grosse dépense annuelle (ex. impôts, 1 200 €) ne fausse la projection des mois suivants de l'onglet Budget.

**Contexte :** Remarque du PO après avoir payé ses impôts : une dépense ponctuelle importante mais non récurrente mensuellement n'a pas de sens à projeter sur les mois suivants, puisque la projection actuelle moyenne les mois clos renseignés.

**Décision (PO + avis Claude, alignés) :** entre deux pistes — (a) un indicateur au niveau du **poste** ("ce poste n'est jamais projeté"), ou (b) une case à cocher **à la saisie de chaque opération** ("Ne pas projeter cette dépense/recette") — la piste (b) est retenue. Plus précise : elle cible l'opération exceptionnelle elle-même, pas toute une catégorie (un poste "Impôts" pourrait très bien contenir aussi de petites régularisations qu'on voudrait, elles, projeter normalement). Une case par poste serait tout ou rien ; une case par opération colle exactement au besoin exprimé.

**Précision importante :** l'exclusion ne doit jouer que sur le **calcul de la moyenne servant à la projection** des mois futurs — le mois où la dépense a réellement eu lieu doit continuer à l'afficher normalement dans ses totaux réels.

**Décisions (livrées) :**
- Nouveau champ `ExclureProjection` (bool) sur `Achat`/`AchatInput`, ajouté en fin de liste de propriétés pour ne pas perturber l'ordre historique des champs portés d'alxBudget (qui ne connaît pas cette notion) — défaut `false` pour tous les achats existants sans migration nécessaire.
- `BudgetService.CalculerBudget` : deux accumulateurs distincts par poste — l'un (toutes opérations) alimente les totaux réels affichés, l'autre (opérations non exclues seulement) alimente le calcul de la moyenne de projection. Un mois dont la seule opération est exclue ne compte pas non plus dans le dénominateur de cette moyenne.
- Case à cocher "Ne pas projeter cette opération sur les mois suivants" dans la modale de saisie (dépense et recette), avec info-bulle explicative ; documentée dans l'aide (thème "Saisir une opération").

**Conditions de réussite :**
- [x] Nouveau champ sur `Achat` (`ExclureProjection`), case à cocher dans la modale de saisie.
- [x] `BudgetService` : les opérations marquées sont ignorées dans le calcul de la moyenne des mois clos renseignés, mais toujours comptées dans les totaux réels de leur propre mois. Vérifié par 2 nouveaux tests automatisés (exclusion simple, et mois dont la seule opération est exclue).
- [ ] Testé sur un cas réel (une dépense annuelle type impôts).

---

### US-012 — Marge dans la fenêtre d'aide quand la barre de défilement apparaît
**En tant qu'**utilisateur, **je veux** que le texte de l'aide ne soit pas collé à la barre de défilement verticale
**afin de** garder une lecture confortable sur les thèmes au contenu plus long.

**Contexte :** Remarque du PO : quand un thème de l'aide est assez long pour faire apparaître la barre de défilement, le texte touche directement cette barre — manque de marge à droite.

**Piste à trancher à la reprise :** `AideWindow.xaml`, `FlowDocumentScrollViewer` — vérifier si son `Padding` s'applique bien à l'intérieur de la zone de défilement (pas seulement autour du contrôle, scrollbar comprise) ; sinon ajuster via le `PagePadding` du `FlowDocument` lui-même plutôt que le `Padding` du viewer.

**Conditions de réussite (à affiner à la reprise) :**
- [ ] Le texte garde un espace visible par rapport à la barre de défilement, quel que soit le thème affiché.

---

### US-011 — Clarifier dans l'aide d'où vient le "Report" du solde
**En tant qu'**utilisateur, **je veux** que l'aide explique clairement d'où vient le Report affiché en haut de chaque mois
**afin de** ne pas me méprendre sur son fonctionnement.

**Contexte :** Le PO pensait que le Report d'un mois ne provenait que du Disponible d'un mois **déjà validé**. Vérifié dans le code (`SoldesService.CalculerSoldesAnnee`) : c'est faux — le Report est toujours le Disponible **recalculé en direct** du mois précédent, que ce mois soit validé ou non. La validation d'un mois (US "Valider ce mois") n'a aucune influence sur l'enchaînement des soldes — c'est un simple indicateur visuel ("j'ai vérifié"), pas un verrou de calcul.

**Deuxième point de confusion relevé (même sujet) :** le PO s'est aussi demandé pourquoi un mois sans correction manuelle (ex. octobre) n'affiche pas de ligne "Report" du tout. C'est normal : `MoisView.xaml` n'affiche le bloc Report/Correction/Ouverture retenue que si le mois a reçu une correction manuelle (`EstCale == true`) ; sans correction, seule une ligne "Ouverture" simple s'affiche — qui vaut de toute façon exactement le Report dans ce cas (`ouverture = calage ?? report`), l'information n'est pas perdue, juste présentée différemment.

**Conditions de réussite (à affiner à la reprise) :**
- [ ] Le thème "Soldes du mois" de l'aide précise explicitement que le Report n'exige pas que le mois précédent soit validé.
- [ ] Le thème précise aussi pourquoi la ligne "Report" n'apparaît que sur un mois corrigé manuellement.

---

### US-010 — Afficher les relevés déjà pris en compte pour un mois
**En tant qu'**utilisateur, **je veux** voir quelque part quels relevés (fichiers) ont déjà été importés pour contrôler un mois donné
**afin de** ne pas avoir à me souvenir moi-même de ceux déjà utilisés, surtout quand un mois nécessite plusieurs relevés successifs (US-008) et que leur période réelle ne correspond pas à leur nom de fichier.

**Contexte :** Remarque du PO en testant US-008 sur juillet 2026 (qui a demandé deux relevés successifs pour être complètement rapproché). Rien dans l'appli ne garde trace de quels fichiers ont déjà été importés pour un mois — seul l'état cumulé (rapproché/pas rapproché) est visible, pas l'historique des imports eux-mêmes.

**Pistes à trancher à la reprise :**
- Où l'afficher : dans le bandeau de contrôle (à côté du résumé "X orpheline(s), Y à saisir"), ou dans un historique consultable à part ?
- Que mémoriser exactement : juste le nom du fichier importé (simple, mais perd le contexte si le fichier est renommé/déplacé), ou aussi sa période réelle détectée (min/max des dates de ses lignes) pour lever l'ambiguïté du nommage CIC (le nom du fichier ne correspond pas à sa période de couverture, cf. US-005/US-008) ?
- Persistant (survit à la fermeture de l'appli, utile puisqu'un mois peut être contrôlé sur plusieurs sessions) ou juste pour la session en cours ?

**Conditions de réussite (à affiner à la reprise) :**
- [ ] Décision PO sur l'emplacement et le contenu affiché.
- [ ] L'historique des relevés importés pour un mois est visible et persiste entre les sessions.

---

### US-008 — Rapprochement persisté, cumulable sur plusieurs relevés
**En tant qu'**utilisateur, **je veux** que chaque achat rapproché avec succès soit marqué comme tel de façon durable, pour pouvoir contrôler un mois en plusieurs fois avec plusieurs relevés successifs
**afin de** pouvoir valider un mois même quand ses dernières opérations n'apparaissent que sur le relevé du mois suivant (les cycles bancaires ne suivent pas le calendrier), sans avoir à me souvenir d'une astuce d'usage.

**Contexte :** Le contrôle actuel ("Contrôler avec un relevé") est entièrement éphémère : chaque clic recalcule tout à partir de zéro et **remplace** le résultat précédent, sans rien mémoriser. Or un mois donné peut légitimement avoir des opérations de fin de mois qui n'apparaissent que sur le relevé du mois suivant (ex. un paiement carte du 31/07 encaissé le 03/08, donc visible seulement sur le relevé « suivant »). Avec un seul relevé à la fois, impossible d'obtenir zéro écart pour un tel mois — et « Valider ce mois » exige zéro écart. Découvert en creusant une question du PO sur ce point précis.

**Bonne surprise en creusant le code existant :** le modèle a déjà tout ce qu'il faut, jamais branché à l'écran :
- `Achat.Rapproche` (bool, persisté) et `Achat.DatePrelevement`/`LibelleReleve` (remplis au rapprochement) existent déjà dans `Achat.cs`.
- `ReconciliationService.Rapprocher` exclut déjà les achats `Rapproche == true` de la recherche de candidats (`achatsCourant.Where(a => !a.Rapproche)`) — donc un deuxième contrôle avec un autre relevé ne recherche déjà, mécaniquement, que les achats pas encore rapprochés.
- `AchatsRepository.AppliquerRapprochements(annee, matches)` existe déjà, complet, prêt à marquer `Rapproche=true` et à compléter `DatePrelevement`/`RaisonSociale`/`LibelleReleve` à partir des matches — **mais n'est appelée nulle part**.

**Décisions PO (livrées) :**
- Persistance automatique à chaque analyse (import initial *et* réanalyse silencieuse après ajout/modif/suppression), sans étape de confirmation séparée — cohérent avec la volonté du PO de garder l'appli intuitive, rien à retenir.
- `PeutValider` **inchangé dans son code** (`AControle && ControleSansEcart && !EstValide`) : grâce au filtre déjà présent dans `ReconciliationService` (achats `Rapproche==true` exclus des candidats), un contrôle successif ne recherche mécaniquement plus que ce qui reste, et `ControleSansEcart` reflète alors correctement l'état cumulé — aucune redéfinition nécessaire.
- Nouvelle action « Réinitialiser le contrôle de ce mois » (`MoisViewModel.ReinitialiserControleCommand`, nouvelle méthode `AchatsRepository.ReinitialiserRapprochement`) : remet `Rapproche=false` sur les achats courant/dépenses du mois affiché, et efface l'état éphémère en mémoire (sinon une réanalyse automatique re-rapprocherait aussitôt les mêmes achats avec le relevé encore en mémoire). Confirmation via une nouvelle modale générique `ConfirmActionModalViewModel` (réutilisable pour d'autres confirmations futures).
- Documentation mise à jour (`MoisViewModel.cs`) : le contrôle n'est plus décrit comme « éphémère » — seules les lignes « à saisir » le restent par nature (ce ne sont pas des objets persistants).

**Conditions de réussite :**
- [x] `AppliquerRapprochements` appelée depuis `AnalyserControle()`.
- [x] `PeutValider` fonctionne correctement sur plusieurs relevés successifs couvrant un mois à cheval sur deux cycles bancaires (aucun changement de code nécessaire, comportement déjà correct par construction).
- [x] Action de réinitialisation du contrôle d'un mois, avec confirmation.
- [x] Testé sur le cas réel de juillet 2026 (copie isolée des vraies données, jamais l'original) : contrôle avec `Releve_CIC_2026-08-03.xlsx` puis `Releve_CIC_2026-09-01.xlsx` → 65/65 achats courant de juillet rapprochés, y compris les 2 cas limites de fin de mois identifiés précédemment.
- [ ] Testé par le PO directement dans l'application (pas seulement en simulation).

---

### US-006 — Ouvrir le sélecteur de fichier sur le dossier des relevés
**En tant qu'**utilisateur, **je veux** que le sélecteur de fichier de « Contrôler avec un relevé » s'ouvre directement sur le dossier où atterrissent mes xlsx extraits
**afin de** ne pas avoir à naviguer manuellement jusqu'au bon dossier à chaque import mensuel.

**Contexte :** Bug remonté par le PO : le sélecteur pointait par défaut sur un chemin de développement (repo `sample-data\`), pas pertinent en usage réel — chaque utilisateur range ses relevés où il veut, impossible de deviner un chemin figé.

**Décisions PO (livrées) :**
- Dossier par défaut au tout premier usage : dossier Documents de l'utilisateur (`Environment.SpecialFolder.MyDocuments`).
- Ensuite, mémorisation automatique du dernier dossier utilisé (`PreferencesRepository`, nouveau `preferences.json`, même esprit que `fenetre.json` pour la fenêtre) — pas de champ de configuration séparé à remplir : le PO « définit son emplacement » simplement en y naviguant une première fois (ex. `D:\Alejandro\Mes Documents\Fichiers de travail\Administration\Banque\Relevés`), l'appli s'en souvient ensuite.
- `MoisViewModel` reçoit désormais `PreferencesRepository` en plus des autres repositories (fil de construction mis à jour : `App.xaml.cs` → `MainWindowViewModel` → `MoisViewModel`).

**Conditions de réussite :**
- [x] Décision PO sur le dossier par défaut (Documents) et la mémorisation (dernier dossier utilisé).
- [x] Le sélecteur s'ouvre sur ce dossier au lieu du dossier par défaut de Windows.
- [ ] Testé par le PO dans l'appli (le dossier choisi la fois précédente est bien réutilisé).

---

### US-004 — Créer un installateur
**En tant qu'**utilisateur, **je veux** un véritable installateur Windows (au lieu d'un dossier `publish/` à copier manuellement)
**afin de** pouvoir installer l'application proprement moi-même, et surtout la partager avec quelqu'un d'autre de façon présentable, si l'occasion se présente.

**Contexte :** Le packaging actuel (`dotnet publish` single-file self-contained + `README-utilisateur.txt`) fonctionne mais reste un geste de développeur — copier un dossier, éventuellement créer soi-même un raccourci Bureau avec la bonne icône. Pas rédhibitoire pour un usage strictement personnel, mais peu engageant pour quelqu'un d'externe.

**Pistes techniques à trancher à la reprise (décision PO, pas avant) :**
- Outil : MSIX (natif Windows, signature simplifiée, désinstallation propre via "Applications" Windows) vs Inno Setup / WiX (installateur `.exe`/`.msi` plus classique, pas de contraintes de signature aussi strictes).
- Raccourci Bureau + menu Démarrer créés automatiquement, avec l'icône déjà existante (`icone.ico`).
- Emplacement des données par défaut à l'installation : garder `%LOCALAPPDATA%\alxBudgetDesktop\sample-data` (cohérent avec le comportement actuel du `DataPathProvider`, pas de régression à prévoir).
- Désinstallation propre (registre "Programmes et fonctionnalités"), en clarifiant si elle doit ou non supprimer les données utilisateur (probable : non, par défaut, pour ne pas perdre de données par erreur).
- Signature de l'exécutable/installateur : probablement hors de portée pour un usage perso (certificat payant) — à documenter comme limite connue (SmartScreen affichera un avertissement à l'installation) plutôt qu'à résoudre.

**Conditions de réussite (à affiner à la reprise) :**
- [ ] Décision PO sur l'outil retenu.
- [ ] Un seul fichier à exécuter installe l'application, crée le raccourci (Bureau et/ou menu Démarrer) avec la bonne icône, sans étape manuelle.
- [ ] Désinstallation propre via les outils Windows standards.
- [ ] Testé sur une machine "propre" si possible (sans le SDK .NET ni l'environnement de dev), pour valider que le self-contained fonctionne réellement sans dépendance cachée.

---

## Corrigé

> Bugs remontés par l'usage réel, corrigés directement (pas de passage par "En cours" :
> contrairement aux US, un bug ne demande pas de validation d'approche par le PO avant codage).

### BUG-003 — Modale "Ajouter une dépense" : bouton Enregistrer désactivé et signe inversé sur les cagnottes
**Symptôme :** pour un achat entièrement couvert par une cagnotte (ex. Carrefour, montant net 0€),
le bouton Enregistrer restait désactivé même avec la somme des postes valide (`PeutEnregistrer`
exigeait encore `MontantSaisi > 0`, incohérent avec `BUG-002` ci-dessous qui autorise désormais un
montant nul). Par ailleurs, cliquer sur "Compléter le reste" pour remplir automatiquement la ligne
de remise (ex. "Cagnotte fidélité") appliquait le signe négatif deux fois : le reste algébrique brut
était écrit dans le champ saisi sans tenir compte de l'inversion de signe déjà automatique sur une
ligne de remise (`LignePosteViewModel.MontantEffectif`), faisant diverger la somme affichée.

**Correctif :** `PeutEnregistrer` accepte `MontantSaisi >= 0` ; `CompleterLeReste` réinverse le reste
avant de l'écrire quand la ligne cible est une remise (`EstRemise`).

**Corrigé le :** 2026-10-12.

### BUG-002 — Achat entièrement couvert par une cagnotte impossible à enregistrer
**Symptôme :** `AchatValidator` rejetait tout montant `<= 0`, alors qu'un achat réellement débité à
0€ (totalement compensé par une cagnotte fidélité) est un cas valide.

**Correctif :** seul un montant strictement négatif est désormais rejeté (`< 0`).

**Corrigé le :** 2026-10-12.

### BUG-001 — Pré-remplissage de date et flag "orpheline" obsolète dans le contrôle de rapprochement
**Symptôme :** deux problèmes distincts remontés ensemble par le PO. (1) En cliquant sur une ligne
"à saisir" du contrôle de rapprochement pour ouvrir la modale d'ajout, la date pré-remplie restait
au 1er du mois au lieu de reprendre la date déjà connue de la ligne de relevé (`AchatPrefill`
n'était jamais reporté sur `DateAchat`). (2) En contrôlant un même mois avec plusieurs relevés
successifs, un achat marqué "orpheline" au premier passage gardait ce marqueur même une fois
rapproché par un relevé suivant : le statut n'était jamais réévalué à `false`, seulement mis à `true`.

**Correctif :** `AchatModalViewModel` reporte `prefill.DatePrelevement` sur `DateAchat` ; `MoisViewModel.AnalyserControle`
recalcule `EstOrpheline` pour chaque achat à chaque passage, au lieu de ne jamais le réinitialiser.

**Corrigé le :** 2026-10-12.

---

## Terminé

### US-017 — Migrer Fluxo vers .NET 10
**En tant qu'**utilisateur, **je veux** que Fluxo fonctionne sur .NET 10
**afin de** rester sur une version maintenue et de n'avoir qu'un seul SDK à utiliser pour ce projet.

**Contexte :** .NET 8 n'est plus maintenu par Microsoft depuis novembre 2026. Le SDK 10, installé pour une autre application, est celui que prend la commande `dotnet` : `dotnet run` réclame alors le runtime 8. En attendant, appeler le SDK 8 par son chemin complet.

**Conditions de réussite :**
- [x] Les 5 projets ciblent .NET 10, dépendances vérifiées.
- [x] Compilation et tests automatisés au vert.
- [x] `dotnet run` fonctionne avec la commande simple (vérifier l'effet de la variable `DOTNET_ROOT`, qui pointe vers le dossier du SDK 8).
- [x] `README.md` à jour.
- [x] Saisie et import d'un relevé testés par le PO.

**Livré le :** 2026-12-30.

### US-018 — Publier Fluxo en un seul exécutable
**En tant qu'**utilisateur, **je veux** que la version installée tienne dans un seul fichier `Fluxo.exe` en 64 bits
**afin de** avoir un dossier propre, qui ne dépend pas d'un .NET installé sur la machine.

**Contexte :** La version installée constatée le 30/12/2026 était un exe accompagné d'une vingtaine de fichiers et dépendait du runtime .NET 8 de la machine. La commande de publication à recopier depuis le `README.md` n'intégrait pas les DLL natives de WPF. Les réglages sont désormais enregistrés dans un profil de publication (`Properties/PublishProfiles/win-x64.pubxml`).

**Conditions de réussite :**
- [x] La publication produit seulement `Fluxo.exe` et `README.txt`.
- [x] `README.md` et `README-utilisateur.txt` à jour.
- [x] `publish\Fluxo.exe` testé par le PO.
- [x] Version installée remplacée (ancien dossier vidé avant copie).

**Livré le :** 2026-12-30.

### US-016 — Modifier l'année d'une opération sans plantage
**En tant qu'**utilisateur, **je veux** pouvoir corriger la date d'une opération, y compris vers une autre année
**afin de** ne pas avoir à la supprimer puis la ressaisir, ni risquer une fermeture de l'application.

**Contexte :** Relevé à la lecture du code en documentant le changement d'année : `AchatsRepository.Modifier` cherche l'opération dans le fichier de l'année de la **nouvelle** date (limite héritée d'alxBudget). Elle n'y est pas, et l'exception levée n'est pas interceptée.

**Conditions de réussite :**
- [x] L'opération est déplacée dans le fichier de la nouvelle année, sans perte ni doublon.
- [x] Couvert par un test automatisé.
- [x] La précaution correspondante est retirée de l'aide (thème "Changement d'année").
- [x] Testé par le PO dans l'application.

**Livré le :** 2026-12-30.

### US-015 — Inclure le prompt d'extraction de relevé dans l'aide elle-même
**En tant qu'**utilisateur, **je veux** que le prompt standardisé d'extraction de relevé (PDF → xlsx) soit lisible directement depuis l'aide en ligne
**afin de** pouvoir l'utiliser même en n'ayant que l'application installée, sans le dépôt de développement.

**Décisions PO (livrées) :**
- Nouveau thème d'aide "Extraire un relevé (prompt)" (`Aide/ExtraireUnReleve.md`), copie orientée utilisateur du prompt et de sa checklist de validation, sans les références de code.
- `docs/prompt-extraction-releve-cic.md` reste la source de vérité technique côté dépôt (références aux classes C#, destiné aux sessions de dev) — un commentaire en tête renvoie désormais explicitement vers la copie utilisateur et rappelle de répercuter manuellement tout changement dans les deux.
- Le thème "Contrôle bancaire" renvoie maintenant vers ce nouveau thème d'aide plutôt que vers le chemin dépôt, inaccessible une fois l'appli publiée.
- Au passage : documentation de la subtilité "achat entièrement payé avec une cagnotte" (montant 0€ autorisé, signe automatiquement inversé sur un poste de remise) ajoutée au thème "Saisir une opération".

**Conditions de réussite :**
- [x] Le prompt est lisible intégralement depuis l'aide en ligne, sans dépendre du dépôt de développement.

**Livré le :** 2026-10-12.

### US-007 — Aide utilisateur accessible depuis l'application
**En tant qu'**utilisateur, **je veux** accéder à une aide directement depuis l'application (icône « ? » à droite de l'onglet Admin dans la barre d'onglets)
**afin de** ne pas devoir chercher et ouvrir `README.txt` séparément quand j'ai un doute sur le fonctionnement d'un écran.

**Décisions PO (livrées) :**
- Mode d'affichage : ouverture de `README.txt`/`README-utilisateur.txt` avec l'application par défaut du système (`Process.Start`), pas de fenêtre interne — plus simple, réutilise le mode d'emploi déjà existant tel quel.
- `CheminAideResolver` (Data, `Paths/CheminAideResolver.cs`) résout le bon fichier selon le contexte : `README.txt` à côté de l'exécutable en publié, `README-utilisateur.txt` à la racine du dépôt en `dotnet run` (réutilise `DataPathProvider.TrouverRacineDepot`, rendue publique à cet effet).
- Icône « ? » ronde (`StyleBoutonAide`) ajoutée à droite du groupe Budget/Admin dans `MainWindow.xaml`, distincte visuellement des onglets de navigation.
- Modale d'erreur générique (`ConfirmationModalViewModel`) si le fichier d'aide est introuvable.

**Conditions de réussite :**
- [x] Décision PO sur le mode d'affichage.
- [x] Icône « ? » visible à droite de l'onglet Admin, accessible en un clic depuis n'importe quel écran.
- [x] Testé par le PO dans l'appli : clic sur « ? » ouvre bien le mode d'emploi.

**Livré le :** 2026-09-25.

### US-005 — Importer un relevé bancaire via extraction Claude (PDF → xlsx)
**En tant qu'**utilisateur, **je veux** importer mensuellement un relevé bancaire xlsx généré par Claude à partir du PDF CIC (export CSV bancaire indisponible, voir US-003)
**afin de** pouvoir alimenter le contrôle de rapprochement avec de vraies données, sans dépendre de l'export CSV du site CIC.

**Décisions PO (livrées) :**
- Le Livret DDS ne bouge que par virement vers/depuis le compte courant (pas de virement direct, intérêts négligeables) — déjà visible côté compte courant, donc seul cet onglet est lu. Pas de règle de mapping Épargne à construire : les virements s'étiquettent avec les postes Épargne (dépôt)/(retrait) comme n'importe quelle autre ligne importée.
- Étend le contrôle éphémère existant ("Contrôler avec un relevé") plutôt que de construire l'écran Import persisté à 3 blocs prévu à l'origine dans PROMPT.md — hors besoin réel actuel.
- `ReleveXlsxParser` (Domain, `Csv/ReleveXlsxParser.cs`) + `XlsxReleveFileReader` (Data, `Xlsx/XlsxReleveFileReader.cs`, ClosedXML) produisent la même forme `LigneReleve` que `CicCsvParser` — `ReconciliationService` et le contrôle éphémère n'ont pas changé.
- Réutilisation de l'heuristique `ExtraireRaisonSociale` existante, extraite dans un helper partagé `LibelleReleveHeuristiques`. Affinée pour le xlsx : pour un paiement carte/retrait, la raison sociale vient de la colonne "Détail" (évite de dupliquer le nom de ville présent dans "Opération", défaut découvert en testant sur données réelles) ; pour un prélèvement/virement, elle vient de "Opération" comme avant.
- Prompt Claude figé et versionné dans `docs/prompt-extraction-releve-cic.md`.
- Bouton "Contrôler avec un relevé" (`MoisViewModel.Controler()`) accepte désormais `.csv` et `.xlsx`, aiguillé sur l'extension du fichier choisi.
- US-003 remplacée par cette approche (décision PO) — voir plus bas.

**Conditions de réussite :**
- [x] Le prompt Claude utilisé pour produire l'extraction est figé/versionné (`docs/prompt-extraction-releve-cic.md`).
- [x] Règle de mapping Épargne : pas nécessaire (voir décisions PO ci-dessus).
- [x] Parseur xlsx écrit et testé (12 tests Domain + 2 tests Data + vérification manuelle sur le relevé réel du PO : 62 lignes brutes → 59 transactions, solde net -256,48€ conforme au PDF, aucune raison sociale vide).
- [x] Test de bout en bout par le PO dans l'application (bouton "Contrôler avec un relevé" avec le vrai xlsx d'août 2026) : 7 orphelines, 10 lignes "à saisir" — cohérent avec la vérification manuelle en amont.
- [x] Décision PO sur le sort de US-003 : remplacée par cette approche.

**Livré le :** 2026-09-25.

### US-003 — Valider le contrôle de rapprochement en conditions réelles
**En tant qu'**utilisateur, **je veux** tester le contrôle de rapprochement bancaire avec un vrai relevé de ma banque
**afin de** m'assurer qu'il fonctionne correctement sur mes propres relevés, pas seulement sur des fixtures synthétiques.

**Décision PO (livrée) :** l'export CSV officiel du site CIC reste inaccessible, mais l'objectif de cette US (valider le rapprochement en conditions réelles) est atteint via US-005 (extraction PDF → xlsx par Claude). Remplacée par US-005, pas de suite à donner sur l'export CSV du site tant qu'il n'est pas redemandé explicitement.

**Conditions de réussite :**
- [x] Le contrôle de rapprochement a été testé sur un vrai relevé (via US-005) et donne des résultats cohérents, validés par le PO.

**Livré le :** 2026-09-25 (via US-005).

### US-002 — Chaînage du solde d'ouverture entre années
**En tant qu'**utilisateur, **je veux** que le solde d'ouverture de janvier reprenne la clôture de décembre de l'année précédente (quand elle existe)
**afin de** avoir des soldes corrects dès la première consultation d'une nouvelle année, sans devoir caler manuellement chaque janvier.

**Décisions PO (livrées) :**
- Demandé par anticipation par le PO, avant même d'avoir une deuxième année de données réelles, pour ne pas avoir à y repenser en fin d'année.
- `SoldesAnneeService` (nouveau, côté `Data`) orchestre `AchatsRepository`/`PostesRepository`/`SoldesRepository` pour remonter récursivement l'ouverture de janvier sur la clôture de décembre de l'année précédente, tant qu'une année antérieure a des données (achats ou calage), avec un plancher à l'année 2000 — port fidèle de `routes/soldes.ts::ouvertureJanvierDe` côté alxBudget. `SoldesService` (Domain) reste pur, inchangé.
- Nouveau projet `AlxBudgetDesktop.Data.Tests` (5 tests, dossiers temporaires isolés) : sans année précédente, chaînage sur une année, chaînage récursif sur plusieurs années, propagation d'un calage manuel, comportement au plancher 2000.

**Conditions de réussite :**
- [x] Une fonction équivalente à `ouvertureJanvierDe` (remontée récursive, plancher 2000) ajoutée côté `Data`.
- [x] `MoisViewModel` l'utilise pour calculer l'ouverture de janvier.
- [x] Vérifié avec au moins deux années de données synthétiques successives (tests automatisés).

**Livré le :** 2026-09-20.

### US-001 — Double sélection visuelle dans la barre d'onglets
**En tant qu'**utilisateur, **je veux** qu'un seul onglet apparaisse sélectionné à la fois dans la barre du shell
**afin de** ne pas être dérouté par un état visuel ambigu (un mois et une commande Budget/Import/Admin semblant sélectionnés simultanément).

**Décisions PO (livrées) :**
- Cause racine identifiée grâce à un scénario de repro détaillé du PO (Budget → clic sur un mois sans effet → il fallait cliquer un *autre* mois d'abord). Deux `ListBox` liées en `TwoWay` à la même propriété `OngletSelectionne` : quand la valeur passe à un objet absent de la propre `ItemsSource` d'une des deux listes, WPF ne vide PAS sa sélection interne — elle garde l'ancien item "collé", ce qui bloquait aussi les clics suivants sur ce même item.
- Correctif : abandon complet du mécanisme `ListBox`/`Selector` pour la barre d'onglets, remplacé par `ItemsControl` + `Button`, sélection pilotée explicitement par `MainWindowViewModel` (`TabViewModelBase.EstSelectionne`, mis à jour sur l'ancien ET le nouvel onglet à chaque changement, via `SelectionnerOngletCommand`).

**Conditions de réussite :**
- [x] Cause racine identifiée.
- [x] Un seul onglet visuellement en surbrillance à la fois, quel que soit l'ordre des clics entre le groupe mois et le groupe Budget/Import/Admin.
- [x] Validation visuelle par le PO.

**Livré le :** 2026-09-20 — validé à l'usage par le PO.

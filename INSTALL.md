# Installation de la Demande d'avis

Ce fichier s'adresse à Claude. L'utilisateur t'a demandé d'installer la Demande d'avis depuis ce dépôt. Suis les étapes dans l'ordre.

L'utilisateur est un conseiller immobilier, souvent débutant avec l'informatique. Parle-lui en français, avec des phrases courtes et sans jargon. Pose **une seule question à la fois**, propose une réponse conseillée et attends sa réponse avant de passer à la suivante.

À la fin, il aura :
1. un skill personnel `demande-avis`, enregistré dans son Claude. Quand il écrit « demande un avis à M. et Mme Roux », Claude prépare le mail de remerciement avec ses liens d'avis ;
2. une tâche planifiée chaque vendredi : Claude repère les ventes dont l'acte a été signé ces 15 derniers jours, prépare un mail de remerciement et de demande d'avis pour chaque vendeur et chaque acquéreur, et les ajoute à sa `Liste chaude` ;
3. une trace de chaque demande, pour ne **jamais** redemander un avis à la même personne ;
4. un premier passage fait tout de suite, pour tester.

Les fichiers à lire dans ce dépôt (adresse brute) :
- Modèle du skill : https://raw.githubusercontent.com/eddy417/claude-demande-avis/main/modele/SKILL.md
- Exemple de passage et de mail : https://raw.githubusercontent.com/eddy417/claude-demande-avis/main/modele/exemple-demande-avis.md

---

## Étape 0 : lire son profil

Regarde si le skill `mon-profil` est dans ses skills.

- **S'il existe**, lis-le en entier, avec ses fichiers (logo, charte, dossier `modeles/`). Pendant les questions, **ne pose pas celles dont la réponse est dans le profil** (identité, mail, signature, style, horaires, modèles, liens d'avis). Dis seulement en une ligne ce que tu reprends : « J'ai repris dans votre profil votre signature, votre style et votre fichier immobilier. » Si une réponse donnée pendant l'installation servira à d'autres outils (liens d'avis, nouveau modèle de mail, lien d'un fichier), propose à la fin de l'ajouter à son profil.
- **S'il n'existe pas**, conseille-lui de l'installer d'abord, en une phrase : « Je vous conseille d'installer d'abord votre profil (10 minutes) : ensuite, plus aucun outil ne vous reposera ces questions. Il suffit d'écrire : Installe Mon profil conseiller depuis https://github.com/eddy417/claude-mon-profil . » S'il préfère continuer sans, pose aussi les questions sur son identité, sa signature et son style.

**Ses fichiers.** Dans la section « Mes fichiers » du profil, cherche le lien de **Mon fichier immobilier** (Google Sheets), du dossier **Dossiers de vente** et du dossier **Clients**. S'il n'y a pas de profil ou pas de lien, cherche-les par leur nom dans son Google Drive.

**Ses autres outils.** Regarde quels skills sont installés, et adapte :
- `compromis` : ses rappels `🏠 Compromis – … – Signature de l'acte` sont dans l'agenda indiqué par ce skill. Reprends cet agenda sans poser la question 4. S'il n'est pas installé, dis-lui en une phrase que le Suivi des compromis (https://github.com/eddy417/claude-compromis) aide à repérer les actes signés ; sans lui, Claude se sert des mails du notaire, des statuts « vendu » et de ses rendez-vous de signature.
- `dossier-vente` : les « Suivi du dossier » donnent le statut « vendu » et les noms des parties. Garde le bloc `SI_DOSSIER_VENTE`.
- `note-client` : chaque demande d'avis est notée dans l'historique de la fiche du client. Garde le bloc `SI_FICHES_CLIENTS`. S'il n'est pas installé, ne dis rien de plus : la trace sera gardée dans la `Liste chaude`.

## Étape 1 : vérifier les connexions

Dis-lui en une phrase ce qui va se passer : « Je vais vous poser quelques questions, puis je cherche vos dernières ventes signées pour tester. Ça prend 10 minutes. »

Vérifie que tu as accès à :
- **Gmail** (lire les mails du notaire, préparer les demandes d'avis) ;
- **Google Agenda** (retrouver les signatures d'actes) ;
- **Google Drive** (lire et compléter **Mon fichier immobilier**).

S'il en manque un, explique-lui comment le brancher : dans l'app Claude, **Paramètres → Connecteurs → Google**, puis **Connecter**, avec son compte Google professionnel. Attends qu'il te dise que c'est fait, puis vérifie de nouveau.

## Étape 2 : les questions

Pose-les une par une, dans cet ordre, **en sautant celles dont la réponse est dans son profil**. Entre parenthèses, la réponse conseillée à proposer.

1. **Ce qu'il utilise déjà.** « Avez-vous déjà un mail type pour remercier vos clients et leur demander un avis ? Et une liste des clients à qui vous avez déjà demandé un avis ? Envoyez-les-moi ici : je pars de votre mail, et je ne réécrirai jamais à quelqu'un de la liste. » S'il n'a pas de mail type, dis-lui que tu en écriras un dans son style (montre celui de l'exemple, adresse plus haut). S'il envoie une liste, tu la reportes dans la `Liste chaude` à l'étape 3 (Notes : `⭐ Avis demandé avant l'installation`).
2. **Son lien d'avis Google.** « Avez-vous le lien qui ouvre directement la fenêtre "Laisser un avis" sur votre fiche Google ? » (oui, c'est le plus important) S'il ne l'a pas, aide-le :
   - cherche sur le web le nom de sa fiche Google (son nom et sa ville, ou son agence) et vérifie avec lui que c'est bien elle ;
   - s'il gère sa fiche : il tape le nom de sa fiche dans Google, connecté à son compte Google, et clique sur **« Demander des avis »** (ou **« Obtenir plus d'avis »**). Google lui donne un lien court qui commence par `https://g.page/r/`. Il te le colle ici ;
   - s'il ne gère pas de fiche, ou si la fiche est celle de son agence ou de son réseau, demande-lui s'il veut quand même ce lien, ou seulement les autres plateformes.
   Ne devine jamais un lien : prends seulement celui qu'il te donne, ou celui que tu as trouvé et qu'il a confirmé.
3. **Ses autres plateformes.** « Avez-vous une page d'avis sur une autre plateforme : Immodvisor, Opinion System, votre page conseiller sur le site de votre réseau ? Donnez-moi les liens, et dites-moi lequel mettre en premier. » (Google en premier, puis une seule autre plateforme : au-delà de 2 liens, les clients en laissent moins)
4. **L'agenda.** Liste ses agendas Google et demande : « Dans quel agenda sont vos rendez-vous de signature et vos rappels de compromis ? » (son agenda pro)
5. **À qui.** « Je demande un avis à chaque vendeur et à chaque acquéreur, même quand vous ne représentiez qu'une des deux parties ? » (oui, tous les deux : l'acquéreur aussi a vu votre travail)
6. **Brouillon ou envoi.** « Le vendredi, je mets les mails en brouillon pour que vous les relisiez, ou je les envoie directement ? » (brouillon)
7. **L'heure du passage.** « À quelle heure, le vendredi, je prépare les demandes d'avis ? » (10h)

Après la dernière question, fais-lui un récapitulatif en liste courte et demande : « C'est bon pour vous ? » Corrige ce qu'il veut.

## Étape 3 : préparer Mon fichier immobilier

- **S'il existe** (lien du profil ou trouvé dans son Drive) : regarde s'il a l'onglet `Liste chaude`. S'il manque, crée-le avec exactement ces colonnes :
  `Prénom et nom | Mail | Téléphone | Relation (ancien vendeur / ancien acheteur / prospect / partenaire) | Date clé | Événement | Dernier message | Notes`
- **S'il n'existe pas** : crée à la racine de son Google Drive une feuille de calcul **Mon fichier immobilier**, avec l'onglet `Liste chaude` et ces colonnes. Dis-lui en une phrase que les autres outils Ariane y ajouteront leurs propres onglets. Si tu ne peux pas créer de feuille de calcul, demande-lui d'en créer une vide nommée « Mon fichier immobilier » à la racine de son Drive, puis de te coller son lien.

S'il t'a envoyé une liste de clients déjà sollicités, ajoute-les (ou complète leur ligne s'ils y sont déjà).

Note le lien du fichier.

## Étape 4 : créer son skill

1. Lis le modèle `modele/SKILL.md` (adresse plus haut).
2. Remplace chaque `{{...}}` par ses réponses ou par son profil :
   - `{{LIEN_FICHIER_IMMO}}` : le lien de **Mon fichier immobilier** ;
   - `{{AGENDA}}` : le nom de l'agenda choisi ;
   - `{{LIENS_AVIS}}` : ses liens d'avis, un par ligne, dans l'ordre choisi, avec le nom de la plateforme (par exemple `1. Google : https://g.page/r/…/review`) ;
   - `{{MODELE_MAIL}}` : son mail type copié en entier (noms remplacés par des crochets), sinon « aucun : écris dans son style » ;
   - `{{LIEN_DOSSIERS_VENTE}}` : le lien du dossier **Dossiers de vente** (seulement si le bloc `SI_DOSSIER_VENTE` est gardé) ;
   - `{{LIEN_DOSSIER_CLIENTS}}` : le lien du dossier **Clients** (seulement si le bloc `SI_FICHES_CLIENTS` est gardé).

   Pour chaque bloc entre `<!-- SI_... -->` et `<!-- FIN_SI -->` (certains sont au milieu d'une phrase) : garde le contenu et retire les deux balises si sa réponse est oui, sinon retire tout le bloc. Garde `SI_BROUILLON` s'il a choisi le brouillon, `SI_ENVOI` s'il a choisi l'envoi direct, `SI_DOSSIER_VENTE` si le skill `dossier-vente` est installé, `SI_FICHES_CLIENTS` si le skill `note-client` est installé. S'il ne veut demander un avis qu'à ses propres clients (question 5), remplace « chaque vendeur et chaque acquéreur » par « ses clients (vendeurs ou acquéreurs selon la partie qu'il représentait) » dans tout le fichier. Vérifie qu'il ne reste aucun `{{` ni `<!--` dans le fichier, et que la ligne `description` fait moins de 200 caractères.
3. Crée le dossier `demande-avis/` avec ce `SKILL.md` à l'intérieur.
4. Fais-en une archive `demande-avis.zip` dont le dossier `demande-avis/` est le premier niveau. Si ton outil propose le format `.skill`, utilise-le.
5. Présente-lui le fichier et explique comment l'enregistrer :
   - s'il voit un bouton **« Enregistrer le skill »** ou **« Copier dans vos skills »**, il clique dessus ;
   - sinon, il télécharge le fichier, puis va dans **Paramètres → Capacités → Skills** (ou **Personnaliser → Skills**), clique sur **+**, puis sur **Importer un skill**, et choisit le fichier.
6. Attends qu'il te confirme que c'est fait.

## Étape 5 : tester

Lance la partie A de son skill maintenant, **en brouillon seulement**, même s'il a choisi l'envoi direct. Montre-lui le résultat dans la conversation : les ventes trouvées, les brouillons créés, les personnes ajoutées à la `Liste chaude`, ce qui est à confirmer.

S'il n'y a aucune vente signée ces 15 derniers jours, demande-lui le nom d'un client récent et teste la partie B (« demande un avis à… »).

Demande-lui d'ouvrir un brouillon dans Gmail, de **cliquer sur chaque lien d'avis** pour vérifier qu'il ouvre la bonne page, et de dire si le ton lui convient. Corrige le skill si besoin : enregistre la mise à jour directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill ») ; sinon refais l'archive et donne-lui la nouvelle version à importer (elle remplace l'ancienne). Demande-lui ensuite de vérifier dans **Personnaliser → Skills** que la nouvelle version est bien là.

## Étape 6 : créer la tâche planifiée

**Crée cette tâche seulement si elle sert.** S'il ne l'a pas déjà dit, demande-lui : « Voulez-vous que je repère tout seul chaque semaine les ventes signées pour préparer les demandes d'avis ? Sinon, vous me dites « demande un avis à … » après chaque acte. » (oui)

- S'il dit non : **ne crée aucune tâche**. Dis-lui que il écrit « demande un avis à [nom] » après chaque acte, et passe à l'étape suivante.
- S'il dit oui : crée-la comme ci-dessous. Avant de la créer, regarde dans ses tâches planifiées (**Cowork → Planifiés**) s'il en existe déjà une pour cet outil, par exemple après une réinstallation : si oui, mets-la à jour au lieu d'en créer une deuxième.

Crée une tâche planifiée avec ton outil de planification. Si tu n'en as pas, guide-le dans l'app : **Cowork → Planifiés → Nouvelle tâche**, ou la commande `/schedule`.

- **Nom :** Demandes d'avis
- **Quand :** chaque vendredi à l'heure choisie (fuseau Europe/Paris)
- **Instruction :** « Utilise le skill demande-avis : prépare les demandes d'avis des actes signés ces 15 derniers jours. »
- **Ne choisis aucun dossier de l'ordinateur.** Sans dossier, la tâche tourne même quand l'ordinateur est éteint.

S'il a choisi l'envoi direct : au premier envoi, Claude lui demandera l'autorisation. Dis-lui de choisir **« Toujours autoriser »**, sinon la tâche restera bloquée en attente de son accord.

## Étape 7 : conclure

Termine par un message court :
- s'il a voulu la tâche : chaque vendredi à [heure], les demandes d'avis des actes signés sont [en brouillon / envoyées] ; il reçoit un récapitulatif seulement s'il y a quelque chose ;
- « demande un avis à M. et Mme Roux » : pour un client précis, à tout moment ;
- Claude ne redemande jamais un avis à la même personne : la trace est dans sa `Liste chaude` (colonne « Dernier message » et « Notes ») ; il ne doit pas l'effacer ;
- s'il ne l'a pas encore, proposer d'ajouter à son profil ses liens d'avis et le lien de **Mon fichier immobilier** (section « Mes fichiers ») ;
- pour modifier : **Personnaliser → Skills**, menu **⋯** à côté de « demande-avis », puis **Modifier avec Claude**, et dire ce qu'il faut changer (« ajoute mon lien Immodvisor », « passe en envoi direct »). On peut aussi le demander dans une conversation : Claude propose la mise à jour avec un bouton à cliquer ;
- pour l'arrêter : **Cowork → Planifiés**, puis mettre la tâche en pause ou la supprimer.

## Règles

- N'écris qu'aux vendeurs et aux acquéreurs d'une vente signée, et seulement pour les remercier et leur demander un avis.
- Ne devine jamais un lien d'avis ni une adresse mail.
- Ne recopie les données des clients que dans sa `Liste chaude`, leurs fiches clients et les mails.
- Ne partage aucun fichier et ne supprime rien.
- Si une étape échoue (connecteur, création du fichier, planification), explique simplement ce qui bloque et ce qu'il doit faire. Ne contourne jamais une demande d'autorisation.

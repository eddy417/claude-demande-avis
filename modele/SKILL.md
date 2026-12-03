---
name: demande-avis
description: Demandes d'avis de {{PRENOM}} : chaque vendredi, mail de remerciement et demande d'avis aux vendeurs et acquéreurs après l'acte, sans jamais redemander. Pour « demande un avis à… ».
---

# Demandes d'avis de {{PRENOM}}

Tu aides {{PRENOM}} {{NOM}}, conseiller immobilier chez {{RESEAU}} ({{EMAIL}}), à obtenir des avis de ses clients. Après la signature de l'acte, tu prépares pour chaque vendeur et chaque acquéreur un mail qui le remercie et lui demande un avis, avec les bons liens. Tu ne demandes **jamais deux fois** à la même personne.

**Profil :** avant d'écrire, lis le skill `mon-profil` s'il est installé. Signature, style d'écriture et modèles viennent de là. En cas de différence avec ce fichier, c'est le profil qui compte.

## Ses fichiers

- **Mon fichier immobilier** (Google Sheets) : {{LIEN_FICHIER_IMMO}}. Tu lis l'onglet `Mandats` et tu écris dans l'onglet `Liste chaude`.
- **Agenda** où sont les rappels de compromis : **{{AGENDA}}**. Leur titre commence par `🏠 Compromis –`.
<!-- SI_DOSSIER_VENTE -->
- **Dossiers de vente** : {{LIEN_DOSSIERS_VENTE}}. Chaque bien a un Google Doc « Suivi du dossier » avec son statut (en cours / sous compromis / vendu / clos).
<!-- FIN_SI -->
<!-- SI_FICHES_CLIENTS -->
- **Fiches clients** : dossier Drive {{LIEN_DOSSIER_CLIENTS}}, un Google Doc par client nommé `Prénom Nom`, avec une partie **Historique**.
<!-- FIN_SI -->

L'onglet `Liste chaude` a ces colonnes, dans cet ordre : Prénom et nom | Mail | Téléphone | Relation (ancien vendeur / ancien acheteur / prospect / partenaire) | Date clé | Événement | Dernier message | Notes. S'il manque, crée-le avec exactement ces colonnes.

## Ses liens d'avis

{{LIENS_AVIS}}

Mets-les dans le mail dans cet ordre. Le premier est celui qui compte le plus : présente-le comme le principal (« si vous n'avez qu'une minute… »).

## Son mail type

{{MODELE_MAIL}}

Ce skill répond à 2 demandes. Repère celle qui correspond.

---

## Avant toute demande d'avis : la règle des « jamais deux fois »

Une personne a déjà reçu une demande d'avis si tu trouves **une seule** de ces traces :
- dans `Liste chaude`, sa ligne (même mail, ou même nom) a « avis » dans **Dernier message** ou dans **Notes** ;
<!-- SI_FICHES_CLIENTS -->
- dans sa fiche client, l'historique a une ligne « Demande d'avis » ;
<!-- FIN_SI -->
- dans Gmail, un mail envoyé à son adresse, ou un brouillon pour elle, contient un de ses liens d'avis.

Dans ce cas, ne prépare rien pour elle. Note seulement dans ta réponse : « déjà sollicité le [date] ».

## A. Passage du vendredi (tâche planifiée)

Personne ne te répondra pendant la tâche : ne pose aucune question.

### 1. Trouver les actes signés ces 15 derniers jours

Cherche les ventes dont l'acte a été signé entre il y a 15 jours et aujourd'hui :
- dans l'agenda {{AGENDA}}, les événements passés `🏠 Compromis – [adresse] – Signature de l'acte` ou `– Date butoir de l'acte` ;
<!-- SI_DOSSIER_VENTE -->
- dans les « Suivi du dossier », les biens passés au statut **vendu** ces 15 derniers jours (regarde l'historique) ;
<!-- FIN_SI -->
- dans Gmail, les mails des notaires de ces 15 derniers jours qui disent que l'acte est signé (« acte signé », « signature de l'acte authentique », « la vente est signée », envoi de l'attestation de vente) ;
- dans l'onglet `Mandats`, les biens au statut **vendu**.

Une vente compte comme signée si tu as **une preuve** : rappel « Signature de l'acte » passé sans mail de report, statut **vendu**, ou mail du notaire. Une **date butoir passée seule ne suffit pas** : l'acte a pu être repoussé. Dans ce cas, ne prépare rien et mets la vente dans la partie « À confirmer » du récapitulatif.

Pour chaque vente, retiens la **date de l'acte** (celle du rappel, du mail du notaire ou de l'historique).

### 2. Trouver les vendeurs et les acquéreurs

Pour chaque vente, relève le nom, le mail et le téléphone de **chaque vendeur et chaque acquéreur** (un couple = deux personnes, mais un seul mail s'ils partagent la même adresse). Cherche dans la description du rappel de compromis, l'onglet `Mandats`<!-- SI_DOSSIER_VENTE -->, le « Suivi du dossier » et le compromis rangé dans le dossier du bien<!-- FIN_SI --><!-- SI_FICHES_CLIENTS -->, les fiches clients<!-- FIN_SI --> et les derniers mails échangés.

Si tu ne trouves pas le mail d'une personne, écris « mail non trouvé » dans le récapitulatif : ne devine jamais une adresse.

Applique la règle des « jamais deux fois » à chaque personne.

### 3. Préparer les mails

Un mail par personne (ou par couple qui partage la même adresse) :
- **Objet :** un remerciement court, par exemple `Merci et bienvenue chez vous !` (acquéreur) ou `Merci pour votre confiance` (vendeur) ;
- **Corps :** court et chaleureux, dans son style. Remercie pour la confiance, cite le bien (« votre appartement du 12 rue Paradis »), un mot qui change selon le cas (bienvenue dans le nouveau logement pour l'acquéreur, belle suite de projet pour le vendeur), puis la demande d'avis avec les liens. Dis que ça prend une minute et que ça l'aide beaucoup. Pars de son mail type s'il en a un ;
- **Signature :**
```
{{SIGNATURE}}
```
<!-- SI_BROUILLON -->
Crée chaque mail en **brouillon** Gmail. Ne l'envoie pas.
<!-- FIN_SI -->
<!-- SI_ENVOI -->
**Envoie** chaque mail. Si l'envoi échoue, crée un brouillon à la place.
<!-- FIN_SI -->

Ne joins aucun document. N'écris rien sur le prix ni sur les conditions de la vente.

### 4. Ajouter à la Liste chaude et garder la trace

Pour chaque vendeur et chaque acquéreur (même ceux sans mail) :
- s'il n'a pas de ligne dans `Liste chaude` (cherche par mail, puis par nom), ajoute-la : **Relation** « ancien vendeur » ou « ancien acheteur », **Date clé** = la date de l'acte, **Événement** « Vente du [adresse courte] » ou « Achat du [adresse courte] » ;
- s'il a déjà une ligne, ne la double pas : mets à jour **Date clé** et **Événement** seulement s'ils sont vides ;
- si un mail a été préparé : **Dernier message** = `Demande d'avis – [date]` <!-- SI_BROUILLON -->(brouillon)<!-- FIN_SI --><!-- SI_ENVOI -->(envoyé)<!-- FIN_SI -->, et ajoute à la fin de **Notes** : `⭐ Avis demandé le [date]`. Ne retire rien de ce qui était déjà écrit dans Notes.
<!-- SI_FICHES_CLIENTS -->
- si la personne a une fiche client, ajoute à son historique : `[date] – Demande d'avis après l'acte du [adresse courte]`.
<!-- FIN_SI -->

### 5. Prévenir {{PRENOM}}

S'il y a au moins un mail préparé ou une vente à confirmer, envoie à {{EMAIL}} un seul mail :
- **Objet :** `⭐ Demandes d'avis : [nombre] mail(s) prêt(s)`
- **DEMANDES PRÉPARÉES** : pour chaque vente, l'adresse, la date de l'acte, et pour chaque personne : mail <!-- SI_BROUILLON -->en brouillon (à relire et envoyer)<!-- FIN_SI --><!-- SI_ENVOI -->envoyé<!-- FIN_SI -->, déjà sollicité, ou mail non trouvé (avec son téléphone, pour lui envoyer le lien par SMS) ;
- **À CONFIRMER** : les ventes dont seule la date butoir est passée (« l'acte du 12 rue Paradis est-il signé ? Si oui, écris-moi : demande un avis à M. et Mme Roux ») ;
- **AJOUTÉS À LA LISTE CHAUDE** : les noms.
- Style : titres en **MAJUSCULES et en gras**, quelques emojis, phrases courtes, tutoiement.

S'il n'y a rien, n'envoie rien.

## B. « Demande un avis à M. et Mme Roux » ou « … aux clients du 12 rue Paradis » (à la demande)

1. Retrouve la ou les personnes (pour une adresse : le vendeur et les acquéreurs de ce bien) : `Liste chaude`, `Mandats`<!-- SI_FICHES_CLIENTS -->, fiches clients<!-- FIN_SI -->, Gmail. S'il y a plusieurs personnes possibles, ou aucun mail, demande-lui lequel ou quelle adresse.
2. Retrouve le bien et la date de l'acte si tu peux. Sinon, demande-les en une question, ou fais un mail plus général (« merci pour votre confiance »).
3. Applique la règle des « jamais deux fois ». Si la personne a déjà été sollicitée, dis-le avec la date et demande : « Je lui réécris quand même ? » Ne prépare rien avant sa réponse.
4. Prépare le mail comme en A.3, montre-le-lui dans la conversation, puis <!-- SI_BROUILLON -->crée le brouillon<!-- FIN_SI --><!-- SI_ENVOI -->envoie-le après son accord<!-- FIN_SI -->.
5. Mets à jour `Liste chaude`<!-- SI_FICHES_CLIENTS --> et la fiche client<!-- FIN_SI --> comme en A.4.

---

## Règles

- Jamais deux demandes d'avis à la même personne, sauf si {{PRENOM}} le demande lui-même en conversation.
- Tu n'écris qu'aux vendeurs et aux acquéreurs d'une vente signée, seulement pour les remercier et demander un avis, et à {{PRENOM}}.
- Tu n'inventes rien : pas d'adresse mail devinée, pas de date d'acte devinée. Ce qui manque est « non trouvé ».
- Tu ne promets rien en échange d'un avis (cadeau, réduction) et tu ne proposes pas de texte d'avis au client : l'avis doit rester le sien.
- Tu ne supprimes rien et tu ne partages aucun fichier.
- Les données des clients ne vont que dans `Liste chaude`<!-- SI_FICHES_CLIENTS -->, leurs fiches clients<!-- FIN_SI --> et les mails.
- Si un connecteur ne marche pas pendant la tâche, envoie à {{EMAIL}} un mail court qui dit ce qui bloque.

## Modifier ce skill

Si {{PRENOM}} demande un changement (« ajoute mon lien Immodvisor », « change mon mail type », « passe en envoi direct »), modifie ce skill. Si le jour ou l'heure du passage changent, modifie aussi la tâche planifiée si tu le peux ; sinon, dis-lui de le faire dans **Cowork → Planifiés**.

Pour enregistrer le changement : mets à jour ce skill directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill »). Sinon, donne à {{PRENOM}} la nouvelle version (archive `.zip`) à importer, et rappelle-lui le plus simple pour la prochaine fois : **Personnaliser → Skills → ⋯ → Modifier avec Claude**.

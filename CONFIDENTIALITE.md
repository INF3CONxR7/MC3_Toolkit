# Politique de confidentialité

**MC3 Toolkit** · En vigueur le 15 décembre 2026

**English:** [read the English version below](#privacy-policy)

## En bref

- MC3 Toolkit marche **sans compte**, et tes projets et tes backups restent sur ton PC.
- Même sans compte, l’appli contacte **GitHub** (mises à jour, catalogues) et montre ton **activité sur Discord**. Tu peux couper presque tout ça dans les Paramètres (seule la liste « Outils », relue à l’ouverture de sa page, n’a pas de réglage).
- Le **compte** est facultatif. Il sert à la Discussion et utilise ton adresse e-mail (celle que tu donnes, ou celle que Discord transmet si tu te connectes avec Discord), un pseudo et, si tu veux, une photo et une bio.
- Ce que tu écris dans la **Discussion** est visible par tous les membres connectés, et ce n’est pas chiffré de bout en bout : n’y mets rien de privé.
- Pas de pub, pas de revente de données, pas de statistiques d’utilisation ni de pisteurs.
- Il n’y a pas encore de bouton pour supprimer ton compte : demande-le-moi en message privé sur Discord.

## Qui s’occupe de tes données

MC3 Toolkit est un projet perso, pas une entreprise. Le responsable (celui qui décide ce qu’on fait de tes données) est **INF3C7ONxR7, développeur de MC3 Toolkit**. Ici, « je » c’est moi, et « tu » c’est toi.

Pour me contacter :

- en message privé à INF3C7ONxR7 sur le serveur Discord : <https://discord.gg/TbFYvqsh5z> (pour tout ce qui est perso, jamais dans un salon public) ;
- le dépôt GitHub : <https://github.com/INF3CONxR7/MC3_Toolkit> (les issues sont publiques : n’y mets aucune info perso).

## 1. Sans compte

Tes projets se créent, s’importent et se modifient **sur ton PC, sans connexion**, copies de sécurité comprises. Aucun fichier de projet n’est envoyé en ligne. Le partage de backups n’existe pas encore ; s’il arrive, je mettrai cette page à jour.

Ce qui se connecte quand même :

| Quoi | Vers | Quand | Pour couper |
|---|---|---|---|
| Recherche de mises à jour | GitHub | Au démarrage, ou sur « Rechercher les mises à jour » | Paramètres › Mises à jour › « Vérifier les mises à jour au démarrage » |
| Catalogue « Communautaire » | GitHub | Au démarrage, à l’ouverture de la page, ou sur « Actualiser » | Paramètres › Communautaire › « Mettre à jour la liste automatiquement » |
| Catalogue « Outils » | GitHub | Au démarrage (si la recherche de mises à jour est active) et à l’ouverture de la page | Pas de réglage pour l’ouverture de la page |
| Mise à jour, outil ou backup originale à télécharger | GitHub | Seulement quand tu le demandes | Ne le demande pas |
| Activité Discord | Ton appli Discord | En continu, si Discord est ouvert sur ton PC | Paramètres › Communautaire › « Afficher mon activité sur Discord » |

GitHub voit ton adresse IP et la version de MC3 Toolkit, mais ni compte, ni pseudo, ni identifiant de ton PC.

**Activité Discord (activée par défaut, avec ou sans compte).** Ton profil Discord montre ce que tu fais dans l’appli (par exemple « Travaille sur un projet »), depuis combien de temps elle est ouverte, ton nombre de projets (ou le nombre de contenus partagés quand tu es sur « Communautaire ») et un bouton « Rejoindre le serveur Discord », **jamais le nom ni le dossier de tes projets**. Tes réglages Discord décident qui la voit.

**Liens et outils.** Les téléchargements du catalogue et les pages des outils s’ouvrent dans ton navigateur, seulement quand tu cliques. Ces sites, et les outils d’autres personnes installés depuis « Outils », ont leurs propres règles : je ne les contrôle pas.

## 2. Ton compte

**Par e-mail**, j’utilise :

- ton **adresse e-mail**, pour te connecter et recevoir les codes. Les autres membres ne la voient jamais ;
- ton **mot de passe**, envoyé en connexion chiffrée (HTTPS) à Supabase, qui n’en garde qu’une empreinte (jamais le mot de passe lui-même), et jamais enregistré sur ton PC ;
- ton **pseudo**. Pendant que tu le tapes, il est envoyé au serveur pour vérifier qu’il est libre, avant même que ton compte existe.

**Codes par e-mail.** Pour confirmer ton inscription ou remplacer un mot de passe oublié, tu reçois un code à 6 chiffres (l’e-mail dit qu’il expire au bout d’une heure). Il part d’une adresse Gmail dédiée au projet, sans lien ni image de suivi. Ton profil n’est créé qu’une fois le code confirmé. Sans confirmation, ton adresse, le pseudo choisi et ton mot de passe (sous forme d’empreinte) restent chez Supabase, sans profil visible, jusqu’à ce que je les supprime.

**Avec Discord** (« Continuer avec Discord », « S’inscrire avec Discord », ou « Lier… » dans Paramètres › Profil), la page d’autorisation de Discord s’ouvre dans ton navigateur. Deux autorisations sont demandées : « identify » et « email ». Discord transmet alors à Supabase ton identifiant Discord, ton nom d’utilisateur et ton nom d’affichage, ton avatar et ton adresse e-mail (sans adresse, la connexion échoue). Ces infos sont rattachées à ton compte. Si l’adresse de ton compte Discord est déjà celle d’un compte MC3 Toolkit, Supabase peut relier Discord à ce compte au lieu d’en créer un nouveau. L’appli ne se sert que de ton nom Discord, pour t’afficher « Discord lié » ; les autres infos reçues restent dans ta session (voir « Ce qui reste sur ton PC »).

- Compte créé avec Discord : ton pseudo de départ vient de ton nom Discord et ta photo est ton avatar Discord. Tu peux changer les deux, mais tu ne peux pas délier Discord.
- Compte créé par e-mail : tu peux lier et délier Discord, sans que ton pseudo ou ta photo changent.

Délier retire Discord de ton compte MC3 Toolkit, mais pas l’autorisation donnée sur Discord : tu peux la retirer dans Discord › Paramètres utilisateur › Applications autorisées.

**Dans Paramètres › Profil**, tu peux changer ou ajouter un mot de passe, lier ou délier Discord, et te déconnecter. « Se déconnecter » ne concerne que ce PC : tes autres PC restent connectés. Tu ne peux pas changer ton adresse e-mail ni supprimer ton compte dans l’appli (voir « Tes droits »).

## 3. Ce que les autres voient de ton profil

Les **membres connectés** (pas les visiteurs sans compte) voient ton pseudo, ta bio, ta photo, ta date d’inscription, ton rôle (membre, modérateur, admin, propriétaire) et un identifiant technique de compte. Ta date de fin de bannissement, s’il y en a une, n’est affichée qu’au staff et à toi (quand tu essaies d’écrire), mais elle reste techniquement lisible par tous les membres connectés. Ton adresse e-mail n’est jamais dans ton profil.

**Ta photo** est recadrée (256 px au plus) et réenregistrée en PNG, sans les métadonnées comme la position GPS. Elle est rangée dans un stockage **public** : quelqu’un qui a son adresse peut la voir sans compte. « Retirer » la supprime.

**Une photo venant de Discord** reste hébergée par Discord. Son adresse contient ton identifiant Discord, et Discord voit l’adresse IP de chaque membre qui l’affiche. Elle reste même si tu délies Discord, jusqu’à ce que tu la changes ou la retires.

L’« Aperçu du profil » des Paramètres (bannière tirée de ton image de fond, nombre de projets, de copies et d’outils) est calculé sur ton PC et n’est pas envoyé.

## 4. La Discussion

C’est un salon unique, réservé aux membres connectés. Sans compte, rien n’y est lu ni envoyé. Dès que MC3 Toolkit est ouvert avec ton compte, la Discussion se connecte en arrière-plan, même si tu n’ouvres pas la page.

**Messages.** Ton texte, ton compte comme auteur, la date et le message auquel tu réponds. Tous les membres connectés, même bannis, peuvent les lire et les rechercher. Ils sont gardés sans limite de durée.

- **Modifier** : seul l’auteur peut le faire. L’ancien texte est remplacé (il n’est pas gardé dans la base) et « modifié » s’affiche.
- **Supprimer** : l’auteur ou le staff. Le texte et les infos du fichier joint sont effacés du serveur, mais « Message supprimé » reste visible avec le pseudo et l’heure. C’est définitif.
- Les notifications déjà affichées chez les autres ne sont pas rappelées.
- **Mentions et épingles** : « @pseudo » est du simple texte. Seul le staff épingle, et son nom n’est pas enregistré.

**Fichiers joints** (.zip, .png ou .at3, 50 Mo au plus). Avant l’envoi, l’appli vérifie leur extension et leurs premiers octets (un programme renommé en .zip est refusé), mais elle n’analyse pas ce que contient un .zip. Ils partent tels quels : contrairement à ta photo de profil, rien n’en est retiré (une image PNG garde ses métadonnées, comme la date, l’appareil ou parfois la position GPS ; un .zip garde les noms et les dates de ses fichiers). Vérifie-les avant de les envoyer. Ils sont rangés dans un stockage **privé**, mais tous les membres connectés voient leur nom et leur taille, et peuvent les télécharger par un lien valable 2 minutes. Les aperçus PNG se chargent tout seuls, en mémoire seulement. Les autres fichiers ne se téléchargent que si tu le demandes, à l’endroit que tu choisis, et l’appli ne les ouvre jamais.

Quand un message est supprimé, l’appli supprime aussi son fichier. Si ça échoue, ou si un message n’a pas pu partir après l’envoi de son fichier et que tu ne choisis ni « Réessayer » ni « Supprimer » (appli fermée, déconnexion), le fichier reste dans le stockage, lisible seulement par toi et le staff.

**Présence.** Même si tu n’ouvres pas la Discussion, les membres connectés te voient en ligne dès que MC3 Toolkit est ouvert avec ton compte (pseudo, photo, identifiant de compte), et voient « … est en train d’écrire » quand tu tapes : seul ton identifiant est envoyé, pas ton texte. Il n’y a pas de mode invisible : pour disparaître, déconnecte-toi ou ferme l’appli.

**Signalements.** Tu choisis une raison parmi cinq. Le staff voit qui a signalé, la raison et le message. La personne signalée ne voit rien, sauf si elle fait elle-même partie du staff : elle voit alors les signalements de ses messages et qui les a faits. Un signalement ne peut pas être retiré, et il reste enregistré même une fois traité.

**Bannissements.** Le staff (les modérateurs et admins que je désigne, et moi) peut bannir pour 1 h, 24 h, 7 jours ou pour toujours, sans raison enregistrée. Un membre banni peut encore lire, supprimer ses propres messages et signaler, mais il ne peut plus écrire, modifier un message ou son profil (pseudo, bio, photo), ni apparaître en ligne.

**Notifications Windows.** Quand MC3 Toolkit n’est pas au premier plan, Windows peut montrer le pseudo de l’auteur et le début du message (200 caractères au plus) ou le nom du fichier joint. Tu règles ça avec la cloche : « Tous les messages », « Mentions seulement » (par défaut) ou « Rien ». Windows peut les garder dans son centre de notifications.

**Recherche et liens.** Ce que tu cherches est envoyé au serveur, et peut apparaître dans ses journaux techniques. Un lien cliqué montre son adresse complète, et ton navigateur ne s’ouvre qu’après « Ouvrir ».

## 5. Ce qui reste sur ton PC

| Quoi | Où |
|---|---|
| Session de connexion : tes jetons de connexion et les infos de ton compte (adresse e-mail, Discord lié), chiffrés par Windows (DPAPI), lisibles seulement par ta session Windows sur ce PC. Écrite après une inscription (par e-mail ou avec Discord), et après une connexion où « Rester connecté sur ce PC » est coché (c’est le cas par défaut) ; décoché, la session reste en mémoire seulement. Supprimée quand tu te déconnectes. | `%LocalAppData%\MC3 Toolkit\session.dat` |
| Réglages (dont les chemins de tes dossiers et de ton image de fond), dossier du dernier projet ouvert, ancien profil local (nom, bio, chemin de la photo, date de création), jour de ta dernière visite de « Communautaire », dernier message lu, notifications. Ces chemins peuvent contenir ton nom d’utilisateur Windows. Ni e-mail, ni mot de passe, ni jeton. | Registre : `HKEY_CURRENT_USER\Software\MC3Toolkit` |
| Catalogues, outils installés, backups originales, photo de l’ancien profil local | `%LocalAppData%\MC3 Toolkit` |
| Journal des mises à jour (2 Mo environ au plus, jamais envoyé). Ses chemins peuvent contenir ton nom d’utilisateur Windows. | `%LocalAppData%\MC3 Toolkit\Logs` |
| Fichiers de mise à jour, supprimés au démarrage suivant une fois vieux de 2 jours | `%TEMP%\MC3Toolkit` |
| Tes projets et leurs copies « Sauvegardes » | `Documents\MC3 Toolkit\Projets` (ou ton dossier) |

Les messages et les photos des membres restent en mémoire seulement. Les mots de passe et les codes ne sont jamais enregistrés.

**Tout effacer** (il n’y a pas de désinstalleur) : déconnecte-toi (Paramètres › Profil › « Se déconnecter »), ferme MC3 Toolkit, supprime les dossiers `%LocalAppData%\MC3 Toolkit` et `%TEMP%\MC3Toolkit`, puis la clé `HKEY_CURRENT_USER\Software\MC3Toolkit` avec l’Éditeur du Registre (`regedit`). La déconnexion seule n’efface pas cette clé. Pour tes projets dans `Documents\MC3 Toolkit`, c’est toi qui vois : c’est ton travail.

## 6. Qui d’autre traite tes données

- **Supabase** : comptes, profils, messages, fichiers et temps réel. <https://supabase.com/privacy>
- **Google (Gmail)** : envoi des e-mails avec les codes ; il reçoit ton adresse e-mail et le code. Une copie de chaque e-mail (ton adresse et le code, inutile une fois expiré) reste dans la boîte Gmail du projet jusqu’à ce que je la supprime. <https://policies.google.com/privacy>
- **Discord** : connexion avec Discord (si tu la choisis), activité Discord, avatars Discord. <https://discord.com/privacy>
- **GitHub** : mises à jour, catalogues et téléchargements. <https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement>

Chacun a ses propres règles et ses propres journaux (ton adresse IP, par exemple), dont je ne contrôle pas la durée. Certains de ces services sont situés ou traitent des données hors de l’Union européenne, notamment aux États-Unis. Pour ces transferts, ils s’appuient sur les garanties prévues par le RGPD (décision d’adéquation « Data Privacy Framework » ou clauses contractuelles types de la Commission européenne), décrites dans leurs politiques.

Comme propriétaire du projet, j’ai accès au tableau de bord Supabase. J’y vois toutes les données du service : profils, messages (même supprimés : auteur et heure), signalements, fichiers joints et, pour chaque compte, l’adresse e-mail, le mode de connexion (e-mail ou Discord) et les infos envoyées par Discord, les dates d’inscription et de dernière connexion, et le pseudo choisi à l’inscription par e-mail (il reste noté même si tu le changes ensuite). Pour la sécurité, Supabase note aussi dans ses journaux l’adresse IP et le logiciel (« MC3-Toolkit ») de chaque connexion. Je ne vends ni ne loue tes données à personne.

## 7. Sécurité

Ce qui est vraiment en place :

- connexions chiffrées (HTTPS) vers Supabase et GitHub ;
- règles côté serveur : sans compte, les profils, les messages et les signalements sont illisibles (on peut seulement tester si un pseudo est déjà pris) ; un membre ne peut modifier que son pseudo, sa bio et sa photo (jamais son rôle ni un bannissement) ; l’auteur d’un message est fixé par le serveur, et lui seul peut le modifier ;
- limites anti-spam : 5 messages par 10 secondes, 10 fichiers par 10 minutes, 10 signalements par heure ;
- session chiffrée, et aucun mot de passe, code ou jeton écrit dans un journal ;
- connexion Discord sécurisée (PKCE) : le retour passe par une adresse locale de ton PC (`127.0.0.1`), sans jeton dans l’adresse ;
- type des fichiers joints vérifié (extension et premiers octets), fichiers jamais ouverts automatiquement, liens confirmés avant de s’ouvrir ;
- mises à jour et outils vérifiés (signature et empreinte SHA-256) avant l’installation.

Les messages ne sont pas chiffrés de bout en bout, et aucun système n’est parfait.

## 8. Combien de temps

- **Compte, profil, messages, signalements, date de fin de bannissement** : jusqu’à la suppression du compte, ou jusqu’à ce qu’ils soient modifiés. Il n’y a **aucun nettoyage automatique**.
- **Fichiers joints** : jusqu’à la suppression du message. Un fichier resté sans message (envoi ou suppression ratés) reste dans le stockage privé jusqu’à ce que je le supprime.
- **Inscription jamais confirmée** (adresse, pseudo, empreinte du mot de passe) : jusqu’à ce que je la supprime.
- **E-mails avec les codes** : dans la boîte Gmail du projet, jusqu’à ce que je les supprime.
- **Sur ton PC** : jusqu’à ce que tu les supprimes. La session part quand tu te déconnectes.
- **Chez Supabase, Google, Discord et GitHub** : selon leurs propres règles, y compris pour leurs journaux (adresses IP). Leurs sauvegardes techniques peuvent garder une ancienne version pendant un temps.

## 9. Pourquoi j’utilise ces données

- **Compte et Discussion** : pour te fournir le service que tu demandes en créant un compte.
- **Modération et sécurité** : mon intérêt légitime à garder la communauté sûre.
- **Mises à jour et catalogues** : mon intérêt légitime à garder l’appli à jour et sûre, et à te montrer les contenus et les outils. Tu peux couper presque tout dans les Paramètres, sauf la liste « Outils » à l’ouverture de sa page.
- **Activité Discord** : mon intérêt légitime à faire connaître MC3 Toolkit (ton activité montre un bouton pour rejoindre le serveur Discord). Elle est activée par défaut, mais tu peux la couper quand tu veux.

## 10. Tes droits

Avec le RGPD, tu as le droit d’accéder à tes données, de les corriger, de les faire supprimer, d’en recevoir une copie, et de t’opposer à leur utilisation ou de la limiter. Tu peux aussi me dire ce que tu veux qu’il arrive à tes données après ton décès.

**Toi-même, dans l’appli** : modifier ton pseudo, ta bio, ta photo et ton mot de passe ; lier ou délier Discord ; modifier ou supprimer tes messages ; couper presque toutes les fonctions automatiques.

**En me le demandant** en message privé à INF3C7ONxR7 sur le serveur Discord (jamais dans un salon public) :

- **supprimer ton compte** : il n’y a pas de bouton dans l’appli, alors je le fais à la main dans Supabase. Ton profil, tes messages et tes signalements partent avec lui. Ta photo et tes fichiers joints sont stockés à part : je les supprime séparément ;
- recevoir une copie de tes données (il n’y a pas d’export dans l’appli) ;
- changer ton adresse e-mail, ou supprimer une inscription jamais confirmée.

Pour vérifier que le compte est bien à toi, je peux te demander de mettre dans ta bio un mot que je te donne, ou de me renvoyer un mot que j’envoie à l’adresse e-mail du compte. Je réponds dans un délai d’un mois au plus. Tu peux aussi faire une réclamation auprès de la CNIL : <https://www.cnil.fr/fr/plaintes>

## 11. Âge minimum

Le compte et la Discussion sont réservés aux **13 ans et plus**. En France, si tu as moins de 15 ans, demande l’accord d’un parent avant de créer un compte. L’appli ne vérifie pas l’âge : un parent peut me contacter pour faire supprimer le compte d’un enfant trop jeune.

## 12. Ce que je ne fais pas

Pas de pub, pas de vente ni de location de données, pas de statistiques d’utilisation, pas de pisteurs, pas de rapports de plantage envoyés, et aucun envoi de tes projets ou de tes backups. Aucune décision automatique ne te concerne : seules les limites anti-spam (voir « Sécurité ») bloquent un envoi pour un temps, et les bannissements sont décidés par une personne.

## 13. Changements

Si cette politique change, la date en haut change aussi, et l’historique reste visible sur GitHub. J’annoncerai les changements importants sur le serveur Discord.

---

# Privacy Policy

**MC3 Toolkit** · Effective December 15, 2026

**Français :** [lire la version française](#politique-de-confidentialité)

## In short

- MC3 Toolkit works **without an account**, and your projects and backups stay on your PC.
- Even without an account, the app contacts **GitHub** (updates, catalogs) and shows your **activity on Discord**. You can turn almost all of this off in Settings (only the “Tools” list, read again when you open its page, has no setting).
- The **account** is optional. It is for the Chat and uses your e-mail address (the one you give, or the one Discord sends if you sign in with Discord), a username and, if you want, a photo and a bio.
- What you write in the **Chat** is visible to every signed-in member, and it is not end-to-end encrypted: don’t post anything private.
- No ads, no selling of data, no usage statistics, no trackers.
- There is no button to delete your account yet: ask me in a private message on Discord.

## Who is responsible

MC3 Toolkit is a hobby project, not a company. The person responsible (who decides what is done with your data) is **INF3C7ONxR7, developer of MC3 Toolkit**. Here, “I” means me and “you” means you.

To contact me:

- by private message to INF3C7ONxR7 on the Discord server: <https://discord.gg/TbFYvqsh5z> (for anything personal, never in a public channel);
- the GitHub repository: <https://github.com/INF3CONxR7/MC3_Toolkit> (issues are public: don’t post personal information there).

## 1. Without an account

Your projects are created, imported and edited **on your PC, offline**, including their safety copies. No project file is ever uploaded. Backup sharing isn’t available yet; if it ever is, I’ll update this page.

What still goes online:

| What | To | When | To turn off |
|---|---|---|---|
| Update check | GitHub | At startup, or on “Check for updates” | Settings › Updates › “Check for updates at startup” |
| “Community” catalog | GitHub | At startup, when the page opens, or on “Refresh” | Settings › Community › “Update the list automatically” |
| “Tools” catalog | GitHub | At startup (if the update check is on) and when the page opens | No setting for opening the page |
| Downloading an update, a tool or an original backup | GitHub | Only when you ask | Just don’t request it |
| Discord activity | Your Discord app | Continuously, if Discord is open on your PC | Settings › Community › “Show my activity on Discord” |

GitHub sees your IP address and the MC3 Toolkit version, but no account, no username and no ID of your PC.

**Discord activity (on by default, with or without an account).** Your Discord profile shows what you are doing in the app (for example “Working on a project”), how long it has been open, how many projects you have (or the number of shared items when you are on “Community”) and a “Join the Discord server” button, **never your projects’ names or folders**. Your Discord settings decide who sees it.

**Links and tools.** The catalog’s downloads and the tools’ pages open in your browser, only when you click. Those websites, and other people’s tools installed from “Tools”, have their own rules: I don’t control them.

## 2. Your account

**With an e-mail address**, I use:

- your **e-mail address**, to sign in and receive codes. Other members never see it;
- your **password**, sent over an encrypted connection (HTTPS) to Supabase, which only keeps a hash of it (never the password itself), and never saved on your PC;
- your **username**. While you type it, it is sent to the server to check that it is free, even before your account exists.

**E-mail codes.** To confirm your sign-up or replace a forgotten password, you receive a 6-digit code (the e-mail says it expires after one hour). It is sent from a Gmail address dedicated to the project, with no links and no tracking images. Your profile is only created once the code is confirmed. Without confirmation, your address, the chosen username and your password (as a hash) stay at Supabase, with no visible profile, until I delete them.

**With Discord** (“Continue with Discord”, “Sign up with Discord”, or “Link…” in Settings › Profile), Discord’s authorization page opens in your browser. Two permissions are requested: “identify” and “email”. Discord then sends Supabase your Discord ID, your username and display name, your avatar and your e-mail address (without an address, sign-in fails). This information is attached to your account. If your Discord account’s address already belongs to an MC3 Toolkit account, Supabase may link Discord to that account instead of creating a new one. The app only uses your Discord name, to show you “Discord linked”; the other information received stays in your session (see “What stays on your PC”).

- Account created with Discord: your starting username comes from your Discord name and your photo is your Discord avatar. You can change both, but you cannot unlink Discord.
- Account created with an e-mail address: you can link and unlink Discord, and your username and photo don’t change.

Unlinking removes Discord from your MC3 Toolkit account, but not the authorization you gave on Discord: you can remove it in Discord › User Settings › Authorized Apps.

**In Settings › Profile**, you can change or add a password, link or unlink Discord, and sign out. “Sign out” only affects this PC: your other PCs stay signed in. You cannot change your e-mail address or delete your account in the app (see “Your rights”).

## 3. What others see of your profile

**Signed-in members** (not visitors without an account) see your username, bio, photo, sign-up date, role (member, moderator, admin, owner) and a technical account ID. Your ban end date, if there is one, is only displayed to staff and to you (when you try to post), but every signed-in member can still technically read it. Your e-mail address is never in your profile.

**Your photo** is cropped (256 px at most) and saved again as PNG, without metadata such as a GPS location. It is kept in **public** storage: someone who has its address can see it without an account. “Remove” deletes it.

**A photo from Discord** stays hosted by Discord. Its address contains your Discord ID, and Discord sees the IP address of every member who displays it. It stays even if you unlink Discord, until you change or remove it.

The “Profile preview” in Settings (banner taken from your background image, number of projects, copies and tools) is computed on your PC and is not sent.

## 4. The Chat

The Chat (called “Discussion” in French) is a single room for signed-in members only. Without an account, nothing is read or sent there. As soon as MC3 Toolkit is open with your account, the Chat connects in the background, even if you don’t open the page.

**Messages.** Your text, your account as author, the date and the message you reply to. All signed-in members, banned ones included, can read and search them. They are kept with no time limit.

- **Edit**: only the author can. The old text is replaced (it is not kept in the database) and “edited” is shown.
- **Delete**: the author or staff. The text and the attachment details are erased from the server, but “Message deleted” stays visible with the username and time. This is final.
- Notifications already shown to others are not recalled.
- **Mentions and pins**: “@username” is plain text. Only staff can pin, and their name is not recorded.

**Attachments** (.zip, .png or .at3, 50 MB at most). Before sending, the app checks their extension and first bytes (a program renamed to .zip is refused), but it does not scan what a .zip contains. They are sent as they are: unlike your profile photo, nothing is removed from them (a PNG image keeps its metadata, such as the date, the device or sometimes the GPS location; a .zip keeps the names and dates of the files inside). Check them before sending. They are kept in **private** storage, but all signed-in members see their name and size, and can download them through a link valid for 2 minutes. PNG previews load automatically, in memory only. Other files are only downloaded when you ask, to the place you choose, and the app never opens them.

When a message is deleted, the app also deletes its file. If that fails, or if a message could not be sent after its file was uploaded and you choose neither “Retry” nor “Delete” (app closed, signed out), the file stays in storage, readable only by you and staff.

**Presence.** Even if you don’t open the Chat, signed-in members see you online as soon as MC3 Toolkit is open with your account (username, photo, account ID), and see “… is typing” while you type: only your account ID is sent, not your text. There is no invisible mode: to disappear, sign out or close the app.

**Reports.** You pick one of five reasons. Staff see who reported, the reason and the message. The reported person sees nothing, unless they are staff themselves: they then see the reports on their messages and who made them. A report cannot be withdrawn, and it stays recorded even once handled.

**Bans.** Staff (the moderators and admins I appoint, and me) can ban for 1 hour, 24 hours, 7 days or permanently, with no reason recorded. A banned member can still read, delete their own messages and report, but can no longer post, edit a message or their profile (username, bio, photo), or appear online.

**Windows notifications.** When MC3 Toolkit is not in the foreground, Windows may show the author’s username and the start of the message (up to 200 characters) or the attachment’s name. You set this with the bell: “All messages”, “Mentions only” (default) or “Nothing”. Windows may keep them in its notification center.

**Search and links.** What you search for is sent to the server, and may appear in its technical logs. A clicked link shows its full address, and your browser only opens after “Open”.

## 5. What stays on your PC

| What | Where |
|---|---|
| Sign-in session: your sign-in tokens and your account details (e-mail address, linked Discord), encrypted by Windows (DPAPI), readable only by your Windows account on this PC. Written after signing up (by e-mail or with Discord), and after signing in with “Stay signed in on this PC” checked (it is by default); unchecked, the session stays in memory only. Deleted when you sign out. | `%LocalAppData%\MC3 Toolkit\session.dat` |
| Settings (including the paths of your folders and background image), folder of the last opened project, old local profile (name, bio, photo path, creation date), day of your last “Community” visit, last message read, notifications. These paths may contain your Windows user name. No e-mail, no password, no token. | Registry: `HKEY_CURRENT_USER\Software\MC3Toolkit` |
| Catalogs, installed tools, original backups, photo of the old local profile | `%LocalAppData%\MC3 Toolkit` |
| Update log (about 2 MB at most, never sent). Its paths may contain your Windows user name. | `%LocalAppData%\MC3 Toolkit\Logs` |
| Update files, deleted at the next startup once they are 2 days old | `%TEMP%\MC3Toolkit` |
| Your projects and their “Sauvegardes” copies | `Documents\MC3 Toolkit\Projets` (or your folder) |

Members’ messages and photos stay in memory only. Passwords and codes are never saved.

**Erase everything** (there is no uninstaller): sign out (Settings › Profile › “Sign out”), close MC3 Toolkit, delete the folders `%LocalAppData%\MC3 Toolkit` and `%TEMP%\MC3Toolkit`, then the key `HKEY_CURRENT_USER\Software\MC3Toolkit` with Registry Editor (`regedit`). Signing out alone does not erase that key. Your projects in `Documents\MC3 Toolkit` are your call: that’s your work.

## 6. Who else processes your data

- **Supabase**: accounts, profiles, messages, files and real-time features. <https://supabase.com/privacy>
- **Google (Gmail)**: sending the e-mails with codes; it receives your e-mail address and the code. A copy of each e-mail (your address and the code, useless once expired) stays in the project’s Gmail mailbox until I delete it. <https://policies.google.com/privacy>
- **Discord**: signing in with Discord (if you choose it), Discord activity, Discord avatars. <https://discord.com/privacy>
- **GitHub**: updates, catalogs and downloads. <https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement>

Each has its own rules and its own logs (your IP address, for example), whose duration I don’t control. Some of these services are located or process data outside the European Union, notably in the United States. For these transfers, they rely on the safeguards provided by the GDPR (the “Data Privacy Framework” adequacy decision or the European Commission’s standard contractual clauses), described in their policies.

As the project owner, I have access to the Supabase dashboard. There I can see all of the service’s data: profiles, messages (even deleted ones: author and time), reports, attachments and, for each account, the e-mail address, the sign-in method (e-mail or Discord) and the information Discord sent, the sign-up and last sign-in dates, and the username chosen when signing up by e-mail (it stays recorded even if you change it later). For security, Supabase also logs the IP address and the software (“MC3-Toolkit”) of each connection. I don’t sell or rent your data to anyone.

## 7. Security

What is actually in place:

- encrypted connections (HTTPS) to Supabase and GitHub;
- server-side rules: without an account, profiles, messages and reports cannot be read (one can only check whether a username is already taken); a member can only change their own username, bio and photo (never their role or a ban); a message’s author is set by the server, and only they can edit it;
- anti-spam limits: 5 messages per 10 seconds, 10 files per 10 minutes, 10 reports per hour;
- an encrypted session, and no password, code or token ever written to a log;
- secure Discord sign-in (PKCE): the return goes through a local address on your PC (`127.0.0.1`), with no token in the address;
- attachment type checked (extension and first bytes), files never opened automatically, links confirmed before they open;
- updates and tools verified (signature and SHA-256 hash) before installing.

Messages are not end-to-end encrypted, and no system is perfect.

## 8. How long

- **Account, profile, messages, reports, ban end date**: until the account is deleted, or until they are changed. There is **no automatic cleanup**.
- **Attachments**: until the message is deleted. A file left without a message (failed send or failed deletion) stays in private storage until I delete it.
- **Sign-up never confirmed** (address, username, password hash): until I delete it.
- **Code e-mails**: in the project’s Gmail mailbox, until I delete them.
- **On your PC**: until you delete them. The session goes when you sign out.
- **At Supabase, Google, Discord and GitHub**: according to their own rules, including for their logs (IP addresses). Their technical backups may keep an older version for a while.

## 9. Why I use this data

- **Account and Chat**: to provide the service you ask for by creating an account.
- **Moderation and security**: my legitimate interest in keeping the community safe.
- **Updates and catalogs**: my legitimate interest in keeping the app up to date and safe, and showing you the content and tools. You can turn off almost all of it in Settings, except the “Tools” list when its page opens.
- **Discord activity**: my legitimate interest in making MC3 Toolkit known (your activity shows a button to join the Discord server). It is on by default, but you can turn it off at any time.

## 10. Your rights

Under the GDPR, you have the right to access your data, correct it, have it deleted, receive a copy, and object to or restrict its use. You can also tell me what you want to happen to your data after your death.

**Yourself, in the app**: change your username, bio, photo and password; link or unlink Discord; edit or delete your messages; turn off almost all automatic features.

**By asking me** in a private message to INF3C7ONxR7 on the Discord server (never in a public channel):

- **deleting your account**: there is no button in the app, so I do it by hand in Supabase. Your profile, your messages and your reports go with it. Your photo and your attachments are stored separately: I delete them separately;
- getting a copy of your data (there is no export in the app);
- changing your e-mail address, or deleting a sign-up that was never confirmed.

To check that the account is yours, I may ask you to put a word I give you in your bio, or to send me back a word I send to the account’s e-mail address. I answer within one month at most. You can also complain to the CNIL, the French data protection authority: <https://www.cnil.fr/en/home>

## 11. Minimum age

The account and the Chat are for people aged **13 or over**. In France, if you are under 15, ask a parent’s permission before creating an account. The app does not check age: a parent can contact me to have a too-young child’s account deleted.

## 12. What I don’t do

No ads, no selling or renting of data, no usage statistics, no trackers, no crash reports sent, and none of your projects or backups uploaded. No automated decision is made about you: only the anti-spam limits (see “Security”) block sending for a while, and bans are decided by a person.

## 13. Changes

If this policy changes, the date at the top changes too, and the history stays visible on GitHub. I will announce important changes on the Discord server.

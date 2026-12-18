# Politique de confidentialité de BlueTools

*Dernière mise à jour : 18 décembre 2026*

BlueTools est une application de bureau Windows. **Le développeur de BlueTools ne collecte, ne reçoit et ne stocke aucune de tes données professionnelles** (projets, clients, devis, factures). Il n'y a ni compte BlueTools, ni publicité, ni statistiques d'utilisation, ni pisteurs. Il y a quatre exceptions, toutes facultatives : si tu connectes ton compte Discord, ton identifiant, ton pseudo et ta photo Discord sont transmis au développeur ; si tu choisis de signaler un problème, le rapport que tu as relu lui est envoyé ; si tu actives les rappels en message privé Discord, leur texte passe par le serveur BlueTools ; et si tu envoies une carte de progression avec la commande `/progression`, elle passe brièvement par le serveur BlueTools avant d'être postée dans Discord (voir plus bas). Si tu connectes Cal.com ou Stripe, BlueTools échange directement avec ces services, depuis ton PC : rien ne passe par le développeur, sauf les notifications de calls et de paiements si tu actives les rappels Discord (voir plus bas).

## Où sont tes données ?

Tes projets, clients, devis, factures, tâches et réglages sont enregistrés **uniquement sur ton ordinateur**, dans le dossier `%APPDATA%\BlueTool`, avec des sauvegardes automatiques dans ce même dossier. Ils ne quittent ton PC que si tu les exportes toi-même (PDF, CSV, fichier de sauvegarde).

## Synchronisation entre tes PC (facultative)

Si tu actives **Synchroniser entre mes PC**, BlueTools copie tes données (avec tes devis signés, tes justificatifs d'achat et tes relevés de revenus) dans un dossier que tu choisis, en général ton **OneDrive**. C'est ton service de stockage (Microsoft, Google, Dropbox…) qui les synchronise avec tes autres PC, sous ton propre compte. La copie indique aussi le nom de ton PC et, si tu as connecté Discord, ton identifiant Discord : ça permet à un nouveau PC de te proposer de récupérer tes données quand tu connectes le même compte. Le développeur de BlueTools n'a pas accès à tes données : elles ne passent jamais par ses serveurs.

Seule exception, si tu as connecté Discord : le PC qui synchronise laisse sur le serveur BlueTools, rattachée à ton compte Discord, une petite indication avec **l'adresse de ton compte OneDrive masquée** (par exemple « ale•••@outlook.com »), le nom du PC et la date. Elle sert uniquement à te dire, sur un nouveau PC connecté avec le même compte Discord, quel compte OneDrive utiliser. Seul un PC connecté avec ton compte Discord peut la lire, et elle est effacée quand tu arrêtes la synchronisation ou que tu déconnectes Discord. L'adresse complète de ton compte OneDrive reste sur ton PC (BlueTools la lit dans Windows pour te l'afficher).

Pour arrêter, désactive la synchronisation : la copie reste dans ton dossier, tu peux la supprimer toi-même.

## Connexions internet

BlueTools ne se connecte à internet que dans les cas suivants, et seulement pour la fonction concernée :

| Fonction | Service contacté | Ce qui est envoyé |
|---|---|---|
| Mises à jour automatiques | GitHub (github.com) | Une demande de la dernière version disponible |
| Remplir une fiche avec un SIRET (France) | API Recherche d'entreprises de l'État (recherche-entreprises.api.gouv.fr) | Le numéro ou le nom recherché |
| Remplir une fiche avec un n° IDE (Suisse) | Registre IDE de l'Office fédéral de la statistique (uid-wse.admin.ch) | Le numéro ou le nom recherché |
| Cours de change (afficher tes montants dans une seule devise) | Frankfurter (api.frankfurter.dev), qui publie les cours de la Banque centrale européenne | Seulement les dates et les devises dont BlueTools a besoin (ex. « cours de l'euro depuis le 1er janvier »). Aucun montant ni aucune donnée sur toi ou tes clients |
| Photo de profil d'un client (quand tu ajoutes le lien de sa chaîne ou que tu demandes sa photo) | YouTube, TikTok, X ou LinkedIn | Le lien de la page indiquée |
| Lien d'un réseau social ou d'un site (fiche client) | Ouvre la page dans ton navigateur | Rien d'autre que l'ouverture du lien |
| Rappels en message privé Discord (facultatif) | Le serveur de BlueTools (hébergé par Railway), puis Discord | Le texte des rappels : titres d'événements, de tâches et de projets, numéros de factures, noms de clients (voir plus bas) |
| Connexion Discord (facultative) | Discord (discord.com), puis le serveur de BlueTools (hébergé par Railway) | Ton autorisation, puis la lecture de ton profil public (pseudo, photo, bannière). Ton identifiant, ton pseudo, ta photo, la date de connexion et la version de l'app sont enregistrés dans la liste des comptes connectés. Une autorisation Discord reste chiffrée sur ton PC pour actualiser ton profil en un clic ; « Déconnecter » la révoque |
| Bouton « Envoyer au développeur » (signaler un problème, facultatif) | Le serveur de BlueTools (hébergé par Railway) | La version de BlueTools, la version de Windows, le message d'erreur et ce que tu as écrit. Rien n'est envoyé sans ton clic |
| « Préparer pour Discord » (Partager la progression, facultatif) | Le serveur de BlueTools (hébergé par Railway), puis Discord | L'image de la carte de progression et le texte qui l'accompagne (voir plus bas). Rien n'est envoyé sans ton clic. « Copier l'image » et « Enregistrer en PNG » n'envoient rien |
| Cal.com (facultatif) | Cal.com (api.cal.com) | Ta clé API, pour lire ton profil et tes réservations (voir plus bas) |
| Stripe (facultatif) | Stripe (api.stripe.com) | Ta clé restreinte, pour créer les liens de paiement de tes factures et lire les paiements reçus (voir plus bas) |
| Bouton « Envoyer un message » | Ouvre l'application ou le site Discord | Rien n'est envoyé par BlueTools |

Ces services appliquent leurs propres politiques de confidentialité.

## Liste des comptes Discord connectés

Si tu connectes ton compte Discord dans BlueTools, ton identifiant Discord, ton pseudo, ta photo de profil, la date de ta première et de ta dernière connexion et la version de BlueTools sont enregistrés sur le serveur de BlueTools, hébergé par Railway. Tant que Discord est connecté, BlueTools indique à ce serveur sa version à chaque ouverture et réouverture de la fenêtre (au plus une fois toutes les 10 minutes, et toutes les 6 heures s'il reste ouvert), avec la date : le développeur sait ainsi qui a bien reçu les mises à jour. Cette liste est visible **uniquement par le développeur** : elle lui permet de te contacter sur Discord et, à l'avenir, de t'offrir des bonus dans l'app. Ton autorisation Discord reste uniquement sur ton PC, chiffrée par Windows (elle sert à actualiser ton profil sans repasser par le navigateur) : elle n'est jamais envoyée au serveur de BlueTools. Rien d'autre (projets, clients, factures…) n'est envoyé, sauf le texte des rappels si tu actives les messages privés Discord (voir plus bas).

Pour te retirer de la liste, clique sur **Déconnecter Discord** dans BlueTools : ton compte est supprimé du serveur et l'autorisation Discord est révoquée. Sans connexion Discord, rien n'est jamais envoyé.

## Partager la progression avec Discord

Sur une fiche projet, **Partager la progression** crée une carte image de l'avancement : le nom de ton entreprise et ton logo, le nom du projet et du client, les tâches que tu as choisi d'afficher, leurs dates et la date de rendu. **Aucun montant n'y figure.** Tu peux la copier ou l'enregistrer : dans ce cas, rien ne quitte ton PC.

Si tu cliques sur **Préparer pour Discord**, la carte est envoyée au serveur de BlueTools, hébergé par Railway, avec ce qui sera écrit au-dessus dans Discord : ton mot pour le client, le nom de ton entreprise, le nombre de tâches terminées et la date de rendu. Elle est rattachée à ton compte Discord et gardée **uniquement en mémoire, jamais enregistrée sur disque**. Quand tu tapes `/progression` dans une conversation Discord, le serveur la poste dans cette conversation par l'application BlueTools, puis l'efface aussitôt. Si tu ne l'envoies pas, elle est effacée au bout de 15 minutes, ou tout de suite si tu cliques sur « Annuler l'envoi ». Une fois postée, la carte est un message Discord comme un autre : elle suit les règles de Discord et tu peux la supprimer dans la conversation.

Pour utiliser `/progression`, tu ajoutes une fois l'application BlueTools à ton compte Discord. Elle répond à cette commande quand tu la tapes et, si tu actives les rappels, t'écrit en message privé : elle ne lit pas tes messages et n'a accès à aucune autre donnée de ton compte.

## Rappels en message privé Discord (facultatif)

Dans Paramètres → Notifications, tu peux recevoir tes rappels en message privé Discord. Cette option est **désactivée par défaut**. Quand elle est active, BlueTools envoie le texte de chaque rappel au serveur de BlueTools, hébergé par Railway, et le bot BlueTools te l'écrit sur Discord. Un rappel contient ce que tu vois dans la notification : le titre de l'événement, de la tâche ou du projet, l'heure ou le retard, le numéro de la facture impayée, son échéance et le nom du client. Si tu as connecté Cal.com ou Stripe, les notifications de calls et de paiements reçus (nom, numéro de facture et montant) te sont aussi envoyées. Le serveur n'écrit qu'au compte Discord connecté dans ton app, jamais à quelqu'un d'autre.

- **Par défaut**, chaque rappel est envoyé au moment voulu par ton PC. Son texte n'est pas enregistré sur le serveur, seulement transmis à Discord.
- **Avec « Même quand mon PC est éteint »** (désactivé par défaut), tes rappels des 7 prochains jours sont enregistrés sur le serveur pour partir à l'heure sans ton PC. Le texte de chaque rappel est effacé dès son envoi, ou au bout d'un jour environ s'il n'a pas pu partir.

Pour ne pas envoyer deux fois le même rappel, le serveur garde environ 3 jours un identifiant technique sans texte. Si tu coupes « Même quand mon PC est éteint », les rappels en attente sont effacés du serveur ; si tu déconnectes Discord, tout ce qui concerne tes rappels est effacé. Une fois reçu, le message suit les règles de Discord et reste dans ta conversation avec le bot.

## Cal.com et Stripe (facultatif)

Dans Paramètres → Intégrations, tu peux connecter ton compte Cal.com et ton compte Stripe en collant une clé API. **Ces clés restent uniquement sur ton PC**, chiffrées par Windows, dans le fichier `integrations.json` du dossier de données de BlueTools. Elles ne sont jamais envoyées au développeur ni copiées par la synchronisation entre tes PC : sur un autre PC, tu reconnectes tes comptes. BlueTools contacte ces services directement depuis ton PC, au démarrage puis toutes les 5 minutes tant que l'app est ouverte.

**Cal.com.** BlueTools lit ton nom d'utilisateur et tes réservations : titre, date et heure, lieu ou lien de visio, nom et e-mail de la personne, ses notes, et si le call est annulé ou déplacé. Ces informations sont ajoutées à ton calendrier **sur ton PC**. Si l'e-mail ne correspond à aucun client, BlueTools peut créer sa fiche client (option que tu peux désactiver). BlueTools ne modifie rien dans ton compte Cal.com.

**Stripe.** BlueTools refuse ta clé secrète et n'accepte qu'une clé restreinte, limitée aux autorisations listées dans le tuto. Quand tu exportes une facture ou copies son lien, BlueTools crée chez Stripe un lien de paiement avec : le montant, la devise, un nom (par exemple « Facture F-2026-031 · nom du client ») et le numéro du document. Il lit ensuite les paiements reçus sur ces liens : montant, date, moyen de paiement, nom et e-mail donnés par ton client, frais Stripe et remboursements, pour mettre ta facture à jour **sur ton PC**. Ton client paie sur la page de Stripe : BlueTools ne voit jamais ses données de carte ou de compte.

Pour arrêter, clique sur **Déconnecter** dans Paramètres → Intégrations : la clé est effacée de ton PC. Tu peux aussi supprimer la clé dans ton compte Cal.com ou Stripe. Les calls et paiements déjà enregistrés restent dans tes données.

## Rapports de problèmes

Si BlueTools rencontre une erreur, elle est notée dans un journal **sur ton PC** (fichier `erreurs.json` dans le dossier de données de BlueTools), que tu peux consulter et vider dans Paramètres → Mises à jour. Ce journal n'est jamais envoyé automatiquement.

Si tu cliques sur **Envoyer au développeur**, le rapport est transmis au serveur de BlueTools, hébergé par Railway. Il contient uniquement la version de BlueTools, la version de Windows, la date, l'écran concerné, le message d'erreur avec son détail technique, et l'explication que tu as écrite. Aucun projet, client, devis ni fichier n'est envoyé, et les chemins de ton PC (par exemple ton nom d'utilisateur Windows) sont masqués. Tu peux lire le contenu exact avant de l'envoyer. Le rapport ne contient aucun identifiant qui te relie à lui : il est seulement lisible par le développeur, qui l'efface une fois le problème réglé (au plus les 500 derniers rapports sont gardés).

## Tes droits

Comme tout est sur ton ordinateur, tu gardes le contrôle total : tu peux exporter, modifier ou supprimer tes données à tout moment depuis l'application (Paramètres → Sauvegarde & export) ou en supprimant le dossier `%APPDATA%\BlueTool`. La désinstallation ne supprime pas tes données.

## Contact

Pour toute question, ouvre une discussion sur https://github.com/LeBlueyy/BlueTools/issues.

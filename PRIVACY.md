# Politique de confidentialité de BlueTools

*Dernière mise à jour : 10 décembre 2026*

BlueTools est une application de bureau Windows. **Le développeur de BlueTools ne collecte, ne reçoit et ne stocke aucune de tes données professionnelles** (projets, clients, devis, factures). Il n'y a ni compte BlueTools, ni publicité, ni statistiques d'utilisation, ni pisteurs. La seule exception est facultative : si tu connectes ton compte Discord, ton identifiant, ton pseudo et ta photo Discord sont transmis au développeur (voir plus bas).

## Où sont tes données ?

Tes projets, clients, devis, factures, tâches et réglages sont enregistrés **uniquement sur ton ordinateur**, dans le dossier `%APPDATA%\BlueTool`, avec des sauvegardes automatiques dans ce même dossier. Ils ne quittent ton PC que si tu les exportes toi-même (PDF, CSV, fichier de sauvegarde).

## Connexions internet

BlueTools ne se connecte à internet que dans les cas suivants, et seulement pour la fonction concernée :

| Fonction | Service contacté | Ce qui est envoyé |
|---|---|---|
| Mises à jour automatiques | GitHub (github.com) | Une demande de la dernière version disponible |
| Remplir une fiche avec un SIRET (France) | API Recherche d'entreprises de l'État (recherche-entreprises.api.gouv.fr) | Le numéro ou le nom recherché |
| Remplir une fiche avec un n° IDE (Suisse) | Registre IDE de l'Office fédéral de la statistique (uid-wse.admin.ch) | Le numéro ou le nom recherché |
| Photo de profil d'un client (mode monteur vidéo) | YouTube ou TikTok | Le lien ou le pseudo de la chaîne indiquée |
| Connexion Discord (facultative) | Discord (discord.com), puis le serveur de BlueTools (hébergé par Railway) | Ton autorisation, puis la lecture de ton profil public (pseudo, photo, bannière). Ton identifiant, ton pseudo, ta photo, la date de connexion et la version de l'app sont enregistrés dans la liste des comptes connectés. L'accès à Discord est révoqué juste après |
| Bouton « Envoyer un message » | Ouvre l'application ou le site Discord | Rien n'est envoyé par BlueTools |

Ces services appliquent leurs propres politiques de confidentialité.

## Liste des comptes Discord connectés

Si tu connectes ton compte Discord dans BlueTools, ton identifiant Discord, ton pseudo, ta photo de profil, la date de ta première et de ta dernière connexion et la version de BlueTools sont enregistrés sur le serveur de BlueTools, hébergé par Railway. Cette liste est visible **uniquement par le développeur** : elle lui permet de te contacter sur Discord et, à l'avenir, de t'offrir des bonus dans l'app. Ton jeton Discord n'est jamais conservé, et rien d'autre (projets, clients, factures…) n'est envoyé.

Pour te retirer de la liste, clique sur **Déconnecter Discord** dans BlueTools : ton compte est supprimé du serveur. Sans connexion Discord, rien n'est jamais envoyé.

## Tes droits

Comme tout est sur ton ordinateur, tu gardes le contrôle total : tu peux exporter, modifier ou supprimer tes données à tout moment depuis l'application (Paramètres → Sauvegarde & export) ou en supprimant le dossier `%APPDATA%\BlueTool`. La désinstallation ne supprime pas tes données.

## Contact

Pour toute question, ouvre une discussion sur https://github.com/LeBlueyy/BlueTools/issues.

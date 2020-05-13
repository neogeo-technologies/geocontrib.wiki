Idées d'évolutions :
* Configuration de l'application :
  * Pouvoir adapter les pages Mentions légales et Aide de chaque instance de GéoContrib
  * Pouvoir changer certains paramètres de l'application via l'interface d'administration : titre, sous-titre, logo de l'application
  * Pouvoir configurer un grand logo et un petit logo
* Droits des utilisateurs
  * Permettre à des internautes anonymes de saisir des signalements
  * Rendre plus légère l'interface de gestion des droits
  * Trier la liste des utilisateur de la page de gestion des droits par ordre alphabétique
  * Interface permettant à un utilisateur de demander aux administrateurs de changer ses droits sur des projets
  * plugin geOrchestra : association automatique d'utilisateurs à un projet via leur appartenance à un rôle LDAP
* Ergonomie :
  * Permettre aux utilisateurs de changer de fond de carte directement dans l'interface carto de consultation ou de contribution
  * Donner plus de place à l'interface cartographique
  * Ne pas être obligé de revenir à la page d'accueil d'un projet pour saisir un nouveau signalement
  * Lorsqu'on applique un nouveau filtre sur la liste des signalements, rester sur la liste plutôt que d'aller sur la carte
  * Outil de géolocalisation de localités dans les interfaces cartographiques
  * Mieux distinguer le titre des types de signalement et le titre d'un signalement
* Exploitation des données :
  * Rendre accessibles certaines fonctions via une API
  * Faciliter la création de vues sur les signalements de projets (dans l'objectif de les publier via des services WMS et WFS en consultation)
* Modèle de données d'un type de signalement
  * Autoriser la modification d'un modèle de données de type de signalement si aucun signalement en cours
  * Créer un type de signalements à partir d'un jeu de données (un fichier GeoJSOn par exemple)
  * Intégrer de nouveaux types de champs (qui pourraient intégrer des contrôles de syntaxe ou l'exploitation d'API externes)
* Autoriser les relations entre signalements de différents types
<p align="center"><img src="assets/banner.svg" width="100%" alt="Thim Core Advanced"></p>

<p align="center"><a href="https://github.com/ThimDev/Thim-Core-Advanced/releases/latest/download/ThimCoreAdvanced.dll"><img src="assets/download.svg" height="56" alt="Télécharger ThimCoreAdvanced.dll"></a></p>

Thim Core Advanced est un plugin serveur pour Nova-Life Amboise. Il regroupe les outils de gestion courante du serveur et ajoute des modules de surveillance liés à l'économie, aux inventaires et au temps de jeu.

Le plugin fonctionne avec une clé de licence valide. Sans activation, les modules restent désactivés.

<p align="center"><img src="assets/features.svg" width="100%" alt="Fonctionnalités"></p>

## Commandes principales

Le préfixe `core` est utilisé par défaut et peut être modifié dans la configuration.

| Commande | Fonction |
| --- | --- |
| `/core panel` | Ouvrir le panneau de gestion |
| `/core admin` | Ouvrir le panneau d'administration |
| `/core annonce <message>` | Diffuser une annonce |
| `/core clearlag` | Lancer un nettoyage immédiat |
| `/core restart [secondes] [raison]` | Programmer un redémarrage |
| `/core maintenance on\|off [raison]` | Gérer le mode maintenance |
| `/core stats` | Afficher les statistiques |
| `/core heure <0-23>` | Régler l'heure de référence |
| `/core meteo <type>` | Appliquer une météo |
| `/core reload` | Recharger la configuration |
| `/core aide` | Afficher l'aide des commandes |
| `/pub [message]` | Publier une annonce d'entreprise |
| `/sondage` | Créer et gérer un sondage |
| `/vote [numéro]` | Participer au sondage actif |
| `/event` | Créer et gérer un événement |
| `/uptime` | Afficher le temps de fonctionnement |
| `/serverinfo` | Afficher l'état du serveur |

## Gestion de la licence

Les commandes suivantes doivent être exécutées depuis la console du serveur :

```text
coreadv.license.add <cle>
coreadv.license.remove <cle>
coreadv.license.list
```

Une clé ne doit jamais être publiée dans un dépôt, une capture d'écran ou un rapport de problème.

## Modules avancés

### Surveillance de l'argent

Le plugin compare l'évolution de la fortune des joueurs et signale les variations dépassant les seuils configurés. Une déconnexion automatique peut être activée. Le système détecte et signale les variations, mais ne modifie pas directement l'argent du joueur.

### Surveillance des inventaires

Les changements inhabituels dans les inventaires peuvent être enregistrés et signalés au staff selon les limites définies dans la configuration.

### Suivi de l'économie

Le plugin conserve des statistiques sur l'argent en circulation, permet d'identifier les personnages les plus fortunés et peut signaler une hausse anormale de l'économie globale.

### Temps de jeu

Le temps passé en jeu est enregistré par personnage. Une récompense de fidélité peut être configurée.

## Installation

1. Arrête le serveur.
2. Place `ThimCoreAdvanced.dll` dans le dossier `Plugins`.
3. Redémarre le serveur.

La procédure complète est dans [INSTALLATION.md](INSTALLATION.md).

## Compatibilité

- Nova-Life Amboise
- Plugin serveur autonome, aucune dépendance

## Distribution

La DLL compilée est disponible dans les [Releases](../../releases). Le code source n'est pas publié.

---

<p align="center"><sub>Créé &amp; imaginé par Thimoute · Propulsé par CookYourServ · <a href="https://discord.gg/8DG7AsMDC">Support Discord</a></sub></p>

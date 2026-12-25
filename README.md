<div align="center">

# $\color{#7CC8FF}{\textsf{\Huge Thim Core Advanced}}$

**Le plugin de gestion de serveur Nova-Life, avec un suivi de l'économie.**

[**Télécharger ThimCoreAdvanced.dll**](https://github.com/ThimDev/Thim-Core-Advanced/releases/latest/download/ThimCoreAdvanced.dll) &nbsp;·&nbsp; [Installation](INSTALLATION.md) &nbsp;·&nbsp; [Support](https://discord.gg/4T2pZX9kYu)

</div>

---

J'ai regroupé ici les annonces, la météo, les redémarrages, les événements et la modération.
La version $\color{#7CC8FF}{\textsf{Advanced}}$ ajoute un suivi de **l'argent** et des **inventaires** des joueurs.

> [!IMPORTANT]
> Il faut une **clé de licence**. Sans elle, aucun module ne démarre.

## $\color{#7CC8FF}{\textsf{Fonctionnalités}}$

**Gestion du serveur**
- Annonces, messages d'accueil et rotations automatiques
- Jour, nuit et météo réglables
- Redémarrages programmés, mode maintenance, nettoyage anti-lag
- Événements, sondages et votes
- Modération du chat, joueurs inactifs, limite de connexions
- Logs envoyés sur **Discord**

**Suivi** $\color{#7CC8FF}{\textsf{Advanced}}$
- $\color{#F5C542}{\textsf{Argent}}$ : le staff est prévenu quand un joueur gagne trop d'un coup
- $\color{#F5C542}{\textsf{Inventaires}}$ : les gros changements sont notés
- $\color{#F5C542}{\textsf{Économie}}$ : argent en circulation, classement des plus riches
- $\color{#F5C542}{\textsf{Temps de jeu}}$ : compté par personnage, récompense possible

## $\color{#7CC8FF}{\textsf{Commandes}}$

| Commande | Rôle |
| --- | --- |
| `/core panel` | Panneau de gestion |
| `/core admin` | Ouvre l'administration |
| `/core annonce <message>` | Envoie une annonce |
| `/core restart [secondes] [raison]` | Programme un redémarrage |
| `/core maintenance on\|off` | Active ou coupe la maintenance |
| `/core clearlag` | Nettoie le sol tout de suite |
| `/event` · `/sondage` · `/vote` | Événements et sondages |

<details>
<summary><b>Toutes les commandes</b></summary>

| Commande | Rôle |
| --- | --- |
| `/core stats` | Statistiques du serveur |
| `/core heure <0-23>` | Règle l'heure |
| `/core meteo <type>` | Change la météo |
| `/core reload` | Recharge la configuration |
| `/core aide` | Aide des commandes |
| `/pub [message]` | Annonce d'entreprise |
| `/uptime` | Temps de fonctionnement |
| `/serverinfo` | État du serveur |

Le préfixe `core` se change dans la configuration.
</details>

## $\color{#7CC8FF}{\textsf{Licence}}$

Depuis la **console du serveur** :

```text
coreadv.license.add <cle>
coreadv.license.list
coreadv.license.remove <cle>
```

> [!CAUTION]
> Ne partage pas ta clé, même sur une capture d'écran.

## $\color{#7CC8FF}{\textsf{Installation}}$

1. Arrête le serveur.
2. Mets `ThimCoreAdvanced.dll` dans `Plugins`.
3. Redémarre.
4. Ajoute ta clé avec `coreadv.license.add`.

Détails dans [INSTALLATION.md](INSTALLATION.md).

---

<div align="center">

<sub>Créé &amp; imaginé par **Thimoute** · Propulsé par **CookYourServ**</sub>

</div>

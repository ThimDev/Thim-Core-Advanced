<div align="center">

# $\color{#7CC8FF}{\textsf{\Huge Thim Core Advanced}}$

**Tout ton serveur Nova-Life dans un seul plugin, avec la surveillance de l'économie en plus.**

[**Télécharger ThimCoreAdvanced.dll**](https://github.com/ThimDev/Thim-Core-Advanced/releases/latest/download/ThimCoreAdvanced.dll) &nbsp;·&nbsp; [Installation](INSTALLATION.md) &nbsp;·&nbsp; [Support](https://discord.gg/8DG7AsMDC)

</div>

---

Une dizaine de plugins remplacés par un seul : annonces, météo, redémarrages, événements, modération.
Et par-dessus, $\color{#7CC8FF}{\textsf{Advanced}}$ garde un œil sur **l'argent**, **les inventaires** et **l'économie** de ton serveur.

> [!IMPORTANT]
> Le plugin demande une **clé de licence**. Sans clé, les modules restent éteints.

## $\color{#7CC8FF}{\textsf{Ce qu'il fait}}$

**Le quotidien du serveur**
- Annonces, messages d'accueil et rotations automatiques
- Jour, nuit et météo réglables
- Redémarrages programmés, mode maintenance, nettoyage anti-lag
- Événements, sondages et votes
- Modération du chat, joueurs inactifs, limite de connexions
- Tout remonte sur **Discord**

**La surveillance** $\color{#7CC8FF}{\textsf{Advanced}}$
- $\color{#F5C542}{\textsf{Argent}}$ : une fortune qui grimpe d'un coup est signalée au staff
- $\color{#F5C542}{\textsf{Inventaires}}$ : les changements anormaux sont enregistrés
- $\color{#F5C542}{\textsf{Économie}}$ : argent en circulation et joueurs les plus riches
- $\color{#F5C542}{\textsf{Temps de jeu}}$ : suivi par personnage, avec une récompense de fidélité

## $\color{#7CC8FF}{\textsf{Commandes}}$

| Commande | Ce que ça fait |
| --- | --- |
| `/core panel` | Ouvre le panneau de gestion |
| `/core admin` | Ouvre l'administration |
| `/core annonce <message>` | Envoie une annonce |
| `/core restart [secondes] [raison]` | Programme un redémarrage |
| `/core maintenance on\|off` | Active ou coupe la maintenance |
| `/core clearlag` | Nettoie le sol tout de suite |
| `/event` · `/sondage` · `/vote` | Événements et sondages |

<details>
<summary><b>Toutes les commandes</b></summary>

| Commande | Ce que ça fait |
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
> Ne publie jamais ta clé : ni dans un dépôt, ni sur une capture, ni dans un ticket.

## $\color{#7CC8FF}{\textsf{Installation}}$

1. Arrête le serveur.
2. Glisse `ThimCoreAdvanced.dll` dans le dossier `Plugins`.
3. Relance.
4. Active ta clé avec `coreadv.license.add`.

Le guide complet est dans [INSTALLATION.md](INSTALLATION.md).

---

<div align="center">

<sub>Créé &amp; imaginé par **Thimoute** · Propulsé par **CookYourServ**</sub>

</div>

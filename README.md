<h1 align="center">🔭 LbcVeille</h1>

<p align="center">
  <b>Une veille d'annonces leboncoin qui travaille en arrière-plan, pour vous.</b><br>
  Recherches priorisées, budget de requêtes intelligent, cartes, fiches détaillées et mises à jour automatiques,<br>
  entièrement en local, sur Windows, Debian et Ubuntu.
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Flask" src="https://img.shields.io/badge/Flask-3.x-000000?style=for-the-badge&logo=flask&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-WAL-003B57?style=for-the-badge&logo=sqlite&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
  <img alt="HTML5 et CSS" src="https://img.shields.io/badge/HTML5-CSS-E34F26?style=for-the-badge&logo=html5&logoColor=white">
  <img alt="Leaflet" src="https://img.shields.io/badge/Leaflet-1.9-199900?style=for-the-badge&logo=leaflet&logoColor=white">
  <img alt="OpenStreetMap" src="https://img.shields.io/badge/OpenStreetMap-cartes-7EBC6F?style=for-the-badge&logo=openstreetmap&logoColor=white">
</p>
<p align="center">
  <img alt="PyInstaller" src="https://img.shields.io/badge/PyInstaller-ex%C3%A9cutable-2C6FBB?style=for-the-badge">
  <img alt="Inno Setup" src="https://img.shields.io/badge/Inno_Setup-installeur-4D4D4D?style=for-the-badge">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">
  <img alt="pytest" src="https://img.shields.io/badge/pytest-53_tests-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%2F11-0078D4?style=for-the-badge">
  <img alt="Debian" src="https://img.shields.io/badge/Debian-12%2B-A81D33?style=for-the-badge&logo=debian&logoColor=white">
  <img alt="Ubuntu" src="https://img.shields.io/badge/Ubuntu-22.04%2B-E95420?style=for-the-badge&logo=ubuntu&logoColor=white">
  <img alt="systemd" src="https://img.shields.io/badge/systemd-service_utilisateur-30D475?style=for-the-badge&logo=linux&logoColor=white">
</p>
<p align="center">
  <a href="https://github.com/xaviersanc/lbc-veille-releases/releases/latest"><img alt="Dernière version" src="https://img.shields.io/github/v/release/xaviersanc/lbc-veille-releases?style=for-the-badge&color=ff6e14&label=version"></a>
  <img alt="Téléchargements" src="https://img.shields.io/github/downloads/xaviersanc/lbc-veille-releases/total?style=for-the-badge&color=1a9d5c&label=t%C3%A9l%C3%A9chargements">
</p>

<p align="center">
  <img src="docs/screenshots/01-tableau-de-bord.png" width="900" alt="Tableau de bord LbcVeille : recherches, importance en pourcentage et répartition du budget de requêtes">
</p>

---

## ✨ L'essentiel

| | |
|---|---|
| 🕵️ **Veille continue** | Un service discret démarre avec l'ordinateur et surveille vos recherches, fenêtre fermée. |
| ⚖️ **Priorités en pourcentage** | Chaque recherche a une importance ; le budget de requêtes (limité pour éviter le blocage) est réparti en conséquence. |
| 🐢🚀 **Rythme au choix** | *Lent mais sûr*, *Moyen*, *Rapide mais risqué* ou *Personnalisé*. Le rythme ralentit tout seul en cas de blocage. |
| 🗺️ **Cartes de France** | Toutes les annonces géolocalisées, regroupées par zone, par recherche ou globalement. |
| 🧾 **Fiches détaillées** | Photos, prix, caractéristiques, description, position : tout ce qu'il faut pour décider sans quitter l'application. |
| 🔔 **Nouveautés repérées** | Les annonces apparues depuis votre dernière visite sont signalées. |
| 📤 **Import / export JSON** | Sauvegarde et partage des recherches, avec ou sans leurs résultats. |
| 📜 **Journal intégré** | Chaque requête, blocage, réglage et mise à jour est consigné et consultable (filtres, téléchargement). |
| 🔄 **Mises à jour intégrées** | Vérification quotidienne, téléchargement contrôlé par empreinte SHA-256, installation en un clic. |

## 🖼️ L'application en images

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/03-recherche.jpg" alt="Détail d'une recherche : carte et annonces"><br><sub><b>Détail d'une recherche</b> — carte de France avec regroupement des annonces, et liste des résultats.</sub></td>
    <td width="50%"><img src="docs/screenshots/02-carte-globale.jpg" alt="Carte globale de toutes les recherches"><br><sub><b>Carte globale</b> — toutes les recherches sur une seule carte, nouveautés signalées.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/04-fiche-annonce.jpg" alt="Fiche détaillée d'une annonce"><br><sub><b>Fiche annonce</b> — galerie photo, caractéristiques, description et localisation.</sub></td>
    <td width="50%"><img src="docs/screenshots/05-creer-une-recherche.png" alt="Formulaire de création d'une recherche"><br><sub><b>Création d'une recherche</b> — mots-clés, catégorie, prix, vendeur, lieux (villes avec rayon, départements, régions) et importance.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/06-reglages.png" alt="Réglages : rythme des requêtes, démarrage automatique, import/export, mises à jour"><br><sub><b>Réglages</b> — rythme des requêtes, veille en arrière-plan, import/export JSON, mises à jour.</sub></td>
    <td width="50%"><img src="docs/screenshots/07-journal.png" alt="Journal de la veille"><br><sub><b>Journal</b> — ici, une mise à jour réelle : vérification, téléchargement, contrôle SHA-256, redémarrage du service.</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/screenshots/08-mise-a-jour.png" alt="Bannière de mise à jour disponible"><br><sub><b>Mise à jour</b> — la bannière apparaît dès qu'une nouvelle version est publiée.</sub></td>
  </tr>
</table>

<sub>Captures réalisées avec des annonces réelles : les photos et les textes appartiennent à leurs auteurs.</sub>

## 🧠 Sous le capot

```mermaid
flowchart LR
  subgraph PC["Poste de l'utilisateur"]
    T["Tâche planifiée Windows<br/>ou service systemd"] --> S
    subgraph S["Processus LbcVeille (instance unique)"]
      W["Boucle de veille<br/>budget · priorités · recul"]
      A["API Flask<br/>127.0.0.1"]
      U["Vérificateur de<br/>mises à jour"]
    end
    W --> DB[("SQLite")]
    A --> DB
    UI["Interface web<br/>fenêtre ou navigateur"] --> A
  end
  W -- "requêtes limitées" --> LBC(["leboncoin"])
  U -- "API publique" --> GH(["GitHub Releases"])
```

### Ordonnancement équitable sous contrainte

leboncoin bloque les clients trop bavards : le nombre de requêtes par heure est donc un **budget** à répartir. À chaque
tour, la veille interroge la recherche qui est **le plus en retard sur sa part** :

```
retard(recherche) = poids / Σ poids × (requêtes faites + 1) − requêtes faites par la recherche
```

Une recherche neuve passe en premier, une demande manuelle passe devant. Après un blocage, le rythme est divisé par
deux (jusqu'à ×8) avec une pause, puis remonte progressivement à chaque succès.

### Compétences mises en œuvre

| Domaine | Réalisation |
|---|---|
| **Concurrence et fiabilité** | Thread de veille, verrou d'instance inter-processus (une seule veille par poste, relais automatique si la première s'arrête), liaison exclusive du port pour empêcher le doublement du rythme de requêtes. |
| **Algorithmique** | Ordonnancement proportionnel par retard, recul exponentiel plafonné, normalisation des poids. |
| **Back-end** | API REST Flask, validation stricte des entrées, SQLite en mode WAL, import/export versionné et tolérant (un fichier partiellement invalide n'empêche pas le reste). |
| **Front-end** | Interface en JavaScript natif (sans framework), cartes Leaflet avec regroupement, rafraîchissement sans perte de saisie, bannière de mise à jour avec suivi de progression. |
| **Packaging multi-plateforme** | Exécutable PyInstaller, installeur Inno Setup (Windows, sans droits administrateur), paquet `.deb` (Debian/Ubuntu), tâche planifiée Windows, service systemd utilisateur. |
| **CI/CD** | GitHub Actions : tests, construction, installation silencieuse et mise à jour par-dessus un service en cours (Windows), installation du `.deb` dans des conteneurs Debian 12 et Ubuntu 22.04/24.04. |
| **Mises à jour sûres** | Adresse de téléchargement limitée au dépôt d'installeurs, taille et empreinte SHA-256 vérifiées, refus sans empreinte, installeur lancé hors du processus puis redémarrage du service. |
| **Sécurité et confidentialité** | Serveur lié à `127.0.0.1`, liens `https` seulement, identifiants de proxy masqués dans le journal, aucune donnée personnelle envoyée lors de la vérification des mises à jour, aucune coordonnée de vendeur collectée. |
| **Qualité** | 53 tests automatisés (ordonnancement, validation, API, import/export, journal, concurrence, mises à jour avec serveur de test local), journalisation de chaque action. |

## 📦 Installation

Téléchargez le dernier installeur depuis la page des [**versions**](https://github.com/xaviersanc/lbc-veille-releases/releases/latest) :

- **Windows 10/11** : `LbcVeille-Setup-x.y.z.exe`, installation pour l'utilisateur, sans droits administrateur.
  Windows SmartScreen peut afficher un avertissement (l'installeur n'est pas signé numériquement) : *Informations
  complémentaires* puis *Exécuter quand même*.
- **Debian 12+ / Ubuntu 22.04+** :
  ```bash
  sudo apt install ./lbcveille_x.y.z_amd64.deb     # puis lancer « LbcVeille » depuis le menu, ou : lbcveille
  ```

Au premier lancement, l'application propose d'installer la veille en arrière-plan (tâche planifiée sous Windows,
service systemd utilisateur sous Linux). Elle se désinstalle à tout moment depuis **Réglages**.

> « H24 » suppose un ordinateur allumé et non en veille.

## 🔄 Mises à jour

Une fois par jour (désactivable), LbcVeille consulte la dernière version publiée ici. Une bannière apparaît sur le
tableau de bord ; sous Windows, **Mettre à jour maintenant** télécharge l'installeur, le vérifie, arrête la veille,
installe en silencieux et la redémarre. Sous Debian/Ubuntu, le paquet est téléchargé et vérifié, puis la commande
`sudo apt install` est affichée (l'installation demande les droits administrateur).

## ⚠️ Limites et responsabilité

- Le client [`lbc`](https://github.com/etienne-hd/lbc) n'est pas une API officielle : leboncoin peut le bloquer ou
  changer son fonctionnement. Les conditions d'utilisation de leboncoin restreignent l'accès automatisé : usage
  personnel, rythme modéré, à vos risques.
- Seules les informations publiques d'une annonce sont lues. Les coordonnées de vendeurs ne sont **pas** récupérées.
- L'interface est locale (`127.0.0.1`) ; seules les cartes (OpenStreetMap), la recherche de ville
  (api-adresse.data.gouv.fr) et les photos (leboncoin) passent par Internet depuis le navigateur.

<p align="center"><sub>LbcVeille · Python · Flask · SQLite · Leaflet</sub></p>

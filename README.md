# Qui est-ce ?

Version numérique en français du jeu de société *Qui est-ce ?*, développée en équipe comme projet de programmation en Licence 2 Informatique à l'Université de Montpellier.

Le principe : trouver le personnage mystère en posant uniquement des questions auxquelles on répond par oui ou par non. Chaque réponse élimine les personnages qui ne correspondent pas, jusqu'à ce qu'il n'en reste qu'un.

C'est une application de bureau construite avec React et Electron. Elle propose trois modes de jeu, un générateur pour créer ses propres plateaux à partir d'images, et la sauvegarde des parties.

## Aperçu

### Menu principal

Le menu donne accès aux trois modes de jeu, au générateur et à une explication des règles.

![Menu principal](./RAPPORT/Home_Page.png)

### Mode facile

Le joueur choisit un attribut (genre, cheveux, lunettes, chapeau, poils faciaux...) et une valeur. Le jeu élimine automatiquement les personnages qui ne correspondent pas à la réponse. La partie peut être sauvegardée et reprise plus tard.

![Mode facile](./RAPPORT/jeubasique.png)

### Mode difficile (contre la montre)

Avant de commencer, le joueur fixe le temps dont il dispose, en secondes.

![Choix du minuteur](./RAPPORT/timer1.png)

Un compte à rebours s'affiche ensuite pendant toute la partie. Si le temps est écoulé avant d'avoir trouvé le personnage, la partie est perdue.

![Mode difficile](./RAPPORT/Timer2.png)

### Mode contre l'IA

Le joueur et la machine cherchent chacun le personnage de l'autre, tour à tour. Le compteur de personnages éliminés de chaque côté permet de suivre qui est le plus proche de la victoire.

![Partie contre l'IA](./RAPPORT/Jeu_AI.png)

La machine choisit ses questions parmi les attributs disponibles et filtre les personnages selon les réponses. Pour éviter les questions inutiles, un petit algorithme vérifie avant chaque question qu'elle peut encore éliminer des personnages. Si une question n'a qu'une seule réponse possible, la machine en pose une autre.

![Fonctionnement de l'IA](./RAPPORT/diagram.png)

### Générateur de plateau

Le générateur permet de jouer avec ses propres personnages : on choisit un dossier d'images sur son ordinateur, on fixe le nombre de personnages, puis on ajoute autant d'attributs que l'on veut. Un bouton de réinitialisation permet de revenir au plateau d'origine.

![Générateur](./RAPPORT/Generator.png)

## Choix techniques

- **React** (hooks `useState` et `useEffect`) pour l'interface et l'état de la partie.
- **Electron** pour en faire une application de bureau. Ce choix est venu d'un problème concret : une page web servie en local n'a pas accès aux fichiers de l'utilisateur, ce qui rendait le générateur impossible. Avec Electron, le jeu peut ouvrir une fenêtre de sélection de dossier et copier les images (`.png`, `.jpg`, `.jpeg`) dans l'application.
- **Fichiers JSON** pour décrire les personnages et leurs attributs, ce qui permet au générateur de créer de nouveaux plateaux sans toucher au code.
- **LocalStorage** pour sauvegarder les parties et pour le minuteur : React ne permettait pas toujours de mettre à jour l'état et de l'afficher immédiatement, donc le minuteur enregistre le temps restant chaque seconde et le relit après chaque question.
- **Bootstrap**, **CSS** et **react-countdown** pour le design et le compte à rebours.
- **Vite** pour le développement et la compilation.

Le rapport complet (en français) est disponible ici : [RAPPORT/Le_rapport.pdf](./RAPPORT/Le_rapport.pdf).

## Installation et lancement

### Prérequis

- Linux ou macOS
- Node.js (version récente)

### 1. Cloner le projet

```bash
git clone https://github.com/SateaMall/Qui-Est-Ce.git
cd Qui-Est-Ce/src
```

Le code de l'application se trouve dans le dossier `src`, c'est là qu'il faut lancer les commandes suivantes.

### 2. Installer les dépendances

```bash
npm i
```

### 3. Lancer le jeu

```bash
npm run dev
```

La fenêtre du jeu s'ouvre automatiquement.

### 4. (Optionnel) Créer une application installable

```bash
npm run build
```

### Tester le générateur

1. Le dossier `GEN-TEST` à la racine du projet contient un jeu d'images pour essayer le générateur (`GEN-TEST/animaux`).
2. Dans le menu, ouvrez **Générateur**, puis **Choisir des images** et sélectionnez ce dossier.
3. Ajoutez autant d'attributs que vous le souhaitez, puis validez la configuration.
4. Le bouton **Reset game** remet les images et les attributs par défaut.

## Auteurs

Projet réalisé par Mohamad Satea Almallouhi, Gurgun Dayioglu, Mariem El Gargouri et Hiba Karame.

Ma contribution : le design de toute l'interface (CSS) et le mode difficile avec son minuteur.

## Licence

MIT

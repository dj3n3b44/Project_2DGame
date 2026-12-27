# 🎮 Sugar Rush – Jeu 2D

Jeu 2D en Java et JavaFX, réalisé en équipe dans le cadre du BUT Informatique à l’IUT de Montreuil.

## 🛠 Fonctions principales
- Déplacement et saut du joueur, avec personnages animés
- Gestion des ennemis, des projectiles et des collisions
- Terrain modifiable : casser et poser des blocs
- Inventaire interactif et fabrication d’objets (épée, arc)
- Interface graphique en JavaFX (FXML)

## 🧱 Technologies
- Java 17, JavaFX 17, Maven
- Architecture MVC : packages `Modele`, `Vue` et `Controleur`

## 🚀 Lancer le jeu
Prérequis : un JDK 17 ou plus récent.

### Avec IntelliJ IDEA
1. Cloner le dépôt.
2. Ouvrir le dossier `code` comme projet Maven.
3. Exécuter la classe `universite_paris8.iut.wad.sae_dev.Main`.

### Avec Maven
Maven doit être installé.

```bash
git clone https://github.com/dj3n3b44/Project_2DGame.git
cd Project_2DGame/code
mvn javafx:run
```

## ⌨️ Commandes
| Action | Commande |
|---|---|
| Aller à gauche / à droite | `Q` / `D` |
| Sauter | `Z` |
| Utiliser l’objet sélectionné | `F` |
| Sélectionner un objet | Clic sur une case de l’inventaire |
| Utiliser un outil sur un bloc | Clic gauche |
| Poser un bloc | Clic droit |

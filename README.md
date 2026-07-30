# 🎮 Infinite Jumper

Un jeu d'arcade en 2D développé en Python avec **Pygame**. Ce projet a été réalisé dans le cadre de la formation à **CentraleSupélec**.

---

## 📸 Aperçu du jeu
> [Gameplay](assets/Gameplay.png)

---

## ✨ Fonctionnalités
* **Gameplay dynamique :** Génération infinie de plateformes.
* **Système de Score & Bonus :** Pièces à récolter et boucliers de protection.
* **Ennemis & Obstacles :** Gestion des collisions et niveaux de difficulté progressifs.
* **Menu principal & Sons :** Interface complète avec effets sonores et musique de fond.

---

## 📝 Description du Jeu

Le joueur contrôle un personnage qui doit grimper de plateforme en plateforme tout en évitant les ennemis, en collectant des pièces et en utilisant des power-ups pour survivre le plus longtemps possible.

Le niveau défile progressivement vers le bas :
* ⚠️ **Chute :** Si le joueur tombe en bas de l'écran $\rightarrow$ **Game Over**.
* 🔄 **Génération infinie :** Les plateformes sont générées et recyclées en continu.
* 👾 **Ennemis :** Des monstres se déplacent sur certaines plateformes.
* 🪙 **Bonus :** Des pièces et des boucliers apparaissent au cours de la partie.

---

## 🏆 Système de Score & Difficulté

Le score repose sur deux mécanismes principaux :
1. **Progression verticale & survie :** Dès que le défilement commence, le score augmente automatiquement en continu. Plus le joueur survit, plus le score monte.
2. **Collecte de pièces :** Chaque pièce ramassée donne un bonus de score supplémentaire via `score.add(amount)`.

L'HUD affiche en temps réel :
* **Score** (survie + pièces)
* **Coins** (nombre de pièces collectées)
* **Speed** (vitesse de défilement, qui accélère au fur et à mesure que le score augmente)

---

## 🛡️ Power-ups

### Le Shield (Bouclier)
* **Apparition :** Le bouclier apparaît parfois au-dessus d'une plateforme sous forme d'icône flottante.
* **Effet :** Quand le joueur le ramasse, un indicateur visuel *"PROTÉGÉ"* s'affiche.
* **Collision :** Lors du prochain contact avec un ennemi, l'ennemi est détruit, le bouclier disparaît et le joueur survit.

*(La structure du code permet d'intégrer facilement d'autres power-ups comme un aimant ou un boost).*

---

## 🕹️ Commandes & Contrôles

* **Déplacement :** Flèches `←` / `→` (avec wrapping horizontal : sortir à droite fait réapparaître à gauche)
* **Sauter :** Touche `ESPACE` ou Flèche `↑` *(Gestion du double saut)*
* **Pause :** Touche `ECHAP` (ESC)
* **Menu Principal :** Boutons `PLAY`, `EXIT` et icône `Mute` pour couper/activer le son.

---

## 🚀 Installation et Lancement

### 1. Prérequis
Assure-toi d'avoir **Python 3.8+** installé sur ton ordinateur.

### 2. Cloner le projet
```bash
git clone [https://github.com/ismailrahhou-alt/Infinite-Jumper.git](https://github.com/ismailrahhou-alt/Infinite-Jumper.git)
cd Infinite-Jumper
3. Installer les dépendances
	pip install -r requirements.txt
4. Lancer le jeu
	python src/Jeu.py



🛠️ Technologies & Librairies
•	Langage : Python 3
•	Moteur 2D : Pygame
•	Gestion de version : Git & GitHub



👤 Auteur
•	Ismail Rahhou 

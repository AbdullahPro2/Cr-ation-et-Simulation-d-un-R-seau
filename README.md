# BIENVENUE SUR SIMULATION D'UN LAN VIRTUELLE

<p align="center">
  <img src="https://github.com/user-attachments/assets/7d16e94a-de34-4da2-ac8b-6fe92e2d71ee" alt="Illustration du projet" width="400">
</p>

<p align="center"><sub>Illustration : Designed by <a href="https://www.freepik.com/author/macrovector">macrovector</a> / <a href="https://www.freepik.com/">Freepik</a></sub></p>

Ce projet a pour objectif de simuler le fonctionnement d’un réseau local (LAN) en langage C, en reproduisant les interactions entre stations et commutateurs (switchs).
L’application lit un fichier de configuration décrivant les équipements et leurs connexions, construit une représentation interne du réseau sous forme de graphe, puis permet de simuler l’envoi de trames Ethernet entre différentes machines.
Les commutateurs apprennent automatiquement les adresses MAC des stations pour gérer la commutation de manière dynamique.
Ce projet a été réalisé pour appliquer les notions de :

Programmation en langage C
Structures de données dynamiques
Concepts fondamentaux des réseaux informatiques

## Technologies utilisées
- **Langage C (ANSI C99)**  
- **Compilation avec GCC**  
- **Gestion dynamique de la mémoire (malloc, free)**  
- **Structures : graphes, tableaux, unions, énumérations**  
- **Lecture/écriture de fichiers (`fopen`, `fgets`, `fclose`)**  
- **Interface console interactive (bibliothèque `<termios>`)**


## Installation et lancement  

### 1. Cloner le projet  
```bash
git clone https://github.com/thomasbarseghian/LAN-Virtuelle.git
cd LAN-Virtuelle
```

### 2. Compiler le projet  
```bash
make
```

Assurez-vous que tous les fichiers `.c` et `.h` sont présents dans le même répertoire.

### 3. Créer un fichier de configuration réseau  
Exemple de fichier `mylan.lan.txt` :  
```
4 3
2;01:45:23:a6:f7:ab;8;1024
1;54:d6:a6:82:c5:23;130.79.80.21
1;c8:69:72:5e:43:af;130.79.80.27
1;77:ac:d6:82:12:23;130.79.80.42
0;1;4
0;2;19
0;3;4
```

### 4. Exécuter le programme  
```bash
./main mylan.lan.txt

== Menu ==

Quelle machine veut envoyer
>  Station MAC : 54:D6:A6:82:C5:01
Station MAC : 54:D6:A6:82:C5:02
Station MAC : 54:D6:A6:82:C5:03
Station MAC : 54:D6:A6:82:C5:04
Station MAC : 54:D6:A6:82:C5:05
Station MAC : 54:D6:A6:82:C5:06
Station MAC : 54:D6:A6:82:C5:07
Station MAC : 54:D6:A6:82:C5:08

À qui vous voulez envoyer
Station MAC : 54:D6:A6:82:C5:02
Station MAC : 54:D6:A6:82:C5:03
Station MAC : 54:D6:A6:82:C5:04
Station MAC : 54:D6:A6:82:C5:05
Station MAC : 54:D6:A6:82:C5:06
Station MAC : 54:D6:A6:82:C5:07
>  Station MAC : 54:D6:A6:82:C5:08
Switch learned MAC 54:D6:A6:82:C5:01 on port 3

Envoi d'une trame de 54:D6:A6:82:C5:01 à 54:D6:A6:82:C5:01
Switch 1 (MAC 01:45:23:A6:F7:02) inspecte la trame...
Switch 0 (MAC 01:45:23:A6:F7:01) inspecte la trame...
Switch learned MAC 54:D6:A6:82:C5:01 on port 0
Switch 2 (MAC 01:45:23:A6:F7:03) inspecte la trame...
Switch learned MAC 54:D6:A6:82:C5:01 on port 0
Switch 6 (MAC 01:45:23:A6:F7:07) inspecte la trame...
Switch learned MAC 54:D6:A6:82:C5:01 on port 0

Machine (MAC: 54d6a682c508) a REÇU la trame !
Trame reçue :
   De     : 54d6a682c501
   Vers   : 54d6a682c508
   Données: Bonjour

Machine (MAC: 54d6a682c508) envoie une ACK à 54d6a682c501
Switch learned MAC 54:D6:A6:82:C5:08 on port 1

Envoi d'une trame de 54:D6:A6:82:C5:08 à 54:D6:A6:82:C5:08
Switch 6 (MAC 01:45:23:A6:F7:07) inspecte la trame...
Switch 2 (MAC 01:45:23:A6:F7:03) inspecte la trame...
Switch 0 (MAC 01:45:23:A6:F7:01) inspecte la trame...
Switch 1 (MAC 01:45:23:A6:F7:02) inspecte la trame...

ACK reçue par 54:D6:A6:82:C5:01 de la part de 54:D6:A6:82:C5:01 : ACK: Message reçu
```

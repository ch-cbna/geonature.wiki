PC de travail : Debian 11 (75x60)

Gestionnaire de fenêtres : KDE (vs. GNOM)

### Vérouiller PC

Ctrl + Alt + L

### Cartes graphiques

Ce PC dispose de deux cartes graphiques : Nvidia et Intel.
La gestion des cartes graphiques se fait dans le Bios.
Par défaut, ce pc tourne en mode "Hybrid graphic", ce qui signifie que les deuxcartes graphiques sont utilisées.

### Pour brancher un écran (port HDMI)

Le mode "Hybrid graphic" ne reconnaît pas le port HDMI. Il faut changer de mode pour pouvoir connecter un écran.

- Se dririger dans le Bios (F12 au démarrage)
- Bios Setup --> Integrated Devices --> Choisir le mode Descrete Graphic qui permettra au PC de ne tourner qu'avec la carte graphique Nvidia


* * *

### Pour mettre des applications dans la barre des tâches

- **Pour les applications de la distribution Linux** :
    Dans la liste des composants graphiques, ajouter l'application aux favoris
    Puis, clic-droit --> Ajouter au tableau de bord
    Puis, clic-droit sur le tableau de bord --> Modifier le tableau de bord --> glisser-déposer
    
- **Pour les applications tierces** :
    Dans le dossier *Applications*, Clic-droit sur une application --> Créer un nouveau --> Lien vers une application
    

### Pour installer des packages

Installer le **.deb** pour intel 86 / int 64 / x64 / am64

### Postman

Pour tester une API avec la méthode HTTP. Permet de tester les URL : POST / DELTE / PUT

### PgModeler

Permet de recréer le MCD d'une BDD

### Element

Chat avec developpeur communauté Geonature
Pour l'installer :

```
deb [signed-by=/usr/share/keyrings/element-io-archive-keyring.gpg] https://packages.element.io/debian/ default main
vi /etc/apt/sources.list.d/element-io.list
apt install element-desktop
```
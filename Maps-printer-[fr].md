# Bienvenue sur le wiki de Maps Printer !

Même si la génération de cartes par atlas et le multipage permettent aujourd'hui dans QGIS de générer plusieurs cartes avec peu de composeurs d'impression dans un seul projet, il n'en reste pas moins que ces options ne sont pas forcément adaptées à tous les projets et qu'on peut souvent se retrouver avec plusieurs composeurs d'impression dans un même projet. Exporter ces mises en page le moment venu peut s'avérer quelque peu pénible, long et répétitif car il faut ouvrir chacun des composeurs pour effectuer l'opération.
Si donc vous êtes de ceux qui gèrent plusieurs mises en page dans leurs projets et cherchent un moyen simple pour interagir avec celles-ci, l'extension Maps Printer pourrait être une solution. Elle offre une façon simple et rapide d'export des cartes au formats PDF ou image (jpg, tif, png, bmp...)

## Comment installer?
Installer l'extension Maps Printer est aussi simple que d'installer n'importe quelle extension de QGIS.
### Depuis l'interface de QGIS
Ouvrez le menu Extension > Gérer/Installer des extensions...

Saisissez dans la barre de recherche les expressions comme _maps_, _impression_, _composeur_

Sélectionnez Maps Printer dans la liste d'extensions filtrées et cliquez sur Installer.
### Depuis le dépôt officiel de QGIS
Maps Printer est disponible sur le [dépôt officiel](http://plugins.qgis.org/plugins/MapsPrinter/) des extensions de QGIS.

Cliquez sur la version de l'extension qui vous intéresse et sur **Download**.

Décompressez le fichier et copiez/collez le sous-dossier MapsPrinter dans le dossier plugin (\.qgis2\python\plugins\) de votre compte utilisateur.

### Depuis le dépôt GitHub
Le code source de Maps Printer est disponible sur [GitHub](https://github.com/DelazJ//MapsPrinter/).

Recherchez la version de l'extension qui vous intéresse parmi les Releases et une fois sélectionnée, téléchargez l'archive correspondante.

Décompressez le fichier, renommez le sous-dossier en MapsPrinter et copiez/collez-le dans le dossier plugin (\.qgis2\python\plugins\) de votre compte utilisateur.

## Utilisation de l'extension Maps Printer
L'installation de l'extension Maps Printer ajoute dans le menu Extension un sous-menu qui contient un bouton pour lancer l'export des composeurs et un bouton pour accéder à l'aide. Une icône est également créée sur la barre d'outils Extensions.  
Une fois que vous avez créé et paramétré vos composeurs d'impression et que vous souhaitez en imprimer certains, cliquez sur l'icône Maps Printer pour lancer l'extension. Une fenêtre s'ouvre.

![La fenêtre Maps Printer](https://github.com/DelazJ/MapsPrinter/blob/CustomProgressDialog/help/image/Interface_fr.png)

### Exporter les composeurs
Maps Printer est une extension développée essentiellement pour faciliter l'export des composeurs vers les formats de fichier pdf ou image (jpg, jpeg, tif, tiff, png, ico...). Au centre de la fenêtre principale de Maps Printer, se trouve la liste des composeurs de votre projet. Si vous créez de nouveaux composeurs, cette liste peut être actualisée à l'aide du bouton **Mettre à jour**. 

Pour exporter vos mises en page, vous devez :

* cocher les composeurs à exporter (soit un par un, soit en faisant une sélection multiple, clic droit, cocher),
* indiquer un dossier de destination,
* choisir le format de fichier à la sortie,
* et cliquer sur "**Exporter**".

### Afficher ou masquer les composeurs
Lorsque vous souhaitez modifier plusieurs composeurs d'impression dans votre projet, il vous faut en ouvrir un, attendre qu'il se charge puis passer au suivant et ainsi de suite. Avec Maps Printer, vous pouvez désormais lancer l'ouverture (ou la fermeture) de plusieurs composeurs en même temps. Sélectionnez dans la liste de composeurs ceux qui vous intéressent (par glisser-déposer, CTRL + clic ou SHIFT + clic) et faites un clic droit. Un menu contextuel vous permet de lancer la commande appropriée.

Extension développée par **Harrissou Sant-anna** (CAUE du Maine-et-Loire)
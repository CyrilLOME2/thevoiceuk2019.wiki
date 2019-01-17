Welcome to the thevoiceuk2019 wiki!

## Obtenir le code source et le gérer via git

Afin de pouvoir laisser travailler plusieurs développeurs ensemble sur le site, on utilise le principe du GitFlow (https://datasift.github.io/gitflow/IntroducingGitFlow.html). Le dépôt distant du code se trouve donc sur ce projet dans GitLab, et le développeur doit le cloner sur un dépôt local pour développer de son côté, puis effectuer des *push* sur le dépôt distant quand ses modifications sont fonctionnelles. On explique donc ci-dessous les outils et la configuration nécessaire pour travailler sur le code.

1. Installer Git en le téléchargeant depuis le site officiel (https://git-scm.com/download/). Lors de l'exécution du wizard d'installation, bien choisir la possibilité d'ajouter git à la variable d'environnement PATH pour pouvoir utiliser les futures commandes nécessaires dans le terminal. Sinon, il faut le rajouter à la variable d'environnement 'PATH' manuellement.

2. Si vous n'en avez pas, générez une clé SSH en exécutant la commande dans le terminal ```ssh-keygen -t rsa -C "your_email@youremail.com"``` en utilisant son adresse e-mail (la partie ```-C "your_email@youremail.com"``` est facultative). Choisir le nom du fichier (ENTREE pour choisir le nom par défaut), entrer un mot de passe (peut être vide, ce qui n'est pas particulièrement grave et fluidifiera vos démarche en cas de pépin par la suite concernant la clé SSH), le confirmer, et la clé SSH est créée dans le dossier ```C:/Users/user/.ssh```. Si, même après avoir ajouté git au 'PATH', la commande de génération de la clé SSH ne fonctionne pas, ouvrir un terminal Git BASH (qui devrait normalement avoir été installé avec Git) et exécuter la commande.

3. Si vous voyez ce fichier, vous avez très probablement un compte GitHub qui possède l'autorisation sur le projet. Il vous faut ajouter votre clé SSH à votre compte GitHub afin que celui-ci reconnaisse votre ordinateur et sache que la clé SSH est autorisée à accéder au projet. Pour cela, allez dans les ```Settings``` de votre compte, dans ```SSH Keys``` et suivez les indications pour ajouter votre toute nouvelle clé SSH.

4. Télécharger SourceTree (https://www.sourcetreeapp.com/) comme interface git enter les dépôts distant et local. Ce logiciel est juste une suggestion, libre à vous de choisir l'interface git que vous voulez, voire simplement d'utiliser le terminal Git BASH (mais attention à pas faire de la merde avec dans ce cas !!). Pour configurer SourceTree, il faut :
  *  Ajouter sa clé SSH à SourceTree dans ```Outils > Ajouter une clé SSH``` et naviguer jusqu'à l'emplacement de votre toute nouvelle clé SSH, puis sélectionner le fichier de clé publique de votre clé SSH (celui avec l'extension ```.pub```).
  *  Il va sûrement falloir redémarrer SourceTree. Le faire au cas-où.
  *  Cliquer sur ```Clone``` et ajouter dans le champs 'Source \ URL' l'URL SSH du projet : ```git@github.com:CyrilLOME2/thevoiceuk2019.git``` trouvable à l'accueil du projet sur GitHub si elle a changé. Choisir le dossier local où vous voulez créer votre repository de projet en local sur votre ordinateur. Normalement, le dépôt distant a été identifié et le bouton 'Cloner' est disponible, cliquer dessus pour terminer la création du dépôt local. En cas de problème, redémarrer SourceTree (le logiciel possède juste quelques bugs pour cette fonctionnalité et est assez capricieux, mais pour le reste, est vraiment utile et ergonomique pour l'utilisation qu'on en ferra)

## Règles de bonnes pratiques du Développeur

**1. Tu feras attention à la branche master et à la version de production.**
On ne fait pas mumuse avec ces deux truc là, sinon on casse le site.

**2. Tu feras de merge-request et des revues de code.**
Même seul s'il n'y a pas d'autre développeur pour faire une revue de code, on relit bien avant de merger une feature à develop et encore plus un release ou une hotfix à master.

**3. Tu documenteras ton code.**
Le code doit être compréhensible par tout autre développeur.

**4. Tu écriras des tests et tu les feras tourner régulièrement.**
On n'a pas fini une fonctionnalité s'il n'y a pas de tests associés. Sans test, on part à la dérive.

**5. [DRY] "Don't Repeat Yourself" (copyright Andrew Pinkham)**
Si vous devez faire copier-coller d'une parcelle de code pour un développement, c'est que le code nécessite un refactoring : créer un méthode qui fait la fonction et appelez là au deux endroits (et pour aller plus loin, ne pas hésiter à faire des classes abstraites, des mixins et des widgets).
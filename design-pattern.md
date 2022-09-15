# singleton : 
1 instance de2 l'application.


# factory : 
Le Factory va vous permettre de beaucoup mieux structurer vos classes. 

Le principe est d'avoir une classe qui va se charger de créer les objets dont on a besoin.

cela simplifie l'instanciation. (de multiple classes filles, ou de types d'objet).

[source vidéo](https://grafikart.fr/tutoriels/factory-570#autoplay)

#### exemple : 
> carFactory -> carTable -> car"Type"


La classe factory contient donc des méthodes **statiques** qui permettent de retourner des instances.


# L'injection de dépendance : 
 (DI pour les intimes) est un design pattern qui permet de solutionner la problématique de **communication entre les classes**.

 [source vidéo : graphikart](https://grafikart.fr/tutoriels/injection-571#autoplay)

La solution à tous nos problème est de passer directement au constructeur l'objet que l'on souhaite utiliser.

Les 2 classes sont donc bien indépendante et c'est au niveau de notre application que l'on va "injecter" nos objets les uns dans les autres.

 Pour nous simplifier la tache on peut alors reprendre le principe des **factory** pour se créer une sorte de conteneur qui va se charger de gérer la dépendance à notre place.
Welcome to the PHP-POO wiki!
Une classe :

     - C'est une pièce de code qui décrit comment on gère/manage un sujet

- Un Objet :

   - On peut créer plusieurs objets à partir de la classe

- Properties :

  - Ce sont les valeurs associées à l'objet, comme la description de l'objet

 - Les Méthodes/Fonctions :

   - c'est des action qui sont effectuées sur un objet, comme changer la couleur.

​

​

- Par exmple une classe : maison 

   - avec un objet : porte 

     - avec les properties : poignet,largeur,longueur 

       - et la méthode : ouvrir qui contient comme consigne mettre la main sur la poignée, tourner la poignée et poussser la porte

         - porte.ouvrir en programation nous ouvrira la porte

           - si on veut une porte automatique on devra juste changer le contenue d'ouvrir et c'est tous

           

           

 - Les mots clés : 

   - Public,Protected et Private sa définie la portée d'utilisation d'une méthode ou d'une properties

     - Exemple : Public function name() { echo"C'est une fonction publique que tous le monde peut réutilisée"}

   - Heritage avec Extends sa veut dire qu'on étend la mère à une sous classe et qu'on peut utiliser ces fonction sauf s'il elle sont private

     - Exemple : class Shape { public function name(){ echo "Sous Classe"}}  

       - class Circle extends Shape {} 

         - $circle = new Circle();

           - $circle->name(); // Sous Classe

   - Implements 

     - Exemple : Redefinir toutes les fonctions qu'il y a dans Shape : class Circle implements Shape { public function name(){echo"I am a circle";} } sa permet d'utiliser les même noms de fonctions pour tous le monde

     

   - Encapsulation/private : par ex un nom est declarer en private et on peut la passer dans la classe pour la fixer ac une  fonction publique

   -  $this fait référence a l'instance en cour 

   - self fait référence au nom de la classe ex si on change de nom de classe sa na pas d'impact sur les fonctions ac self

   - Constante = une variable qui ne va pas bouger s'ecrit "const NOM = "Muzaffer" "

   - Méthode Static : public Static function c'est propre à la classe et pas à chaque instance

   - trait NomDuTrait { Avec la function } pour utiliser un trait on fait use NomDuTrait dans la classe ou use NomDuTrait et on redefinie la function



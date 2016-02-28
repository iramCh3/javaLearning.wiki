## Classe  in Java:-
A class is a blue print from which individual objects are created.
Class contain many objects, methods and variables.
   
A sample of a class is given below:

    Publi class Dog{
      String color;
      Int age;
    Void barking(){
      
     }     
  } 

## Dirrerance Between Local and Class variable:-
Local variables: Variables defined inside methods, constructors or blocks are called local variables. The variable will be declared and initialized within the method and the variable will be destroyed when the method has completed.
Class variables: Class variables are variables declared with in a class, outside any method, with the static keyword.

## Constructors:-
When discussing about classes, one of the most important sub topic would be constructors. Every class has a constructor. If we do not explicitly write a constructor for a class the Java compiler builds a default constructor for that class.
Each time a new object is created, at least one constructor will be invoked. The main rule of constructors is that they should have the same name as the class. A class can have more than one constructor


    Public class  Baby{
       Public Baby(){
        }
      Public Baby(string name){
        }
 
    }

## Types of access modifier
## Access Control Modifiers:-
Java provides a number of access modifiers to set access levels for classes, variables, methods and constructors. 
The four access levels are:
•	Visible to the package, the default. No modifiers are needed.
•	Visible to the class only (private).
•	Visible to the world (public).
•	Visible to the package and all subclasses (protected).

## Non Access Modifiers:-
Java provides a number of non-access modifiers to achieve many other functionality.
•	The static modifier for creating class methods and variables
•	The final modifier for finalizing the implementations of classes, methods, and variables.
•	The abstract modifier for creating abstract classes and methods.

## Getter and Setter:-
the public setX() and getX() methods are the access point of the instance variable of the class.Normally, these are referred as getter and setter. Therefore any class that wants to access the variables should access them through these getter and setter.



Add a using reference.

    using CloneRanger;

## Option 1 - Standard method ##

Create an instance of the Cloner class.

    Cloner cloner = new Cloner();
    
Clone your object.
        
    MyObject myObjectClone = cloner.Clone(myObject);

## Option 2 - Extension method ##

Clone your object.
        
    myObjectClone = myObject.Clone();
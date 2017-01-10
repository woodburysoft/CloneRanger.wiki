Add a using reference.

    using CloneRanger;

## Option 1 ##

Create an instance of the Cloner class.

    Cloner cloner = new Cloner();
    
Clone your object.
        
    MyObject myObjectClone = cloner.Clone(myObject);

## Option 2 ##

Clone your object.
        
    myObjectClone = myObject.Clone();
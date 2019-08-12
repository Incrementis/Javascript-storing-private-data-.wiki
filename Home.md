# Welcome to the Javascript-storing-private-data- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-getOwnPropertyNames-and-Object.keys-/wiki)|
[NEXT PROJECT  :arrow_forward: ](#)
***

In other highlevel programming languages(like C++) [information hiding](https://www.webopedia.com/TERM/I/information_hiding.html) is often a standard possibility.
In javascript information hiding could be done by using [closure](https://github.com/Incrementis/Javascript-closures-fact-one-/wiki).

A class structure seen in the next picture

![ERROR: No image found!](https://github.com/Incrementis/Javascript-storing-private-data-/blob/master/wiki_images/Figure2.png)

could be done as follows:

```javascript
function myClass()
{
    // Private member variable
    var myAttribute = 0;
    
    
    // First method
    this.setAttribute = function(attribute)
    {
        myAttribute = attribute;
    }
    
    // Second method
    this.getAttribute = function()
    {
        return myAttribute;
    }
    
}


// Instance
myInstance = new myClass();

// Outputs 0
console.log(myInstance.getAttribute());

myInstance.setAttribute(42);

// Outputs 42
console.log(myInstance.getAttribute());
```

Because of javascripts closure ability, the variable _**myAttribute**_ in the code snippet should be private.
This means that a direct access to the variable with e.g. _**myInstance.myAttribute**_ should not be possible. 
A self made access to the variable would offer the class methods _**this.setAttribute**_ and _**this.getAttribute**_.

## Content




STILL IN WORK!
# Welcome to the Javascript-storing-private-data- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-getOwnPropertyNames-and-Object.keys-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-mutable-data-and-prototypes-/wiki)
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
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-storing-private-data-/blob/master/wiki_images/Figure1.png)

* Every cup in the picture should be clickable.
* Only one cup should be the right one and left clicking it, would give positive points. The other cups would give negative points if left clicked.
* The riddle offers an option for compensating negative points. The answer would be checked automatically by giving the correct input. 
* Positive points for correct cup would be **50** when left clicked.
* Positive points for riddle would be **30** when answered correctly.
* Negative points for incorrect cups would be **-15** when left clicked.
* Maximal rounds would be 5 when played to the end.
* 🅱️ utton "_RESTART_" should refreshe the page.

To use the project just download the files and execute "**index.html**". Note that all files(folder "**wiki_images**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.
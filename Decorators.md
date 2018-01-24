# Decorators 
Decorators brings a way to modify the generated document post generation. 

## How does Decorators work 
A decorator contains of three main parts 
* Target specifier
* Modifiers/Rules 
* Properties 

### Target specifier
The target specifier is a [jQuery selector](https://api.jquery.com/category/selectors/) to find all places to alter/modify. 
To find all tags with the class System.Title - you need to escape the dot in System.Title with a \. like System\.Title


### Modifiers/Rules
Modifiers/Rules can be conditional -  Modifiers/Rules can be of 2 kinds 
* CSS - Sets the style of the selected element 
* Content - sets /replaces the content of the selected element


### Properties 
Properties is a way to make the decorator easier to use by extracting key settings into properties, instead of having it "hard coded" in the decorator rules. The end user can change the values of the properties at runtime.
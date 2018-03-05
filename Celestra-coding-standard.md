        ___  ____  __    ____  ___  ____  ____    __     
       / __)( ___)(  )  ( ___)/ __)(_  _)(  _ \  /__\    
      ( (__  )__)  )(__  )__) \__ \  )(   )   / /(__)\   
       \___)(____)(____)(____)(___/ (__) (_)\_)(__)(__)  
    

# Celestra coding standard

***

## Common

* No prototype modification, except the polyfills.
* Use 2 spaces instead of tabs.
* Use semicolons (;) after every statements.
* Remove the line ending whitespaces.
* Use single space after the IFs, LOOPs, etc.
* Use single space before and after the operators.

    `if (x < 10) { str = "smaller"; }`
    

* No basic indentation in the JS closure functions.

      (function(window,document){     
          
      var Celestra={};   
       
      if (typeof window !== "undefined") {
        window.Celestra = Celestra;
      }
    
      }(window,document));
    

***

## Apostrophes

* Use double apostrophes (") instead of simple apostrophes (') in the JS code.

    `e("ERROR(" + error.code + "): " + error.message);`

* Use simple apostrophes (') in the HTML code at the object events.

    `<button onclick='var forEach2 = toFunction([].forEach, "argument2");'>Try</button>`

* Use double apostrophes (") in the HTML code in any other cases.

    `<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1"/>`
  
***

## Function declarations

* Add space after the function name in the library.
* Add space between the function parameters.

    `function qsa (s, c) { ... }`

***

## Function calls
  
* No space after the function name at the function calling.
* Add space between the function parameters.

    `getCurrentPosition(s, getE);`

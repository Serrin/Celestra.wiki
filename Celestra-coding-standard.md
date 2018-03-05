
# Celestra coding standard

***

## Common

1. No prototype modification, except the polyfills.
2. Use 2 spaces instead of tabs.
3. Use semicolons (;) after every statements.
4. Remove the line ending whitespaces.
5. Use single space after the IFs, LOOPs, etc.
6. Use single space before and after the operators.

    
    if (x < 10) { str = "smaller"; }
    

7. No basic indentation in the JS closure functions.
    (function(window,document){
    
    var Celestra={};
    
    if (typeof window !== "undefined") {
      window.Celestra = Celestra;
    }

    }(window,document));

***

## Apostrophes

1. Use double apostrophes (") instead of simple apostrophes (') in the JS code.

    e("ERROR(" + error.code + "): " + error.message);

2. Use simple apostrophes (') in the HTML code at the object events.

    <button onclick='var forEach2 = toFunction([].forEach, "argument2");'>Try</button>

3. Use double apostrophes (") in the HTML code in any other cases.

    <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1"/>
  
***

## Function declarations

1. Add space after the function name in the library.
2. Add space between the function parameters.

    function qsa (s, c) { ... }

***

## Function usage
  
1. No space after the function name at the function calling.
2. Add space between the function parameters.

    getCurrentPosition(s, getE);

[ Manual ](https://geogebra.github.io/docs)

[Home](https://www.geogebra.org) [Resources](https://www.geogebra.org/math) [Download](https://www.geogebra.org/download)

### [Manual](../)

  *     * Commands
      * [3D Commands](../commands/3D_Commands/)
      * [Algebra Commands](../commands/Algebra_Commands/)
      * [Chart Commands](../commands/Chart_Commands/)
      * [Conic Commands](../commands/Conic_Commands/)
      * [Discrete Math Commands](../commands/Discrete_Math_Commands/)
      * [Function Commands](../commands/Functions_and_Calculus_Commands/)
      * [Geometry Commands](../commands/Geometry_Commands/)
      * [GeoGebra Commands](../commands/GeoGebra_Commands/)
      * [List Commands](../commands/List_Commands/)
      * [Logic Commands](../commands/Logic_Commands/)
      * [Optimization Commands](../commands/Optimization_Commands/)
      * [Probability Commands](../commands/Probability_Commands/)
      * [Scripting Commands](../commands/Scripting_Commands/)
      * [Spreadsheet Commands](../commands/Spreadsheet_Commands/)
      * [Statistics Commands](../commands/Statistics_Commands/)
      * [Financial Commands](../commands/Financial_Commands/)
      * [Text Commands](../commands/Text_Commands/)
      * [Transformation Commands](../commands/Transformation_Commands/)
      * [Vector and Matrix Commands](../commands/Vector_and_Matrix_Commands/)
      * [CAS Specific Commands](../commands/CAS_Specific_Commands/)
    * Tools
      * [Movement Tools](../tools/Movement_Tools/)
      * [Point Tools](../tools/Point_Tools/)
      * [Line Tools](../tools/Line_Tools/)
      * [Special Line Tools](../tools/Special_Line_Tools/)
      * [Polygon Tools](../tools/Polygon_Tools/)
      * [Circle and Arc Tools](../tools/Circle_and_Arc_Tools/)
      * [Conic Section Tools](../tools/Conic_Section_Tools/)
      * [Measurement Tools](../tools/Measurement_Tools/)
      * [Transformation Tools](../tools/Transformation_Tools/)
      * [Special Object Tools](../tools/Special_Object_Tools/)
      * [Action Object Tools](../tools/Action_Object_Tools/)
      * [General Tools](../tools/General_Tools/)
      * [CAS Tools](../tools/CAS_Tools/)
      * [Spreadsheet Tools](../tools/Spreadsheet_Tools/)
      * [3D Graphics Tools](../tools/3D_Graphics_Tools/)
      * [Custom Tools](../tools/Custom_Tools/)



Manual English

  * [Manual](../../en/)

  * [Reference](../../../reference/en/)




[](../)

  * [Manual](../)
  * [Scripting](./)



English

[Česky](../../cs/Skriptování/) [Deutsch](../../de/Skripting/) [English](./) [Español](../../es/Programación_\(guiones\)/) [Français](../../fr/Script/) [Magyar](../../hu/Szkriptelés/) [Italiano](../../it/Scripting/) [日本語](../../ja/スクリプティング/) [Nederlands](../../nl/Scripting/) [Język polski](../../pl/Skrypty/) [Türkçe](../../tr/Betikleme/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Scripting.adoc)

# Scripting

Script is a sequence of commands, that are executed one after each other.

GeoGebra supports two scripting languages - GGBScript and Javascript. You can enter scripts in the _Scripting_ tab of the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) [Properties Dialog](../Properties_Dialog/) of the object you want to assign a script to.

__ |  The _Properties_ panel needs to be closed for scripts to work.  
---|---  
  
Different objects support different types of scripting; the execution of scripts can be triggered by :

  * clicking a particular object (_OnClick_ tab)

  * updating a particular object (when value or properties of the object are changed) (_OnUpdate_ tab)

  * changing the content of an input box (_OnChange_ tab)

  * when the mouse button is released (or finger is removed from the screen for touch devices) after dragging an object (_On Drag-end_ tab)

  * loading the file (for JavaScript - _Global Javascript_ tab)

  * Javascript listeners (see [the API reference](../../../reference/en/GeoGebra_Apps_API/))




The difference between _OnUpdate_ and _OnChange_ scripting for an input box is that in case the script is entered in the _OnUpdate_ tab, it is executed only when the focus is removed from the input box (by e.g. clicking on a button, clicking in the _Graphics View_ , etc…​), whereas scripting entered in the _OnChange tab_ will be executed as soon as the content of the input box changes, and the focus is still on the input box itself.

__ | 

  * Check this <https://www.geogebra.org/m/bek5uqah> demo of _OnChange_ and _OnUpdate_ scripts for an input box.
  * Check this <https://www.geogebra.org/m/kxgvyqvj> demo of _OnDrag-end_ scripting for a draggable point.

  
---|---  
  
## GGBScript

You can create scripts consisting of GeoGebra commands, as you would use them in the [Input Bar](../Input_Bar/). After triggering the script, every command is executed, in the same order they are written, sequentially.

  * _a_ is an integer-valued [slider](../tools/Slider/) ranging from 1 to 3 (therefore Increment equals 1)

  * type in: `list1 = {"red", "green", "blue"}`

  * in properties of _a_ , set "On Update" script to `SetColor(a, Element(list1, a))`

  * by moving the slider you change its color




**Explanation:** Every time the slider is moved, there an update occurs. So, for every move the script is called and the value of _a_ is used to get one color from the list and change the color of the slider _a_.

__ |  You can use `#` to start a comment  
---|---  
  
__ |  **![Note](../_images/18px-Bulbgraph.png)Hint:** Some commands can only be used for scripting. The list of these command is available in the [Scripting_Commands](../commands/Scripting_Commands/) page.  
---|---  
  
## JavaScript

JavaScript is a programming language used by many Internet technologies. Unlike GeoGebra Script, in Javascript commands don't have to be executed as a simple sequence, but a control flow (`if`, `while`, `for`) can be used. For generic JavaScript you can find a nice tutorial on [developer.mozilla.org](https://developer.mozilla.org/en/JavaScript/Guide). In GeoGebra, you can use special JavaScript methods which allow you to change the construction. These methods belong to ggbApplet object, which means that you call them as `ggbApplet.method_name(parameter,..,parameter)`. For complete list of these methods see [the API reference](../../../reference/en/GeoGebra_Apps_API/).
    
    
    for(var i =0;i<10;i++)
       ggbApplet.evalCommand("A_"+i+"=(random()*10,random()*10)");

This script creates 10 points _A 0_ to _A 9_ at random coordinates.

__ |  Scripting with JavaScript is very versatile, but many tasks can also be achieved using the simpler GeoGebraScript.  
---|---  
  
### Global JavaScript

In the _Global JavaScript_ part of the _Scripting_ tab in the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) _Properties Dialog_ you may define **functions** (not variables) which will be available from the other scripts. You can also define function _ggbOnInit(name, api)_ , which is called automatically once the construction is loaded. The _ggbOnInit_ function can be used for registering some _listeners_ , as shown below.
    
    
    function onAdd(name){
        alert("Object "+name+" was added.");
    }
    
    function ggbOnInit(name, api){
        api.registerAddListener("onAdd");
    }

First we defined function _onAdd_ that given a string shows a message depending on that string. After that, using the _ggbOnInit_ function, we told GeoGebra to call this function whenever a new object is added. Once we reload our construction, function _ggbOnInit_ will be called and since then, when user adds a point named e.g. _A_ , message "Object A was added" will appear.

You can also use _listeners_ for actions like rename, delete and clear construction. A complete list is available in [the API reference](../../../reference/en/GeoGebra_Apps_API/).

__ |  Using any ggbApplet methods in _Global JavaScript_ outside of ggbOnInit will not work as intended since they will be called before the construction is loaded.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

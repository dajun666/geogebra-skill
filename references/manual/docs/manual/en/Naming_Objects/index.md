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
  * [Naming Objects](./)



English

[Česky](../../cs/Pojmenování_objektů/) [Deutsch](../../de/Objekte_benennen/) [English](./) [Español](../../es/Nombres_de_objetos/) [Français](../../fr/Appellation_des_objets/) [Magyar](../../hu/Objektumok_elnevezése/) [Italiano](../../it/Assegnare_un_nome_agli_oggetti/) [日本語](../../ja/オブジェクトに名前をつける/) [Nederlands](../../nl/Objecten_benoemen/) [Język polski](../../pl/Nazywanie_Obiektów/) [Türkçe](../../tr/Nesneleri_Adlandırma/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Naming_Objects.adoc)

# Naming Objects

You can assign a certain name to an object when you create it using the [Input Bar](../Input_Bar/):

  * [Points](../Points_and_Vectors/): In GeoGebra, points are always named using upper case letters. Just type in the name (e.g. A, P) and an equal sign in front of the coordinates or commands.




`C = (2, 4)`, ` P = (1; 180°)`

  * [Vectors](../Points_and_Vectors/): In order to distinguish between points and vectors, vectors need to have a lower case name in GeoGebra. Again, type in the name (e.g. v, u) and an equal sign in front of the coordinates or commands.




`v = (1, 3)`, ` u = (3; 90°)`

  * [Lines](../Lines_and_Axes/), circles, and [conic sections](../Conic_sections/): These objects can be named by typing in the name and a colon in front of their equations or commands.




`g: y = x + 3`, `c: (x-1)^2 + (y – 2)^2 = 4`, `hyp: x^2 – y^2 = 2`

  * [Functions](../Functions/): You can name functions by typing, for example, `f(x) =` or `g(x) =` in front of the function’s equation or commands.




`h(x) = 2 x + 4`, `q(x) = x^2, trig(x) = sin(x)`

__ | 

  * If you don’t manually assign a name to an object, GeoGebra assigns the names of new objects in alphabetical order.
  * You can create indices within the names of objects by using an underscore. For example A1 is entered as `A_1` and sAB is entered as `s_{AB}` into the _Input Bar_.

  
---|---  
  
## Reserved labels

These are the labels you can't use for objects: x, y, z, xAxis, yAxis, zAxis, abs, sgn, sqrt, exp, log, ln, ld, lg, cos, sin, tan, acos, arcos, arccos, asin, arcsin, atan, arctan, cosh, sinh, tanh, acosh, arcosh, arccosh, asinh, arcsinh, atanh, arctanh, atan2, erf, floor, ceil, round, random, conjugate, arg, gamma, gammaRegularized, beta, betaRegularized, sec, csc, cosec, cot, sech, csch, coth

In the symbol list of the _Input Bar_ , you will find special characters for the following constants:

  * π - the circle constant pi, which you can also type with Alt \+ p

  * ℯ - the Euler number, e.g. for the exponential function ℯ^x, which you can also type with Alt \+ e

  * ί - the imaginary unit, e.g. for complex numbers like z = 3 + ί, which you can also type with Alt  
i




When the variable names e and i are not used yet, they are automatically read as ℯ and ί respectively for convenience.

## Renaming objects

Select the ![Menu-edit-rename.svg](../_images/18px-Menu-edit-rename.svg.png) _Rename_ option in the [Context Menu](../Context_Menu/) of the object or open the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) [Properties Dialog](../Properties_Dialog/) window of the object and enter the new name in the _Name_ box of the _Basic_ tab.

__ | 

  * Dependencies are usually automatically resolved: this means that the name of the object is also changed in its definition. Scripting involving objects that were assigned a new name need to be changed manually.
  * If you assign to an object a name that is already in use by another object, the name of this last object will be changed, e.g. if you change the name of point _B_ to _A_ and a point _A_ already exists, the former point _A_ gets the new name _A 1_.

  
---|---  
  
See also [Labels and Captions](../Labels_and_Captions/).

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

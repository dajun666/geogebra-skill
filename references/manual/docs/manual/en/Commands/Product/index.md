[ Manual ](https://geogebra.github.io/docs)

[Home](https://www.geogebra.org) [Resources](https://www.geogebra.org/math) [Download](https://www.geogebra.org/download)

### [Manual](../../)

  *     * Commands
      * [3D Commands](../3D_Commands/)
      * [Algebra Commands](../Algebra_Commands/)
      * [Chart Commands](../Chart_Commands/)
      * [Conic Commands](../Conic_Commands/)
      * [Discrete Math Commands](../Discrete_Math_Commands/)
      * [Function Commands](../Functions_and_Calculus_Commands/)
      * [Geometry Commands](../Geometry_Commands/)
      * [GeoGebra Commands](../GeoGebra_Commands/)
      * [List Commands](../List_Commands/)
      * [Logic Commands](../Logic_Commands/)
      * [Optimization Commands](../Optimization_Commands/)
      * [Probability Commands](../Probability_Commands/)
      * [Scripting Commands](../Scripting_Commands/)
      * [Spreadsheet Commands](../Spreadsheet_Commands/)
      * [Statistics Commands](../Statistics_Commands/)
      * [Financial Commands](../Financial_Commands/)
      * [Text Commands](../Text_Commands/)
      * [Transformation Commands](../Transformation_Commands/)
      * [Vector and Matrix Commands](../Vector_and_Matrix_Commands/)
      * [CAS Specific Commands](../CAS_Specific_Commands/)
    * Tools
      * [Movement Tools](../../tools/Movement_Tools/)
      * [Point Tools](../../tools/Point_Tools/)
      * [Line Tools](../../tools/Line_Tools/)
      * [Special Line Tools](../../tools/Special_Line_Tools/)
      * [Polygon Tools](../../tools/Polygon_Tools/)
      * [Circle and Arc Tools](../../tools/Circle_and_Arc_Tools/)
      * [Conic Section Tools](../../tools/Conic_Section_Tools/)
      * [Measurement Tools](../../tools/Measurement_Tools/)
      * [Transformation Tools](../../tools/Transformation_Tools/)
      * [Special Object Tools](../../tools/Special_Object_Tools/)
      * [Action Object Tools](../../tools/Action_Object_Tools/)
      * [General Tools](../../tools/General_Tools/)
      * [CAS Tools](../../tools/CAS_Tools/)
      * [Spreadsheet Tools](../../tools/Spreadsheet_Tools/)
      * [3D Graphics Tools](../../tools/3D_Graphics_Tools/)
      * [Custom Tools](../../tools/Custom_Tools/)



Manual English

  * [Manual](../../../en/)

  * [Reference](../../../../reference/en/)




[](../../)

  * [Manual](../../)
  * [Product Command](./)



English

[Česky](../../../cs/commands/Soucin/) [Deutsch](../../../de/commands/Produkt/) [English](./) [Español](../../../es/commands/Producto/) [Français](../../../fr/commands/Produit/) [Magyar](../../../hu/commands/Szorzat/) [Italiano](../../../it/commands/Prodotto/) [日本語](../../../ja/commands/Product/) [Nederlands](../../../nl/commands/Product/) [Język polski](../../../pl/commands/IloczynElementów/) [Türkçe](../../../tr/commands/Çarpım/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Product.adoc)

# Product Command

Product( <List of Raw Data> )
    

Calculates the product of all numbers in the list.

`Product({2, 5, 8})` yields _80_.

Product( <List of Numbers>, <Number of Elements> )
    

Calculates the product of the first _n_ elements in the list.

`Product({1, 2, 3, 4}, 3)` yields _6_.

Product( <List of Numbers>, <List of Frequencies> )
    

Calculates the product of all elements in the _list of numbers_ raised to the value given in the _list of frequencies_ for each one of them.

  * `Product({20, 40, 50, 60}, {4, 3, 2, 1})` yields _1536000000000000_

  * `Product({sqrt(2), cbrt(3), sqrt(5), cbrt(-7)}, {4, 3, 2, 3})` yields _-420_




__ |  The two lists must have the same length.  
---|---  
  
Product( <Expression>, <Variable>, <Start Value>, <End Value> )
    

Calculates the product of the expressions that are obtained by replacing the given variable with every integer from the given _start_ to the given _end_ values.

  * `Product(k, k, 1, 7)` yields 5040

  * `Product(x + k, k, 2, 3)` yields _f_(_x_)=(_x_ \+ 2)(_x_ \+ 3).




## CAS Syntax

Product( <List of Expressions> )
    

Calculates the product of all elements in the list.

`Product({1, 2, x})` yields _2x_.

Product( <Expression>, <Variable>, <Start Value>, <End Value> )
    

Calculates the product of the expressions that are obtained by replacing the given variable with every integer from the given _start_ to the given _end_ values.

`Product(x + 1, x, 2, 3)` yields _12_.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

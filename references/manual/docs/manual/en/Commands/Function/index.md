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
  * [Function Command](./)



English

[Česky](../../../cs/commands/Funkce/) [Deutsch](../../../de/commands/Funktion/) [English](./) [Español](../../../es/commands/Función/) [Français](../../../fr/commands/Fonction/) [Magyar](../../../hu/commands/Függvény/) [Italiano](../../../it/commands/Funzione/) [日本語](../../../ja/commands/Function/) [Nederlands](../../../nl/commands/Functie/) [Język polski](../../../pl/commands/Funkcja/) [Türkçe](../../../tr/commands/İşlev/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Function.adoc)

# Function Command

Function( <List of Numbers> )
    

Yields the following function: The first two numbers determine the start _x_ -value and the end _x_ -value. The rest of the numbers are the _y_ -values of the function in between in equal distances.

  * `Function[{2, 4, 0, 1, 0, 1, 0}]` yields a triangular wave between _x = 2_ and _x = 4_.

  * `Function[{-3, 3, 0, 1, 2, 3, 4, 5}]` yields a linear equation with slope _= 1_ between _x = -3_ and _x = 3_.




Function(Function, Start x-value, End x-value)
    

Restricts the visualization of the given function to the interval [_Start x-value_ , _End x-value_].

  * `Function(x + 2, 1, 2)` restricts the visualization of the graph of the function _y_ = _x_ \+ 2 to the interval [1, 2].




Function( <Expression>, <Parameter Variable 1>, <Start Value>, <End Value>, <Parameter Variable 2>, <Start Value>, <End Value> )
    

Restricts the visualization of the representative surface of a function of two variables in 3D space.

The expression `a(x, y) = x + 0y` creates a function of two variables, whose graph in 3D space is the **plane** _z_ = _a_(_x_ , _y_) = _x_.`Function[u, u, 0, 3, v, 0, 2] ` creates the function of two variables _b_(_u_ , _v_) = _u_ , whose graph in 3D space is the **rectangle** Polygon[(0, 0, 0), (3, 0, 3), (3, 2, 3), (0, 2, 0)] contained in plane _z_ = _a_(_x_ ,_y_) = _x_.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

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
  * [Zip Command](./)



English

[Česky](../../../cs/commands/Zip/) [Deutsch](../../../de/commands/Zip/) [English](./) [Español](../../../es/commands/Zip/) [Français](../../../fr/commands/Compactée/) [Magyar](../../../hu/commands/EredményLista/) [Italiano](../../../it/commands/Compatta/) [日本語](../../../ja/commands/Zip/) [Nederlands](../../../nl/commands/Zip/) [Język polski](../../../pl/commands/ZmiennaNaListę/) [Türkçe](../../../tr/commands/Zip/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Zip.adoc)

# Zip Command

Zip( <Expression>, <Var1>, <List1>, <Var2>, <List2>, …​)
    

Creates [list](../../Lists/) of objects obtained by substitution of variables in the expression by elements of corresponding lists. If the number of variables matches the number of lists, each variable is taken from the following list. If the number of variables exceeds number of lists by one, the last variable takes values from 1, 2, 3, …​, _k_ where _k_ is the length of the shortest list. Length of the resulting list is minimum of lengths of input lists.

Let P, Q, R, S be some points. `Zip(Midpoint(A, B), A, {P, Q}, B, {R, S})` returns a list containing [midpoints](../Midpoint/) of segments _PR_ and _QS_.

Let _list1={x^2, x^3, x^6}_ be a list of polynomials. `Zip(Degree(a), a, list1)` returns the list _{2, 3, 6}_.

Let _list1={1, 2, 5}_ be a list of numbers. `Zip(Simplify(a*x^(b-1)), a, list1,b)` returns the list _{1, 2x, 5x²}_.

Variables can also be functions: `Zip(f(2), f, {x+1,x+3})` returns the list _{3, 5}_.

__ |  In each list the elements must be of the same type.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

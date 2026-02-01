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
  * [Sort Command](./)



English

[Česky](../../../cs/commands/Tridit/) [Deutsch](../../../de/commands/Sortiere/) [English](./) [Español](../../../es/commands/Ordena/) [Français](../../../fr/commands/Trier/) [Magyar](../../../hu/commands/Rendezés/) [Italiano](../../../it/commands/Ordina/) [日本語](../../../ja/commands/Sort/) [Nederlands](../../../nl/commands/Sorteer/) [Język polski](../../../pl/commands/Porządkuj/) [Türkçe](../../../tr/commands/Sırala/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Sort.adoc)

# Sort Command

Sort( <List> )
    

Sorts a list of numbers, text objects, or points.

  * `Sort({3, 2, 1})` gives you the list _{1, 2, 3}_.

  * `Sort({"pears", "apples", "figs"})` gives you the list elements in alphabetical order.

  * `Sort({(3, 2), (2, 5), (4, 1)}) ` gives you _{(2, 5), (3, 2), (4, 1)}_.




__ |  Lists of points are sorted by _x_ -coordinates.  
---|---  
  
Sort( <Values>, <Keys> )
    

Sorts the first list _Values_ according to the corresponding second list _Keys_.

  * In order to sort a list of polynomials `list1 = {x^3, x^2, x^6}` according to degree, create the dependent list of degrees `list2 = Zip(Degree(a), a, list1)`. After that, ` Sort(list1, list2)` yields the requested _list3 = {x^2, x^3, x^6}_.

  * In order to draw the polygon having as vertices the complex roots of \\(x^{10}-1\\), sorted by their arguments, create `list1 = {ComplexRoot(x^10-1)}`, then use the command `Polygon(Sort(list1, arg(list1)))`. This command yields _poly1 = 2.94_.




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

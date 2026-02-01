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
  * [Sample Command](./)



English

[Česky](../../../cs/commands/NahodnyVyber/) [Deutsch](../../../de/commands/Stichprobe/) [English](./) [Español](../../../es/commands/Muestra/) [Français](../../../fr/commands/Echantillon/) [Magyar](../../../hu/commands/Minta/) [Italiano](../../../it/commands/Campione/) [日本語](../../../ja/commands/Sample/) [Nederlands](../../../nl/commands/Steekproef/) [Język polski](../../../pl/commands/Próba/) [Türkçe](../../../tr/commands/Örneklem/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Sample.adoc)

# Sample Command

Sample( <List>, <Size> )
    

Returns list of _n_ randomly chosen elements of a list; elements can be chosen several times.

`Sample({1, 2, 3, 4, 5}, 5)` yields for example _list1 = {1, 2, 1, 5, 4}_.

Sample( <List>, <Size>, <With Replacement> )
    

Returns list of _n_ randomly chosen elements of a list. Elements can be chosen several times if and only if the last parameter is true.

`Sample({1, 2, 3, 4, 5}, 5, true)` yields for example _list1 = {2, 3, 3, 4, 5}_.

__ |  In the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/) the input list can contain different types of objects:

  * `Sample({-5, 2, a, 7, c}, 3)` yields for example _{a, 7, -5}_.
  * The list can include lists as well: Let _List1_ be _{1, 2, 3}_ : `Sample({List1, 4, 5, 6, 7, 8}, 3, false)` yields for example _{6, {1, 2, 3}, 4}_.

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

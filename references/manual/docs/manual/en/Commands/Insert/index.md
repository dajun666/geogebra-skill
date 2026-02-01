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
  * [Insert Command](./)



English

[Česky](../../../cs/commands/Vlozit/) [Deutsch](../../../de/commands/Einfügen/) [English](./) [Español](../../../es/commands/Intercala/) [Français](../../../fr/commands/Insérer/) [Magyar](../../../hu/commands/Beszúr/) [Italiano](../../../it/commands/Inserisci/) [日本語](../../../ja/commands/Insert/) [Nederlands](../../../nl/commands/Invoegen/) [Język polski](../../../pl/commands/Wstaw/) [Türkçe](../../../tr/commands/ArayaSok/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Insert.adoc)

# Insert Command

Insert( <Object>, <List>, <Position> )
    

Inserts the object in the list at the given position.

`Insert(x^2, {1, 2, 3, 4, 5}, 3)` places _x 2_ at the third position and creates the list _{1, 2, x 2, 3, 4, 5}_.

__ |  If the position is a negative number, then the position is counted from the right.  
---|---  
  
`Insert(x^2, {1, 2, 3, 4, 5}, -1)` places _x 2_ at the end of the list and creates the list _{1, 2, 3, 4, 5, x 2}_.

Insert( <List>, <List>, <Position> )
    

Inserts all elements of the first list in the second list at the given position.

`Insert({11, 12}, {1, 2, 3, 4, 5}, 3)` places the elements of the first list at the third (and following) position(s) of the second list and creates the list _{1, 2, 11, 12, 3, 4, 5}_.

__ |  If the position is a negative number, then the position is counted from the right.  
---|---  
  
`Insert({11, 12}, {1, 2, 3, 4, 5}, -2)` places the elements of the first list at the end of the second list before its last element and creates the list _{1, 2, 3, 4, 11, 12, 5}_.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

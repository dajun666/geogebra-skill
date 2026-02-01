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
  * [CountIf Command](./)



English

[Česky](../../../cs/commands/CountIf/) [Deutsch](../../../de/commands/ZähleWenn/) [English](./) [Español](../../../es/commands/CuentaSi/) [Français](../../../fr/commands/NbSi/) [Magyar](../../../hu/commands/SzámolásHa/) [Italiano](../../../it/commands/ContaSe/) [日本語](../../../ja/commands/CountIf/) [Nederlands](../../../nl/commands/TelAls/) [Język polski](../../../pl/commands/LiczJeżeli/) [Türkçe](../../../tr/commands/EğerSay/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/CountIf.adoc)

# CountIf Command

CountIf( <Condition>, <List> )
    

Counts the number of elements in the list satisfying the condition.

  * `CountIf(x < 3, {1, 2, 3, 4, 5})` gives you the number _2_.

  * `CountIf(x < 3, A1:A10)`, where _A1:A10_ is a range of cells in the spreadsheet, counts all cells whose values are less than _3_.




__ |  For list of numbers arbitrary condition may be used. For list of other objects one can use only conditions of the form `x==constant` or `x!=constant`.  
---|---  
  
CountIf( <Condition>, <Variable>, <List> )
    

As above, using a more flexible syntax.

Given points _P_ , _Q_ , _R_ `CountIf(x(A) < 3, A, {P, Q, R})` will count only the points whose x-coordinate is less than _3_. The variable _A_ is replaced in turn with _P_ then _Q_ then _R_ for the check. Therefore `CountIf(x(A) < 3, A, {(0, 1), (4, 2), (2, 2)})` yields the number _2_.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

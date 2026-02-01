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
  * [KeepIf Command](./)



English

[Česky](../../../cs/commands/NechejJestli/) [Deutsch](../../../de/commands/BehalteWenn/) [English](./) [Español](../../../es/commands/ConservaSi/) [Français](../../../fr/commands/GarderSi/) [Magyar](../../../hu/commands/MegtartHa/) [Italiano](../../../it/commands/TieniSe/) [日本語](../../../ja/commands/KeepIf/) [Nederlands](../../../nl/commands/BehoudAls/) [Język polski](../../../pl/commands/TrzymajJeżeli/) [Türkçe](../../../tr/commands/DoğruysaTut/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/KeepIf.adoc)

# KeepIf Command

KeepIf( <Condition>, <List> )
    

Creates a new list that only contains those elements of the initial list that fulfil the condition.

`KeepIf(x<3, {1, 2, 3, 4, 1, 5, 6})` returns the new list _{1, 2, 1}_.

__ |  For list of numbers arbitrary condition may be used. For list of other objects one can use only conditions of the form `x==constant` or `x!=constant`.  
---|---  
  
KeepIf( <Condition>, <Variable>, <List> )
    

This syntax allows a more flexible condition.

For Points _P, Q, R_ `KeepIf(x(A) < 3, A, {P, Q, R})` will filter the points whose _x_ -coordinate is less than _3_ out of the list. The variable _A_ is replaced in turn with _P_ then _Q_ then _R_ for the check.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

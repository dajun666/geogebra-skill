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
  * [Classes Command](./)



English

[Česky](../../../cs/commands/Tridy/) [Deutsch](../../../de/commands/Klassen/) [English](./) [Español](../../../es/commands/Clases/) [Français](../../../fr/commands/Classes/) [Magyar](../../../hu/commands/Osztályok/) [Italiano](../../../it/commands/Classi/) [日本語](../../../ja/commands/Classes/) [Nederlands](../../../nl/commands/Klassengrenzen/) [Język polski](../../../pl/commands/Klasy/) [Türkçe](../../../tr/commands/Aralıklar/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Classes.adoc)

# Classes Command

Classes( <List of Data>, <Start>, <Width of Classes> )
    

Gives a list of class boundaries. The first boundary (min) is equal to _Start_ , the last boundary (max) will be at least the maximum of the _List_ and the boundaries will be equally spaced between min and max.

`Classes({0.1, 0.2, 0.4, 1.1}, 0, 1)` gives {0, 1, 2}

Classes( <List of Data>, <Number of Classes> )
    

Gives a list of class boundaries. The first boundary (min) is equal to the minimum of the _List_ , the last boundary (max) will be the maximum of the _List_ and the boundaries will be equally spaced between min and max.

`Classes({1, 3, 5, 7, 8, 9, 10}, 3)` gives {1, 4, 7, 10}

__ |  By convention this uses the a ≤ x < b rule for each class except for the last class which is a ≤ x ≤ b  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

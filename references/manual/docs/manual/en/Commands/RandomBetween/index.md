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
  * [RandomBetween Command](./)



English

[Česky](../../../cs/commands/NahodneMezi/) [Deutsch](../../../de/commands/Zufallszahl/) [English](./) [Español](../../../es/commands/AleatorioEntre/) [Français](../../../fr/commands/AléaEntreBornes/) [Magyar](../../../hu/commands/Véletlenszám/) [Italiano](../../../it/commands/CasualeTra/) [日本語](../../../ja/commands/RandomBetween/) [Nederlands](../../../nl/commands/ToevalsgetalTussen/) [Język polski](../../../pl/commands/LosowaCałkowita/) [Türkçe](../../../tr/commands/Rastgele/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/RandomBetween.adoc)

# RandomBetween Command

RandomBetween( <Minimum Integer> , <Maximum Integer> )
    

Generates a random integer between _minimum_ and _maximum_ (inclusive).

`RandomBetween(0, 10)` yields a number between _0_ and _10_ (inclusive)

RandomBetween( <Minimum Integer> , <Maximum Integer> , <Boolean Fixed> )
    

If _Boolean Fixed_ = "true", it generates a random integer between _minimum_ and _maximum_ (inclusive), which is updated just once (when file is loaded and also on undo/redo).

`RandomBetween(0, 10, true)` yields a number between _0_ and _10_ (inclusive)

__ |  Press F9 to see the difference between those two syntaxes.  
---|---  
  
RandomBetween( <Minimum Integer> , <Maximum Integer>, <Number of Samples> )
    

Generates a list of random integers between _minimum_ and _maximum_ (inclusive). The number of random integers in the list is the _number of samples_.

`RandomBetween(0, 10, 5)` yields {1,3,4,8,2}, or {7,5,6,1,7}, etc.

__ |  See also [SetSeed command](../SetSeed/), [RandomElement command](../RandomElement/), [RandomBinomial command](../RandomBinomial/), [RandomNormal command](../RandomNormal/), [RandomPoisson command](../RandomPoisson/), [RandomUniform command](../RandomUniform/).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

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
  * [SD Command](./)



English

[Česky](../../../cs/commands/SO/) [Deutsch](../../../de/commands/Standardabweichung/) [English](./) [Español](../../../es/commands/DE/) [Français](../../../fr/commands/EcartType/) [Magyar](../../../hu/commands/Szórás/) [Italiano](../../../it/commands/DS/) [日本語](../../../ja/commands/SD/) [Nederlands](../../../nl/commands/stafwp/) [Język polski](../../../pl/commands/OdchylenieStandardowe/) [Türkçe](../../../tr/commands/SS/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/SD.adoc)

# SD Command

SD( <List of Raw Data> )
    

Calculates the [standard deviation](https://en.wikipedia.org/wiki/Standard_deviation) of the numbers in the list.

__ |  This command has also the equivalent syntax `stdevp( <List of Raw Data> )`.  
---|---  
  
  * `SD({1, 2, 3, 4, 5})` yields _1.41_

  * `stdevp({1, 2, 3, 4, 5})` yields _1.41_




SD( <List of Numbers>, <List of Frequencies> )
    

Calculates the weighted _standard deviation_ of the given numbers.

__ |  This command has also the equivalent syntax `stdevp( <List of Numbers>, <List of Frequencies> )`.  
---|---  
  
  * `SD({1, 2, 3, 4, 5}, {5, 4, 3, 2, 1})` yields _1.25_

  * `stdevp({1, 2, 3, 4, 5}, {5, 4, 3, 2, 1})` yields _1.25_




## CAS Syntax

SD( <List of Raw Data> )
    

Calculates the _standard deviation_ of the numbers in the list.

__ |  This command has also the equivalent syntax `stdevp( <List of Raw Data> )`.  
---|---  
  
  * `SD({1, 2, 3, 4, 5})` yields \\(\sqrt{2}\\).

  * `stdevp({1, 2, 3, 4, 5})` yields \\(\sqrt{2}\\).

  * `SD({-3 + 2 x, -1- 4 x, -2 + 5 x^2})` is [evaluated](../../tools/Evaluate/) as \\( \sqrt{2} \frac{\sqrt{25x⁴ + 10x³ + 28x² - 18x + 3} } { 3 } \\).




SD( <List of Numbers>, <List of Frequencies> )
    

Calculates the weighted _standard deviation_ of the given numbers.

__ |  This command has also the equivalent syntax `stdevp( <List of Numbers>, <List of Frequencies> )`.  
---|---  
  
  * `SD({1, 2, 3, 4, 5}, {5, 4, 3, 2, 1})` yields \\(\frac{\sqrt{14}}{3}\\)

  * `stdevp({1, 2, 3, 4, 5}, {5, 4, 3, 2, 1})` yields \\(\frac{\sqrt{14}}{3}\\)




__ |  See also [Mean Command](../Mean/).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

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
  * [SampleSD Command](./)



English

[Česky](../../../cs/commands/VyberovaSO/) [Deutsch](../../../de/commands/StichprobenStandardabweichung/) [English](./) [Español](../../../es/commands/DEmuestral/) [Français](../../../fr/commands/EcartTypeEchantillon/) [Magyar](../../../hu/commands/MintaSzórása/) [Italiano](../../../it/commands/DSCampione/) [日本語](../../../ja/commands/SampleSD/) [Nederlands](../../../nl/commands/stafw/) [Język polski](../../../pl/commands/OdchylenieStandardowePróby/) [Türkçe](../../../tr/commands/ÖrneklemSS/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/SampleSD.adoc)

# SampleSD Command

SampleSD( <List of Raw Data> )
    

Returns the [sample standard deviation](https://en.wikipedia.org/wiki/Standard_deviation#Estimation) of the given [list](../../Lists/) of numbers.

__ |  This command has also the equivalent syntax `stdev( <List of Raw Data> )`.  
---|---  
  
  * `SampleSD({1, 2, 3})` yields _1_.

  * `stdev({1, 2, 3})` yields _1_.




SampleSD( <List of Numbers>, <List of Frequencies> )
    

Returns the [sample standard deviation](https://en.wikipedia.org/wiki/Standard_deviation#Estimation) of the numbers in the given _list_ , having the specified frequencies.

__ |  This command has also the equivalent syntax `stdev( <List of Numbers>, <List of Frequencies> )`.  
---|---  
  
  * `SampleSD({1, 2, 3, 4},{1, 1, 1, 2})` yields _1.3_.

  * `stdev({1, 2, 3, 4},{1, 1, 1, 2})` yields _1.3_.




__ |  If the list contains undefined variables in the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/), the command yields a formula for the _sample standard deviation_.  
---|---  
  
`SampleSD({1, 2, a})` yields \\(\frac{\sqrt{a²-3a+3}}{\sqrt{3}}\\).

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

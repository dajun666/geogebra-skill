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
  * [DotPlot Command](./)



English

[Česky](../../../cs/commands/BodovyGraf/) [Deutsch](../../../de/commands/DotPlot/) [English](./) [Español](../../../es/commands/GráficoPuntos/) [Français](../../../fr/commands/NuagePoints/) [Magyar](../../../hu/commands/PontDiagram/) [Italiano](../../../it/commands/DiagrammaPunti/) [日本語](../../../ja/commands/DotPlot/) [Nederlands](../../../nl/commands/DotPlot/) [Język polski](../../../pl/commands/WykresPunktowy/) [Türkçe](../../../tr/commands/NoktaÇiz/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/DotPlot.adoc)

# DotPlot Command

DotPlot( <List of Raw Data> )
    

Returns a dot plot for the given list of numbers, as well as the list of the dot plot points. If a number _n_ appears in the list of raw data _k_ times, the returned list contains points _(n, 1), (n, 2), …​, (n, k)_.

`DotPlot({2, 5, 3, 4, 3, 5, 3})` yields _{(2, 1), (3, 1), (3, 2), (3, 3), (4, 1), (5, 1), (5, 2)}_.

DotPlot( <List of Raw Data>, <Stack Adjacent Dots (optional)>, <Scale Factor (optional)> )
    

Returns a dot plot for the given list of data, as well as the list of the dot plot points. If a data _n_ appears in the list of raw data _k_ times, the returned list contains points _(n, 1), (n, 2), …​, (n, k)_. If you choose a _Scale Factor s_ , the returned list contains points _(n, 1s), (n, 2s), …​, (n, ks)_. _Stack Adjacent Dots_ means a Boolean Value (true or false): If you choose _true_ , points (which are close to each other) are stacked. If you choose _false_ , the result will be the same as without _< Stack Adjacent Dots (optional)>_.

The command DotPlot will also work with a list of text.

`DotPlot({"Red", "Red", "Red", "Blue", "Blue"})` yields _{(1, 1), (1, 2), (2, 1), (2, 2), (2, 3)}_.

__ |  If you use a list of text the DotPlot command will put the result in alphabetical order. (e.g. _Blue_ appears two times, _Red_ three times and B comes before R in the alphabet, so you get _(1, 1), (1, 2)_ for _Blue_ and _(2, 1), (2, 2), (2, 3)_ for _Red_.)  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

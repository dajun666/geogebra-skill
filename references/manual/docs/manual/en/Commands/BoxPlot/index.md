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
  * [BoxPlot Command](./)



English

[Česky](../../../cs/commands/ObdelnikovyDiagram/) [Deutsch](../../../de/commands/Boxplot/) [English](./) [Español](../../../es/commands/DiagramaCaja/) [Français](../../../fr/commands/BoiteMoustaches/) [Magyar](../../../hu/commands/BoxPlot/) [Italiano](../../../it/commands/BoxPlot/) [日本語](../../../ja/commands/BoxPlot/) [Nederlands](../../../nl/commands/Boxplot/) [Język polski](../../../pl/commands/WykresPudełkowy/) [Türkçe](../../../tr/commands/KutuÇizim/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/BoxPlot.adoc)

# BoxPlot Command

BoxPlot( yOffset, yScale, List of Raw Data )
    

Creates a box plot using the given raw data and whose vertical position in the coordinate system is controlled by variable _yOffset_ and whose height is influenced by factor _yScale_.

`BoxPlot(0, 1, {2, 2, 3, 4, 5, 5, 6, 7, 7, 8, 8, 8, 9})`

BoxPlot( yOffset, yScale, Start Value, Q1, Median, Q3, End Value )
    

Creates a box plot for the given statistical data in interval (_Start Value, End Value_).

BoxPlot( <yOffset>, <yScale>, <List of Raw Data>, <Boolean Outliers> )
    

This allows outliers to be plotted as "X"s rather than included in the boxplot. For this command, [outliers](https://en.wikipedia.org/wiki/Outlier) are data lying below _Q1 - 1.5 * (Q3 - Q1)_ or above _Q3 + 1.5 * (Q3 - Q1)_ ([see IQR](https://en.wikipedia.org/wiki/IQR)).

BoxPlot( <yOffset>, <yScale>, <List of Data>, <List of Frequencies>, <Boolean Outliers> )
    

This allows data from a frequency table to be easily plotted as a boxplot.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

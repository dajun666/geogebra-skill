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
  * [BarChart Command](./)



English

[Česky](../../../cs/commands/SloupcovyGraf/) [Deutsch](../../../de/commands/Balkendiagramm/) [English](./) [Español](../../../es/commands/Barras/) [Français](../../../fr/commands/Barres/) [Magyar](../../../hu/commands/Oszlopdiagram/) [Italiano](../../../it/commands/DiagrammaBarre/) [日本語](../../../ja/commands/BarChart/) [Nederlands](../../../nl/commands/Staafdiagram/) [Język polski](../../../pl/commands/DiagramKolumnowy/) [Türkçe](../../../tr/commands/SütunGrafiği/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/BarChart.adoc)

# BarChart Command

BarChart( <List of Data>, <List of Frequencies> )
    

Creates a bar chart using the list of data with corresponding frequencies.

  * `BarChart({10, 11, 12, 13, 14}, {5, 8, 12, 0, 1})`

  * `BarChart({5, 6, 7, 8, 9}, {1, 0, 12, 43, 3})`

  * `BarChart({0.3, 0.4, 0.5, 0.6}, {12, 33, 13, 4})`




__ |  The numbers in the list of raw data need to be arranged in increasing order.  
---|---  
  
BarChart( <List of Raw Data>, <Width of Bars>, <Vertical Scale Factor (optional)> )
    

Creates a bar chart using the given raw data; the bars have the given width and the height of the bars depends on the vertical scale factor.

  * `BarChart({1, 1, 1, 2, 2, 2, 2, 2, 3, 3, 3, 5, 5, 5, 5}, 1)`

  * `BarChart({1, 1, 1, 2, 2, 2, 2, 2, 3, 3, 3, 5, 5, 5, 5}, 1, 2)`




BarChart( <List of Data> , <List of Frequencies>, <Width of Bars> )
    

Creates a bar chart using the list of data and corresponding frequencies. Bars' width is given.

  * `BarChart({10, 11, 12, 13, 14}, {5, 8, 12, 0, 1}, 0.5)` leaves gaps between bars.

  * `BarChart({10, 11, 12, 13, 14}, {5, 8, 12, 0, 1}, 0)` produces a line graph.




BarChart( <Start Value>, <End Value>, <List of Heights> )
    

Creates a bar chart over the given interval: the number of bars is determined by the length of the list, whose elements are the heights of the bars.

`BarChart(10, 20, {1, 2, 3, 4, 5})` gives a bar chart with five bars of specified height in the interval [10, 20].

BarChart( <Start Value>, <End Value> , <Expression>, <Variable>, <From Number>, <To Number> )
    

Creates a bar chart over the interval [_Start Value_ , _End Value_], that calculates the bars’ heights using the expression of the given _Variable_ in the interval [_From number_ , _To number_].

If _p = 0.1_ , _q = 0.9_ , and _n = 10_ are numbers, then `BarChart(-0.5, n + 0.5, BinomialCoefficient(n,k) * p^k * q^(n-k), k, 0, n)` gives you a bar chart in the interval [_-0.5, n+0.5_]. The heights of the bars depend on the probabilities calculated using the given expression.

BarChart( <Start Value>, <End Value>, <Expression>, <Variable>, <From Number>, <To Number>, <Step Width> )
    

Creates a bar chart over the interval [_Start Value_ , _End Value_], that calculates the bars’ heights using the expression of the given _Variable_ in the interval [_From number_ , _To number_] with given _Step width_.

__ |  It is possible to specify a different color/filling for each bar in the ![Menu-options.svg](../../_images/16px-Menu-options.svg.png) [Object Properties](../../Object_Properties/).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

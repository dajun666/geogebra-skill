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
  * [FrequencyPolygon Command](./)



English

[Česky](../../../cs/commands/FrekvencniPolygon/) [Deutsch](../../../de/commands/Häufigkeitspolygon/) [English](./) [Español](../../../es/commands/PolígonoFrecuencias/) [Français](../../../fr/commands/PolygoneEffectifs/) [Magyar](../../../hu/commands/GyakoriságGrafikon/) [Italiano](../../../it/commands/PoligonoFrequenza/) [日本語](../../../ja/commands/FrequencyPolygon/) [Nederlands](../../../nl/commands/Frequentiepolygoon/) [Język polski](../../../pl/commands/WielokątCzęstości/) [Türkçe](../../../tr/commands/FrekansÇokgeni/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/FrequencyPolygon.adoc)

# FrequencyPolygon Command

__ |  Frequency polygon is a line graph drawn by joining all the midpoints of the top of the bars of a histogram. Therefore usage of this command is the same as usage of [Histogram Command](../Histogram/).  
---|---  
  
FrequencyPolygon( <List of Class Boundaries>, <List of Heights> )
    

Creates a frequency polygon with vertices in given heights. The class boundaries determine the x-coordinate of each vertex.

`FrequencyPolygon({0, 1, 2, 3, 4, 5}, {2, 6, 8, 3, 1})` creates the corresponding line graph.

FrequencyPolygon( <List of Class Boundaries>, <List of Raw Data>, <Boolean Use Density>, <Density Scale Factor (optional)> )
    

Creates a frequency polygon using the raw data. The class boundaries determine the x-coordinates of vertices and are used to determine how many data elements lie in each class. The y-coordinate of a vertex is determined as follows

  * If _Use Density = true_ , height = (Density Scale Factor) * (class frequency) / (class width)

  * If _Use Density = false_ , height = class frequency




By default, Use Density = true and Density Scale Factor = 1.

FrequencyPolygon( <Boolean Cumulative>, <List of Class Boundaries>, <List of Raw Data>, <Boolean Use Density> , <Density Scale Factor (optional)> )
    

If Cumulative is true this creates a frequency polygon where each vertex y-coordinate equals the frequency of the class plus the sum of all previous frequencies.

__ |  For further examples see [Histogram Command](../Histogram/).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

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
  * [ContingencyTable Command](./)



English

[Deutsch](../../../de/commands/Kontingenztafel/) [English](./) [Español](../../../es/commands/TablaContingencia/) [Français](../../../fr/commands/TableContingences/) [Magyar](../../../hu/commands/KeresztTábla/) [Italiano](../../../it/commands/TabellaContingenza/) [日本語](../../../ja/commands/ContingencyTable/) [Nederlands](../../../nl/commands/ContingentieTabel/) [Język polski](../../../pl/commands/TablicaWielodzielcza/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands) [Česky [Create] ](https://github.com/geogebra/manual/new/main/cs/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/ContingencyTable.adoc)

# ContingencyTable Command

ContingencyTable( <List of Text>, <List of Text> )
    

Draws a [Contingency Table](https://en.wikipedia.org/wiki/Contingency_table) created from the two given lists. Unique values from the first list are used as row values in the table. Unique values from the second list are used as column values in the table.

ContingencyTable( <List of Text>, <List of Text>, <Options> )
    

Draws a [Contingency Table](https://en.wikipedia.org/wiki/Contingency_table) created from the two given lists as described above. The text _Options_ controls the display of optional calculations within the table.

__ |  Possible values for _Options_ are "|", "_", "+", "e", "k", "=".

  * "|" = show column percentages
  * "_" = show row percentages
  * "+" = show total percentages
  * "e" = show expected counts
  * "k" = show Chi Squared contributions
  * "=" = show results of a Chi Squared test

  
---|---  
  
ContingencyTable( <List of Row Values>, <List of Column Values>, <Frequency Table> )
    

Draws a [Contingency Table](https://en.wikipedia.org/wiki/Contingency_table) using the given list of row values, column values and corresponding frequency table.

`ContingencyTable({"Males","Females"},{"Right-handed", "Left-handed"},{{43,9},{44,4}})` yields the corresponding Contingency Table.

ContingencyTable( <List of Row Values>, <List of Column Values> <Frequency Table>, <Options> )
    

Draws a [Contingency Table](https://en.wikipedia.org/wiki/Contingency_table) using the given list of row values, column values and corresponding frequency table. The text _Options_ controls the display of optional calculations within the table as described above.

`ContingencyTable({"Males","Females"},{"Right-handed", "Left-handed"},{{43,9},{44,4}},"_")` yields the corresponding Contingency Table showing the row percentages.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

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
  * [FrequencyTable Command](./)



English

[Česky](../../../cs/commands/FrekvencniTabulka/) [Deutsch](../../../de/commands/Häufigkeitstabelle/) [English](./) [Español](../../../es/commands/TablaFrecuencias/) [Français](../../../fr/commands/TableauEffectifs/) [Magyar](../../../hu/commands/GyakoriságTáblázat/) [Italiano](../../../it/commands/TabellaFrequenza/) [日本語](../../../ja/commands/FrequencyTable/) [Nederlands](../../../nl/commands/Frequentietabel/) [Język polski](../../../pl/commands/TablicaCzęstości/) [Türkçe](../../../tr/commands/FrekansTablosu/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/FrequencyTable.adoc)

# FrequencyTable Command

FrequencyTable( <List of Raw Data> )
    

Returns a table (as text) whose first column contains sorted list of unique elements of list _L_ and second column contains the count of the occurrences of value in the first column. List _L_ can be numbers or text.

FrequencyTable( <Boolean Cumulative>, <List of Raw Data> )
    

If _Cumulative = false_ , returns the same table as Frequency( <List of Raw Data> ) If _Cumulative = true_ , returns a table whose first column is the same as in FrequencyTable( <List of Raw Data> ) and the second contains cumulative frequencies of values in the first column.

FrequencyTable( <List of Class Boundaries>, <List of Raw Data> )
    

Returns a table (as text) whose first column contains intervals (classes) and second column contains the count of numbers in _List of Raw Data_ , which belong to the interval in the first column. All intervals except the highest interval are of the form [a, b). The highest interval has the form [a, b].

FrequencyTable( <Boolean Cumulative>, <List of Class Boundaries>, <List of Raw Data> )
    

If _Cumulative = false_ , returns the same table as FrequencyTable( <List of Class Boundaries>, <List of Raw Data> ) If _Cumulative = true_ , returns a table whose first column is the same as in FrequencyTable( <List of Raw Data> ) and the second contains cumulative frequencies of values in the first column.

FrequencyTable( <List of Class Boundaries>, <List of Raw Data>, <Use Density> , <Density Scale Factor (optional)> )
    

Returns a table (as text) whose first column contains intervals (classes) and second contains frequencies for the corresponding [Histogram Command](../Histogram/).

FrequencyTable( <Boolean Cumulative>, <List of Class Boundaries>, <List of Raw Data>, <Use Density> , <Density Scale Factor (optional)> )
    

Returns a table (as text) whose first column contains intervals (classes) and second contains frequencies for the corresponding [Histogram Command](../Histogram/).

FrequencyTable( <List of Raw Data>,<Scale Factor (optional)> )
    

Returns a table (as text) whose first column **Value** contains a sorted list of unique elements of the _< List of Raw Data>_ and second column **Frequency** contains the count of the occurrences of value in the first column multiplied by the _< Scale Factor>_. The list can be numbers or text.

`FrequencyTable({"red", "red", "green", "green", "blue"}, 5)` returns a table with first column _Value_ with entries blue, green, red (alphabetical order) and second column _Frequency_ with entries 5, 10, 10.

`FrequencyTable({1, 1, 1, 2, 2, 3, 3, 4, 5}, 2)` returns a table with first column _Value_ with entries 1, 2, 3, 4, 5 and second column _Frequency_ with entries 6, 4, 4, 2, 2.

__ |  In the list there appears 1 three-times, so the count of the occurences of 1 (=3) has to be multiplied by the scale factor 2 to get entry 6 in the second column.  
---|---  
  
__ |  This command is similar to [Frequency Command](../Frequency/) and [Histogram Command](../Histogram/). Articles about these commands contain some related examples.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

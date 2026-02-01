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
  * [Frequency Command](./)



English

[Česky](../../../cs/commands/Cetnost/) [Deutsch](../../../de/commands/Häufigkeit/) [English](./) [Español](../../../es/commands/Frecuencia/) [Français](../../../fr/commands/Effectifs/) [Magyar](../../../hu/commands/Gyakoriság/) [Italiano](../../../it/commands/Frequenza/) [日本語](../../../ja/commands/Frequency/) [Nederlands](../../../nl/commands/Frequentie/) [Język polski](../../../pl/commands/Częstość/) [Türkçe](../../../tr/commands/Frekans/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Frequency.adoc)

# Frequency Command

Frequency( <List of Raw Data> )
    

Returns a list with a count of the occurrences of each unique value in the given list of data. This input list can be numbers or text. The list is sorted in ascending order of the unique values. To get a list of the corresponding unique values use the [Unique Command](../Unique/).

Enter `list1 = { "a", "a", "x", "x", "x", "b" }`. `Frequency(list1)` returns the list _{ 2, 1, 3 }_. `Unique(list1)` returns the list _{ "a", "b", "x" }_.

Frequency( <Boolean Cumulative>, <List of Raw Data> )
    

If _Cumulative_ = _false_ , returns the same list as Frequency( <List of Raw Data> ) If _Cumulative_ = _true_ , returns a list of cumulative frequencies for Frequency( <List of Raw Data> ) .

Enter `list1 = { 0, 0, 0, 1, 1, 2 }`. `Frequency(true, list1)` returns the list _{ 3, 5, 6 }_. `Frequency(false, list1)` returns the list _{ 3, 2, 1}_. `Unique(list1)` returns the list _{ 0, 1, 2 }_.

Frequency( <List of Class Boundaries>, <List of Raw Data> )
    

Returns a list of the counts of values from the given data list that lie within intervals of the form [a, b), where _a_ and _b_ are all the couples of consecutive numbers in the given class boundaries list. The highest interval has the form [a, b].

`Frequency({1, 2, 3}, {1, 1, 2, 3})` returns the list _{ 2, 2 }_.

Frequency( <List of Text>, <List of Text> )
    

Returns a contingency matrix containing counts of paired values from the two lists. The rows of the matrix correspond to the unique values in the first list, and the columns correspond to the unique values in the second list. To get a list of the unique values for each list use the command [Unique Command](../Unique/).

Let `list1 = {"a", "b", "b", "c", "c", "c", "c"}` and `list2 = {"a", "b", "a", "a", "c", "c", "d"}`. Then `Frequency(list1, list2)` returns the matrix \\(\begin{pmatrix} 1 & 0 & 0 & 0\\\ 1 &1 & 0 &0 \\\ 1 & 0 & 2 & 1 \\\ \end{pmatrix}\\)

__ |  See also the [ContingencyTable](../ContingencyTable/) command.  
---|---  
  
Frequency( <Boolean Cumulative>, <List of Class Boundaries>,<List of Raw Data> )
    

If _Cumulative_ = _false_ , returns the same list as Frequency( <List of Class Boundaries>, <List of Raw Data> ) If _Cumulative_ = _true_ , returns a list of cumulative frequencies for Frequency( <List of Class Boundaries>, <List of Raw Data> )

Frequency( <List of Class Boundaries>, <List of Raw Data>, <Use Density> , <Density Scale Factor> (optional) )
    

Returns a list of frequencies for the corresponding [Histogram Command](../Histogram/). If _Use density_ = _false_ , returns the same list as Frequency( <List of Class Boundaries>, <List of Raw Data> ) If _Use density_ = _true_ , returns the list of frequencies of each class.

Let `data = {1, 2, 2, 2, 3, 3, 4, 4, 4, 4}` be the list of raw data and `classes={0, 2, 5}` the list of class boundaries. Then `Frequency(classes, data, false)` and `Frequency(classes, data)` both return the list _{1, 9}_ , while `Frequency(classes, data, true)` returns the list _{0.5, 3}_.

Frequency( <Boolean Cumulative>, <List of Class Boundaries>, <List of Raw Data>, <Use Density> , <Density Scale Factor>(optional) )
    

Returns a list of frequencies for the corresponding [Histogram Command](../Histogram/).

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

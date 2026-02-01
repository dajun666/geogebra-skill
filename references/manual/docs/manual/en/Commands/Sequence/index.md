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
  * [Sequence Command](./)



English

[Česky](../../../cs/commands/Posloupnost/) [Deutsch](../../../de/commands/Folge/) [English](./) [Español](../../../es/commands/Secuencia/) [Français](../../../fr/commands/Séquence/) [Magyar](../../../hu/commands/Sorozat/) [Italiano](../../../it/commands/Successione/) [日本語](../../../ja/commands/Sequence/) [Nederlands](../../../nl/commands/Rij/) [Język polski](../../../pl/commands/Ciąg/) [Türkçe](../../../tr/commands/Dizi/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Sequence.adoc)

# Sequence Command

Sequence( <End Value > )
    

Creates a list of integers from 1 to the given end value.

  * `Sequence(4)` creates the list _{1, 2, 3, 4}_.

  * `2^Sequence(4)` creates the list _{2, 4, 8, 16}_.




Sequence( <Start value k >, <End value n > )
    

Creates a list of integers from _k_ to _n_ (increasing or decreasing).

  * `Sequence(7,13)` creates the list {_7, 8, 9, 10, 11, 12, 13_}

  * `Sequence(18,14)` creates the list {_18, 17, 16, 15, 14_}

  * `Sequence(-5, 5)` creates the list {_-5, -4, -3, -2, -1, 0, 1, 2, 3, 4, 5_}.




__ |  This syntax can be further simplified: instead of using e.g. the formal `Sequence(7,13)` it is possible to obtain the same result by typing in the input bar `7..13` .  
---|---  
  
Sequence( <Start value k>, <End value n>, <Increment> )
    

Creates a list of integers from _k_ to _n_ using the given increment.

  * `Sequence(7,13,2)` creates the list {7, 9, 11, 13}

  * `Sequence(7,13,4)` creates the list {7, 11}




Sequence( <Expression>, <Variable k>, <Start Value a>, <End Value b> )
    

Yields a list of objects created using the given expression and the index _k_ that ranges from start value _a_ to end value _b_.

  * `Sequence((2, k), k, 1, 5)` creates a list of points whose _y_ -coordinates range from 1 to 5: _{(2, 1), (2, 2), (2, 3), (2, 4), (2, 5)}_

  * `Sequence(x^k, k, 1, 10)` creates the list {_x, x², x³, x⁴, x⁵, x⁶, x⁷, x⁸, x⁹, x¹⁰_}




Sequence( <Expression>, <Variable k>, <Start Value a>, <End Value b>, <Increment> )
    

Yields a list of objects created using the given expression and the index _k_ that ranges from start value _a_ to end value _b_ with given increment.

  * `Sequence((2, k), k, 1, 3, 0.5)` creates a list of points whose _y_ -coordinates range from 1 to 3 with an increment of _0.5_ : _{(2, 1), (2, 1.5), (2, 2), (2, 2.5), (2, 3)}_

  * `Sequence(x^k, k, 1, 10, 2)` creates the list {_x, x³, x⁵, x⁷, x⁹_}.




__ | 

  * Since the parameters _a_ and _b_ are dynamic you could use [slider](../../tools/Slider/) variables in both cases above as well.
  * See [Lists](../../Lists/) for more information on list operations.

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

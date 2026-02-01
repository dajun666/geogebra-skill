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
  * [SetValue Command](./)



English

[Česky](../../../cs/commands/NastavitHodnotu/) [Deutsch](../../../de/commands/SetzeWert/) [English](./) [Español](../../../es/commands/Valor/) [Français](../../../fr/commands/SoitValeur/) [Magyar](../../../hu/commands/Érték/) [Italiano](../../../it/commands/ImpValore/) [日本語](../../../ja/commands/SetValue/) [Nederlands](../../../nl/commands/SetValue/) [Język polski](../../../pl/commands/UstawWartość/) [Türkçe](../../../tr/commands/DeğeriVer/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/SetValue.adoc)

# SetValue Command

SetValue( <Boolean>, <0|1> )
    

Sets the state of a boolean / check box : 1 = true, 0 = false

If _b_ is a boolean, ` SetValue(b,1)` sets the boolean _b_ as _true_.

SetValue( <Object>, <Object> )
    

Let _A_ be the first and _B_ the second object. If _A_ is a [free object](../../Free_Dependent_and_Auxiliary_Objects/) or a [Point](../../Points_and_Vectors/) restricted to [Path or Region](../../Geometric_Objects/), its value is set to current value of _B_ (i.e. _A_ doesn't change value if _B_ is changed afterwards).

If _f_ is a function, `SetValue(f, RandomElement({cos(x), 3x+2, ln(x)}))` defines, at random, f as being one of the functions proposed in the list.

SetValue( <List>, <Number>, <Object> )
    

Let _n_ be the _< Number>_. The command SetValue sets the n-th element of a free list to the current value of the object. Number _n_ can be at most 1 + length of L.

SetValue( <Dependent Object>, ? )
    

This is a special syntax that will set a dependent object to undefined without needing to fully redefine it using `=`.

SetValue( <[drop-down list](../../Action_Objects/)>, <Number n > )
    

Set _n_ as [the index of the selected element](../SelectedIndex/) in the drop-down list.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

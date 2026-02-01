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
  * [IndexOf Command](./)



English

[Česky](../../../cs/commands/IndexPrvku/) [Deutsch](../../../de/commands/IndexVon/) [English](./) [Español](../../../es/commands/ÍndiceDe/) [Français](../../../fr/commands/Position/) [Magyar](../../../hu/commands/Pozíció/) [Italiano](../../../it/commands/PosizioneDi/) [日本語](../../../ja/commands/IndexOf/) [Nederlands](../../../nl/commands/IndexVan/) [Język polski](../../../pl/commands/Pozycja/) [Türkçe](../../../tr/commands/Endeksi/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/IndexOf.adoc)

# IndexOf Command

IndexOf( <Object>, <List> )
    

Returns position of first occurrence of Object in List.

`IndexOf(5, {1, 3, 5, 2, 5, 4})` returns _3_.

__ |  When the object is not found, result is _undefined_.  
---|---  
  
IndexOf( <Object>, <List>, <Start Index> )
    

Same as above, but the search starts at given index.

  * `IndexOf(5, {1, 3, 5, 2, 5, 4}, 3)` returns _3_.

  * `IndexOf(5, {1, 3, 5, 2, 5, 4}, 4)` returns _5_.

  * `IndexOf(5, {1, 3, 5, 2, 5, 4}, 6)` returns _undefined_.




IndexOf( <Text>, <Text> )
    

Specifies the position at which the short text appears for the first time in the whole text.

`IndexOf("Ge", "GeoGebra")` returns _1_.

IndexOf( <Text>, <Text>, <Start Index> )
    

Same as above, but the search starts at given index.

`IndexOf("Ge", "GeoGebra",2)` returns _4_.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

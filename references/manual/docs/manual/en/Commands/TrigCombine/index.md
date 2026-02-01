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
  * [TrigCombine Command](./)



English

[Česky](../../../cs/commands/TrigonometrickyUpravit/) [Deutsch](../../../de/commands/TrigKombiniere/) [English](./) [Español](../../../es/commands/TrigCombina/) [Français](../../../fr/commands/TrigoCombiner/) [Magyar](../../../hu/commands/TrigEgyesít/) [Italiano](../../../it/commands/TrigCombina/) [日本語](../../../ja/commands/TrigCombine/) [Nederlands](../../../nl/commands/Goniometrie_Combineer/) [Język polski](../../../pl/commands/ZwińTryg/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/TrigCombine.adoc)

# TrigCombine Command

TrigCombine( <Expression> )
    

Combines products of trigonometric terms into sums, or combines sums of trigonometric terms into an expression containing only a trigonometric function.

  * `TrigCombine(sin(x) cos(3x))` gives \\(\frac{1}{2} \sin \left( 4 x \right) - \frac{1}{2} \sin \left( 2 x \right)\\)

  * `TrigCombine(sin(x) + cos(x))` gives \\(\sqrt{2} \cos \left( x - \frac{1}{4} \pi \right)\\).




TrigCombine( <Expression>, <Target Function> )
    

Combines the terms of a trigonometric expression into an equivalent expression, containing only the given target function.

`TrigCombine(sin(x) + cos(x), sin(x))` gives \\(\sqrt{2} \sin \left( x + \frac{1}{4} \pi \right)\\).

__ | 

  * In the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/) undefined variables can be used as well.

  
---|---  
  
`TrigCombine(sin(p) cos(3p))` gives \\(\frac{1}{2} \sin \left( 4 p \right) - \frac{1}{2} \sin \left( 2 p \right)\\).

  * See also [TrigExpand Command](../TrigExpand/) and [TrigSimplify Command](../TrigSimplify/).




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

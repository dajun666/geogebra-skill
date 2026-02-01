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
  * [SurdText Command](./)



English

[Česky](../../../cs/commands/IracionalniText/) [Deutsch](../../../de/commands/IrrationalerText/) [English](./) [Español](../../../es/commands/TextoIrracional/) [Français](../../../fr/commands/TexteMath/) [Magyar](../../../hu/commands/GyökösAlak/) [Italiano](../../../it/commands/IrrazionaleInTesto/) [日本語](../../../ja/commands/SurdText/) [Nederlands](../../../nl/commands/TekstIrrationaal/) [Język polski](../../../pl/commands/NiewymiernaPostać/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/SurdText.adoc)

# SurdText Command

SurdText( <Point> )
    

Creates a text representation of the point, with coordinates in the form \\(\frac{a+b\sqrt{c}}{d}\\).

`SurdText((2.414213562373095, 1.414213562373095))` creates the text _(\\(1 + \sqrt{2}, \sqrt{2})\\)_

SurdText( <Number> )
    

Creates a text representation of the number in the form \\(\frac{a+b\sqrt{c}}{d}\\).

  * `SurdText(2.414213562373095)` creates the text _\\(1 + \sqrt{2}\\)_

  * `SurdText(2.439230484541326)` creates the text _\\(\frac{7+3 \sqrt{3} }{5}\\)_




SurdText( <Number>, <List> )
    

Creates a text representation of the number, rewritten as a multiple of the constants in the list. If the list is empty, the command uses a list of common constants.

  * `SurdText(3.718281828459045, {exp(1)})` creates the text _\\(e + 1\\)_

  * `SurdText(5.382332347441762, {sqrt(2), sqrt(3), sqrt(5)})` creates the text _\\( \sqrt{5} + \sqrt{3} + \sqrt{2}\\)_

  * `SurdText(1.693147180559945, {ln(2)})` creates the text _\\( \ln(2) + 1\\)_




__ | 

  * In order to use this command in a Text object, the option **_LaTeX Formula_** needs to be enabled in the _Text_ tab of the ![Menu-options.svg](../../_images/16px-Menu-options.svg.png) [Properties Dialog](../../Properties_Dialog/) of the text.
  * Since this command works with a rounded decimal number as input, in some cases the result might be unexpected.
  * If a suitable answer can't be found, the number will be returned. For example, the command `SurdText(1.23456789012345)` returns _1.23456789012345_.
  * See also the [FractionText](../FractionText/) and [ScientificText](../ScientificText/) commands.

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

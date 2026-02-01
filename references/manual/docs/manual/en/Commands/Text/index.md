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
  * [Text Command](./)



English

[Česky](../../../cs/commands/Text/) [Deutsch](../../../de/commands/Text/) [English](./) [Español](../../../es/commands/Texto/) [Français](../../../fr/commands/Texte/) [Magyar](../../../hu/commands/Szöveg/) [Italiano](../../../it/commands/Testo/) [日本語](../../../ja/commands/Text/) [Nederlands](../../../nl/commands/Tekst/) [Język polski](../../../pl/commands/Tekst/) [Türkçe](../../../tr/commands/Metin/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Text.adoc)

# Text Command

Text( <Object> )
    

Creates a [text](../../Texts/) containing the formula of the given object.

If _a = 2_ and _c = a 2_, then `Text(c)` creates the text _"4"_.

__ |  By default, values are substituted to the corresponding variables.  
---|---  
  
Text( <Object>, <Boolean for Substitution of Variables> )
    

Creates a text containing the formula of the given object. The Boolean variable determines whether values are substituted to variables (_true_) or variable names are shown in the text (_false_).

If _a = 2_ and _c = a 2_, then

  * `Text(c, true)` creates the text _"4"_ and

  * `Text(c, false)` creates the text _"a 2"_.




Text( <Object>, <Point> )
    

Creates a text containing the formula of the given object at the given position (point).

`Text("hello", (2, 3))` creates the text _"hello"_ at _(2, 3)_.

Text( <Object>, <Point>, <Boolean for Substitution of Variables> )
    

Creates a text containing the formula of the given object at the given position (point). The Boolean variable determines whether values are substituted to variables (_true_) or variable names are shown in the text (_false_).

If _a = 2_ and _c = a 2_, then `Text(c, (2, 1), true)` creates the text _"4"_ at _(2, 1)_.

Text( <Object>, <Point>, <Boolean for Substitution of Variables>, <Boolean for LaTeX formula> )
    

Creates a text containing the formula of the given object at the given position (point). The first Boolean variable determines whether values are substituted to variables (_true_) or variable names are shown in the text (_false_). If the second Boolean variable is _true_ , the text is rendered using [LaTeX](../../LaTeX/).

If _a = 2_ and _c = a 2_, then `Text(c, (2, 1), true, true)` creates the LaTeX text _"4"_ at _(2, 1)_.

Text( <Object>, <Point>, <Boolean for Substitution of Variables>, <Boolean for LaTeX formula>, <Horizontal alignment [-1|0|1]>, <Vertical alignment [-1|0|1]> )
    

Creates a text containing the formula of the given object at the given position (point). The first Boolean variable determines whether values are substituted to variables (_true_) or variable names are shown in the text (_false_). If the second Boolean variable is _true_ , the text is rendered using [LaTeX](../../LaTeX/). The values -1, 0, 1 define the horizontal and vertical alignment, shifting the text from the default position respectively as follows:

  * -1: horizontal shift leftwards / vertical shift downwards

  * 0: centers the text object horizontally / vertically at the given point

  * 1: horizontal shift rightwards / vertical shift upwards




If _a = 2_ and _c = a 2_, then `Text(c, (2, 1), true, true, -1, 0)` creates the LaTeX text _"4"_ to the left of _(2, 1)_ , and vertically aligned with the point.

__ |  See also ![Mode text.svg](../../_images/22px-Mode_text.svg.png) [Text](../../tools/Text/) tool.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

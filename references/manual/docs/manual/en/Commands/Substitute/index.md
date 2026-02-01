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
  * [Substitute Command](./)



English

[Česky](../../../cs/commands/Substituce/) [Deutsch](../../../de/commands/Ersetze/) [English](./) [Español](../../../es/commands/Sustituye/) [Français](../../../fr/commands/Substituer/) [Magyar](../../../hu/commands/Helyettesít/) [Italiano](../../../it/commands/Sostituisci/) [日本語](../../../ja/commands/Substitute/) [Nederlands](../../../nl/commands/Vervangen/) [Język polski](../../../pl/commands/Podstaw/) [Türkçe](../../../tr/commands/YerineKoy/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Substitute.adoc)

# Substitute Command

## CAS Syntax

Substitute( <Expression>, <from>, <to> )
    

Replaces in _expression_ all occurrences of _from_ with _to_ and evaluates the result when variables are substituted with values.

  * `Substitute((3 m - 3)^2 - (m + 3)^2, m, a)` yields _8 a 2 \- 24 a_.

  * `Substitute((3 m - 3)^2 - (m + 3)^2, m, 2)` yields _-16_.




Substitute( <Expression>, <Substitution List> )
    

Replaces in _expression_ every occurrence of the variables in the _substitution list_ with the corresponding terms or values, and evaluates numerical substitutions.

  * `Substitute(2x + 3y - z, {x = a, y = 2, z = b})` yields _2a - b + 6_.

  * `Substitute(2x + 3y - z, x = a, y = 2, z = b)` yields _2a - b + 6_.




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

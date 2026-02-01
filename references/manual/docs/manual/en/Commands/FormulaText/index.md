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
  * [FormulaText Command](./)



English

[Česky](../../../cs/commands/LaTeX/) [Deutsch](../../../de/commands/FormelText/) [English](./) [Español](../../../es/commands/FórmulaTexto/) [Français](../../../fr/commands/LaTeX/) [Magyar](../../../hu/commands/LaTeX/) [Italiano](../../../it/commands/LaTeX/) [日本語](../../../ja/commands/FormulaText/) [Nederlands](../../../nl/commands/LaTeX/) [Język polski](../../../pl/commands/FormułaTekstowa/) [Türkçe](../../../tr/commands/LaTeX/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/FormulaText.adoc)

# FormulaText Command

FormulaText( <Object> )
    

Returns the formula that defines the object as a LaTeX text. Values are substituted for variables by default.

Let _a = 2_ and _f(x) = a x 2_. `FormulaText(f)` returns _2 x 2_ (as a LaTeX text).

__ |  In GeoGebra Classic v.5, the command `FormulaText($1)` returns the content of cell 1 of the CAS View as a LaTeX text.  
---|---  
  
FormulaText( <Object>, <Boolean for Substitution of Variables> )
    

Returns the formula that defines the object as a LaTeX text. The Boolean variable determines if values are substituted for variables (_true_) or if variable names are shown in the text (_false_).

Let _a = 2_ and _f(x) = a x 2_.

`FormulaText(f, true)` returns _2 x 2_ (as a LaTeX text).

`FormulaText(f, false)` returns _a x 2_ (as a LaTeX text).

FormulaText( <Object>, <Boolean for Substitution of Variables>, <Boolean Show Name> )
    

Returns the formula that defines the object as a LaTeX text. The first Boolean variable determines if values are substituted for variables (_true_) or if variable names are shown in the text (_false_), the second Boolean variable determines if the object name is shown in the text (_true_) or not (_false_).

Let _a = 2_ and _f(x) = a x 2_.

`FormulaText(f, true, true)` returns _f(x) = 2 x 2_ (as a LaTeX text).

`FormulaText(f, false, false)` returns _a x 2_ (as a LaTeX text).

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

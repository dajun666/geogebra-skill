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
  * [ParseToFunction Command](./)



English

[Česky](../../../cs/commands/PrelozitNaFunkci/) [Deutsch](../../../de/commands/VerwandleInFunktion/) [English](./) [Español](../../../es/commands/TextoAFunción/) [Français](../../../fr/commands/AnalyserFonction/) [Magyar](../../../hu/commands/FüggvénykéntMegad/) [Italiano](../../../it/commands/AnalizzaFunzione/) [日本語](../../../ja/commands/ParseToFunction/) [Nederlands](../../../nl/commands/ParseToFunction/) [Język polski](../../../pl/commands/InterpretujJakoFunkcję/) [Türkçe](../../../tr/commands/İşleveDöndür/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/ParseToFunction.adoc)

# ParseToFunction Command

ParseToFunction( <Text> )
    

Parses the text containing the function definition and creates the corresponding [function](../../Functions/).

  * ` ParseToFunction("x^2")` creates the function _f_(_x_) = _x_ 2 _._

  * ` ParseToFunction("t+2/t")` creates the function _f_(_t_) = _t_ \+ 2/_t_.




ParseToFunction( <Function>, <Text> )
    

Parses the string and stores the result to a [function](../../Functions/) _f_ , which must be defined and [free](../../Free_Dependent_and_Auxiliary_Objects/) before the command is used.

Define ` f(x) = 3x² + 2` and ` text1 = "f(x) = 3x + 1"`. ` ParseToFunction(f, text1)` returns _f(x) = 3x +1_.

ParseToFunction( <Text>, <List of variables> )
    

Parses the text containing the function definition and creates the corresponding [function](../../Functions/) of the variables defined in the list.

` ParseToFunction("2u+3v",{"u", "v"})` creates the function _a(u,v) = 2u + 3v_.

__ |  See also [ParseToNumber](../ParseToNumber/) command.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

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
  * [ParseToNumber Command](./)



English

[Česky](../../../cs/commands/PrelozitNaCislo/) [Deutsch](../../../de/commands/VerwandleInZahl/) [English](./) [Español](../../../es/commands/TextoANúmero/) [Français](../../../fr/commands/AnalyserNombre/) [Magyar](../../../hu/commands/SzámkéntMegad/) [Italiano](../../../it/commands/AnalizzaNumero/) [日本語](../../../ja/commands/ParseToNumber/) [Nederlands](../../../nl/commands/ParseToNumber/) [Język polski](../../../pl/commands/InterpretujJakoLiczbę/) [Türkçe](../../../tr/commands/SayıyaDöndür/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/ParseToNumber.adoc)

# ParseToNumber Command

ParseToNumber( <Number>, <Text> )
    

Parses the text and stores the result to a [number](../../Numbers_and_Angles/) _a_ , which must be defined and [free](../../Free_Dependent_and_Auxiliary_Objects/) before the command is used.

Define ` a = 3` and ` text1 = "6"`. ` ParseToNumber(a, text1)` returns _a = 6_.

__ |  This is a [scripting command](../Scripting_Commands/) which only sets the value of a number once. To convert a text _text1_ into a number which is updated dynamically, use [FromBase](../FromBase/)(text1,10).  
---|---  
  
ParseToNumber( <Text> )
    

Parses the text and stores the result to a [number](../../Numbers_and_Angles/).

`ParseToNumber("1+2+5-pi")` creates the number _a = 4.86_.

__ |  See also [ParseToFunction](../ParseToFunction/) command.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

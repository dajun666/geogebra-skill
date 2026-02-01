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
  * [FutureValue Command](./)



English

[Česky](../../../cs/commands/BudouciHodnota/) [Deutsch](../../../de/commands/Endwert/) [English](./) [Español](../../../es/commands/ValorFuturo/) [Français](../../../fr/commands/ValeurFuture/) [Magyar](../../../hu/commands/JövőbeliÉrték/) [Italiano](../../../it/commands/ValoreFuturo/) [日本語](../../../ja/commands/FutureValue/) [Nederlands](../../../nl/commands/Eindwaarde/) [Język polski](../../../pl/commands/PrzyszłaWartość/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/FutureValue.adoc)

# FutureValue Command

FutureValue( <Rate>, <Number of Periods>, <Payment>, <Present Value (optional)>, <Type (optional)> )
    

Returns the future value of an investment based on periodic, constant payments and a constant interest rate.

  * **< Rate>** Interest rate per period.

  * **< Number of Periods>** Total number of payment periods in an annuity.

  * **< Payment>** The amount paid in each period.

  * **< Present Value (optional)>** Total amount that a series of future payments is worth now. If you do not enter a value, it is assumed to be 0.

  * **< Type (optional)>** Indicates when payments are due. If you do not enter a value or you enter 0 the payment is due at the end of the period. If you enter 1 it is due at the beginning of the period.




`FutureValue(10%/12, 15, -200, 0, 1)` yields a future value of 3207.99.

__ |  Make sure that you are consistent about the units you use for `<Rate>` and `<Number of Periods>`. If you make monthly payments on a four-year loan at an annual interest rate of 10 percent, use 10%/12 for rate and 4*12 for number of payments.  
---|---  
  
__ |  For all arguments, cash paid out is represented by negative numbers and cash received by positive numbers.  
---|---  
  
__ |  See also [Payment](../Payment/), [Rate](../Rate/), [Present Value](../PresentValue/) and [Periods](../Periods/) commands.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

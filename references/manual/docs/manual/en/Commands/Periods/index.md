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
  * [Periods Command](./)



English

[Česky](../../../cs/commands/PocetObdobi/) [Deutsch](../../../de/commands/Perioden/) [English](./) [Español](../../../es/commands/Períodos/) [Français](../../../fr/commands/Périodes/) [Magyar](../../../hu/commands/IdőszakokSzáma/) [Italiano](../../../it/commands/NumeroRate/) [日本語](../../../ja/commands/Periods/) [Nederlands](../../../nl/commands/Perioden/) [Język polski](../../../pl/commands/Okresy/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Periods.adoc)

# Periods Command

Periods( <Rate>, <Payment>, <Present Value>, <Future Value (optional)>, <Type (optional)> )
    

Returns the number of periods for an annuity based on periodic, fixed payments and a fixed interest rate.

  * **< Rate>** Interest rate per period.

  * **< Payment>** The amount paid in each period.

  * **< Present Value>** Total amount that a series of future payments is worth now.

  * **< Future Value (optional)>** A cash balance you want to attain after the last payment. If you do not enter a future value, it is assumed to be 0.

  * **< Type (optional)>** Indicates when payments are due. If you do not enter a value or you enter 0 the payment is due at the end of the period. If you enter 1 it is due at the beginning of the period.




`Periods(10%/12, -200, -400, 10000)` yields a number of payments of 39.98.

`Periods(10%/12, -200, -400, 10000, 1)` yields a number of payments of 39.7.

__ |  If you make monthly payments on an annual interest rate of 10 percent, use 10%/12 for `<Rate>`.  
---|---  
  
__ |  For all arguments, cash paid out is represented by negative numbers and cash received by positive numbers.  
---|---  
  
__ |  See also [Payment](../Payment/), [Rate](../Rate/), [Present Value](../PresentValue/) and [Future Value](../FutureValue/) commands.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

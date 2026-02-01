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
  * [Iteration Command](./)



English

[Česky](../../../cs/commands/Iterace/) [Deutsch](../../../de/commands/Iteration/) [English](./) [Español](../../../es/commands/Iteración/) [Français](../../../fr/commands/Itération/) [Magyar](../../../hu/commands/Iteráció/) [Italiano](../../../it/commands/Iterazione/) [日本語](../../../ja/commands/Iteration/) [Nederlands](../../../nl/commands/Iteratie/) [Język polski](../../../pl/commands/Iteracja/) [Türkçe](../../../tr/commands/Döngü/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Iteration.adoc)

# Iteration Command

Iteration( <Function>, <Start Value>, <Number of Iterations> )
    

Iterates the function _n_ times (_n_ = number of iterations) using the given start value.

  * After defining `f(x) = x^2` the command `Iteration(f, 3, 2)` gives you the result (32)2 = 81.

  * _Repeated addition_ : To obtain the repeated addition of 7 to the number 3, define `g(x) = x + 7`, then `Iteration(g, 3, 4)` yields (((3+7) +7) +7) +7 = 31.




Iteration( <Expression>, <Variable Name>, …​, <Start Values>, <Number of Iterations> )
    

Iterates the expression _n_ times (_n_ = number of iterations) using the given start value. The result is then the last element of the output of [IterationList Command](../IterationList/), with the same parameters.

`Iteration(a^2+1,a,{(1+ί)/(sqrt(2))},5)` will do a repeated iteration on a complex number

__ |  See [IterationList Command](../IterationList/) for further details.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

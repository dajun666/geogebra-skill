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
  * [Factor Command](./)



English

[Česky](../../../cs/commands/Rozklad/) [Deutsch](../../../de/commands/Faktorisiere/) [English](./) [Español](../../../es/commands/Factoriza/) [Français](../../../fr/commands/Factoriser/) [Magyar](../../../hu/commands/SzorzatAlak/) [Italiano](../../../it/commands/Fattorizza/) [日本語](../../../ja/commands/Factor/) [Nederlands](../../../nl/commands/Ontbinden/) [Język polski](../../../pl/commands/RozkładNaCzynniki/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Factor.adoc)

# Factor Command

__ |  ![Globe.png](../../_images/64px-Globe.png) This command differs among variants of English:

  * Factor (US)
  * Factorise (UK + Aus)

  
---|---  
  
Factor( <Polynomial> )
    

Factors the polynomial.

`Factor(x^2 + x - 6)` yields _(x - 2) (x + 3)_.

__ |  This command needs to load the Computer Algebra System, so can be slow on some computers.  
---|---  
  
## CAS Syntax

In the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/) you can also use the following syntax:

Factor( <Number> )
    

Expresses a number in its prime factorization

`Factor(360)` yields _2³ 3² 5_.

Factor( <Expression>, <Variable> )
    

Factors an expression with respect to a given variable.

  * `Factor(x^2 - y^2, x)` yields _(x - y) (x + y)_ , the factorization of _x 2 \- y2_ with respect to _x_ ,

  * `Factor(x^2 - y^2, y)` yields _-(y - x) (y + x)_ , the factorization of _x 2 \- y2_ with respect to _y_.




__ |  This command factors expressions over the [Rational Numbers](https://en.wikipedia.org/wiki/Rational_number). To factor over irrational real numbers, see the [IFactor Command](../IFactor/). To factor over complex numbers, see the [CFactor Command](../CFactor/) and [CIFactor Command](../CIFactor/).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

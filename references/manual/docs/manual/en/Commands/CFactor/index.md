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
  * [CFactor Command](./)



English

[Česky](../../../cs/commands/CFaktor/) [Deutsch](../../../de/commands/KFaktorisiere/) [English](./) [Español](../../../es/commands/FactorC/) [Français](../../../fr/commands/CFactorisation/) [Magyar](../../../hu/commands/SzorzatAlakKomplex/) [Italiano](../../../it/commands/FattorizzaC/) [日本語](../../../ja/commands/CFactor/) [Nederlands](../../../nl/commands/OntbindenComplex/) [Język polski](../../../pl/commands/ZRozkładWielomianu/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/CFactor.adoc)

# CFactor Command

__ |  ![Globe.png](../../_images/64px-Globe.png) This command differs among variants of English:

  * CFactor (US)
  * CFactorise (UK + Aus)

  
---|---  
  
## CAS Syntax

CFactor( <Expression> )
    

Factorizes a given expression, allowing for complex factors.

`CFactor(x^2 + 4)` yields _(x + 2 ί) (x - 2 ί)_ , the factorization of _x 2 \+ 4_.

CFactor( <Expression>, <Variable> )
    

Factorizes an expression with respect to a given variable, allowing for complex factors.

  * `CFactor(a^2 + x^2, a)` yields _(ί x + a) (- ί x + a)_ , the factorization of _a 2 \+ x2_ with respect to _a_.

  * `CFactor(a^2 + x^2, x)` yields _(x + ί a) (x - ί a)_ , the factorization of _a 2 \+ x2_ with respect to _x_.




__ |  This command factors expressions over the [Complex Rational Numbers](https://en.wikipedia.org/wiki/Gaussian_rational). To factor over rational numbers, see the [Factor Command](../Factor/).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

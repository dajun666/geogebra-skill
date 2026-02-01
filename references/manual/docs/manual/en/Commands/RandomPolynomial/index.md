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
  * [RandomPolynomial Command](./)



English

[Česky](../../../cs/commands/NahodnyPolynom/) [Deutsch](../../../de/commands/ZufälligesPolynom/) [English](./) [Español](../../../es/commands/PolinomioAleatorio/) [Français](../../../fr/commands/PolynômeAuHasard/) [Magyar](../../../hu/commands/VéletlenPolinom/) [Italiano](../../../it/commands/PolinomioCasuale/) [日本語](../../../ja/commands/RandomPolynomial/) [Nederlands](../../../nl/commands/Toevalsveelterm/) [Język polski](../../../pl/commands/LosowyWielomian/) [Türkçe](../../../tr/commands/RastgelePolinom/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/RandomPolynomial.adoc)

# RandomPolynomial Command

RandomPolynomial( <Degree> , <Minimum for Coefficients>, <Maximum for Coefficients> )
    

Returns a randomly generated polynomial in _x_ of degree _d_ , whose (integer) coefficients are in the range from _minimum_ to _maximum_ , both included.

  * `RandomPolynomial(0, 1, 2)` yields either _1_ or _2_.

  * `RandomPolynomial(2, 1, 2)` yields a random polynomial with a degree of two and only _1_ and _2_ as coefficients, for example _2x 2 \+ x + 1_.




## CAS Syntax

The following command is only available in the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/).

RandomPolynomial( <Variable>, <Degree> , <Minimum for Coefficients>, <Maximum for Coefficients> )
    

Returns a randomly generated polynomial in _Variable_ of degree _d_ , whose (integer) coefficients are in the range from _minimum_ to _maximum_ , both included.

  * `RandomPolynomial(a, 0, 1, 2)` yields either _1_ or _2_.

  * `RandomPolynomial(a, 2, 1, 2)` yields a random polynomial with a degree of two and only _1_ and _2_ as coefficients, for example _2a 2 \+ a + 1_.




__ |  In both cases if _minimum_ or _maximum_ are not integers, _round(minimum)_ and _round(maximum)_ are used instead.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

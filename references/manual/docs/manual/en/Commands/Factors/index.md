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
  * [Factors Command](./)



English

[Česky](../../../cs/commands/Cinitele/) [Deutsch](../../../de/commands/Faktoren/) [English](./) [Español](../../../es/commands/Factores/) [Français](../../../fr/commands/Facteurs/) [Magyar](../../../hu/commands/Tényezők/) [Italiano](../../../it/commands/Fattori/) [日本語](../../../ja/commands/Factors/) [Nederlands](../../../nl/commands/Factoren/) [Język polski](../../../pl/commands/Czynniki/) [Türkçe](../../../tr/commands/Çarpanlar/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Factors.adoc)

# Factors Command

Factors( <Polynomial> )
    

Gives a list of lists of the type _{factor, exponent}_ such that the product of all these factors raised to the power of the corresponding exponents equals the given polynomial. The factors are sorted by degree in ascending order.

`Factors(x^8 - 1)` yields _{{x - 1, 1}, {x + 1, 1}, {x^2 + 1, 1}, {x^4 + 1, 1}}_.

__ |  Not all of the factors are irreducible over the reals.  
---|---  
  
Factors( <Number> )
    

Gives matrix of the type \\(\left( \begin{array}{ll} prime_1 & exponent_1 \\\ prime_2 & exponent_2 \\\prime_3 & exponent_3 \\\ \end{array} \right) \\) such that the product of all these primes raised to the power of the corresponding _exponents_ equals the given number. The primes are sorted in ascending order.

  * `Factors(1024)` yields _( 2 10 )_ , since \\(1024 = 2^{10}\\).

  * `Factors(42)` yields \\(\left( \begin{array}{ll} 2 & 1 \\\ 3 & 1 \\\7 & 1 \\\ \end{array} \right) \\), since \\(42 = 2^1・3^1・7^1\\).




__ |  See also [PrimeFactors Command](../PrimeFactors/) and [Factor Command](../Factor/).  
---|---  
  
__ |  In the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/) undefined variables can be used as input and the results are returned as proper matrices.  
---|---  
  
`Factors(a^8 - 1)` yields \\(\left( \begin{array}{cc} a - 1 & 1 \\\ a +1 & 1 \\\a^2 + 1& 1 \\\a^4 + 1& 1 \\\ \end{array} \right)\\).

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

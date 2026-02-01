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
  * [ChiSquaredTest Command](./)



English

[Deutsch](../../../de/commands/ChiQuadratTest/) [English](./) [Español](../../../es/commands/TestChiCuadrado/) [Français](../../../fr/commands/KhiCarréTest/) [Italiano](../../../it/commands/TestChiQuadro/) [日本語](../../../ja/commands/ChiSquaredTest/) [Nederlands](../../../nl/commands/Chi_Kwadraat_Test/) [Język polski](../../../pl/commands/TestChiKwadrat/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands) [Magyar [Create] ](https://github.com/geogebra/manual/new/main/hu/modules/ROOT/pages/commands) [Česky [Create] ](https://github.com/geogebra/manual/new/main/cs/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/ChiSquaredTest.adoc)

# ChiSquaredTest Command

ChiSquaredTest( <Matrix> )
    

Performs a [chi-squared test](https://en.wikipedia.org/wiki/Chi-squared_test) that compares the given matrix of observed counts against the matrix of expected counts determined by the hypothesis of independence. The matrix of expected counts is calculated internally. Each expected count is found from the row and column totals of the given matrix of observed counts using the rule: \\( \text{expected count} = \frac{\text{row total} × \text{column total}}{\text{total observed counts}} \\)

Results are returned in list form as _{Probability value, chi-squared test statistic}_.

`ChiSquaredTest({{1, 2, 1}, {3, 2, 3}})` yields _{0.69, 0.75}_.

ChiSquaredTest( <Observed List>, <Expected List> )
    

Performs a [Goodness of Fit test](https://en.wikipedia.org/wiki/Goodness_of_fit) that compares the given list of observed counts against the given list of expected counts. To compute the probability, _n_ -1 degrees of freedom are assumed, where _n_ is the number of elements in each list. For lists of different sizes the result is undefined. Results are returned in list form as _{Probability value, chi-squared test statistic}_.

`ChiSquaredTest({1, 2, 3, 4}, {3, 2, 4, 2})` yields _{0.31, 3.58}_.

ChiSquaredTest( <Observed Matrix>, <Expected Matrix> )
    

Performs a [chi-squared test](https://en.wikipedia.org/wiki/Chi-squared_test) that compares the given matrix of observed counts against the given matrix of expected counts. To compute the probability, \\((r-1)\cdot(c-1)\\) degrees of freedom are assumed, where _r_ and _c_ are the number of rows and columns in each matrix. For matrices of different size the result is undefined. Results are returned in list form as _{Probability value, chi-squared test statistic}_.

`ChiSquaredTest({{1, 2, 1}, {3, 2, 3}}, {{2, 3, 2}, {4, 2, 3}})` yields _{0.45, 1.58}_.

ChiSquaredTest( <List>, <List>, <Degrees of Freedom> )
    

Performs a [Goodness of Fit test](https://en.wikipedia.org/wiki/Goodness_of_fit) that compares the given list of observed counts against the given list of expected counts, using a specific number of degrees of freedom. Results are returned in list form as _{Probability value, chi-squared test statistic}_. For lists of different sizes the result is undefined.

`ChiSquaredTest({1, 2, 3, 4}, {3, 2, 4, 2}, 2)` yields _{0.17, 3.58}_.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

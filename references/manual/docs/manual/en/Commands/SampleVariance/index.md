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
  * [SampleVariance Command](./)



English

[Česky](../../../cs/commands/VyberovyRozptyl/) [Deutsch](../../../de/commands/Stichprobenvarianz/) [English](./) [Español](../../../es/commands/VarianzaMuestral/) [Français](../../../fr/commands/VarianceEchantillon/) [Magyar](../../../hu/commands/MintaVariancia/) [Italiano](../../../it/commands/VarianzaCampione/) [日本語](../../../ja/commands/SampleVariance/) [Nederlands](../../../nl/commands/Steekproefvariantie/) [Język polski](../../../pl/commands/WariancjaPróby/) [Türkçe](../../../tr/commands/ÖrneklemVaryans/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/SampleVariance.adoc)

# SampleVariance Command

SampleVariance( <List of Raw Data> )
    

Returns the [sample variance](https://en.wikipedia.org/wiki/Sample_variance#Population_variance_and_sample_variance) of the given list of numbers.

`SampleVariance({1, 2, 3, 4, 5})` yields _a = 2.5_.

SampleVariance( <List of Numbers>, <List of Frequencies> )
    

Returns the [sample variance](https://en.wikipedia.org/wiki/Sample_variance#Population_variance_and_sample_variance) of the given list of numbers with the specified frequencies.

`SampleVariance({1, 2, 3, 4, 5}, {3, 2, 4, 4, 1})` yields _a = 1.67_.

__ |  If the list in the ![Menu view spreadsheet.svg](../../_images/16px-Menu_view_spreadsheet.svg.png) [CAS View](../../CAS_View/) contains undefined variables, this command yields a formula for the sample variance.  
---|---  
  
`SampleVariance({a, b, c})` yields \\(\frac{1}{3} a^{2} - \frac{1}{3} ab - \frac{1}{3}ac + \frac{1}{3} b^{2} - \frac{1}{3} bc + \frac{1}{3} c^{2}\\).

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

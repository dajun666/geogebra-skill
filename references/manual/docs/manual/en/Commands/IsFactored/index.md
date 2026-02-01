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
  * [IsFactored Command](./)



English

[Česky](../../../cs/commands/JeRozlozen/) [English](./) [Español](../../../es/commands/EstáFactorizado/) [Français](../../../fr/commands/EstFactorisé/) [Italiano](../../../it/commands/TestFattorizzato/) [日本語](../../../ja/commands/IsFactored/) [Nederlands](../../../nl/commands/IsOntbonden/) [Język polski](../../../pl/commands/CzyRozłożonyNaCzyniki/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands) [Magyar [Create] ](https://github.com/geogebra/manual/new/main/hu/modules/ROOT/pages/commands) [Deutsch [Create] ](https://github.com/geogebra/manual/new/main/de/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/IsFactored.adoc)

# IsFactored Command

__ |  ![Globe.png](../../_images/64px-Globe.png) This command differs among variants of English:

  * IsFactored (US)
  * IsFactorised (UK + Aus)

  
---|---  
  
IsFactored( <Polynomial> )
    

Returns ''true'' if the polynomial is factored in \\(\mathbb Q\\) and ''false'' otherwise. In general, in order to consider a polynomial decomposition as factored, the coefficient of the leading term of each factor needs to be positive.

  * `IsFactored(x)` yields _true_  


  * `IsFactored(0.5)` yields _true_  


  * `IsFactored(5)` yields _true_  


  * `IsFactored(x^2-1)` yields _false_  


  * `IsFactored(x^2-2)` yields _true_  


  * `IsFactored(x(x+1))` yields _true_  


  * `IsFactored(x(2x+2))` yields _false_  


  * `IsFactored(x^3-1)` yields _false_  


  * `IsFactored(x(x/2+1/2))` yields _false_  


  * `IsFactored((x+1)(x^2-1))` yields _false_  


  * `IsFactored(-2x-2)` yields _false_  


  * `IsFactored(2x+2)` yields _false_  





© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

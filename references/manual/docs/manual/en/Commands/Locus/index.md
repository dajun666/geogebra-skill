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
  * [Locus Command](./)



English

[Česky](../../../cs/commands/MnozinaBodu/) [Deutsch](../../../de/commands/Ortslinie/) [English](./) [Español](../../../es/commands/LugarGeométrico/) [Français](../../../fr/commands/Lieu/) [Magyar](../../../hu/commands/MértaniHely/) [Italiano](../../../it/commands/Luogo/) [日本語](../../../ja/commands/Locus/) [Nederlands](../../../nl/commands/MeetkundigePlaats/) [Język polski](../../../pl/commands/MiejsceGeometryczne/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Locus.adoc)

# Locus Command

Locus( <Point Creating Locus Line Q>, <Point P>)
    

Returns the locus curve of the point _Q_ , which depends on the point _P_.

__ |  Point _P_ needs to be a point on an object (e. g. line, segment, circle).  
---|---  
  
Locus( <Point Creating Locus Line Q>, <Slider t>)
    

Returns the locus curve of the point _Q_ , which depends on the values assumed by the slider _t_.

Locus( <Slopefield>, <Point> )
    

Returns the locus curve which equates to the slopefield at the given point.

Locus( <f(x, y)>, <Point> )
    

Returns the locus curve which equates to the solution of the differential equation \\(\frac{dy}{dx}=f(x,y)\\) in the given point. The solution is calculated numerically.

Loci are specific object types, and appear as [auxiliary objects](../../Free_Dependent_and_Auxiliary_Objects/). Besides Locus command, they are the result of some [Discrete Math Commands](../Discrete_Math_Commands/) and [SolveODE Command](../SolveODE/). Loci are [paths](../../Geometric_Objects/) and can be used within path-related commands such as [Point](../Point/). Their properties depend on how they were obtained, see e.g. [Perimeter Command](../Perimeter/) and [First Command](../First/).

__ |  See also ![Mode locus.svg](../../_images/22px-Mode_locus.svg.png) [Locus](../../tools/Locus/) tool.  
---|---  
  
![Warning](../../_images/18px-Attention.png) **Warning**

A locus is undefined when the dependent point is the result of a [Point Command](../Point/) with two parameters, or a [PathParameter Command](../PathParameter/).

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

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
  * [Ellipse Command](./)



English

[Česky](../../../cs/commands/Elipsa/) [Deutsch](../../../de/commands/Ellipse/) [English](./) [Español](../../../es/commands/Elipse/) [Français](../../../fr/commands/Ellipse/) [Magyar](../../../hu/commands/Ellipszis/) [Italiano](../../../it/commands/Ellisse/) [日本語](../../../ja/commands/Ellipse/) [Nederlands](../../../nl/commands/Ellips/) [Język polski](../../../pl/commands/Elipsa/) [Türkçe](../../../tr/commands/Elips/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Ellipse.adoc)

# Ellipse Command

Ellipse( <Focus>, <Focus>, <Semimajor Axis Length> )
    

Creates an ellipse with two focal points and semimajor axis length.

`Ellipse((0, 1), (1, 1), 1)` yields _12x² + 16y² - 12x - 32y = -7_.

__ |  If the condition: _2*semimajor axis length > Distance between the focus points_ isn't met, you will get an hyperbola.  
---|---  
  
Ellipse( <Focus>, <Focus>, <Segment> )
    

Creates an ellipse with two focal points, where the length of the semimajor axis equals the length of the given segment.

Let _s = Segment((0,1), (2,1))_ : `Ellipse((0, 1), (2, 1), s)` yields _3x² + 4y² - 6x - 8y = 5_.

Ellipse( <Focus>, <Focus>, <Point> )
    

Creates an ellipse with two focal points passing through a given point.

`Ellipse((0, 1), (2, 1), (1,2))` yields _1x² + 2y² - 2x - 4y = -1_.

__ |  See also ![Mode ellipse3.svg](../../_images/24px-Mode_ellipse3.svg.png) [Ellipse](../../tools/Ellipse/) tool .  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

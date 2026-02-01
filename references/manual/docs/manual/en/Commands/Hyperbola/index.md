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
  * [Hyperbola Command](./)



English

[Česky](../../../cs/commands/Hyperbola/) [Deutsch](../../../de/commands/Hyperbel/) [English](./) [Español](../../../es/commands/Hipérbola/) [Français](../../../fr/commands/Hyperbole/) [Magyar](../../../hu/commands/Hiperbola/) [Italiano](../../../it/commands/Iperbole/) [日本語](../../../ja/commands/Hyperbola/) [Nederlands](../../../nl/commands/Hyperbool/) [Język polski](../../../pl/commands/Hiperbola/) [Türkçe](../../../tr/commands/Hiperbol/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Hyperbola.adoc)

# Hyperbola Command

Hyperbola( <Focus>, <Focus>, <Semimajor Axis Length> )
    

Creates a hyperbola with given focus points and semimajor axis length.

`Hyperbola((0, -4), (2, 4), 1)` yields _-8xy - 15y² + 8y = -16_.

__ |  If the condition: _0 < 2*semimajor axis length < Distance between the focus points_ isn't met, you will get an ellipse.  
---|---  
  
Hyperbola( <Focus>, <Focus>, <Segment> )
    

Creates a hyperbola with given focus points where the length of the semimajor axis equals the length of the segment.

Let `a = Segment((0,1), (2,1))`. `Hyperbola((4, 1), (-2, 1), a)` yields _-5x² + 4y² + 10x - 8y = -19_ .

Hyperbola( <Focus>, <Focus>, <Point> )
    

Creates a hyperbola with given focus points passing through a given point.

`Hyperbola((1, 1), (2, 1), (-2,-4))` yields _-2.69x² + 1.30y² + 8.07x - 2.62y = 4.52_ .

__ |  See also ![Mode hyperbola3.svg](../../_images/24px-Mode_hyperbola3.svg.png) [Hyperbola](../../tools/Hyperbola/) tool .  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

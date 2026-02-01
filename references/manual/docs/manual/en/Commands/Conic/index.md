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
  * [Conic Command](./)



English

[Česky](../../../cs/commands/Kuzelosecka/) [Deutsch](../../../de/commands/Kegelschnitt/) [English](./) [Español](../../../es/commands/Cónica/) [Français](../../../fr/commands/Conique/) [Magyar](../../../hu/commands/Kúpszelet/) [Italiano](../../../it/commands/Conica/) [日本語](../../../ja/commands/Conic/) [Nederlands](../../../nl/commands/Kegelsnede/) [Język polski](../../../pl/commands/KrzywaStożkowa/) [Türkçe](../../../tr/commands/Konik/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Conic.adoc)

# Conic Command

Conic( <Point>, <Point>, <Point>, <Point>, <Point> )
    

Returns a conic section through the five given points.

`Conic((0, -4), (2, 4), (3,1), (-2,3), (-3,-1))` yields _151x² - 37x y + 72y² + 14x - 42y = 1320_ .

__ |  If four of the points lie on one line, then the conic section is not defined.  
---|---  
  
Conic( <Number a>, <Number b>, <Number c>, <Number d>, <Number e>, <Number f> )
    

Returns a conic section \\(a\cdot x^2+d\cdot xy+b\cdot y^2+e\cdot x+f\cdot y=-c\\).

`Conic(2, 3, -1, 4, 2, -3)` yields _2x² + 4x y + 3y² + 2x - 3y = 1_ .

Conic( <List> )
    

Returns a conic section \\(a\cdot x^2+d\cdot xy+b\cdot y^2+e\cdot x+f\cdot y=-c\\).

`Conic({2, 3, -1, 4, 2, -3})` yields _2x² + 4x y + 3y² + 2x - 3y = 1_ .

__ |  See also ![Mode conic5.svg](../../_images/24px-Mode_conic5.svg.png) [Conic through 5 Points](../../tools/Conic_through_5_Points/) tool and [Coefficients](../Coefficients/) command.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

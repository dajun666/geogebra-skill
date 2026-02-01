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
  * [Axes Command](./)



English

[Česky](../../../cs/commands/Osy/) [Deutsch](../../../de/commands/Achsen/) [English](./) [Español](../../../es/commands/Ejes/) [Français](../../../fr/commands/Axes/) [Magyar](../../../hu/commands/Tengelyek/) [Italiano](../../../it/commands/Assi/) [日本語](../../../ja/commands/Axes/) [Nederlands](../../../nl/commands/Assen/) [Język polski](../../../pl/commands/Osie/) [Türkçe](../../../tr/commands/Eksenler/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Axes.adoc)

# Axes Command

Axes( <Conic> )
    

Returns the equations of the major and minor axes of a conic section.

__ |  See also [MajorAxis](../MajorAxis/) and [MinorAxis](../MinorAxis/) commands.  
---|---  
  
Axes( <Quadric> )
    

Creates the 3 axes of the given quadric.

`Axes(x^2 + y^2 + z^2= 3)` returns the three lines

_a_ : _X_ = (0, 0, 0) + _λ_ (1, 0, 0), _b_ : _X_ = (0, 0, 0) + _λ_ (0, 1, 0) and _c_ : _X_ = (0, 0, 0) + _λ_ (0, 0, 1)

__ |  Specifically:

  * if the given quadric is a _cylinder_ , the command yields the two axes of the bottom circle and the rotation axis.
  * if the given quadric is a _sphere_ , the command yields the three axes parallel to the coordinate system axes.

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

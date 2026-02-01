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
  * [Minimize Command](./)



English

[Česky](../../../cs/commands/Minimalizovat/) [Deutsch](../../../de/commands/Minimiere/) [English](./) [Español](../../../es/commands/Minimiza/) [Français](../../../fr/commands/Minimiser/) [Magyar](../../../hu/commands/MinimumKeresés/) [Italiano](../../../it/commands/Minimizza/) [日本語](../../../ja/commands/Minimize/) [Nederlands](../../../nl/commands/Minimaliseer/) [Język polski](../../../pl/commands/Minimalizuj/) [Türkçe](../../../tr/commands/EnKüçüğünüAl/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Minimize.adoc)

# Minimize Command

__ |  ![Globe.png](../../_images/64px-Globe.png) This command differs among variants of English:

  * Minimize (US)
  * Minimise (UK + Aus)

  
---|---  
  
Minimize( <Dependent number>, <Free number> )
    

Calculates the free number which gives the minimal value of the dependent number. The free number must be a slider and the slider interval will be used as the search interval. The relationship should be continuous and have only one _local_ minimum in the interval. If the construction is complicated, this command might return ? to avoid using too much processor time.

Let _a_ be a slider in [0,10] and _t1_ the right triangle with vertices _C_ = (_a_ , 0), _A_ = (0, 0) and _B_ = (0,10 - _a_). `Minimize(t1, a)` gives 0, the value of _a_ that minimizes the area of _t1_ (when the triangle degenerates into a segment).

Minimize( <Dependent Number>, <Point on Path> )
    

Calculates the position of the point which gives the minimal value of the dependent number. The point must be a point on a path and the path will be used as the search interval. The relationship should be continuous and have only one local minimum point in the interval. If the construction is complicated, this command might return ? to avoid using too much processor time.

Let _c_ be a circle, _C_ a point on it and _D_ a point outside the circle. If `f = Segment(C,D)` then `Minimize(f,C)` creates the point on _c_ having minimum distance from _D_.

__ |  See also [Maximize](../Maximize/) command.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

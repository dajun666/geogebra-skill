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
  * [FitPoly Command](./)



English

[Česky](../../../cs/commands/RegresePolynomialni/) [Deutsch](../../../de/commands/TrendPoly/) [English](./) [Español](../../../es/commands/AjustePolinómico/) [Français](../../../fr/commands/AjustPoly/) [Magyar](../../../hu/commands/GörbeillesztésPolinom/) [Italiano](../../../it/commands/RegPol/) [日本語](../../../ja/commands/FitPoly/) [Nederlands](../../../nl/commands/VeeltermRegr/) [Język polski](../../../pl/commands/RegresjaWielomianowa/) [Türkçe](../../../tr/commands/YaklaştırPolinom/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/FitPoly.adoc)

# FitPoly Command

FitPoly( <List of Points>, <Degree of Polynomial> )
    

Calculates the polynomial regression model of given _degree_ that fits the specified _points_.

`FitPoly({(-1, -1), (0, 1), (1, 1), (2, 5)}, 3)` yields _f(x) = x 3 \- 1 x2 \+ 1_.

FitPoly( <Freehand Function>, <Degree of Polynomial> )
    

Calculates the polynomial regression model of given _degree_ that fits a function drawn using the [Freehand Shape Tool](../../tools/Freehand_Shape/).

__ | 

  * To obtain a polynomial of degree _n_ the list must contain at least _n_ \+ 1 points.
  * See also [FitExp Command](../FitExp/), [FitLog Command](../FitLog/), [FitPow Command](../FitPow/) and [FitSin Command](../FitSin/).
  * When working with big/small numbers, consider normalizing them for a more accurate result. See [Normalize Command](../Normalize/).

  
---|---  
  
## CAS Syntax

FitPoly( <List of Points>, <Degree of Polynomial> )
    

Calculates the polynomial regression model of given _degree_ that fits the specified _points_.

`FitPoly({(-1, -1), (0, 1), (1, 1), (2, 5)}, 3)` yields _x 3 \- x2 \+ 1_.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

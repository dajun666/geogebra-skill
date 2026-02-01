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
  * [UnitPerpendicularVector Command](./)



English

[Česky](../../../cs/commands/JednotkovyNormVektor/) [Deutsch](../../../de/commands/Einheitsnormalvektor/) [English](./) [Español](../../../es/commands/VectorNormalUnitario/) [Français](../../../fr/commands/VecteurUnitaireOrthogonal/) [Magyar](../../../hu/commands/EgységnyiNormálVektor/) [Italiano](../../../it/commands/VersorePerpendicolare/) [日本語](../../../ja/commands/UnitPerpendicularVector/) [Nederlands](../../../nl/commands/Eenheidsnormaalvector/) [Język polski](../../../pl/commands/WersorProstopadły/) [Türkçe](../../../tr/commands/BirimDikVektör/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/UnitPerpendicularVector.adoc)

# UnitPerpendicularVector Command

UnitPerpendicularVector( <Line>)
    

Returns the perpendicular vector with length 1 of the given line.

`UnitPerpendicularVector(3x + 4y = 5)` yields _\\(\begin{pmatrix}0.6\\\0.8\end{pmatrix}\\)_.

UnitPerpendicularVector( <Segment> )
    

Returns the perpendicular vector with length 1 of the given segment.

Let `s = Segment((1,1), (4,5))`.

`UnitPerpendicularVector(s)` yields _\\(\begin{pmatrix}-0.8\\\0.6\end{pmatrix}\\)_.

UnitPerpendicularVector( <Vector> )
    

Returns the perpendicular vector with length 1 of the given vector. The vector must be defined first.

Let v=\\(\begin{pmatrix}3\\\4\end{pmatrix}\\). `UnitPerpendicularVector(v)` yields _\\(\begin{pmatrix}-0.8\\\0.6\end{pmatrix}\\)_.

## CAS Syntax

__ |  In the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/) vectors with undefined variables are also valid input.  
---|---  
  
`UnitPerpendicularVector((a, b))` yields _(\\(\frac{-b}{\sqrt{a^2 + b^2}}\\),\\(\frac{a}{\sqrt{a^2+ b^2}}\\))_.

UnitPerpendicularVector( <Plane> )
    

Creates a unit vector orthogonal to the plane.

__ |  See also [PerpendicularVector Command](../PerpendicularVector/).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

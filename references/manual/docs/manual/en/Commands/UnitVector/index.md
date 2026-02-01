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
  * [UnitVector Command](./)



English

[Česky](../../../cs/commands/JednotkovyVektor/) [Deutsch](../../../de/commands/Einheitsvektor/) [English](./) [Español](../../../es/commands/VectorUnitario/) [Français](../../../fr/commands/VecteurUnitaire/) [Magyar](../../../hu/commands/EgységVektor/) [Italiano](../../../it/commands/Versore/) [日本語](../../../ja/commands/UnitVector/) [Nederlands](../../../nl/commands/Eenheidsvector/) [Język polski](../../../pl/commands/Wersor/) [Türkçe](../../../tr/commands/BirimVektör/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/UnitVector.adoc)

# UnitVector Command

UnitVector( <Vector> )
    

Yields a vector with length 1, which has the same direction and orientation as the given vector. The vector must be defined first.

Let _v=\\(\begin{pmatrix}3\\\4\end{pmatrix}\\)_. `UnitVector(v)` yields _\\(\begin{pmatrix}0.6\\\0.8\end{pmatrix}\\)_.

UnitVector( <Line> )
    

Yields the direction vector of the given line with length 1.

`UnitVector(3x + 4y = 5)` yields _\\(\begin{pmatrix}0.8\\\\-0.6\end{pmatrix}\\)_.

UnitVector( <Segment> )
    

Yields the direction vector of the given segment with length 1.

Let `s = Segment((1,1),(4,5))`.

`UnitVector(s)` yields _\\(\begin{pmatrix}0.6\\\0.8\end{pmatrix}\\)_.

__ |  **![Note](../../_images/18px-Bulbgraph.png)Hint:** In the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/) three-dimensional vectors and vectors with undefined variables are also valid inputs.  
---|---  
  
  * `UnitVector((a, b))` yields _(\\(\frac{a}{\sqrt{a^2 + b^2}}\\), \\(\frac{b}{\sqrt{a^2 + b^2}}\\))_.

  * `UnitVector((2, 4, 4))` yields _(\\(\frac{1}{3}\\), \\(\frac{2}{3}\\), \\(\frac{2}{3}\\))_.




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

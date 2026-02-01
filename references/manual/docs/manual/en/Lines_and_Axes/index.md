[ Manual ](https://geogebra.github.io/docs)

[Home](https://www.geogebra.org) [Resources](https://www.geogebra.org/math) [Download](https://www.geogebra.org/download)

### [Manual](../)

  *     * Commands
      * [3D Commands](../commands/3D_Commands/)
      * [Algebra Commands](../commands/Algebra_Commands/)
      * [Chart Commands](../commands/Chart_Commands/)
      * [Conic Commands](../commands/Conic_Commands/)
      * [Discrete Math Commands](../commands/Discrete_Math_Commands/)
      * [Function Commands](../commands/Functions_and_Calculus_Commands/)
      * [Geometry Commands](../commands/Geometry_Commands/)
      * [GeoGebra Commands](../commands/GeoGebra_Commands/)
      * [List Commands](../commands/List_Commands/)
      * [Logic Commands](../commands/Logic_Commands/)
      * [Optimization Commands](../commands/Optimization_Commands/)
      * [Probability Commands](../commands/Probability_Commands/)
      * [Scripting Commands](../commands/Scripting_Commands/)
      * [Spreadsheet Commands](../commands/Spreadsheet_Commands/)
      * [Statistics Commands](../commands/Statistics_Commands/)
      * [Financial Commands](../commands/Financial_Commands/)
      * [Text Commands](../commands/Text_Commands/)
      * [Transformation Commands](../commands/Transformation_Commands/)
      * [Vector and Matrix Commands](../commands/Vector_and_Matrix_Commands/)
      * [CAS Specific Commands](../commands/CAS_Specific_Commands/)
    * Tools
      * [Movement Tools](../tools/Movement_Tools/)
      * [Point Tools](../tools/Point_Tools/)
      * [Line Tools](../tools/Line_Tools/)
      * [Special Line Tools](../tools/Special_Line_Tools/)
      * [Polygon Tools](../tools/Polygon_Tools/)
      * [Circle and Arc Tools](../tools/Circle_and_Arc_Tools/)
      * [Conic Section Tools](../tools/Conic_Section_Tools/)
      * [Measurement Tools](../tools/Measurement_Tools/)
      * [Transformation Tools](../tools/Transformation_Tools/)
      * [Special Object Tools](../tools/Special_Object_Tools/)
      * [Action Object Tools](../tools/Action_Object_Tools/)
      * [General Tools](../tools/General_Tools/)
      * [CAS Tools](../tools/CAS_Tools/)
      * [Spreadsheet Tools](../tools/Spreadsheet_Tools/)
      * [3D Graphics Tools](../tools/3D_Graphics_Tools/)
      * [Custom Tools](../tools/Custom_Tools/)



Manual English

  * [Manual](../../en/)

  * [Reference](../../../reference/en/)




[](../)

  * [Manual](../)
  * [Lines and Axes](./)



English

[Česky](../../cs/Přímky_a_osy/) [Deutsch](../../de/Linien_und_Achsen/) [English](./) [Español](../../es/Rectas_y_Ejes/) [Français](../../fr/Lignes_et_Axes/) [Magyar](../../hu/Egyenesek_és_tengelyek/) [Italiano](../../it/Rette_e_assi/) [日本語](../../ja/直線と軸/) [Nederlands](../../nl/Rechten_en_assen/) [Język polski](../../pl/Proste_i_osie/) [Türkçe](../../tr/Doğrular_ve_Eksenler/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Lines_and_Axes.adoc)

# Lines and Axes

## Lines

You can enter a line as a linear equation in _x_ and _y_ or in parametric form into the Input Bar. In both cases previously defined variables (e.g. numbers, points, vectors) can be used within the equation.

__ |  You can enter a line’s name at the beginning of the input followed by a colon.  
---|---  
  
2D

  * Type in `g: 3x + 4y = 2` to enter line _g_ as a linear equation.

  * You can enter a line in parametric form thus: `g: X = (-5, 5) + t (4, -3)`

  * Define the parameters _m_ = 2 and _b_ = -1. Then, you can enter the equation `h: y = m*x + b` to get a line _h_ in y-intercept-form.




3D

  * You can enter a line in parametric form thus:

    * `g: X = (1, 6, 3) + λ (7, -4, 4)` ; or via

    * `g: Line[(1, 6, 3), Vector[(7, -4, 4)]]`

  * You can enter a line as an intersection of 2 planes, by one of the following 3 equivalent input :

    * `IntersectPath[4x+7y=46,y+z=9]`

    * `(4x + 7y = 46, y + z = 9)`

    * `7y = 46 - 4x = 7(9 - z)`




## Axes

The two coordinate axes are available in commands using the names _xAxis_ and _yAxis_.

The command `PerpendicularLine[A, xAxis]` constructs the perpendicular line to the x-axis through a given point A.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

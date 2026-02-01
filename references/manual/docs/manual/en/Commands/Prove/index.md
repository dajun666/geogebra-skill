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
  * [Prove Command](./)



English

[Česky](../../../cs/commands/Dokazat/) [Deutsch](../../../de/commands/Prüfe/) [English](./) [Español](../../../es/commands/Demuestra/) [Français](../../../fr/commands/Prouver/) [Magyar](../../../hu/commands/Bizonyít/) [Italiano](../../../it/commands/Verifica/) [日本語](../../../ja/commands/Prove/) [Nederlands](../../../nl/commands/Bewijs/) [Język polski](../../../pl/commands/Udowodnij/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Prove.adoc)

# Prove Command

Prove( <Boolean Expression> )
    

Returns whether the given boolean expression is true or false in general.

Normally, GeoGebra decides whether a [boolean expression](../../Boolean_values/) is true or not by using numerical computations. However, the Prove command uses [symbolic methods](https://en.wikipedia.org/wiki/Symbolic_computation) to determine whether a statement is _true_ or _false_ in general. If GeoGebra cannot determine the answer, the result is _undefined_.

We define three free points, `A=(1,2)`, `B=(3,4)`, `C=(5,6)`. The command `AreCollinear(A,B,C)` yields _true_ , since a numerical check is used on the current coordinates of the points. Using `Prove(AreCollinear(A,B,C))` you will get _false_ as an answer, since the three points are not collinear in general, i.e. when we change the points.

Let us define a triangle with vertices _A_ , _B_ and _C_ , and define `D=MidPoint(B,C)`, `E=MidPoint(A,C)`, `p=Line(A,B)`, `q=Line(D,E)`. Now both `p∥q` and `Prove(p∥q)` yield _true_ , since a midline of a triangle will always be parallel to the appropriate side. See also [interactive version of this example](https://www.geogebra.org/m/vhZETdtd).

__ |  See also [ProveDetails](../ProveDetails/) command, [Boolean values](../../Boolean_values/), and [GeoGebra Automated Reasoning Tools: A Tutorial](https://github.com/kovzol/gg-art-doc/tree/master/pdf/english.pdf).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

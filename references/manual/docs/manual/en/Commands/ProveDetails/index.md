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
  * [ProveDetails Command](./)



English

[Česky](../../../cs/commands/PodrobnostiDukazu/) [Deutsch](../../../de/commands/PrüfeDetails/) [English](./) [Español](../../../es/commands/DemuestraDetalles/) [Français](../../../fr/commands/PreuveDétaillée/) [Magyar](../../../hu/commands/BizonyításRészletek/) [Italiano](../../../it/commands/DettagliVerifica/) [日本語](../../../ja/commands/ProveDetails/) [Nederlands](../../../nl/commands/BewijsDetail/) [Język polski](../../../pl/commands/UdowodnijSzczegółowo/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/ProveDetails.adoc)

# ProveDetails Command

ProveDetails( <Boolean Expression> )
    

Returns some details of the result of the automated proof.

Normally, GeoGebra decides whether a [boolean expression](../../Boolean_values/) is true or not by using numerical computations. However, the ProveDetails command uses [symbolic methods](https://en.wikipedia.org/wiki/Symbolic_computation) to determine whether a statement is true or false in general. This command works like the [Prove](../Prove/) command, but also returns some details of the result as a [list](../../Lists/):

  * An empty list **{}** if GeoGebra cannot determine the answer.

  * A list with one element: **{false}** , if the statement is not true in general.

  * A list with one element: **{true}** , if the statement is always true (in all cases when the diagram can be constructed).

  * A list with more elements, containing the boolean value _true_ and another list for some so-called _non-degeneracy conditions_ , if the statement is true under certain conditions, e.g. {true, {"AreCollinear(A,B,C),AreEqual(C,D)"}}. This means that if none of the conditions are true (and the diagram can be constructed), then the statement will be true.

  * A list **{true,{" …​"}}**, if the statement is true under certain conditions, but these conditions cannot be translated to human readable form for some reasons.




Let us define a triangle with vertices _A_ , _B_ and _C_ , and define `D=MidPoint(B,C)`, `E=MidPoint(A,C)`, `p=Line(A,B)`, `q=Line(D,E)`. Now `ProveDetails(p∥q)` returns {true}, which means that if the diagram can be constructed, then the midline _DE_ of the triangle is parallel to the side _AB_.

Let _AB_ be the segment _a_ , and define `C=MidPoint(A,B)`, `b=PerpendicularBisector(A,B)`, `D=Intersect(a,b)`. Now `ProveDetails(C==D)` returns {true,{"AreEqual(A,B)"}}: it means that if the points _A_ and _B_ differ, then the points _C_ and _D_ will coincide.

Let _AB_ be the segment _a_ , and define `l=Line(A,B)`. Let _C_ be an arbitrary point on line _l_ , moreover let `b=Segment(B,C)`, `c=Segment(A,C)`. Now `ProveDetails(a==b+c)` returns {true,{"a+b==c", "b==a+c"}}: it means that if neither \\(a+b=c\\), nor \\(b=a+c\\), then \\(a=b+c\\).

It is possible that the list of the non-degeneracy conditions is not the simplest possible set. For the above example, the simplest set would be the empty set.

__ |  See also [Prove](../Prove/) command, [Boolean values](../../Boolean_values/), [GeoGebra Automated Reasoning Tools: A Tutorial](https://github.com/kovzol/gg-art-doc/tree/master/pdf/english.pdf) and [technical details of the algorithms](http://dev.geogebra.org/trac/wiki/TheoremProving).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

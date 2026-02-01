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
  * [LocusEquation Command](./)



English

[Česky](../../../cs/commands/RovniceMnozinyBodu/) [Deutsch](../../../de/commands/Ortsliniengleichung/) [English](./) [Español](../../../es/commands/EcuaciónLugar/) [Français](../../../fr/commands/EquationLieu/) [Magyar](../../../hu/commands/MértanihelyEgyenlete/) [Italiano](../../../it/commands/EquazioneLuogo/) [日本語](../../../ja/commands/LocusEquation/) [Nederlands](../../../nl/commands/VergelijkingMP/) [Język polski](../../../pl/commands/RównanieMiejscaGeometrycznego/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/LocusEquation.adoc)

# LocusEquation Command

LocusEquation( <Locus> )
    

Calculates the equation of a Locus and plots this as an Implicit Curve.

LocusEquation( <Point Creating Locus Line Q>, <Point P> )
    

Calculates the equation of a Locus by using inputs tracer point _Q_ and mover point _P_ , and plots this as an Implicit Curve.

Let us construct a parabola as a locus: Create free Points _A_ and _B_ , and Line _d_ lying through them (this will be the directrix of the parabola). Create free point _F_ for the focus. Now create _P_ on Line _d_ (the mover point), then create line _p_ as a perpendicular line to _d_ through _P_. Also create line _b_ as perpendicular bisector of Line Segment _FP_. Finally, point _Q_ (the point creating locus line) is to be created as intersection of Lines _p_ and _b_. Now `LocusEquation(Q,P)` will find and plot the exact equation of the locus.

LocusEquation( <Boolean Expression>, <Free Point> )
    

Calculates the locus of the free point such that the boolean condition is satisified.

`LocusEquation(AreCollinear(A, B, C), A)` for free points _A_ , _B_ , _C_ calculates the set of positions of _A_ that make _A_ , _B_ and _C_ collinear—i.e. a line through _B_ and C _._

__ | 

  * The Locus must be made from a Point (not from a Slider)
  * Works only for a restricted set of geometric loci, i.e. using points, lines, circles, conics. (Rays and line segments will be treated as (infinite) lines.)
  * If the locus is too complicated then it will return 'undefined'.
  * If there is no locus then the implicit curve is the empty set 0=1.
  * If the locus is the whole plane then the implicit curve is the equation 0=0.
  * The calculation is done using [Gröbner bases](https://en.wikipedia.org/wiki/Gr%C3%B6bner_basis), so sometimes extra branches of the curve will appear that were not in the original locus.
  * Further informations and examples on [geogebra.org](https://www.geogebra.org/m/KZVzqVEM). A [collection of implicit locus examples](https://www.geogebra.org/m/mbXQuvUV) is also available.
  * See also [Locus](../Locus/) command and [GeoGebra Automated Reasoning Tools: A Tutorial](https://github.com/kovzol/gg-art-doc/tree/master/pdf/english.pdf).

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

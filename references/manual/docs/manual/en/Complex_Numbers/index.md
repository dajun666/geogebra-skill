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
  * [Complex Numbers](./)



English

[Česky](../../cs/Komplexní_čísla/) [Deutsch](../../de/Komplexe_Zahlen/) [English](./) [Español](../../es/Números_complejos/) [Français](../../fr/Nombres_complexes/) [Magyar](../../hu/Komplex_számok/) [Italiano](../../it/Numeri_complessi/) [日本語](../../ja/複素数/) [Nederlands](../../nl/Complexe_getallen/) [Język polski](../../pl/Liczby_Zespolone/) [Türkçe](../../tr/Karmaşık_Sayılar/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Complex_Numbers.adoc)

# Complex Numbers

GeoGebra does not support complex numbers directly, but you can use [points and vectors](../Points_and_Vectors/) to display complex numbers in the plane and perform algebraic operations with complex numbers.

When entering the complex number 3 + 4ί into the Input Bar, the point (3, 4) is displayed in the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../Graphics_View/). The complex number is shown in rectangular form as 3 + 4ί in the ![Menu view algebra.svg](../_images/16px-Menu_view_algebra.svg.png) [Algebra View](../Algebra_View/).

__ |  You can display any point as a complex number in the ![Menu view algebra.svg](../_images/16px-Menu_view_algebra.svg.png) _Algebra View_. Open the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) [Properties Dialog](../Properties_Dialog/) for the point and select _Complex Number_ from the list of Coordinates formats on tab _Algebra_.  
---|---  
  
Unless you are in the ![Menu view cas.svg](../_images/16px-Menu_view_cas.svg.png) [CAS View](../CAS_View/) or you have previously defined a variable named _i_ , entering _i_ is recognized as the ordered pair _i_ = (0, 1) or the complex number 0 + 1ί. This means that you can use _i_ to enter complex numbers into the _Input Bar_ (e.g. _w_ = 3 + 4 _i_) of the _Algebra View_. In the CAS View use the shortcut Alt \+ i. to enter the imaginary unit ί.

Addition and subtraction:

  * `(2 + 1ί) + (1 – 2ί)` gives you the complex number 3 – 1ί.

  * `(2 + 1ί) - (1 – 2ί)` gives you the complex number 1 + 3ί.




Multiplication and division:

  * `(2 + 1ί) * (1 – 2ί)` gives you the complex number 4 – 3ί.

  * `(2 + 1ί) / (1 – 2ί)` gives you the complex number 0 + 1ί.




__ |  The usual multiplication `(2, 1)*(1, -2)` gives you the scalar product of the two vectors.  
---|---  
  
The following commands and [predefined operators](../Predefined_Functions_and_Operators/) can also be used:

  * `x(w)` or `real(w)` return the real part of the complex number _w_

  * `y(w)` or `imaginary(w)` return the imaginary part of the complex number _w_

  * `abs(w)` or `Length(w)` return the absolute value of the complex number _w_

  * `arg(w)` or `Angle(w)` return the argument of the complex number _w_




__ |  arg(w) is a number between -180° and 180°, while Angle[w] returns values between 0° and 360°.  
---|---  
  
  * `conjugate(w)` or `Reflect(w,xAxis)` return the conjugate of the complex number _w_




GeoGebra also recognizes expressions involving [real](../Numbers_and_Angles/) and complex numbers.

  * `3 + (4 + 5ί)` gives you the complex number 7 + 5ί.

  * `3 - (4 + 5ί)` gives you the complex number -1 - 5ί.

  * `3 / (0 + 1ί)` gives you the complex number 0 - 3ί.

  * `3 * (1 + 2ί)` gives you the complex number 3 + 6ί.




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

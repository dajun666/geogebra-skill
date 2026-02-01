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
  * [FractionText Command](./)



English

[Česky](../../../cs/commands/ZlomekText/) [Deutsch](../../../de/commands/BruchText/) [English](./) [Español](../../../es/commands/TextoFracción/) [Français](../../../fr/commands/FractionTexte/) [Magyar](../../../hu/commands/TörtAlak/) [Italiano](../../../it/commands/FrazioneInTesto/) [日本語](../../../ja/commands/FractionText/) [Nederlands](../../../nl/commands/TekstAlsBreuk/) [Język polski](../../../pl/commands/UłamekJakoTekst/) [Türkçe](../../../tr/commands/KesirMetni/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/FractionText.adoc)

# FractionText Command

FractionText( <Number> )
    

Creates and shows in the ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../../Graphics_View/) a LaTeX text containing the fraction form of the given number.

Given line _a: y = 1.5 x + 2_ , `FractionText(Slope(a))` creates the LaTeX text \\(\frac{3}{2}\\).

FractionText( <Point> )
    

Creates and shows in the ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../../Graphics_View/) a LaTeX text containing the fraction form of the coordinates of the given point.

Given point _A=(1.33,0.8)_ , `FractionText(A)` creates the LaTeX text _\\( \left( \frac{133}{100} ,\frac{4}{5} \right) \\)_.

FractionText( <Number>, <Boolean Single fraction>)
    

Creates and shows in the ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../../Graphics_View/) a LaTeX text containing the fraction form of the given number. The boolean sets the position of a possible negative sign of the fraction. If _true_ , the minus sign will be displayed in the numerator, if _false_ the minus sign will be displayed in front of the fraction.

Given the number _n = -0.8_ , then

  * `FractionText(n, true)` creates the LaTeX text \\(\frac{- 4}{5}\\).

  * `FractionText(n, false)` creates the LaTeX text \\(-\frac{4}{5}\\).




__ |  See also [SurdText](../SurdText/) command.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

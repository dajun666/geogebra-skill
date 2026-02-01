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
  * [Cross Command](./)



English

[Česky](../../../cs/commands/VektorovySoucin/) [Deutsch](../../../de/commands/Kreuzprodukt/) [English](./) [Español](../../../es/commands/ProductoVectorial/) [Français](../../../fr/commands/ProduitVectoriel/) [Magyar](../../../hu/commands/VektoriálisSzorzat/) [Italiano](../../../it/commands/ProdottoVettore/) [日本語](../../../ja/commands/Cross/) [Nederlands](../../../nl/commands/Vectorieel_Product/) [Język polski](../../../pl/commands/IloczynWektorowy/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Cross.adoc)

# Cross Command

Cross( <Vector u> , <Vector v> )
    

Calculates the [cross product](https://en.wikipedia.org/wiki/Cross_product) of _u_ and _v_. Instead of vectors you can also use lists.

  * `Cross((1, 3, 2), (0, 3, -2))` yields _(-12, 2, 3)_

  * `Cross({1, 1, 1}, {-1, -1, -1})` yields _{0, 0, 0}_




For 2D vectors or points the result is the _z_ -coordinate of the actual cross product.

`Cross((1,2),(4,5))` yields -3.

__ |  If a vector in the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/) contains undefined variables, the command yields a formula for the cross product, e.g. `Cross((a, b, c), (d, e, f))` yields _(b f - c e, -a f + c d, a e - b d)_.  
---|---  
  
__ | 

  * You can also use the [operator](../../Predefined_Functions_and_Operators/) `u ⊗ v`
  * See also [Dot Command](../Dot/).

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

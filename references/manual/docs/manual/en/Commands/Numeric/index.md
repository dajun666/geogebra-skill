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
  * [Numeric Command](./)



English

[Česky](../../../cs/commands/Vycislit/) [Deutsch](../../../de/commands/Numerisch/) [English](./) [Español](../../../es/commands/ValorNumérico/) [Français](../../../fr/commands/Numérique/) [Magyar](../../../hu/commands/Közelítés/) [Italiano](../../../it/commands/Numerico/) [日本語](../../../ja/commands/Numeric/) [Nederlands](../../../nl/commands/Numeriek/) [Język polski](../../../pl/commands/WartośćLiczbowa/) [Türkçe](../../../tr/commands/Sayısal/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Numeric.adoc)

# Numeric Command

## CAS Syntax

Numeric( <Expression> )
    

Tries to determine a numerical approximation of the given expression. The number of decimals depends on the global rounding you choose in the [Options Menu](../../Options_Menu/).

`Numeric(3 / 2)` yields _1.5_.

Numeric( <Expression>, <Significant Figures> )
    

Tries to determine a numerical approximation of the given expression, using the entered number of significant figures.

`Numeric(sin(1), 20)` yields _0.84147098480789650665_.

__ |  If you don't specify enough digits then you can get an apparently wrong answer due to [floating point cancelation](http://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html).  
---|---  
  
`Numeric(-500000000/785398163*sin(785398163/500000000)*1258025227.19^2+500000000/785398163*1258025227.19^2,10)` will give _4096_ but `Numeric(-500000000/785398163*sin(785398163/500000000)*1258025227.19^2+500000000/785398163*1258025227.19^2,30)` will give _0.318309886345536696694580314215_.

__ |  See also ![24px Mode numeric.svg](../../_images/24px-Mode_numeric.svg.png) [Numeric](../../tools/Numeric/) tool.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

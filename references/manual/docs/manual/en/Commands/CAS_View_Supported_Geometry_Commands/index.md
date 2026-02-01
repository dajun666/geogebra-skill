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
  * [CAS View Supported Geometry Commands](./)



English

[English](./) [Español](../../../es/commands/Comandos_geométricos_compatibles_con_la_Vista_CAS/) [Français](../../../fr/commands/Commandes_Calcul_formel_Geometrie/) [Italiano](../../../it/commands/Comandi_geometrici_supportati_in_vista_CAS/) [日本語](../../../ja/CASビューがサポートする幾何コマンド/) [Język polski](../../../pl/commands/Polecenia_Geometryczne_Obsługiwane_w_Widoku_CAS/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands) [Nederlands [Create] ](https://github.com/geogebra/manual/new/main/nl/modules/ROOT/pages/commands) [Magyar [Create] ](https://github.com/geogebra/manual/new/main/hu/modules/ROOT/pages/commands) [Deutsch [Create] ](https://github.com/geogebra/manual/new/main/de/modules/ROOT/pages/commands) [Česky [Create] ](https://github.com/geogebra/manual/new/main/cs/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/CAS_View_Supported_Geometry_Commands.adoc)

# CAS View Supported Geometry Commands

From GeoGebra 5 onwards, the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/) supports exact versions of the following _Geometry Commands_.

## Exact Calculations

Command | ![Tool Evaluate.gif](../../_images/Tool_Evaluate.gif) [Evaluate](../../tools/Evaluate/) | ![Tool Numeric.gif](../../_images/Tool_Numeric.gif) [Numeric](../../tools/Numeric/) or Input, _Rounding 2 Decimal Places_  
---|---|---  
**Angle[(1,0),(0,0),(1,2)]** | \\(arctan \left( 2 \right)\\) | **Numeric** : 1.11 **Input** : 63.43° _or_ 1.11 rad _according Angle Unit selected_  
**AngleBisector[(0,1),(0,0),(1,0)]** | \\(y = x\\) | **Numeric** : \\(y = x\\) **Input** : \\(- 0.71 x +0.71 y = 0\\)  
**Circumference[x 2+y2=1/sqrt(π)]** | \\(2 \; \sqrt{\pi \; \sqrt{\pi}}\\) | 4.72  
**Distance[(0,0), x + y = 1]** Simplify[Distance[(0,0), x+y=1]] | \\( \frac{1}{\sqrt{2}}\\) \\(\frac{\sqrt{2}}{2}\\) | 0.71  
**Distance[(0,0),x+2y=4]** Simplify[Distance[(0,0),x+2y=4]] | \\(\frac{4}{\sqrt{5}}\\) \\(4 \cdot \frac{\sqrt{5}}{5}\\) | 1.79  
**Distance[(0,4),y=x^2]** Simplify[Distance[(0,4),y=x^2]] | \\(\sqrt{ \left( \frac{7}{2} - 4 \right)^{2} + \left( -\frac{1}{2} \; \sqrt{14} \right)^{2}}\\), \\(\frac{\sqrt{15}}{2}\\) | 1.94  
**Distance[(0.5,0.5),x 2+y2=1]** **Simplify[ Distance[(0.5,0.5),x 2+y2=1]]** | \\(\frac{\frac{1}{\sqrt{2}}}{\sqrt{2}} \; \sqrt{ \left( -\sqrt{2} + 1 \right) \; \left( -\sqrt{2} + 1 \right) \; \sqrt{2} \; \sqrt{2}}\\), \\(\frac{-\sqrt{2} + 2}{2}\\) | 0.29  
**Ellipse[(2,1),(5,2),(5,1)]** | \\(28 \; x^{2} - 24 \; x \; y - 160 \; x + 60 \; y^{2} - 96 \; y + 256 = 0\\) | **Numeric** : \\(28 \; x^{2} - 24 \; x \; y - 160 \; x + 60 \; y^{2} - 96 \; y + 256 = 0\\) **Input** : \\(7 \; x^{2} - 6 \; x \; y + 15 \; y^{2} - 40 \; x + - 24 \; y = - 64\\)  
**Ellipse[(2,1),(5,2),(6,1)]** | \\(32 \; x^{2} \; \sqrt{2} + 36 \; x^{2} - 224 \; x \; \sqrt{2} - 24 \; x \; y - 216 \; x \; ... \\) \\( \; ... + 32 \; \sqrt{2} \; y^{2} - 96 \; \sqrt{2} \; y + 256 \; \sqrt{2} + 68 \; y^{2} - 120 \; y + 196 = 0\\) | **Numeric** : \\(81.25 \; x^{2} - 24 \; x \; y - 532.78 \; x + 113.25 \; y^{2} - 255.76 \; y + 558.04 = 0\\) **Input** : \\(81.25 \; x^{2} - 24 \; x \; y - 532.78 \; x + 113.25 \; y^{2} - 255.76 \; y = - 558.04 \\)  
**Radius[x 2+y2=1/sqrt(π)]** | \\(\frac{\sqrt{\pi \; \sqrt{\pi}}}{\pi}\\) | 0.75  
  
## Symbolic Computations

Command | ![Tool Evaluate.gif](../../_images/Tool_Evaluate.gif) [Evaluate](../../tools/Evaluate/) | ![Tool Numeric.gif](../../_images/Tool_Numeric.gif) [Numeric](../../tools/Numeric/)  
---|---|---  
**Circle[(a,b),r]** | (y - b)² + (x - a)² = r² | ![Delete.png](../../_images/12px-Delete.png)  
**Distance[(a,b),(c,d)]** | \\(\sqrt{ \left( b - d \right)^{2} + \left( a - c \right)^{2}}\\) | \\(\sqrt{a^{2} - 2 \; a \; c + b^{2} - 2 \; b \; d + c^{2} + d^{2}}\\)  
**Distance[(a,b),p x + q y = r]** |  |   
**Line[(a,b),(c,d)]** | \\(y = \frac{x}{a - c} \; \left( b - d \right) + \frac{1}{a - c} \; \left( a \; d - b \; c \right)\\) | \\(y = \frac{a \; d - b \; c + b \; x - d \; x}{a - c}\\)  
**Line[(a,b),y=p x+q]** | \\(y = p x - a p + b\\) | \\(y = -a p + b + p x\\)  
**MidPoint[(a,b),(c,d)]** | \\( \left( \frac{a + c}{2}, \frac{b + d}{2} \right) \\) | \\( \left( 0.5 \; a + 0.5 \; c, 0.5 \; b + 0.5 \; d \right) \\)  
**PerpendicularBisector[(a,b),(c,d)]** | \\(y = \frac{-a + c}{b - d} \; x + \frac{a^{2} + b^{2} - c^{2} - d^{2}}{2 \; b - 2 \; d}\\) | \\(y = \frac{a^{2} - 2 \; a \; x + b^{2} - c^{2} + 2 \; c \; x - d^{2}}{2 \; b - 2 \; d}\\)  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

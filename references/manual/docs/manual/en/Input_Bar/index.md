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
  * [Input Bar](./)



English

[Česky](../../cs/Vstupní_pole/) [Deutsch](../../de/Eingabezeile/) [English](./) [Español](../../es/Barra_de_Entrada/) [Français](../../fr/Saisie/) [Magyar](../../hu/Parancssor/) [Italiano](../../it/Barra_di_inserimento/) [日本語](../../ja/入力バー/) [Nederlands](../../nl/Invoerveld/) [Język polski](../../pl/Pole_Wprowadzania/) [Türkçe](../../tr/Giriş_Çubuğu/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Input_Bar.adoc)

# Input Bar

## Input Bar and Algebra Input

In GeoGebra Desktop, the _Input Bar_ is by default located in the bottom of GeoGebra window. You can show it or hide it using the [View Menu](../View_Menu/) or can [change it's position](../GeoGebra_5_0_Desktop_vs_Web_and_Tablet_App/) within the GeoGebra window.

In the GeoGebra Web and Tablet Apps an _Algebra Input_ is integrated directly into the ![Menu view algebra.svg](../_images/16px-Menu_view_algebra.svg.png) [Algebra View](../Algebra_View/). Therefore, the _Input Bar_ is not displayed by default if the ![Menu view algebra.svg](../_images/16px-Menu_view_algebra.svg.png) _Algebra View_ is part of the GeoGebra window. However, the _Input Bar_ can be shown using the ![Menu-view.svg](../_images/16px-Menu-view.svg.png) _View Menu_ , replacing the _Input Field_.

Both, the _Input Bar_ and _Algebra Input_ are providing the same functionalities in GeoGebra. However, the _Algebra Input_ additionally features an _Equation Editor_ , which makes it easier for you to enter equations and expressions.

![Algebra-View.png](../_images/323px-Algebra-View.png) GeoGebra Web and Tablet Apps |  ![Algebra-View-Desktop.png](../_images/325px-Algebra-View-Desktop.png) GeoGebra Desktop  
---|---  
  
## Algebraic Input and Commands

The _Input Bar_ allows you to directly create and [redefine](../Redefine_Dialog/) mathematical objects in the ![Menu view algebra.svg](../_images/16px-Menu_view_algebra.svg.png) _Algebra View_ by entering or modifying their algebraic representations (e.g. values, coordinates, equations).

The input `f(x) = x^2` gives you the function _f_ in the ![Menu view algebra.svg](../_images/16px-Menu_view_algebra.svg.png) _Algebra View_ and its function graph in the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../Graphics_View/).

__ |  Always press Enter after typing algebraic input into the _Input Bar_.  
---|---  
  
Additionally, you may input [Commands](../Commands/) in order to easily create new or work with existing objects. For more information, please see [Geometric Objects](../Geometric_Objects/) and [General Objects](../General_Objects/).

Typing `A=(1,1)` and hitting the Enter key creates a [free](../Free_Dependent_and_Auxiliary_Objects/) point _A_ with coordinates (1, 1). Create another free point `B=(3,4)` in the same way. Then, type in `Line(A, B)` in order to create a [dependent](../Free_Dependent_and_Auxiliary_Objects/) line through both points _A_ and _B_.

You can toggle the focus between the _Input Bar_ and the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) _Graphics View_ at any time by pressing the Enter key. This allows you to enter expressions and commands into the _Input Bar_ without having to click on it first.

## Displaying Input History

After placing the cursor in the _Input Bar_ you can use the ↑ up and ↓ down arrow keys on your keyboard in order to navigate through prior input step by step. Hit the Enter key in order to transfer the selected prior input back into the _Input Bar_.

## Insert Name, Value, or Definition of an Object into the Input Bar of the GeoGebra Desktop Version

**Insert the name of an object** : Activate the ![Mode move.svg](../_images/20px-Mode_move.svg.png)[Move Tool](../tools/Move/) and select the object whose name you want to insert into the _Input Bar_. Then, press F5 on your keyboard.

__ |  The name of the object is appended to any expression you typed into the _Input Bar_ before pressing F5.  
---|---  
  
**Insert the value of an object** : To insert an object’s value (e.g. coordinates of a point `(1, 3)`, equation `3x – 5y = 12`) into the _Input Bar_ , select the ![Mode move.svg](../_images/20px-Mode_move.svg.png) _Move Tool_ and click on the object whose value you want to insert into the _Input Bar_. Then, press F4 on your keyboard.

__ |  The value of the object is appended to any expression you typed into the _Input Bar_ before pressing F4.  
---|---  
  
**Insert the definition of an object** : There are two ways of inserting an object’s definition (e.g. `A = (4, 2)`, `c = Circle(A, B)`) into the _Input Bar_.

  * Hold the Alt key and select the object to insert the object’s definition and delete whatever input might have been in the _Input Bar_ before.

  * Activate the ![Mode move.svg](../_images/20px-Mode_move.svg.png) _[Move Tool](../tools/Move/)_ and select the object whose definition you want to insert into the _Input Bar_. Then, press F3 on your keyboard.




__ |  The definition of the object replaces any expression you typed into the _Input Bar_ before pressing F3.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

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
  * [Histogram Command](./)



English

[Česky](../../../cs/commands/Histogram/) [Deutsch](../../../de/commands/Histogramm/) [English](./) [Español](../../../es/commands/Histograma/) [Français](../../../fr/commands/Histogramme/) [Magyar](../../../hu/commands/Hisztogram/) [Italiano](../../../it/commands/Istogramma/) [日本語](../../../ja/commands/Histogram/) [Nederlands](../../../nl/commands/Histogram/) [Język polski](../../../pl/commands/Histogram/) [Türkçe](../../../tr/commands/Histogram/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Histogram.adoc)

# Histogram Command

Histogram( <List of Class Boundaries>, <List of Heights> )
    

Creates a histogram with bars of the given heights. The class boundaries determine the width and position of each bar of the histogram.

`Histogram({0, 1, 2, 3, 4, 5}, {2, 6, 8, 3, 1})` creates a histogram with 5 bars of the given heights. The first bar is positioned at the interval [_0, 1_], the second bar is positioned at the interval [_1, 2_], and so on.

Histogram( <List of Class Boundaries>, <List of Raw Data>, <Boolean Use Density>, <Density Scale Factor>(optional) )
    

Creates a histogram using the raw data. The class boundaries determine the width and position of each bar of the histogram and are used to determine how many data elements lie in each class. Bar height is determined as follows

  * If _Use Density = true_ , height = (Density Scale Factor) * (class frequency) / (class width)

  * If _Use Density = false_ , height = class frequency




By default, Use Density = true and Density Scale Factor = 1. This creates a histogram with total area = n, the number of data values.

__ |  All elements of Raw Data must be within the interval of the class boundaries, otherwise “undefined” will be returned.  
---|---  
  
__ |  By convention this uses the a ≤ x < b rule for each class except for the last class which is a ≤ x ≤ b  
---|---  
  
(_Default Histogram_)

`Histogram({10, 20, 30, 40}, {10, 11, 11, 12, 18, 20, 25, 40}, true)` creates a histogram with 3 bars, with the heights 0.5 (first bar), 0.2 (second bar), and 0.1 (third bar).

This histogram has total area = 0.5*10 + 0.2*10 + 0.1*10 = 8.

(_Count Histogram_)

`Histogram({10, 20, 30, 40}, {10, 11, 11, 12, 18, 20, 25, 40}, false)` creates a histogram with 3 bars, with the heights 5 (first bar), 2 (second bar), and 1 (third bar). This histogram does not use density scaling and gives bar heights that equal the count of values in each class.

(_Relative Frequency Histogram_)

`Histogram({10, 20, 30, 40}, {10, 11, 11, 12, 18, 20, 25, 40}, true, 10/ 8)` creates a histogram with 3 bars, with the heights 0.625 (first bar), 0.25 (second bar), and 0.125 (third bar). This histogram uses density scaling to give bar heights that equal the proportion of values in each class.

If n is the number of data values, and the classes have constant width w, then Density Scale Factor = w/n creates a relative histogram.

(_Normalized Histogram_)

`Histogram({10, 20, 30, 40}, {10, 11, 11, 12, 18, 20, 25, 40}, true, 1/8)` creates a histogram with 3 bars, with the heights .0625 (first bar), .025 (second bar), and .0125 (third bar).

This histogram has total area = .0625*10 + .025*10 + .0125*10 = 1.

If n is the number of data values, then Density Scale Factor = 1/n creates a normalized histogram with total area = 1. This is useful for fitting a histogram with a density curve.

Histogram( <Boolean Cumulative>, <List of Class Boundaries>, <List of Raw Data>, <Boolean Use Density> , <Density Scale Factor> (optional) )
    

If Cumulative is true this creates a histogram where each bar height equals the frequency of the class plus the sum of all previous frequencies.

`Histogram(true, {10, 20, 30, 40}, {10, 11, 11, 12, 18, 20, 25, 40}, true)` creates a histogram with 3 bars, with the heights 0.5 (first bar), 0.7 (second bar), and 0.8 (third bar).

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

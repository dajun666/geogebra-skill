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
  * [BinomialDist Command](./)



English

[Česky](../../../cs/commands/Binomicke/) [Deutsch](../../../de/commands/Binomial/) [English](./) [Español](../../../es/commands/DistribuciónBinomial/) [Français](../../../fr/commands/Binomiale/) [Magyar](../../../hu/commands/BinomiálisEloszlás/) [Italiano](../../../it/commands/Binomiale/) [日本語](../../../ja/commands/BinomialDist/) [Nederlands](../../../nl/commands/BinomialeVerdeling/) [Język polski](../../../pl/commands/RozkładDwumianowy/) [Türkçe](../../../tr/commands/Binom/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/BinomialDist.adoc)

# BinomialDist Command

BinomialDist( <Number of Trials>, <Probability of Success> )
    

Returns a histogram of a [Binomial distribution](https://en.wikipedia.org/wiki/Binomial_distribution). The parameter _Number of Trials_ specifies the number of independent Bernoulli trials and the parameter _Probability of Success_ specifies the probability of success in one trial.

BinomialDist( <Number of Trials>, <Probability of Success>, <Boolean Cumulative> )
    

Returns a histogram of a Binomial distribution when _Cumulative_ = false. Returns a graph of a cumulative Binomial distribution when _Cumulative_ = true. First two parameters are same as above.

BinomialDist( <Number of Trials>, <Probability of Success>, <Variable Value>, <Boolean Cumulative> )
    

Let X be a Binomial random variable and let v be the variable value. Returns P( X = _v_) when _Cumulative_ = false. Returns P( X ≤ _v_) when _Cumulative_ = true. First two parameters are same as above.

BinomialDist( <Number of Trials>, <Probability of Success>, <List of values>)
    

Calculates P(_u_ ≤ X ≤ _v_) by applying the previous syntax (with _Cumulative_ = false) and adding the values obtained when the elements of the _List of values_ are used as _variable values_.

`BinomialDist(10, 0.2, {1,2,3})` yields _0.77175_ , and is equivalent to `BinomialDist(10, 0.2, 1, false)` \+ `BinomialDist(10, 0.2, 2, false)` \+ `BinomialDist(10, 0.2, 3, false)`

__ |  The syntaxes `BinomialDist(10, 0.2, {1,2,3})` and `BinomialDist(10, 0.2, 1..3)` are equivalent.  
---|---  
  
## CAS Syntax

BinomialDist( <Number of Trials>, <Probability of Success>, <Variable Value>, <Boolean Cumulative> )
    

Let X be a Binomial random variable and let v be the variable value. Returns P( X = _v_) when _Cumulative_ = false. Returns P( X ≤ _v_) when _Cumulative_ = true.

You can plot a graph with eg `f(x):=BinomialDist(100,x,36,true)-BinomialDist(100,x,23,true)`

Assume transfering three packets of data over a faulty line. The chance an arbitrary packet transfered over this line becomes corrupted is \\(\frac{1}{10}\\), hence the propability of transfering an arbitrary packet successfully is \\(\frac{9}{10}\\).

  * `BinomialDist(3, 0.9, 0, false)` yields _\\(\frac{1}{1000}\\)_ , the probability of none of the three packets being transferred successfully.

  * `BinomialDist(3, 0.9, 1, false)` yields _\\(\frac{27}{1000}\\)_ , the probability of exactly one of three packets being transferred successfully.

  * `BinomialDist(3, 0.9, 2, false)` yields _\\(\frac{243}{1000}\\)_ , the probability of exactly two of three packets being transferred successfully.

  * `BinomialDist(3, 0.9, 3, false)` yields _\\(\frac{729}{1000}\\)_ , the probability of all three packets being transferred successfully.

  * `BinomialDist(3, 0.9, 0, true)` yields _\\(\frac{1}{1000}\\)_ , the probability of none of the three packets being transferred successfully.

  * `BinomialDist(3, 0.9, 1, true)` yields _\\(\frac{7}{250}\\)_ , the probability of at most one of three packets being transferred successfully.

  * `BinomialDist(3, 0.9, 2, true)` yields _\\(\frac{271}{1000}\\)_ , the probability of at most two of three packets being transferred successfully.

  * `BinomialDist(3, 0.9, 3, true)` yields _1_ , the probability of at most three of three packets being transferred successfully.

  * `BinomialDist(3, 0.9, 4, false)` yields _0_ , the probability of exactly four of three packets being transferred successfully.

  * `BinomialDist(3, 0.9, 4, true)` yields _1_ , the probability of at most four of three packets being transferred successfully.




BinomialDist( <Number of Trials>, <Probability of Success>, <List of values>)
    

Calculates P(_u_ ≤ X ≤ _v_) by applying the previous syntax (with _Cumulative_ = false) and adding the values obtained when the elements of the _List of values_ are used as _variable values_.

`BinomialDist(10, 0.2, {1,2,3})` yields \\(\frac{1507328}{1953125}\\), and is equivalent to `BinomialDist(10, 0.2, 1, false)` \+ `BinomialDist(10, 0.2, 2, false)` \+ `BinomialDist(10, 0.2, 3, false)`

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")

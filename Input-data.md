## Structure of input data

At the moment ‘time-series data links’, ‘subscripting data links’ as well as combinations of these links are supported. A data link is a link of a VENSIM variable element to a database table column.

A subscripting data link (SDL) is used to run one VENSIM simulation for every row parameter in a database table separately. A table with multiple SDLs is used to assign more than one parameter to every independent simulation run (Fig. 1; A).

![Fig. 1](https://github.com/simsynser/SimSyn/blob/master/Images/DataStructure.jpg)
**Fig. 1.** *A) Database table with two subscripting data links (SDL); B) Database table with two time series links (TSL)*

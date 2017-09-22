SimSyn is in an initiale stage of development. So far little time has been spent on testing software functionality.
Please report any issues, bugs and weird or unexpected software behavior per [e-mail](https://github.com/simsynser). I really appreciate your help.   

## Parsing errors

Parsing errors are probably the most frequently occuring problems in SimSyn. The procedure of parsing Vensim models to code is pretty sensitive to typos, ambiguities in Vensim equations and models.

Here is a list of problems observed so far:

| No. | Type | Wrong | Right | Explanation |
| :---: | :----: | :-----: | :-----: | :-----------: |
|  1  | Equation | temp. ^ 4 * x | (temp. ^ 4) * x | ambiguous equation |
|  2  | Variable name | °C | Degree celsius | symbol error |
|  3  | Equation | DELAY1(Input, 1 ) | DELAY1(Input, 1) | empty space |
|  4  | Variable name | state | other name | name "state" is used by class object |

Moreover, only a subset of the Vensim functionality can be translated to code. Check section 1.2.7 in the [PySD documentation](https://media.readthedocs.org/pdf/pysd/master/pysd.pdf) to identify supported translator functions. 

## Uncaught errors

In case of an uncaught runtime error, an error message is reported to a log-file which is created by the system once the application is closed. The log-file named ‘SimSyn.exe.log’ is located in the SimSynEXE folder and may help fixing problems. Make sure you have writing access to the SimSynEXE folder as otherwise no error log will be generated.
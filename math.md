Need to ensure that all math expressions are correctly and consistently parsed. There are multiple different symbolic parsers/evaluators currently being used:

libSBML: used to import/export model to SBML format
http://sbml.org/Software/libSBML/5.12.0/docs/formatted/cpp-api/libsbml-math.html
muParser: used by DUNE
https://beltoforion.de/article.php?a=muparser&p=features&s=idDef1#idDef1
SymEngine: used by the GUI
supports virtually any kind of expression, presumably parsing is similar to Sympy, but haven't found documentation to link to
ExprTK: optionally used by the GUI
https://github.com/ArashPartow/exprtk/blob/master/readme.txt
todo

identify & document common subset of valid expressions that we will support
add checks to the GUI to ensure expressions are valid according to this
create test set of valid expressions, and add unit tests checking that all math parsers correctly import, export and evaluate these expressions
(long term: can probably drop muParser and ExprTk support in favour of SymEngine)
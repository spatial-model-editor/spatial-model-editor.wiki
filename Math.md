Need to ensure that all math expressions are correctly and consistently parsed. There are multiple different symbolic parsers/evaluators currently being used:

- libSBML: used to import/export math to SBML format
   - <http://sbml.org/Software/libSBML/5.18.0/docs/formatted/cpp-api/libsbml-math.html>
- muParser: used by DUNE
   - <https://beltoforion.de/article.php?a=muparser&p=features&s=idDef1#idDef1>
- SymEngine: used by the GUI
   - supports all sorts of math

For simple expressions they all work and give the same results, but they all have more complicated features which do not have the same syntax or behaviour, and also have different built-in constants.

We should probably define a subset of math expressions that we support, as well as any built-in constants or functions, and have tests to ensure that these are correctly parsed by all three libraries, and that any other expression results in a warning/error message in the GUI for the user.

- libSBML also has support for units in math, should investigate this
- longer term it might be desirable to replace muParser with SymEngine+LLVM in DUNE
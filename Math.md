We use three libraries to parse & evaluate math expressions:
- libSBML: import/export math to SBML format, evaluate math
   - <http://sbml.org/Software/libSBML/5.18.0/docs/formatted/cpp-api/libsbml-math.html>
- muParser: parse & evaluate math, used for DUNE simulations
   - <https://beltoforion.de/article.php?a=muparser&p=features&s=idDef1#idDef1>
- SymEngine: parse, symbolically manipulate & evaluate math, used by the GUI & for Pixel simulations
   - <https://github.com/symengine/symengine>

For simple expressions they all work and give the same results, but they also have more complicated features which do not have the same syntax or behaviour between different libraries, and also have different built-in constants.

There are two kinds of math expressions we have to deal with:
- reaction terms
  - must be fast to evaluate & symbolically differentiable
  - for Pixel: need to be parsed & compiled by SymEngine+LLVM
  - for DUNE: need to be symbolically differentiated (we use SymEngine) and then written in a form that muParser can parse & evaluate
  - for SBML import/export: need to be parsed by libSBML
- all other expressions (initial concentrations, analytic geometry, etc)
  - do not need high performance evaluation or symbolic manipulations
  - should support as much of the SBML standard as possible
  - only need to be parsed & evaluated by libSBML

TODO

- We should define a subset of common math that we support for reaction terms (which all three libraries support)
- For all other expressions we should use libSBML to both parse and evaluate them (and not SymEngine as we do currently), 
- libSBML also has support for checking units in math, should investigate this
- longer term it might also be desirable to replace muParser with SymEngine+LLVM in DUNE
- In SBML, the reaction rate is a math expression in terms of species and parameter `SId`s
- However, the user sees `Name`s of species and parameters
  - `Name`s are not necessarily alphanumeric, or unique, e.g. can contain spaces, `*`, `+`, etc
- Need to display equations in terms of Names, and allow user to edit them

To display:
- Start with equation in terms of `SId`s
- Have a map from `SId` to `Name`
- Modify SymEngine printer to use `Name` instead of `SId` when printing
   - NB if `Name` is not alphanumeric, i.e. cannot be parsed as symbol, then put it in quotes

User can then edit the expression, as long as they always put quotes around any `Name`s that cannot be parsed as symbols

To parse:
- Start with equation in terms of `Name`s (possibly in quotes)
- Replace "name" with corresponding `SId`
- Still have unquoted names to deal with: replace them using same logic as existing inlining code
- Can now parse the equation in terms of `SId` with SymEngine
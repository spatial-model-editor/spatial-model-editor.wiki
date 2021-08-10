## clang-tidy

- ensure CMake is generating a compilation database
  - `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON`
- to see available checks
  - `clang-tidy --list-checks --checks=*`
- to apply in-place fix to all files for the `modernize-use-nodiscard` check
  - `run-clang-tidy -header-filter='.*' -checks='-*,modernize-use-nodiscard' -fix`
- note this produced duplicate `[[nodiscard]]` entries in Qt gui headers (automoc confusion?), so removed these changes
  - `git checkout -- src/gui/*/*.hpp`

## clang-format

- to run clang-format on the changed files
  - `git diff --name-only | xargs -n1 clang-format -i`
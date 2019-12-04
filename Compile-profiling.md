Start with a fresh CMake+Ninja build:

- `mkdir build`
- `cd build`
- `export CXXFLAGS=-ftime-trace`
- `cmake .. -GNinja -DCMAKE_BUILD_TYPE=Debug [paths to static libs]`
- `ninja`

To see which `.cpp` files are slow to compile:

- Ninja log file `.ninja_log` contains start & end wall time for each compilation unit
- To list compile times of 20 slowest compilation units:
- `awk '{ printf "%.1fs - %s\n", ($2-$1)/1000.0, $4 }' .ninja_log | sort -rg | head -n 20`

To see why a `.cpp` file is slow to compile:

- The `-ftime-trace` flag on Clang produes JSON profiling info for each file
- To view, either use `chrome://tracing/` in google chrome browser, or <https://www.speedscope.app/>


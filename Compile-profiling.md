To see which cpp files are slow:
- Ninja log file `.ninja_log` contains start&end wall time for each compilation unit
- To list compile time of 20 slowest compilation units:
- `awk '{ printf "%.1fs - %s\n", ($2-$1)/1000.0, $4 }' .ninja_log | sort -rg | head -n 20`

To see why a cpp file is slow to compile:

- `export CXXFLAGS=-ftime-trace`
- `cmake .. -GNinja -DCMAKE_BUILD_TYPE=Debug`

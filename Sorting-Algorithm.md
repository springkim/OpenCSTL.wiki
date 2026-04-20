* **qsort**: Default qsort
* **msort**: Merge sort
* **tsort**: Tim sort
* **pdqsort**: Pattern-defeating Quicksort
* **rsort**: LSD Radix sort
* **pmsort**: Parallel Merge sort

### AMD Ryzen AI 9 HX 370

|ENV/SORTING|qsort|msort|tsort|pdqsort|rsort|pmsort|
|-|-|-|-|-|-|-|
|Windows/GCC|3632.33|1985.04|1897.76|1731.67|834.42|904.90|
|Windows/Clang|3579.19|1507.26|1864.56|1667.96|832.88|929.84|
|Windows/MSVC|3735.54|2239.40|2031.28|2840.16|900.42|934.35|
|Windows/TCC|5906.01|5467.04|5234.41|6196.76|2639.43|1374.25|
|Windows/NVCC|3552.48|3341.63|3122.72|3041.80|845.77|818.91|

### Intel(R) Core(TM) Ultra 9 288V

|ENV/SORTING|qsort|msort|tsort|pdqsort|rsort|pmsort|
|-|-|-|-|-|-|-|
|Linux/GCC|3062.21|1910.44|1880.95|1718.06|1144.05|928.33|
|Linux/Clang|2957.69|1500.27|1706.21|1637.62|1197.66|977.43|
|Linux/TCC|3375.22|3752.22|3594.69|4418.40|1681.73|1049.11|
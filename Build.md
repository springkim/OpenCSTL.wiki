# C Compiler



### [PellesC](https://www.pellesc.se/) (pocc)

<img height="450" alt="image" src="https://github.com/user-attachments/assets/8ff45dd7-7505-45a1-b39a-50dc6c1eb8e3" />


```bash
pocc main_ansi.c /Ze /Zx /std=C11                             # => main_ansi.obj
polink main_ansi.obj user32.lib kernel32.lib advapi32.lib     # => main_ansi.exe
main_ansi.exe
```

<details>
<summary>pocc</summary>

```
Pelles ISO C Compiler, Version 14.00.3
Copyright (c) Pelle Orinius 1999-2026

Syntax:
POCC [options] srcfile{.c|.asm}

Options:
/arch:<id>         Select target architecture
/D<name>[=<text>]  Define a preprocessor symbol
/diag:<kind>       Select diagnostic kind CLASSIC or CARET
/E                 Preprocess only (to stdout)
/Fo<outfile>       Name the output file
/fp:<model>        Set floating-point model PRECISE or FAST
/Gh                Enable hook function call
/Gi                Enable trap for signed integer overflow
/Go                Define compatibility names and use OLDNAMES.LIB
/GA                Assume _tls_index is zero for thread-local storage
/GT                Generate fiber-safe access for thread-local storage
/GX                Enable 64-bit time_t for X64
/hotpatch[:<n>]    Enable Microsoft hotpatching
/I<path>           Add a search path for #include files
/J                 Default char type is unsigned
/M                 Preprocess only; write MAKE dependencies to stdout
/MD                Enable dynamic C runtime library (POCRT*.DLL)
/MT                Enable multi-threading support (CRTMT*.LIB)
/openmp            Enable OpenMP 3.1 extensions
/O1                Same as /Os
/O2                Same as /Ot
/Ob<n>             Set inline expansion model 0, 1 or 2
/Os                Optimize, favor code space
/Ot                Optimize, favor code speed
/Ox                Perform maximum optimizations
/P                 Preprocess only (to srcfile.i)
/std:<mode>        Select language mode C23, C17, C11 or C99
/T<target>         Select output target (/T? displays a list)
/U<name>           Undefine a preprocessor symbol
/utf-8             Set source and execution character set to UTF-8
/V<n>              Set verbosity level 0, 1 or 2
/W<n>              Set warning level 0, 1 or 2
/Wd<n>             Disable warning #n
/X                 Don't search standard places for #include files
/Zc[-]             Enable colorized diagnostics
/Zd                Enable line number debugging information
/Ze                Enable Microsoft extensions
/Zg                Write function prototypes to stdout
/Zi                Enable full debugging information
/Zs                Syntax check only
/Zx                Enable Pelle's C extensions
```

</details>

<details>
<summary>pocc c version check</summary>

```c
#include <stdio.h>
int main(void) {
#ifdef __STDC_VERSION__
    printf("__STDC_VERSION__ = %ld\n", __STDC_VERSION__);
#else
    printf("__STDC_VERSION__ is not defined\n");
#endif

#ifdef __POCC__
    printf("__POCC__ = %d\n", __POCC__);
#endif

#ifdef __POCC_STDC_VERSION__
    printf("__POCC_STDC_VERSION__ = %ld\n", __POCC_STDC_VERSION__);
#endif
    return 0;
}

```

```
pocc pocc_test.c /Ze /Zx /std=C23 && polink pocc_test.obj && pocc_test.exe
__STDC_VERSION__ is not defined
__POCC__ = 1400
__POCC_STDC_VERSION__ = 202311

pocc pocc_test.c /Ze /Zx /std=C17 && polink pocc_test.obj && pocc_test.exe
__STDC_VERSION__ is not defined
__POCC__ = 1400
__POCC_STDC_VERSION__ = 201710


pocc pocc_test.c /Ze /Zx /std=C11 && polink pocc_test.obj && pocc_test.exe
__STDC_VERSION__ is not defined
__POCC__ = 1400
__POCC_STDC_VERSION__ = 201112

pocc pocc_test.c /Ze /Zx /std=C99 && polink pocc_test.obj && pocc_test.exe
__STDC_VERSION__ is not defined
__POCC__ = 1400
__POCC_STDC_VERSION__ = 199901
```

</details>

* * *

### [Dev C++](https://www.embarcadero.com/free-tools/dev-cpp/free-download)
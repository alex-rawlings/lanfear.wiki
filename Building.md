Lanfear relies on an underlying C++ library for the orbit integration. On most systems, this can be built with:

```bash
./build.sh
```

Some challenges might occur on CSC systems in Finland. In this case, the code can be built with:

```bash
_debug_shell
./build.sh
exit
```

The package can the be installed via `pip` as described in the [README](https://github.com/alex-rawlings/lanfear).
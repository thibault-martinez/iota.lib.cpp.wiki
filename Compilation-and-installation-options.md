# Custom installation directory
By default, the `make install` command will install the library globally in your system (`/usr/lib` for example).

You can change that location by using a dedicated cmake option:
```bash
cmake -DCMAKE_INSTALL_PREFIX=/destination/path ..
```

# Building tests
```bash
cmake .. -DCMAKE_BUILD_TYPE=Debug
```

# Keccak Embedded Optimizations
Please refer to the [embedded wiki page](https://github.com/thibault-martinez/iota.lib.cpp/wiki/Embedded#keccak).

Welcome to the mbench wiki!

## Quick starting Guide
### Install instructions
Install the compiler and library with:
```shell
$ ./configure && make install
```

### Compiling and running examples
Compile the benchmark examples in `examples/MESI` with:
```shell
$ mbench_bc examples/MESI/lhe.b lhe
```

Run the binary with:
```shell
$ ./lhe -o output-prefix -s 32kB:128MB
```

This will run the _load hit exclusive_ benchmark on stream of size from 32kB to 128Mb and store the performance recorded in files `output-prefix-th0.dat` and `output-prefix-th0.csv`.
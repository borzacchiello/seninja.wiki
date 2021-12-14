# CRC32

The memory model of SENinja can be valuable for reasoning on symbolic memory accesses. This can be useful, e.g., to invert a CRC32 when the implementation of the checksum uses a hash-table.

You can find a CRC32 [benchmark](https://github.com/borzacchiello/crc32-sym/blob/master/main?raw=true) in this repository: https://github.com/borzacchiello/crc32-sym.

The program takes as input (first command-line argument) the size `s` of a buffer. Then, it computes the CRC32 of two buffers of size `s`: a [randomly generated one](https://github.com/borzacchiello/crc32-sym/blob/master/main.c#L41), and a [one whose content is read from stdin](https://github.com/borzacchiello/crc32-sym/blob/master/main.c#L46). Finally, it [checks](https://github.com/borzacchiello/crc32-sym/blob/master/main.c#L21) whether the CRC32 of the two buffers is equal.

The benchmark can be useful to assess how much time SENinja takes to invert the check, thus generating a buffer with the same CRC32 with respect to the buffer generated randomly.
Note that, due to the implementation of the CRC32, the symbolic engine must handle correctly symbolic memory accesses (no concretization).

To analyze the benchmark in SENinja using the GUI, you can:
- load the binary in BinaryNinja
- start the exploration at the first instruction of `main` (`0x4006c0`)
- setup a *concrete* command line input (`tools/SENinja/Setup argv...`) with the desired size of the buffer (e.g., 64)
- run the exploration until a fork (right-click, `plugins/SENinja/Run/Continue until branch`)
- select the state at `0x40069d` (right-click, `plugins/SENinja/change current state`)
- evaluate stdin in the current state (using the python console):
``` python
>>> import seninja
>>> s = seninja.get_current_state()
>>> s.solver.evaluate(seninja.get_stdin_bv(s))
```

Alternatively, in the benchmark repository, there is a [script](https://github.com/borzacchiello/crc32-sym/blob/master/bninja_scripts/harness.py) that automatize these steps (you can use this [plugin](https://github.com/borzacchiello/BNLocalScriptLoader) to load the script in the GUI).

### Performance

The benchmarks [repository](https://github.com/borzacchiello/crc32-sym) holds some scripts to run both KLEE and angr on the same benchmark (more info in the repository itself).
The following chart summarizes the running time of SENinja with respect to both KLEE and angr (the _cross_ indicates that the experiment did not terminate within the 1h timeout):
![chart](https://raw.githubusercontent.com/wiki/borzacchiello/seninja/imgs/crc32-chart.png)

# More Examples

For more examples that show how to use the tool, look at [this](https://github.com/borzacchiello/seninja/wiki/Examples) section of the wiki.
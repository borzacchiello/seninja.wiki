# APIs

Many functionalities of SENinja can be accessed through the embedded python console of BinaryNinja.
It is also possible to write a `.py` script that uses the SENinja APIs that can be executed using the embedded python console using [this](https://github.com/borzacchiello/BNLocalScriptLoader) plugin.

This page provides some example of interaction with the SENinja APIs.

## Creating expressions

In this section, we will see how to create and manipulate concrete **bitvectors** and symbolic expressions.
The code that implements expressions lives the `/expr` subfolder and is highly inspired by [claripy](https://github.com/angr/claripy).

```python
import seninja # If you installed the plugin using the plugin manager,
               # use `import borzacchiello_seninja as seninja`

concrete_bv  = seninja.BVV(0xdeadbeef, 32)  # value, size
concrete_bv += 10
concrete_bv *= 14
concrete_bv  = concrete_bv.ZeroExt(32)
print(concrete_bv)               # <BVV64 0x000000002d80719e>
print(concrete_bv.Extract(7, 0)) # <BVV8 0x9e>
print(concrete_bv.value)         # 763392414
print(concrete_bv.as_bytes())    # b'\x00\x00\x00\x00-\x80q\x9e'

symbolic_bv  = seninja.BVS("symb", 32)  # name, size
symbolic_bv += 10
symbolic_bv *= 42
symbolic_bv  = symbolic_bv.SignExt(32)
print(symbolic_bv)               # <BVExpr64 SignExt(32, (symb + 10)*42)>
print(symbolic_bv + concrete_bv) # <BVExpr64 SignExt(32, (symb + 10)*42) + 763392414>
```

## Interacting with the state

The current active state is accessible through the python console using:
```python
import seninja
s = seninja.get_current_state()
```
### Registers

[...]

### Memory

[...]

### Solver

[...]


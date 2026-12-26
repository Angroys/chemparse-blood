# chemparse-blood: a port of the Python library chemparse in Blood

chemparse-blood is an independent port of part of the Python library [chemparse](https://github.com/gmboyer/chemparse) 0.3.2 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: chemical formulas as amounts per element. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/science.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`parse_formula` with fractions, exponents, charges, square brackets and nested parentheses

**Limits:** No digits of other scripts, and at most 200 nested parentheses. Every error is a `ValueError`. The gain on long formulas comes mostly from not copying the rest of the text after each element.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/chemparse-blood.git
cd chemparse-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("chemparse")
```

## Tests

4 tests in Blood, and 711 cases with the same result as the original. The port refused 1 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Parse 300 simple formulas | 7.13 | 1.37 | 5.2 times faster |
| Parse 200 formulas with groups | 9.91 | 1.01 | 9.9 times faster |
| Parse one formula of 300 elements | 3.77 | 0.0285 | 132 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can chemparse-blood replace the Python library chemparse?

Only for the part it covers: `parse_formula` with fractions, exponents, charges, square brackets and nested parentheses. No digits of other scripts, and at most 200 nested parentheses. Every error is a `ValueError`. The gain on long formulas comes mostly from not copying the rest of the text after each element. For input it does not cover it stops with an error. You build it yourself, and importing chemparse still loads the original.

### Is chemparse-blood faster than chemparse?

In the main task (Parse 300 simple formulas) this project measured 7.13 ms for the original and 1.37 ms for the Blood version, which is 5.2 times faster. No measured task was slower.

### Does chemparse-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.

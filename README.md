# python-barcode-blood: a port of the Python library python-barcode in Blood

python-barcode-blood is an independent port of part of the Python library [python-barcode](https://github.com/WhyNotHugo/python-barcode) 0.16.1 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: EAN, Code 39 and Code 128 barcodes. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/graphics.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`EAN8`, `EAN13`, `EAN14`, `JAN`, `Code39`, `Code128` and `Gs1_128` with `build` and `to_ascii`

**Limits:** Gives the bars only: no SVG or image files, and no writers. The original prepares a writer for every code, and the port does not, which is part of the gain. PZN, ISBN, ITF, UPC and Codabar are not included. Only the digits 0 to 9, and not those of other scripts.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/python-barcode-blood.git
cd python-barcode-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("python-barcode")
```

## Tests

4 tests in Blood, and 3912 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 200 EAN-13 codes | 1.7 | 0.854 | 2.0 times faster |
| 100 Code 128 codes of 20 characters | 2.38 | 0.391 | 6.1 times faster |
| 100 Code 39 codes of 20 characters | 0.993 | 0.354 | 2.8 times faster |
| Bars of one letter in Code 128 | 0.00193 | 0.00232 | 1.2 times slower |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can python-barcode-blood replace the Python library python-barcode?

Only for the part it covers: `EAN8`, `EAN13`, `EAN14`, `JAN`, `Code39`, `Code128` and `Gs1_128` with `build` and `to_ascii`. Gives the bars only: no SVG or image files, and no writers. The original prepares a writer for every code, and the port does not, which is part of the gain. PZN, ISBN, ITF, UPC and Codabar are not included. Only the digits 0 to 9, and not those of other scripts. For input it does not cover it stops with an error. You build it yourself, and importing python-barcode still loads the original.

### Is python-barcode-blood faster than python-barcode?

In the main task (200 EAN-13 codes) this project measured 1.7 ms for the original and 0.854 ms for the Blood version, which is 2.0 times faster. 1 of the 4 measured tasks was slower.

### Does python-barcode-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.

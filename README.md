# EEE 431 · Digital Communications

**Şevval Erbay · Bilkent University · Fall 2026**

I used MATLAB to study how efficiently a source can be encoded and how reliably a receiver can recover transmitted bits. The first assignment covers scalar quantization and lossless text compression. The second compares QPSK receivers and bit mappings in additive white Gaussian noise (AWGN).

## Assignments

| Assignment | Experiments | Files |
| --- | --- | --- |
| [1 · Source coding](Assignment%201/) | Compared uniform and Lloyd–Max quantizers on 100,000 samples of $Z = X - Y$. Implemented a variable-width Lempel–Ziv–Welch (LZW) encoder and decoder for an excerpt from *Crime and Punishment*. | [Brief](Assignment%201/Matlab1.pdf) · [MATLAB](Assignment%201/Erbay_Sevval.m) · [Report](Assignment%201/Erbay_%C5%9Eevval.pdf) |
| [2 · QPSK modulation and detection](Assignment%202/) | Derived the symbol error probability for quadrature phase shift keying (QPSK) and checked it against Monte Carlo simulations. Compared maximum likelihood (ML) and maximum a posteriori (MAP) detection, then tested natural binary and Gray labeling. | [Brief](Assignment%202/2026_Fall_MATLAB2.pdf) · [MATLAB](Assignment%202/Erbay_Sevval.m) · [Report](Assignment%202/Erbay_%C5%9Eevval.pdf) |

## Selected results

### Quantization and compression

Lloyd–Max improved the signal-to-quantization-noise ratio (SQNR) at both resolutions.

| Levels | Uniform SQNR | Lloyd–Max SQNR | Gain |
| ---: | ---: | ---: | ---: |
| 8 | 15.886 dB | 16.622 dB | +0.736 dB |
| 32 | 27.894 dB | 28.499 dB | +0.605 dB |

LZW encoded 25,106 characters in **86,059 bits**, a 31.4% reduction from the 5-bit fixed-length baseline. The decoder recovered the preprocessed text exactly.

### QPSK over AWGN

I simulated one million symbols at each signal-to-noise ratio.

- **Receiver choice.** With symbol probabilities of 0.1, 0.2, 0.3 and 0.4, MAP reduced the symbol error rate from 29.25% to 26.62% at $E_s/N_0 = 0$ dB. This was a 9.0% relative reduction compared with ML.
- **Bit labeling.** At $E_b/N_0 = 8.5$ dB, natural binary labeling produced 229 bit errors and Gray labeling produced 152 out of two million bits. Both used the same ML decisions. With Gray labeling, each pair of adjacent constellation points differs by just one bit.

## Running the simulations

Set MATLAB’s current folder to the repository root and run either command. Both scripts use seed `431` and include or generate all input data.

```matlab
run('Assignment 1/Erbay_Sevval.m')
run('Assignment 2/Erbay_Sevval.m')
```

Each script clears the workspace and closes open figures when it starts. Outputs are saved in the corresponding assignment folder.

- **Assignment 1** prints the quantization and compression results and saves ten PNG plots. Set `saveFigs = false` to skip the image files.
- **Assignment 2** saves five PNG plots and two tables, `SER_results.csv` for symbol error rates and `BER_results.csv` for bit error rates.

## License

[CC0 1.0 Universal](LICENSE)

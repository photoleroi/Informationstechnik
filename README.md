# FM-Transmitter-Simulation in GNU Radio

Simulation eines FM-Senders (Frequenzmodulation) in GNU Radio Companion mit einer sinusförmigen Nachricht. Es wird keine Hardware benötigt.

Grundlage ist Lab 3, Teil 1 der [UVic ECE Communications Labs](https://mistic-lab.github.io/ece-communications-labs/ece350/lab3/FM-transmitter-sim).

## Ziel

- Aufbau eines FM-Senders als Flowgraph
- Verständnis des Zusammenhangs zwischen Nachrichtensignal, Modulationsindex β und Spektrum
- Überprüfung der Bessel-Beziehung zwischen Träger und erstem Seitenband

## Theorie

Für eine sinusförmige Nachricht $m(t) = A_m \cos(2\pi f_m t)$ gilt:

$$s(t) = A_c \cos\big(2\pi f_c t + \beta \sin(2\pi f_m t)\big) = \mathrm{Re}\{\,A_c\, e^{j\beta\sin(2\pi f_m t)}\, e^{j2\pi f_c t}\}$$

- $f_c$: Trägerfrequenz
- $f_m$: Nachrichtenfrequenz
- $\beta$: Modulationsindex (Phasenhub)

Das Spektrum besteht aus diskreten Linien bei $f_c \pm n f_m$. Ihre Amplituden sind proportional zu den Bessel-Funktionen $J_n(\beta)$. Das Leistungsverhältnis von erstem Seitenband zu Träger beträgt

$$\Delta P = 20 \log_{10}\left|\frac{J_1(\beta)}{J_0(\beta)}\right|$$

Die Bandbreite lässt sich mit der Carson-Regel abschätzen: $B \approx 2(\beta + 1) f_m$.

## Aufbau des Flowgraphs

| Parameter | Wert |
|---|---|
| Abtastrate | 500 kHz |
| $f_m$ (Nachricht) | 5 kHz (Bereich 0–10 kHz) |
| $f_c$ (Träger) | 25 kHz (Bereich 0–100 kHz) |
| $\beta$ | 4 (Bereich 0–10, Schrittweite 0,025) |

Signalweg:

1. **Signal Source** (Float, Sine, Frequenz $f_m$)
2. **Multiply Const** (Faktor $\beta$)
3. **Throttle** (begrenzt die Rechengeschwindigkeit, da keine Hardware den Takt vorgibt)
4. **Phase Mod** (Sensitivity = 1) erzeugt $e^{j\phi}$ aus dem reellen Signal $\phi$
5. **Multiply** mit einer komplexen **Signal Source** ($e^{j2\pi f_c t}$) ergibt $s_+(t)$
6. **Complex To Real** ergibt $s(t)$
7. Visualisierung mit **QT GUI Time Sink** (für $m(t)$ und $s(t)$) und **QT GUI Frequency Sink** (für $s(t)$)
8. **File Sink** speichert das komplexe Signal

$f_m$, $f_c$ und $\beta$ lassen sich zur Laufzeit über **QT GUI Range**-Schieberegler verändern.

![Flowgraph](images/flowgraph.png)

## Ergebnisse

![m(t)](images/m_sine_time.png)
![s(t) Zeitbereich](images/s_sine_time.png)
![s(t) Spektrum](images/s_sine_fft.png)

- Die Seitenbänder liegen bei $f_c \pm n f_m$, also im Abstand von $f_m$ = 5 kHz.
- Bei Änderung von $f_m$ ändert sich der Abstand der Seitenbänder, bei Änderung von $f_c$ verschiebt sich das gesamte Spektrum.
- Überprüfung der Bessel-Beziehung für $\beta = 4$:
  - Theorie: $J_0(4) \approx -0{,}397$, $J_1(4) \approx -0{,}066$, also $\Delta P \approx -15{,}6\ \text{dB}$
  - Messung: Träger … dB, erstes Seitenband … dB, Differenz … dB

## Dateien

| Datei | Beschreibung |
|---|---|
| `FM_transmitter.grc` | GNU-Radio-Flowgraph |
| `FM_transmitter.py` | generiertes Python-Skript |
| `images/` | Screenshots der Plots |

Die erzeugte Rohdatei (`FM_TX_5kHz_sine.dat`) ist wegen ihrer Größe nicht im Repository enthalten.

## Ausführen

Getestet mit GNU Radio 3.10 (Homebrew, macOS).

```bash
brew install gnuradio
ulimit -n 10240
gnuradio-companion FM_transmitter.grc
```

Hinweise für macOS:

- `ulimit -n 10240` vor dem Start vermeidet die Fehlermeldung `vmcircbuf ... Too many open files`.
- Bei „runden“ Frequenzen (z. B. 1000 Hz bei 32 kHz Abtastrate) kann ein Time Sink eingefroren wirken, weil jedes Update dieselbe Phase zeigt. Eine leicht verstimmte Frequenz oder eine andere Update Period beseitigt das.

## Quellen

- UVic ECE Communications Labs, Lab 3: FM Signalspbpaste > FM_Transmitter_Simulation/README.md
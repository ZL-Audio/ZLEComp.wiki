Welcome to the ZLEComp wiki! If you have not downloaded ZLEComp, [download it](https://github.com/ZL-Audio/ZLEComp/releases) and try it!

# Usages

- General configuration
  - `Out Gain (dB)`: the amount of gain applied to the output signal
  - `Mix (%)`: the percent of wet(compressed) signal
  - `Over Sampling`: the rate of over-sampling
  - `RMS (ms)`: the length of buffer used in RMS calculation
    - when `RMS (ms)` equals zero, the peak value is used instead
    - when `Segment (ms)` is non-zero, the `RMS (ms)` will be forced to an integer multiple of `Segment (ms)`
  - `Lookahead (ms)`: the length of look-ahead
  - `Segment (ms)`: the length of sub-buffer
    - when `Segment (ms)` equals zero, each sub-buffer contains one sample
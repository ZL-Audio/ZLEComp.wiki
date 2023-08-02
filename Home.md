Welcome to the ZLEComp wiki! If you have not downloaded ZLEComp, [download it](https://github.com/ZL-Audio/ZLEComp/releases) and try it!

# Usages

- Output
  - `Out Gain (dB)`: the amount of gain applied to the output signal
  - `Mix (%)`: the percent of wet(compressed) signal
- Configuration
  - audio glitches may happen when the following parameters changes
  - `Over Sampling`: the rate of over-sampling
  - `RMS (ms)`: the length of buffer used in RMS calculation
    - when `RMS (ms)` equals zero, the peak value is used instead
    - when `Segment (ms)` is non-zero, the `RMS (ms)` will be forced to an integer multiple of `Segment (ms)`
  - `Lookahead (ms)`: the length of look-ahead
  - `Segment (ms)`: the length of sub-buffer
    - when `Segment (ms)` equals zero, each sub-buffer contains one sample
- Computer
  - `Threshold (dB)`: the threshold
  - `Ratio`: the ratio
  - `Knee Width`: the width of the knee
  - `Knee Depth`: the depth of the knee
  - `Knee Slope`: the slope of the knee
  - `Bound (dB)`: the maximum absolute value of compression
- Detector
  - `Side Gain (dB)`: the amount of gain applied to the side-chain signal
  - `Attack (ms)`: the attack time
  - `Release (ms)`: the release time
  - `Ext`: whether uses the external input as side-chain
  - `Audit`: whether audit the side-chain
  - (Attack) `Style`: the style of attack
  - (Release) `Style`: the style of release
  - `Smooth`: the percent of smooth applied to attack & release
  - `Stereo Link`: the percent of link between left & right channel
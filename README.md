# Mosquito Sensor: Identifying Mosquitoes by Sound

An Arduino-based listening device that records mosquito wing beats so species and sex can be identified from their audio signatures.

Built in 2017 as a student researcher with Dr. Timothy Riedel at the UT Austin DIY Diagnostics Lab.

## Goals

- Build an Arduino listening device: a microphone and preamplifier feed the Arduino's analog-to-digital converter, and the samples are saved to an SD card as WAV files
- Analyze the recordings with FFT spectrograms to identify the type and sex of each mosquito

## Device and results

| ATmega Arduino listening device | Sample spectrogram |
|---|---|
| ![The Arduino listening device](/images/device.jpg) | ![A spectrogram of a recording](/images/spectrogram.png) |

## Challenges

- Most online examples for recording audio to an SD card target the Arduino Uno, which uses a different microcontroller than the Arduino Zero
- Power supply noise was eliminated by giving the microphone amplifier its own supply
- Microphone hiss was reduced in post-processing with Audacity

## Code

| Path | Contents |
|---|---|
| `ATMEGA-Mosquito-Sensor-v1.ino` | Working design on the ATmega2560 |
| `AZ-*` | Earlier experiments on the 32-bit Arduino Zero (ADC timing, SD card writes, audio recording) |
| `APC_18_DigitalAudioRec_v3.ino` | Digital audio recording sketch |

## Tools

Arduino (C++), ATmega2560, Arduino Zero, SoX, Audacity

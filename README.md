# Crainium Voice Studio

Records speech datasets for training text-to-speech models, on Mac and Windows. The app shows a sentence, you read it into the microphone, and one key saves the take and moves on.

![Recording a sentence with a live waveform](docs/voice-recording.webp)

## Download

Get the [latest release](https://github.com/hrabafh-debug/crainium-voice-studio-updates/releases/latest):

- **Mac (Apple silicon):** the file ending in `osx-arm64.dmg`
- **Windows:** `CrainiumVoiceStudio-win-Setup.exe`

The system may warn you when you first open the app. Only continue if you trust where it comes from.

The interface is in Czech.

## How it works

1. Prepare a text file with sentences separated by `~$~` and drop it into the window.
2. Choose the output folder and sample rate (22,050 Hz suits most text-to-speech models).
3. Press the space bar to record. Press it again to save and go to the next sentence.

| Key | Action |
| --- | --- |
| Space | Record, then save and continue |
| `R` | Record the last saved sentence again |
| `Esc` | Discard the current take |
| `P` | Play the take |
| `←` `→` | Previous and next sentence |

Every action can be mapped to another key, for example on a USB keypad or a foot pedal.

![Dataset overview with recorded and remaining sentences](docs/voice-dataset.webp)

## Output

The output folder uses the LJSpeech format, which Piper, Coqui and XTTS training can read:

```
wavs/00001.wav    16-bit mono PCM
wavs/00001.txt    the text you read
metadata.csv      00001|text
```

The app trims silence and key clicks from every take, and flags takes that are clipped or too quiet.

## About this repository

It holds only finished builds and automatic updates, not the source code. The sentences in the screenshots are sample data.

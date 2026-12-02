# NLP_SpeechVisualization

## Project Overview

This project demonstrates how Python can be used to visualize and analyze speech audio. The program loads a `.wav` audio file and generates two different visualizations: a waveform and a spectrogram.

The goal of this project is to better understand how speech signals work and how they can be used in natural language processing and speech recognition.

## Required Libraries

- Librosa – Used to load and process audio files.
- Matplotlib – Used to create and display visualizations.

## Installation and Setup

1. Download or clone this GitHub repository.
2. Open the project in PyCharm.
3. Install the required libraries by entering the following command in the terminal:

   `pip install librosa matplotlib`

4. Make sure the `.wav` audio file is located in the project folder.
5. Make sure the audio filename in the Python code matches the actual file.
6. Run the Python program to generate the waveform and spectrogram.

## How the Program Works

The program performs the following steps:

- Loads the speech audio file.
- Stores the audio signal and sample rate.
- Generates a waveform showing amplitude over time.
- Generates a spectrogram showing frequency and intensity over time.
- Displays both visualizations for analysis.

## Waveform

The waveform represents the speech signal in the time domain. It shows how the amplitude changes throughout the recording. This makes it easier to identify stronger sounds, quieter sounds, and pauses in speech.

## Spectrogram

The spectrogram represents the speech signal using both time and frequency. It uses different colors to show the intensity of frequencies throughout the recording. This allows us to see details about speech that are not visible in a waveform.

## Reflection Questions

**1. What does the waveform show about the speech signal?**

The waveform shows how the amplitude of the speech changes over time. It helps identify louder sounds, quieter sounds, and pauses in the recording.

**2. What does the spectrogram show that the waveform does not?**

The spectrogram shows the different frequencies present in the speech and how they change over time. The waveform only shows amplitude over time.

**3. Where does the signal appear louder or stronger?**

The signal appears stronger in areas where the waveform has larger peaks. These areas generally represent louder parts of the recording.

**4. Do you notice any regions that appear more steady or more noisy?**

Vowel sounds generally appear more steady and have more consistent frequency patterns. Certain consonants, such as S or SH sounds, can appear more noisy and irregular.

**5. Why might a spectrogram be more useful than a waveform for speech recognition tasks?**

A spectrogram provides more information about the frequencies that make up speech. This helps speech recognition systems identify and separate different sounds, making it easier to recognize spoken words.

## What I Learned

During this project, I learned how to load and visualize audio files using Python. I also learned the difference between time-domain and time-frequency representations and why both are useful when analyzing speech.

## What Was Challenging

The most challenging part was understanding how to read the spectrogram and what the different colors and frequency patterns represent. Comparing it to the waveform helped me better understand how speech signals work.

## Conclusion

This project helped me understand how computers can process and analyze human speech. Waveforms and spectrograms provide different types of information that can be useful when developing speech recognition and other audio processing applications.

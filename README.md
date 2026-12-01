<img width="1920" height="1048" alt="pyx2" src="https://github.com/user-attachments/assets/d575657c-9eab-4725-b9e5-4adce74d7da3" />
<img width="1174" height="379" alt="pyx-github" src="https://github.com/user-attachments/assets/cb5eeff3-71c8-4ea6-97b6-5d2cb22f5bb5" />

Pyx (皮影戏) is a specialist tonal speech toolkit for tonal language study in the classroom, self-study environments and tone phonetics and speech prosody research.

<img width="1920" height="1048" alt="pyx4" src="https://github.com/user-attachments/assets/5c358c27-f201-4364-b1a8-18ac3edf2d67" />
<img width="1920" height="1048" alt="pyx2" src="https://github.com/user-attachments/assets/11b5e243-67fa-48a5-89ad-d6fd1363c59d" />
<img width="1920" height="1048" alt="pyx1" src="https://github.com/user-attachments/assets/d8d4a9dc-4fef-4d52-b962-23d837057508" />
<img width="1920" height="1048" alt="pyx5" src="https://github.com/user-attachments/assets/7896c001-8a6f-4525-a0d2-074bc6464445" />

Pyx integrates audio shadowing capabilities with pitch and tone visualisation to address the needs of tonal language learners in the classroom. Students and instructors can observe visualised tones and make recordings that can be plotted to an overlapping contour line for instant and objective visual and aural feedback.

Pyx is specifically designed for the study of Chinese languages, allowing visual insight and feedback into the actual tones of each character-associated syllable, rather than an alternative reliance on canonical tone defintions or abstracted phonological tone descriptions. The aim is to develop a useful tool for studying Chinese languages and lesser-documented dialects in particular, for which tone study remains a largely insurmountable barrier for the non-native student, but can also be used for the study of any tonal language and is intended to be adapted for independent study usage in the near future.

Pyx integrates a basic version of the qTA model (quantitative Target Approximation, see Xu, Y. & Prom-on, S. (2010-present year). qTAtrainer.praat. Available from: http://www.homepages.ucl.ac.uk/~uclyyix/qTAtrainer/) for synthetic tone contour generation.

## Features

- auto-segmentation of audio files for listening and shadowing practice
- subtitle panel per segment that can be shown or hidden
- auto and manual recording modes for shadowing audio with accompanying aural and visual feedback
- spectrogram and algorithmic tone contour visualisation for comparison of source and shadowed tone realisation
- integrated quantitative target approximation model
- recorded audio can be compared against source audio and/or a synthetic contour and awarded an accuracy score
- pitch and octave adjustment to align different voice pitches during speaker comparison
- manual contour draw tool for missed vocal pulses and octave adjustment for misaligned octave correction
- focus modelling for tone-intonation interaction analysis
- ability to integrate periogram visualisation (https://github.com/finkelbert/ProPer_Projekt/tree/master)
- researcher tools for testing tone production and perception in experiment conditions
- study tools for shadowing randomised sentences from a personalised sentence bank

## Installation

Download the right file for your computer from the releases link to the right.
(You do not need a GitHub account to download.)

WINDOWS
-------
1. Download the .zip file to run locally without installation


MAC
---
1. Which Mac do you have?  Click the Apple menu (top left) > "About This Mac".
      - If it says "Chip: Apple M1 / M2 / M3 / M4"  ->  download the file with  apple-silicon  in its name.
      - If it says "Processor: Intel"               ->  download the file with  intel  in its name.
2. Open the downloaded  .dmg  file and drag  Pyx  into  Applications.
3. The first time, open Pyx from Applications. A message will say it cannot be checked for malware. Then:
      a) Click "Done" (do not click "Move to Trash").
      b) Open  Apple menu > System Settings > Privacy & Security.
      c) Scroll down to the message about Pyx and click  "Open Anyway". Type your Mac password.
   (On an older Mac you can instead right-click the app, choose Open, then Open.)
   You only have to do this once.
4. When it asks to use the MICROPHONE, click OK.


FIRST USE
---------
- File > Open, and choose an mp3 or wav file.  Each file opens in its own tab.
- Your work is saved next to the audio file (a .srt and a .pyx file). Keep them together.
- Press the red circle to record yourself.

If the microphone seems silent:
  Windows:  Settings > Privacy & security > Microphone > allow apps to use your microphone.
  Mac:      System Settings > Privacy & Security > Microphone > switch Pyx on.


## Project background

This project was born out of a need for a shadowing tool for Chinese language learners, one that specifically allows for spectral analysis of tone within the shadowing environment. The Windows and Android-only software WorkAudioBook was the original inspiration for this project, as it is no longer supported on newer machines, and in the development of pyx the opportunity was taken to address the unique needs of the tonal language learner who adopts the shadowing technique for their pronunciation practice.    

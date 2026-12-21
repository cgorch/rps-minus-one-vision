# Rock Paper Scissors Minus One: Vision-Based Decision System

A Python notebook that looks at **one photo of both players' hands** and recommends **which hand to keep** in a round of Rock Paper Scissors Minus One (RPS-1). It combines computer vision (hand detection and gesture recognition) with a game-theory strategy calculator.

Course project for AISE 3350A (Cyber-Physical Systems), Western University. Team of 3.

![Demo: original photo, notebook recommendation, annotated photo](images/demo.jpg)

## What it does

1. **Reads the photo.** The opponent's wrists enter from the top of the image and yours from the bottom, with all four hands visible before either player withdraws one.
2. **Detects the hands.** Google's pretrained [MediaPipe Gesture Recognizer](https://developers.google.com/edge/mediapipe/solutions/vision/gesture_recognizer) finds hands and landmarks. No model was trained or fine-tuned.
3. **Fixes the orientation problem.** Running the model on the full photo performed poorly, so the photo is split into overlapping upper and lower crops with NumPy, and the opponent's (upper) crop is rotated 180 degrees so both players' hands face the same way.
4. **Classifies each gesture.** The model's labels are mapped to Rock, Paper and Scissors. When it returns `Unknown`, a rule-based fallback uses finger-joint landmarks to decide which fingers are extended.
5. **Chooses a strategy.** A maximin calculation finds the probability of keeping each hand that maximizes your worst-case expected payoff, so an opponent cannot exploit a predictable rule. Example: with Scissors and Rock against Scissors and Paper, keep Scissors with probability 2/3, which raises the worst-case payoff from 0 to 1/3.
6. **Shows the result.** The notebook prints the probabilities and the recommendation, and marks the hand to keep on the photo.

## Results

Hand recognition on 12 composite photos (made by combining pairs of two-hand photos, 48 hands in total). Example of a composite test photo:

![Example composite test photo](images/composite-test-photo-example.jpg)

| Approach | Hands detected | Gestures correct | Photos with all four correct |
|---|---:|---:|---:|
| Full-image recognition | 41/48 | 20/48 (41.7%) | 0/12 |
| Overlapping crops + rotation | 48/48 | 48/48 (100%) | 12/12 |

Hand recognition on 5 real single-shot photos, before and after the team's refinements (configurable crop and confidence settings, rule-based classifier, better overlap filtering):

| Measure | Initial | Updated |
|---|---:|---:|
| Hands detected | 17/20 | 20/20 |
| Gestures confirmed correct | 11/20 | 20/20 |
| Recommendations produced | 1/5 | 5/5 |

The initial 11/20 is the number of gestures confirmed correct; two initial labels were not checked.

![Hand recognition before and after the update](images/hand-recognition-before-after.png)

## Run it

The notebook is designed for Google Colab.

1. Open `rps_minus_one.ipynb` in [Google Colab](https://colab.research.google.com) (File > Open notebook > GitHub, or upload the file).
2. Run the setup and implementation cells in order. The first run installs `mediapipe`, `numpy` and `Pillow` and downloads the pretrained model.
3. In the **Run one photo** cell, upload one JPG or PNG when prompted.
4. Read the recommendation and check the annotated image to confirm the gestures were labeled correctly.

Photo tips: two hands per player, opponent at the top and you at the bottom, all four hands and wrists fully in frame, good lighting, space between the players' hands, and slightly spread fingers for Paper.

Tested with `mediapipe` 1.3.0, `numpy` 2.4.6 and `Pillow` 11.3.0 on Colab. To run locally, use `pip install -r requirements.txt`, and note that the upload cell at the end uses Colab's file picker.

The notebook also contains the full written report (introduction, methods, results, discussion and bibliography).

## Limitations

- Assumes a controlled layout: wrists enter from the bottom (you) and top (opponent), and the camera is overhead. Swapped positions or a rotated camera can cause wrong player assignments.
- The rule-based classifier depends on finger landmarks, so unusual or partly extended fingers can be misclassified.
- Lowering the detection confidence helps find difficult hands but can accept unreliable detections. Hands that are very close together may be merged by the duplicate filter.
- The test set is small (12 composite photos and 5 single-shot photos), so the 100% results should not be read as general accuracy.

## Team and contributions

Cullan Gorchinsky
- Implemented and tested the initial overlapping-crop approach
- Compared full-image recognition with overlapping crops on the 12 composite images
- Ran the before-and-after comparison on the 5 single-shot photos
- Prepared the report's methods and results sections
- Imported the code from VS Code and got it working inside the notebook

Sean Reilly
- Wrote the introduction, motivation and background, including RPS-1 explained with cyber-physical systems and game theory
- Wrote the discussion sections: approach, challenges, interpretation of results, limitations and societal implications

Jonathan Ferraioli
- Modified and developed the second-stage gesture recognition (image padding and MediaPipe landmark-based gesture rules)
- Verified gesture recognition across additional test images
- Wrote the conclusion and proofread the discussion

## Repository contents

- `rps_minus_one.ipynb`: the notebook with the code and the full report
- `images/`: figures used in this README
- `requirements.txt`: Python dependencies

## Acknowledgements

- Google MediaPipe Gesture Recognizer (pretrained model, not modified)
- AISE 3350A lecture material on cyber-physical systems and game theory

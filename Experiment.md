
Topology: Experiment -> Scenario -> Test -> Assertion

Each experiment should develop scenarios based on the content of the video.

Every assertion should have the same metrics to be compared on computation time and similarity score.
Additionally, the assertion should compare encrypted and plaintext similarity scores and computation.

Assertion Metrics:
* SSO - Compare All Frames
* SSO - Compare First / Last Frames
* SSO - Compare Random Half

Encryption Parameters:
- Cryptosystem: CKKS
- Polynomial Degree: 4096
- Encode Scalar: 2^40
- qSizes: [60, 40, 40, 60]

# Experiment 1: RGB Color from YouTube

Source: https://www.youtube.com/watch?v=LT-oNf3A7IU (RGB Color)

Video Duration: 15 minutes

Frame Rate: 60 FPS

Resolution: 720p

## Scenario 1: Fade Single Color

Duration: 5 minutes, 8 seconds

Fade a single color, every 15 seconds consisting of 6 colors in total.

### Test 1: Trim Impact on Similarity Score

Compare different segments of the same video to determine the impact of trimming on the similarity score.

The trimming implementation is performed before normalization, so that every normalized byte array sums to 1.
However, when comparing the Exchanged Ciphertext, trimming is performed after the normalized byte array is encrypted, so this can negatively impact the similarity score.

#### Assertion 1: First 14 seconds vs. Next 14 seconds of video

* Hypothesis: The same frames are repeated every 15 seconds, so these segments should be identical.
* Expected Similarity Scores:
    * 0.0  <= KLD >= 0.05
    * 0.95 <= Bhattacharyya Coefficent >= 1.0
    * 0.95 <= Cramer Distance >= 1.0

#### Assertion 2: Offset by 2 seconds of 14 second segments

* Hypothesis: The single color offset should slightly negatively impact the similarity score from the previous assertion.
* Expected Similarity Scores:
    * 0.0  <= KLD >= 0.05
    * 0.9  <= Bhattacharyya Coefficent >= 0.95
    * 0.9  <= Cramer Distance >= 0.95

#### Assertion 3: First 7 seconds vs. Next 7 seconds of video

* Hypothesis: Comparing different color intensities should have a significant impact on the similarity score.
* Expected Similarity Scores:
    * 0.5  <= KLD >= 0.6
    * 0.95 <= Bhattacharyya Coefficent >= 1.0
    * 0.8  <= Cramer Distance >= 0.9

# Experiment 2: Static Video from ffmpeg

Using ffmpeg to generate static colored videos with no audio.

Resolution: 720p

## Scenario 1: Black and White

Compare absolute black and white videos to determine the similarity score between the two.

### Test 1: 10s

Duration: 10 seconds

```bash
ffmpeg -f lavfi -i color=c=black:s=1280x720 -c:v libx264 -t 10 -pix_fmt yuv420p -an Black_720p.mp4
ffmpeg -f lavfi -i color=c=white:s=1280x720 -c:v libx264 -t 10 -pix_fmt yuv420p -an White_720p.mp4
```

#### Assertion 1: Full Video Comparison

* Hypothesis: The similarity score should be 0.0 for all metrics.
* Expected Similarity Scores:
    * 0.0  <= KLD >= 0.05
    * 0.0  <= Bhattacharyya Coefficent >= 0.05
    * 0.0  <= Cramer Distance >= 0.05

## Scenario 2: Red and Green

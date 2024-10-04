*Work In Progress*

Topology: Experiment -> Scenario -> Test -> Assertion

Each experiment should develop scenarios based on the content of the video.

Every assertion should have the same metrics to be compared on computation time and similarity score.
Additionally, the assertion should compare encrypted and plaintext similarity scores and computation.

Assertion Metrics:
* SSO - Compare All Frames
* SSO - Compare First / Last Frames
* SSO - Compare Random Half

Similarity Score Indicators:
* Kullback-Leibler Divergence (KLD) - A measure of how one probability distribution diverges from a second, expected probability distribution.
> Range from 0 to infinity, where 0 indicates that the two distributions are identical.
* Bhattacharyya Coefficient - The probability of overlap between two distributions bounded between 0 and 1.
> Bounded between 0 and 1, where 1 indicates that the two distributions are identical.
* Cramer Distance - A measure of the similarity between two statistical samples.
> Bounded between 0 and 1, where 1 indicates that the two samples are identical.

Encryption Parameters:
- Cryptosystem: CKKS
- Polynomial Degree: 4096
- Encode Scalar: 2^40
- qSizes: [60, 40, 40, 60]

---

# Experiment 1: Static Colors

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

#### Assertion 1: 100% Similarity

* Hypothesis: The score should indicate high similarity between the two videos, as the segment distribution will not change.
* Expected Similarity Scores:
    * 0.0  <= KLD >= 0.01
    * 0.99  <= Bhattacharyya Coefficent >= 1
    * 0.99  <= Cramer Distance >= 1

---

# Experiment 2: RGB Color from YouTube

Source: https://www.youtube.com/watch?v=LT-oNf3A7IU (RGB Color)

Video Duration: 15 minutes

Frame Rate: 60 FPS

Resolution: 720p

## Scenario 1: Fade Single Color

Duration: 5 minutes, 8 seconds

Fade a single color, every 15 seconds consisting of 6 colors in total.

### Test 1: Alignment

Compare different segments of the same video to determine the impact of trimming on the similarity score.

#### Assertion 1: First 14s vs. Next 14s of video

* Hypothesis: The same frames are repeated every 15 seconds, so these segments should be identical.
* Expected Similarity Scores:
    * 0.0  <= KLD >= 0.01
    * 0.99 <= Bhattacharyya Coefficent >= 1.0
    * 0.99 <= Cramer Distance >= 1.0

#### Assertion 2: Offset by 2s of 14s segments

* Hypothesis: The single color offset should slightly reduce the similarity score from the previous assertion.
* Expected Similarity Scores:
    * 0.0  <= KLD >= 0.05
    * 0.90 <= Bhattacharyya Coefficent >= 0.95
    * 0.90 <= Cramer Distance >= 0.95

#### Assertion 3: First 7s vs. Next 7s of video

* Hypothesis: Comparing different colors should slightly reduce the similarity score from the previous assertions.
* Expected Similarity Scores:
    * 0.0  <= KLD >= 0.05
    * 0.90 <= Bhattacharyya Coefficent >= 0.95
    * 0.90 <= Cramer Distance >= 0.95

#### Test 2: Compare to Static Color

Compare a static color to a fading color to determine the similarity score between the two.

#### Assertion 1: Black 10s

* Hypothesis: The score should indicate low similarity, as static color will have little variation,
while the fading color will have a changing distribution.
* Expected Similarity Scores:
    * 0.5 <= KLD >= 0.6
    * 0.4 <= Bhattacharyya Coefficent <= 0.5
    * 0.4 <= Cramer Distance <= 0.5

#### Assertion 2: White 10s

* Hypothesis: The score should match the previous assertion, as the distribution of the static color is the same.
* Expected Similarity Scores:
    * 0.5 <= KLD >= 0.6
    * 0.4 <= Bhattacharyya Coefficent <= 0.5
    * 0.4 <= Cramer Distance <= 0.5

## Scenario 2: Moving Single Color

Duration: 5 minutes, 50 seconds

Moving bars of single colors, moving right every 2 seconds.

### Test 1: Alignment

Compare different segments of the same video to determine the impact of trimming on the similarity score.

#### Assertion 1: First 100s vs. Next 100s of video

* Hypothesis: The bars move at the same pace every 2 seconds, so these distributions should be identical.
* Expected Similarity Scores:
    * 0.0  <= KLD >= 0.01
    * 0.99 <= Bhattacharyya Coefficent >= 1.0
    * 0.99 <= Cramer Distance >= 1.0

#### Assertion 2: Offset by 2s of 100s segments

* Hypothesis: The moving bars offset should slightly reduce the similarity score from the previous assertion.
* Expected Similarity Scores:
    * 0.0  <= KLD >= 0.05
    * 0.90 <= Bhattacharyya Coefficent >= 0.95
    * 0.90 <= Cramer Distance >= 0.95

### Test 2: Compare to Static Color

Compare a static color to moving bars to determine the similarity score between the two.

#### Assertion 1: Black 100s

* Hypothesis: The score should indicate low similarity, as static color will have little variation,
while the moving bars will have a changing distribution.
* Expected Similarity Scores:
    * 0.5 <= KLD >= 0.6
    * 0.4 <= Bhattacharyya Coefficent <= 0.5
    * 0.4 <= Cramer Distance <= 0.5

#### Assertion 2: White 100s

* Hypothesis: The score should match the previous assertion, as the distribution of the static color is the same.
* Expected Similarity Scores:
    * 0.5 <= KLD >= 0.6
    * 0.4 <= Bhattacharyya Coefficent <= 0.5
    * 0.4 <= Cramer Distance <= 0.5

## Scenario 3: Moving Multiple Colors

Duration: 3 minutes, 59 seconds

Moving bars of multiple colors (Red, Green, Blue), moving left every 1 second.

### Test 1: Compare to Static Color

Compare a static color to moving bars to determine the similarity score between the two.

#### Assertion 1: Black 100s

* Hypothesis: The score should indicate low similarity, as static color will have little variation,
while the moving bars will have a changing distribution.

#### Assertion 2: White 100s

* Hypothesis: The score should match the previous assertion, as the distribution of the static color is the same.
while the moving bars will have a changing distribution.

### Test 2: Compare to Moving Single Color

Compare moving bars of single colors to moving bars of multiple colors to determine the similarity score between the two.

#### Assertion 1: Moving Single Color 100s

* Hypothesis: The score should indicate low similarity, as the distribution of the moving bars of multiple colors will have more variation.

---

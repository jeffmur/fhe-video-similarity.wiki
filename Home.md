
The purpose of this application is to compute the similarity of two encrypted, pre-processed videos.

## Overview

### Purpose:

Target Platforms: Linux + Android

1. Upload + Process Video Frames
2. Store the result via cache/application storage (video, thumbnail)
3. Transform video into a normalized byte array + store (Preprocessor)
4. Optionally, encrypt + send?
5. Calculate Probability Distribution (similarity score)

## TODOs:

- [x] Upload Videos
- [ ] Store Videos + Metadata
    * Prompt User for: Start Timestamp, Start Frame, End Frame, Video
- [ ] Pre-processor Class
    * Convert List[Frames] -> Normalized Byte array (0 - 1) for each second of video
- [ ] Integrate Probability Distribution: https://github.com/jeffmur/fhe-similarity-score
- [ ] Integrate Fully Homomorphic Encryption: https://github.com/jeffmur/fhel
    * Distribution binaries!! (Linux)

### Use Cases

As a user, I would like to upload + cache videos onto the app.

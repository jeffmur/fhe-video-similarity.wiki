Video contains a Thumbnail, metadata, and methods for managing byte data.

# Dependencies

- [opencv_dart](https://pub.dev/packages/opencv_dart): A Dart wrapper for OpenCV, a computer vision library.

- [XFile](https://pub.dev/packages/cross_file): A cross-file platform to interface with files on various operating systems.

# Class Diagram

```mermaid

classDiagram

    UploadedMedia o-- Meta
    Image <|-- UploadedMedia
    Video o-- Image
    Video <|-- UploadedMedia

    class Meta {

        String name
        String extension
        DateTime created
        DateTime lastModified

        asJson(): JSON
        fromJson(): Meta

    }

    class UploadedMedia {

        XFile atRest
        DateTime created
        DateTime lastModified

        info(): Meta
        asBytes(): Uint8List
        fromBytes(Uint8List): UploadedMedia

    }

    class Image {

        [int, int] dimensions

    }

    class Video {

        int startFrame
        int endFrame

        duration(): Duration
        totalFrames(): int
        asFrames(): List~Uint8List~
        trim(Duration, Duration): void
        thumbnail(int): Image

    }

```

# Usage

User can upload a video from local gallery, trim the video, and cache the video for future use. The video is then normalized and added to the manifest as a csv file.

```mermaid

---
title: Uploading a Video
---

flowchart LR
    A[Select Video<br>from Gallery] --> B{Trim Video}
    B --> |Yes| C[Trim Video]
    B --> |No| D[Manifest]
    C --> D

```
<br>

User can select a video from the cache, trim the video, and normalize the video. The normalized video is then added to the manifest.

```mermaid
---
title: Pre-Processing a Video
---

flowchart LR
    A[Select Video<br>from Cache] --> B{Trim Video}
    B --> |Yes| C[Trim Video]
    B --> |No| D[Normalize Video]
    C --> D
    D --> E[Manifest]

```
<br>

Similarity of Simultaneous Observation (SSO) is a method of generating normalized vector to be compared with each other. The video is split into 1 second segments, within each segment, the sum of the byte count for all frames is calculated. The sum of these values are normalized between 0 and 1. 

This algorithm allows for a direct comparison between the two videos regardless of the resolution or frame rate. However, the paper requires the same encoding, h264, to be used for the comparison.

GhostPeerShare only supports the SSO method for comparison, and supports FrameCount parameter for the user to specify the number of frames to be used for the comparison. Options include: [FirstLast, RandomHalf, All, Even, Odd], with the tradeoff of: The less frames used, the faster the comparison, but the less accurate.

```mermaid
---
title: Normalizing a Video
---

flowchart LR
    A[Raw Video Frames] --> B[Split By Segment]
    B --> C[Sum of Byte Counts in each Frame]
    C --> D[Probability Distribution Form]
    D --> F[Manifest]

```


Welcome to the fhe-video-similarity wiki!

## Purpose:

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

```mermaid

classDiagram

    class Media {
        <<Abstract>>

        XFile file
        Uint8List buffer

    }

    class Image {

        Widget preview()
    
    }

    class Video {

        Image thumbnail
        Duration duration
        int frameCount
        
        generateThumbnail(Video): Image
    }

    Media <|-- Image: inherits

    Image *-- Video: thumbnail
    Media <|-- Video: inherits


    class Manager {

        String primaryStorageKey

        upload(): Uploader
        store(Media): Storage
        process(Media): Processor
        
    }

    Manager o-- Uploader
    Manager o-- Storage
    Manager o-- Processor

    class MediaType {
        <<Enumeration>>
        video
        image
    }


    class Uploader {

        + selectMedia(MediaType): Media
        - selectVideo(): Video
        - selectImage(): Image

    }


    class Storage {
        String primaryKey

        Future<void> save(Media)
        Future<Media> retrieve(Media)

    }

    class Processor {

        normalizedByteArray(Video): Uint8List

    }

```

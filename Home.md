Welcome to the fhe-video-similarity wiki!


## Purpose:

1. Upload + Process Video Frames
2. Store the result via cache/application storage (video, thumbnail, post-processing artifacts)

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

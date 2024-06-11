Topology of the system + components.

## System Design + Artifacts

The main objective of this work is to provide a modular design and interface for future implementation of various media types and pre-processing methods.

### Classes

Provide a comphrensive session manager to facilitate media management within the application.

```mermaid

classDiagram

    class Manager {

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

### Media Types



#### Dependencies

- [XFile](https://pub.dev/packages/cross_file): A cross-file platform to interface with files on various operating systems.

```mermaid

classDiagram

    MediaType o-- Meta
    Image <|-- MediaType
    Video o-- Image
    Video <|-- MediaType
    Manifest <-- Meta

    class Meta {

        String name
        String extension
        DateTime created
        DateTime lastModified

        asJson(): JSON
        fromJson(): Meta

    }

    class MediaType {

        XFile atRest
        DateTime created
        DateTime lastModified

        info(): Meta
        fromBytes(): MediaType

    }

    class Image {

        [int, int] dimensions
        asBytes(): Uint8List

    }

    class Video {

        Duration length

        int startFrame
        int endFrame
        int totalFrames

        asBytes(): List~Uint8List~
        trim(Duration, Duration): void
        thumbnail(int): Image

    }

    class Manifest {

        Manifest _instance
        String filename

        get(String)
        insert(String, Meta)
        delete(String)

    }

```
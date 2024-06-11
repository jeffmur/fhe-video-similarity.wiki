Topology of the system + components.

## System Design + Artifacts

The main objective of this work is to provide a modular design and interface for future implementation of various media types and pre-processing methods.

### Classes

Provide a comphrensive session manager to facilitate media management within the application.

```mermaid

classDiagram

    class Manager {

        promptUserInput(): ImportMedia
        process(Media): Processor
        cache(Meta): Manifest

    }

    Manager o-- ImportMedia
    Manager o-- Processor

    class Type {
        <<Enumeration>>
        Video
        Image
    }


    class ImportMedia {

        selectMedia(Type): Media

    }

    class Processor {

        normalizedByteArray(Video): Uint8List

    }

```

### Media Types

Organize media be imported and cached within Application Storage.

#### Dependencies

- [XFile](https://pub.dev/packages/cross_file): A cross-file platform to interface with files on various operating systems.

```mermaid

classDiagram

    UploadedMedia o-- Meta
    Image <|-- UploadedMedia
    Video o-- Image
    Video <|-- UploadedMedia
    Manifest <-- Meta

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

    class Manifest {

        Manifest _instance
        String filename

        get(String)
        insert(String, Meta)
        delete(String)

    }

```
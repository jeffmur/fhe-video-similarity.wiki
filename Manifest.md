Organize and cache artifacts to the Application Directory.

Directory Structure:

```bash
.
├── { start_frame }-{ end_frame }-{ start_timestamp }
│   ├── thumbnail.jpg
│   ├── video.mp4
│   └── { algorithm }-{ parameters }.csv
└── manifest.json
```

# Dependencies

- [XFile](https://pub.dev/packages/cross_file): A cross-file platform to interface with files on various operating systems.

# Class Diagram

```mermaid

classDiagram

    Manifest o-- XFileStorage
    XFileStorage <|-- ApplicationStorage

    class ApplicationStorage {
        String primaryKey
        
        path(): String;
    }

    class XFileStorage {
        String parentDir
        String name
        XFile file

        XFileStorage(String, String, XFile)
        XFileStorage.fromBytes(String, Uint8List): XFileStorage
        file(): XFile
        readAsBytes(): Uint8List
        write(): XFile
        exists(): bool
    }

    class Manifest {

        Manifest _singleton

        read(String): XFile
        add(String): void
        write(String): XFileStorage
    }
```

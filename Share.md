Archive ciphertext and metadata to create shareable files.

# Dependencies

- [fhel](https://pub.dev/packages/fhel): A library using Fully Homomorphic Encryption.

- [archive](https://pub.dev/packages/archive): A library to create, read, and write archive files in standard formats.

- [share_plus](https://pub.dev/packages/share_plus): A Flutter plugin to share content from your Flutter app via the platform's share dialog.

# Class Diagram

```mermaid

classDiagram

    ImportCiphertextVideoZip <|-- ImportArchive
    ExportCiphertextVideoZip <|-- ExportArchive
    ExportModifiedCiphertextVideoZip <|-- ExportArchive

        
    class ImportArchive {
        String extractDir
        String archivePath

        ImportArchive(String, String)
        
        extract(): void
        extractFiles(): List~File~
    }

    class ImportCiphertextVideoZip {
        Manifest manifest

        parseMetaData(File): VideoMeta
        extractCiphertextVideo(File): List~File~
        addFilesToManifest(List~File~, String): void
    }


    class ExportArchive {
        String tempDir
        String archivePath
        List~File~ files

        ExportArchive(String, String, List~File~)
        
        create(): File
    }

    class ExportCiphertextVideoZip {
        List~double~ frames;
        Video ctVideo;
        Session session;
    }

    class ExportModifiedCiphertextVideoZip {
        Map~String, List<Ciphertext>~ scores
        VideoMeta meta
    }

```

# Usage

User can import and export ciphertext and metadata to create shareable files.

```mermaid
---
title: Sequence Diagram
---

sequenceDiagram
    actor A as Alice
    participant B as ExportCiphertextVideoZip
    actor C as Charlie
    participant D as ImportCiphertextVideoZip
    participant E as ExportModifiedCiphertextVideoZip

    A->>B: Video, Encryption Settings
    B->>B: Encrypt Video
    A->>C: Share Zip
    C->>D: Upload Zip
    D->>D: Extract Zip
    D->>E: Homomorphic Similarity Scores
    E->>C: Modified Ciphertext Video Zip
    C->>A: Share Zip

```
<br>

GhostPeerShare computes KLD, Bhattacharyya Coefficient, and Cramer Distance similarity scores for comparison metrics.

A Probability Distribution Array (PDF) is created from the video frames, see [Video.md](./Video.md) for more information.

```mermaid
---
title: Step 1 - Export Ciphertext Zip
---

flowchart LR
    A[meta.json] -->|JSON String| B[ExportCiphertextVideoZip]
    C[kld.enc] -->|Normalized Byte Array| B
    D[kld_log.enc] -->|"Log(Normalized Byte Array)"| B
    E[bhattacharyya_sqrt.enc] -->|"SQRT(Normalized Byte Array)"| B
    F[cramer.enc] -->|"CDF(Normalized Byte Array)"| B

```
<br>

For Step 2, the recipient will import the zip file and extract the ciphertext and metadata. The recipient will then compute the homomorphic similarity scores and create a modified ciphertext video zip.

For Step 3, the recipient will share the modified ciphertext video zip with the originator. However, the only difference is that `kld_log.enc` is not included in the modified ciphertext video zip, as it no longer needed for the comparison.

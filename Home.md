Welcome to the fhe-video-similarity wiki!

```mermaid
---
title: Video Similarity
---
classDiagram

    class Video {
        +string path
        +normalize(): List~double~
    }

    class KLD {
        +divergence(List~double~, List~double~)
        +fheDivergence(Ciphertext x, Ciphertext logX, List~double~ Y)
    }

    class Similarity {
        +String name
        +score(Map params): double
    }

```
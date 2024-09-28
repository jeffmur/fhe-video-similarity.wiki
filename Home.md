
GhostPeerShare is a Fully Homomorphic Encryption Video Sharing Application.

The main objective of this application is to modernize the initial implementation of Private Video Sharing for Mobile Phones using Fully Homomorphic Encryption (PPVS).

Target Audience: Researchers, Developers, and Privacy Advocates

# Related Work

Lagesse, B., Nguyen, G., Goswami, U., & Wu, K. (2021). You had to be there: Private video sharing for mobile phones using fully homomorphic encryption. 2021 IEEE International Conference on Pervasive Computing and Communications Workshops and other Affiliated Events (PerCom Workshops), 730–735. https://doi.org/10.1109/PerComWorkshops51409.2021.9431029

Wu, K., & Lagesse, B. (2019). Do you see what I see? Detecting hidden streaming cameras through similarity of simultaneous observation. 2019 IEEE International Conference on Pervasive Computing and Communications (PerCom), 1–10. https://doi.org/10.1109/PERCOM.2019.8767411

# Actor stories
<!-- As an actor, I want to... -->

- As a user, I want to find videos that are similar to the ones I have locally.
- As a user, I want to share videos with others without worrying about privacy.
- As a user, I want to control how I share videos with others.

> GhostPeerShare facilitates the exchange of videos between peers without revealing the contents of the video. 

<details>
<summary> Sequence Diagram (Click Here) </summary>

<br>

```mermaid
sequenceDiagram
    actor A as Alice
    actor B as Bob

    A->>B: Ciphertext of Video
    B->>B: Similarity Score<br>of Ciphertext & Plaintext
    B->>A: Modified Ciphertext
    A->>A: Decrypt & Reveal <br> Similarity Scores
    opt If Similarity > 90%
        A->>B: Raw Video
    end
```

</details>

- As a researcher, I want to compute the similarity between two videos.

> GhostPeerShare provides a localized comparison of two videos to determine the similarity between the two.

- As a developer, I want to exchange and compare additional media types.

> GhostPeerShare is designed to be modular, allowing for the future implementation of various media types and pre-processing methods.

- As a privacy advocate, I want to ensure that the application is secure and private.

> GhostPeerShare uses Fully Homomorphic Encryption to ensure that the contents of the video are never revealed during the exchange process.

# Design

The principal design of GhostPeerShare is to provide a modular design and interface for future implementation of various media types, pre-processing methods, and underlying Fully Homomorphic Encryption libraries.

## System Design + Artifacts

> Note: This does not contain all classes, but only a few to demonstrate the structure and organization of the application.

[Video](wiki/video): Supported media type with appropriate pre-processing methods.

[Manifest](wiki/manifest): Organize and cache artifacts to the Application Directory.

[Share](wiki/share): Facilitate the exchange of videos between peers.

[Experiment](wiki/experiment): Define and execute scenarios to test the application & performance.



# Manifest

Purpose: Organize and cache artifacts to the Application Directory.

This should remain specific to the application and not be used for general-purpose storage, as it is intended to be used for the application's internal state.

Directory Structure:

```bash
.
├── { start_frame }-{ end_frame }-{ start_timestamp }
│   ├── thumbnail.jpg
│   ├── video.mp4
│   └── { algorithm }-{ parameters }.csv
└── manifest.json
```



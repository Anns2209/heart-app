# Heartbeat Classifier

An Android and server-based research prototype for classifying heart sounds from WAV recordings. The Android app records or selects an audio file, sends it to a classification API, and displays the returned result and (when available) a spectrogram.

> **Research use only.** This project is an academic prototype and is not a medical device. Its output must not be used to diagnose a condition or guide medical decisions. Consult a qualified healthcare professional for health concerns.

## Project at a glance

| Component | Description |
| --- | --- |
| Android app | Java application built with Android Studio for recording or selecting heart-sound audio and viewing classification results. |
| Classification API | Python server that accepts WAV uploads and runs the classifier. |
| Model | CRNN-based classifier using log-Mel spectrogram input, based on [AutomaticHeartSoundClassification](https://github.com/SiyuLou/AutomaticHeartSoundClassification). |
| Deployment support | Docker Compose and Apache reverse-proxy configuration are included. |

This project was developed as part of a bachelor’s thesis at the Faculty of Electrical Engineering and Computer Science (FERI), University of Maribor.

## Repository structure

```text
heart-app/
├── klient/
│   └── HeartbeatClassifier/              # Android application
└── streznik/
    ├── apache/                           # Apache reverse-proxy configuration
    │   ├── httpd.conf
    │   └── zz-heart-app.conf
    ├── app/
    │   ├── AutomaticHeartSoundClassification/ # Classifier code/model project
    │   ├── serverr.py                    # Python API server
    │   ├── Dockerfile
    │   ├── find_threshold.py
    │   ├── requirements.txt
    │   ├── threshold.json
    │   ├── spectrograms/                 # Generated spectrograms
    │   └── uploads/                      # Uploaded WAV files
    └── docker-compose.yml
```

## Requirements

- Python 3.9 or newer and `pip` (for running the server without Docker)
- Docker with the Docker Compose plugin (optional)
- Android Studio (for building and running the Android app)
- Apache with the `proxy`, `proxy_http`, and `headers` modules (for reverse-proxy deployment)

## Run the API locally

### Option 1: Python virtual environment

```bash
git clone https://github.com/Anns2209/heart-app.git
cd heart-app/streznik/app

python3 -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python serverr.py
```

The server is configured to listen on port `5012`. Submit a WAV file to the local classification route:

```bash
curl -X POST -F "file=@/path/to/audio.wav" http://127.0.0.1:5012/classify
```

### Option 2: Docker Compose

Run Compose from the directory containing `docker-compose.yml`:

```bash
cd heart-app/streznik
docker compose build
docker compose up -d
```

Test the API:

```bash
curl -X POST -F "file=@/path/to/audio.wav" http://localhost:5012/classify
```

To stop the services:

```bash
docker compose down
```

## Android application

Open `klient/HeartbeatClassifier/` in Android Studio, let Gradle sync, and run the app on a compatible device or emulator. The app supports:

- Recording or selecting a WAV audio file
- Uploading the recording to the classification service
- Displaying the returned normal/abnormal classification
- Showing a spectrogram image when one is returned by the server

The app requires microphone, network, and audio-file access. Relevant Android permissions include `RECORD_AUDIO`, `INTERNET`, and storage/media access as appropriate for the Android version. Ensure the app is configured to reach the API host you are using; the emulator and a physical device may require different host addresses.

## API and reverse proxy

The server's local route is `POST /classify`, with the uploaded audio sent as a multipart form field named `file`. The Android client is described as using `/api/predict` through the Apache proxy. Check the client and Apache configuration when changing deployment paths; the public-facing proxy route and local server route may differ.

Apache configuration examples are in `streznik/apache/`. For an Apache installation that uses `/etc/httpd/conf.d/`, the included proxy configuration can be installed there and Apache restarted:

```bash
sudo cp streznik/apache/zz-heart-app.conf /etc/httpd/conf.d/
sudo systemctl restart httpd
```

Confirm that the required proxy and headers modules are enabled for your distribution before restarting Apache. Paths and service names can vary between Linux distributions.

## Model and training

The classifier is based on [AutomaticHeartSoundClassification](https://github.com/SiyuLou/AutomaticHeartSoundClassification). The project documentation describes a CRNN with log-Mel spectrogram inputs and two output classes. Training uses WAV audio and a `label.csv` dataset; the adapted training command is:

```bash
python train.py --config config_crnn.json
```

Training data and model artifacts may have separate licensing or usage terms; consult the upstream project and dataset terms before using or redistributing them.

## Data and privacy

Audio recordings may contain sensitive health-related information. Use only recordings you have permission to process, and review the server's upload handling, retention, and access controls before deploying it or sending real recordings. Do not expose the development server directly to the public internet without appropriate security and transport protection.

## Acknowledgements

The classifier implementation is based on [SiyuLou/AutomaticHeartSoundClassification](https://github.com/SiyuLou/AutomaticHeartSoundClassification). Please refer to that repository for its original implementation and any applicable licensing terms.

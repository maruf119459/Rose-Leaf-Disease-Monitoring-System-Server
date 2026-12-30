# Rose Leaf Disease Monitoring System

A field monitoring system for rose growers. An ESP32 reports temperature, humidity, light, soil moisture and rain, and a ResNet50 model identifies leaf disease from a photo taken in the mobile app.

This repository holds the **backend server**. The mobile app (**RoseLeaf Monitor**, built with React and Capacitor) and the ESP32 firmware are kept separately.

## Contents

- [How it works](#how-it-works)
- [Mobile app features](#mobile-app-features)
- [Server features](#server-features)
- [Getting started](#getting-started)
- [Replacing the model](#replacing-the-model)
- [REST API](#rest-api)
- [Real-time events](#real-time-events)
- [Connecting the ESP32](#connecting-the-esp32)
- [Deploying to Render](#deploying-to-render)
- [Project structure](#project-structure)
- [Known limitations](#known-limitations)

## How it works

```mermaid
flowchart LR
  S[Field sensors] --> E[ESP32]
  E -->|Reading every 5 minutes| B[Node.js server]
  A[RoseLeaf Monitor app] -->|Leaf photo| B
  B --> M[ResNet50 worker threads]
  B <--> D[(MongoDB)]
  B -->|Live readings and results| A
  A --> F[Firebase Authentication]
```

## Mobile app features

**Account**
- Sign up with name, email, phone number, field location and a strong password, with a strength meter
- Log in, log out, reset a forgotten password and change your password
- View, copy or regenerate the ESP32 device token; regenerating asks for your password

**Home**
- Live temperature, humidity, soil moisture and light readings
- Shows whether it has rained today
- Keeps the last reading on the phone, so it can still be seen offline

**Leaf disease detection**
- Take a photo or upload one from the phone
- See the predicted disease with its confidence
- Enter the period of susceptibility in days to tag the earlier sensor readings with that disease

**Field log**
- Daily averages, which open into 8-hour blocks and then single readings
- Rain and detected diseases shown for each period
- Filter by date and download the data as CSV

### Leaf classes

Black Spot · Downy Mildew · Insect Infested · Mosaic · Rust · Healthy

## Server features

- Firebase ID token checks for app users, and a device token for each ESP32
- ResNet50 inference in worker threads, so a detection does not block sensor data
- Live readings through Socket.IO
- Averages by day and by 8-hour block, and CSV export
- Rate limits: 300 requests a minute on the API and 12 a minute on detection
- Images are processed in memory (up to 8 MB) and are not saved to disk

**Built with:** Node.js, Express, MongoDB (Mongoose), Firebase Admin, Socket.IO, TensorFlow.js

## Getting started

You need Node.js 20, a MongoDB database, a Firebase project with Email/Password sign-in. The converted model is already in `inference/tfjs_model`.

```bash
git clone https://github.com/maruf119459/Rose-Leaf-Disease-Monitoring-System-Server.git
cd Rose-Leaf-Disease-Monitoring-System-Server
npm install
```

Create a `.env` file:

| Variable | Value |
|---|---|
| `PORT` | Server port, for example `5000` |
| `MONGO_URI` | MongoDB connection string |
| `FIREBASE_SERVICE_ACCOUNT_JSON` | Firebase service account key, as one line |
| `ALLOWED_ORIGINS` | App origins, for example `capacitor://localhost` |
| `INFERENCE_WORKERS` | Number of worker threads; the default is `2` |
| `MODEL_PATH` | Optional: another model location; the default is `inference/tfjs_model` |
| `NODE_ENV` | `development` or `production` |

```bash
npm run dev
```

Open `http://localhost:5000/health` to check that it is running. Wait for `[Inference] Model ready` in the terminal before testing detection.

## Replacing the model

You only need this to use a newly trained model. The server runs the model with TensorFlow.js, so a Keras model must be converted first. If the model contains a `Lambda` preprocessing layer, remove it first: the server resizes images to 224 × 224 and applies the ResNet50 preprocessing itself.

```bash
pip install tensorflow tensorflowjs
tensorflowjs_converter --input_format=keras resnet50_deploy.h5 inference/tfjs_model
```

The output folder contains `model.json` and one or more `.bin` files.

## REST API

App requests need the header `Authorization: Bearer <Firebase ID token>`. The ESP32 sends `X-Device-Token` instead.

### Account

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/users` | Create a profile and receive a device token |
| GET | `/api/users/me` | Get your profile |
| PATCH | `/api/users/me` | Update your profile |
| POST | `/api/users/me/device-token/regenerate` | Create a new device token |

### Sensors

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/sensors` | Save a reading from the ESP32 |
| GET | `/api/sensors/latest` | Latest reading |
| GET | `/api/sensors/logs/daily?from&to` | Daily averages |
| GET | `/api/sensors/logs/day/:date/eight-hour` | One day in 8-hour blocks |
| GET | `/api/sensors/logs/day/:date/block/:blockIndex/raw` | Single readings in a block |
| GET | `/api/sensors/logs/export.csv` | CSV export |

### Detection

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/detect` | Classify a leaf photo (form field `image`) |
| PATCH | `/api/detect/susceptibility` | Tag past readings with `disease` and `days` |

`GET /health` reports the server status.

## Real-time events

| Event | Direction | Meaning |
|---|---|---|
| `authenticate` | App → server | Send the Firebase ID token |
| `authenticate:success`, `authenticate:error` | Server → app | Sign-in result |
| `sensor:update` | Server → app | New sensor reading |

## Connecting the ESP32

| Sensor | Pins |
|---|---|
| LDR (light) | GPIO34 |
| DHT22 (temperature and humidity) | GPIO4 |
| Soil moisture | AO → GPIO35, DO → GPIO25 |
| Rain | AO → GPIO32, DO → GPIO33 |

1. Sign up in the app and copy the device token from the Account page.
2. In the Arduino IDE, install the ESP32 board package and the `DHT sensor library`, `Adafruit Unified Sensor` and `ArduinoJson` libraries.
3. In the firmware, set `WIFI_SSID`, `WIFI_PASSWORD`, `SERVER_BASE_URL` and `DEVICE_TOKEN`.
4. Upload it and open the Serial Monitor at 115200 baud. `Server responded: 201` means the reading was saved.

## Deploying to Render

1. Create a **Web Service** from this repository.
2. Set the build command to `npm install` and the start command to `npm start`.
3. Add the variables from your `.env` file.
4. Deploy, then wait for `[Inference] Model ready` in the logs.

Detection uses a lot of CPU, so a paid instance is recommended.

## Project structure

```text
config/        Database and Firebase setup
controllers/   User, sensor and detection logic
inference/     Converted model and worker pool
middleware/    User and device authentication, error handling
models/        Mongoose models
routes/        REST routes
sockets/       Socket.IO events
server.js      Entry point
```

## Known limitations

The current app build saves a fixed location in Dhaka when "Get current location" is pressed, instead of the phone's GPS position.

## Author

**Md. Mohiuddin Maruf** · [GitHub](https://github.com/maruf119459)

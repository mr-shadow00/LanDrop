<div align="center">

<img src="public/icons/icon-192.png" alt="LanDrop logo" width="96" height="96">

# LanDrop

**Send files between the devices on your network from the browser. Nothing to install on the devices.**

![Node.js 20](https://img.shields.io/badge/Node.js-20-339933?logo=nodedotjs&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![ZimaOS / CasaOS](https://img.shields.io/badge/ZimaOS%20%2F%20CasaOS-ready-4c8bf5)

</div>

---

## Overview

LanDrop is a self-hosted file-sharing page in the style of AirDrop. Every device that opens the page appears as a bubble around yours. Pick a device, choose a file, and the other person gets a request that they can accept or decline.

Files travel through your own server. The server keeps each file only until the recipient has downloaded it, or for 30 minutes at most, and then deletes it.

## Screenshots

| Desktop | Phone |
| :---: | :---: |
| ![LanDrop on a desktop browser](docs/screenshots/desktop.png) | <img src="docs/screenshots/phone.png" alt="LanDrop on a phone" width="260"> |

> The screenshots show three browsers connected at the same time. Device names are generated at random.

## Features

- Automatic discovery: every browser connected to the server sees the others.
- A random, friendly name for each device (for example "Sapphire Cobra"), which you can rename.
- The device type and browser are detected and shown with each device.
- The recipient must accept a transfer before any file is sent.
- Progress feedback during the transfer.
- Temporary files are removed after download or after 30 minutes.
- Optional limit on the maximum file size.
- Web app manifest and service worker included, so the page can be added to a home screen.

## How it works

LanDrop uses a WebSocket connection for discovery and for the accept or decline handshake. The file itself is sent with a normal HTTP upload and download.

```mermaid
sequenceDiagram
    participant A as Sender browser
    participant S as LanDrop server
    participant B as Recipient browser
    A->>S: transfer offer (WebSocket)
    S->>B: incoming file request
    B->>S: accept or decline
    S->>A: response forwarded
    A->>S: PUT /api/upload/id (file stream)
    S->>B: transfer ready
    B->>S: GET /api/download/id
    S-->>S: temporary file deleted
```

## Project structure

```text
landrop/
├── server/
│   ├── index.js               Express and WebSocket server
│   └── names.js               Word lists for random device names
├── public/                    Web interface
│   ├── index.html
│   ├── manifest.json          Web app manifest
│   ├── sw.js                  Service worker
│   ├── css/                   Styles
│   ├── js/                    Interface logic
│   └── icons/                 App icons
├── package.json
├── package-lock.json
├── LanDrop compose.yaml       Docker Compose file for ZimaOS / CasaOS
├── .dockerignore
├── .gitignore
└── docs/
    └── screenshots/           Images used in this README
```

## Installation on ZimaOS or CasaOS

### 1. Copy the files to your server

Create the folder `/DATA/AppData/landrop/app` on your server and copy these items into it. The `docs` folder and the compose file do not need to be copied.

```text
/DATA/AppData/landrop/
└── app/
    ├── server/              <- copy the whole folder
    ├── public/              <- copy the whole folder
    ├── package.json         <- copy
    ├── package-lock.json    <- copy
    └── node_modules/        <- created automatically on first start
```

### 2. Add the app

1. Open the **Custom Install** option in your ZimaOS or CasaOS dashboard.
2. Choose **Import** and paste the contents of `LanDrop compose.yaml`.
3. Replace `your-time-zone` in the `TZ` line with your own time zone, for example `Europe/London`.
4. Click **Install**.

The first start downloads the dependencies, so it needs an internet connection and can take a minute or two. After that, open `http://<server-ip>:8091` on every device that should take part.

> **Port note:** the compose file publishes LanDrop on host port `8091`, the same port used by the NetPulse compose file. If you run both apps, change the first number in one of the `ports` entries.

## Configuration

| Variable | Default in compose | Description |
| --- | --- | --- |
| `PORT` | `3000` | Port inside the container. The compose file publishes it on host port `8091`. |
| `TZ` | `your-time-zone` | Container time zone. Replace the placeholder with your own. |
| `MAX_FILE_BYTES` | not set (no limit) | Optional. Maximum accepted file size in bytes. |
| `LANDROP_TMP` | system temp folder | Optional. Folder where in-flight files are kept. |

`MAX_FILE_BYTES` and `LANDROP_TMP` are not in the compose file. To use them, add them to the `environment` section.

## Usage

1. Open LanDrop on two or more devices. Each device shows the others around a centre circle.
2. On the sending device, click or tap the recipient and choose a file.
3. On the receiving device, accept the request.
4. The file downloads in the recipient's browser.

To rename your own device, click the name shown in the top-right corner of the page.

## Data and storage

LanDrop does not keep a library of files. Transfers are stored in a temporary folder only while they are in progress, and removed once downloaded or after 30 minutes. There is nothing to back up.

## Security notes

- LanDrop has no login. Every device that can reach the server can see every other connected device and send files to it. Run it only on a trusted network.
- Do not expose the app to the internet.
- Recipients always have to accept a transfer. Each download works only once and is tied to the recipient's device.

## Run without Docker

You need Node.js 20 or newer.

```bash
npm install --omit=dev
PORT=3000 node server/index.js
```

Open `http://localhost:3000` in two browsers to try it.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Other devices do not appear | Make sure every device opened the same server address, and that no firewall blocks the port. |
| The page does not load right after installing | The first start is downloading dependencies. Wait a minute and refresh. |
| The port is already in use | Another app uses `8091`. Change the first number in the `ports` entry. |
| A large file fails | A `MAX_FILE_BYTES` limit may be set, or the recipient declined the request. |

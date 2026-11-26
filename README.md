# TDarr-Flows

Tdarr flows used in the [Connection Refused](https://connectionrefused.dev) homelab media stack.

## Included Flows

- `tdarr-flow.json`: Re-encodes non-AV1 video files to AV1 using Intel Quick Sync Video (QSV), applies resolution-based quality and bitrate targets, cleans up problem streams (`png,mjpeg,bmp`, `0x67337874` / `tx3g`, data streams), falls back to software decoding for VC-1 and MPEG-4, retries without subtitles on encode errors, keeps the original file if the new encode is not smaller, and notifies Radarr, Sonarr, and Plex.

## Prerequisites

- Tdarr Server and Node with Flows enabled.
- An Intel CPU / GPU with Quick Sync Video (QSV) AV1 encoding support (or update the encoder blocks if using NVENC, VCE, or CPU encoding).
- Radarr, Sonarr, and Plex (optional, if you want automated library refreshes).

## Importing the Flow

1. Open the Tdarr web UI and go to **Flows**.
2. Click **Create** (or **Import**) and paste or upload the contents of `tdarr-flow.json`.
3. Save the flow and assign it to your library under **Libraries > [Your Library] > Transcode Options**.

## Setting Library Variables

This flow reads per-library variables from Tdarr so one flow can serve both movie and TV libraries.  To set them, open **Libraries > [Your Library] > Variables** in the Tdarr web UI and add the key/value pairs below.

| Variable | Example Value | Purpose |
| --- | --- | --- |
| `name` | `Radarr` or `Sonarr` | Tells the flow whether to notify Radarr or Sonarr after an encode finishes. |
| `radarrurl` | `http://192.168.1.10:7878` | Base URL for your Radarr instance (used when `name` is `Radarr`). |
| `radarrapi` | `your-radarr-api-key` | Radarr API key. |
| `sonarrurl` | `http://192.168.1.10:8989` | Base URL for your Sonarr instance (used when `name` is `Sonarr`). |
| `sonarrapi` | `your-sonarr-api-key` | Sonarr API key. |
| `librarykey` | `1` | Plex library section ID passed to the Plex refresh plugin.  Note: `librarykey` `4` also triggers **Normalize Audio** in the flow; adjust or remove that check if your Plex section IDs differ. |

## Updating the Plex Notification Node

The **Notify Plex** node (`Tdarr_Plugin_goof1_URL_Plex_Refresh`) contains placeholder values for your Plex server IP and token.  After importing the flow:

1. Open the flow in Tdarr and select the **Notify Plex** node near the bottom.
2. Replace `<YOUR_PLEX_IP>` with your Plex server IP or hostname.
3. Replace `<YOUR_PLEX_TOKEN>` with your `X-Plex-Token`.
4. Save the flow.

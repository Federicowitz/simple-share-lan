# SimpleShare LAN

**SimpleShare LAN** is a lightweight web application for fast peer-to-peer file transfers over a local network (LAN). It allows users to send and receive files directly between browsers without installing additional software.

---

## Overview

SimpleShare LAN works by establishing a **peer-to-peer connection** between two devices on the same network. Users can transfer files in real time using configurable chunk sizes, providing a balance between speed and reliability.

---

## Usage Instructions

### 1. Setting Up

1. Open the SimpleShare LAN webpage on one device.  
2. The page will generate a **four-digit code**, a QR code and a direct link for connecting other devices.
3. On the second device, enter the four-digit code, scan the QR code or open the link.
   - This will automatically open the webpage and establish a connection to the first device.  
4. It is **indifferent which device opens first**; the connection is fully bidirectional.

### 2. Establishing Connection

- Once the QR code or link is used, a **peer-to-peer connection** is established.  
- The connection status is displayed at the top of the page.  
- After the connection is established, **files can be sent and received in both directions**, without restriction on which device initiated the transfer.

Only one pair can transfer files at a time. Return to the same tab to reconnect automatically. Pairing survives a reload via session storage. If one tab is permanently closed, select **Termina sessione** on the remaining device and pair again. If the connection drops while both pages remain loaded, the sender continues from the byte count reported by the receiver. Reloading discards in-memory state. Keep both tabs open and in the foreground for large transfers.

The code identifies a device and is not a password. Use a trusted network. The default configuration needs internet access for PeerJS signaling and external scripts.

### 3. Sending and Receiving Files

1. Either device can select files in the upload area to send to the other device.  
2. Files are split into **chunks** and sent sequentially.  
3. The receiving device reconstructs the files and offers a browser download.
4. Transfer progress and speed are displayed for each file.

---

## Transfer settings

Choose a mode on the sender before selecting files.

- **Auto** adjusts the read size and send buffer using acknowledged throughput.
- **Stabile** reads 16 KiB at a time with a 1 MiB buffer.
- **Prestazioni** reads 1 MiB at a time with an 8 MiB buffer.
- **Manuale** selects 16 KiB to 1 MiB reads and a 1 to 16 MiB buffer.

**Test velocità LAN** sends an 8 MiB sample to the connected device and measures end-to-end throughput including acknowledgement. Run it from the other device for the reverse direction. The result includes browser and protocol overhead. The sample is discarded.

**Ricevuti** and **Inviati** have independent clear buttons. Clearing a list removes finished entries only.

## Technical Details

SimpleShare LAN uses modern web technologies to provide **efficient peer-to-peer file transfers** with external signaling and optional STUN address discovery.

### 1. Peer-to-Peer Communication

- **WebRTC DataChannel** is used for all file transfers.
  - Transport protocol: **UDP**, encapsulated via **SCTP** for reliability.
  - Reliable mode ensures all chunks arrive in order without loss.
- **PeerJS** library simplifies establishing WebRTC connections.
  - Manages peer IDs and connection signaling.
  - Handles events such as connection open, data received, and connection close.

### 2. File Transfer Process

- Files are divided into **binary chunks** in JavaScript.
- Each read is split into raw binary messages up to 64 KiB, bounded by the negotiated SCTP limit. The receiver acknowledges progress and confirms completion. Both browsers need this version of the protocol.
- The receiver keeps completed files as browser Blobs. Large transfers depend on available browser storage and memory.
- Automatic downloads are enabled by default and can be disabled under **Impostazioni trasferimento**. A completed transfer does not confirm that the browser saved the file.
- Use **Scarica** to retry a single file or **Scarica tutti (.zip)** for one uncompressed ZIP32 archive of all completed receipts in the tab. Duplicate names are numbered. For archives at or above 4 GiB, use individual downloads.
- Receipts survive disconnection and session changes in the same page. Clear them with **Svuota ricevuti**. Closing or reloading the tab discards them.
- CRC checksums for ZIP downloads run on demand in a Web Worker.

### 3. Signaling and Network Requirements

- Each connection starts with an empty ICE server list. After the other browser answers, if no direct ICE path is established within 7 seconds, the initiator retries once with Cloudflare STUN on both ends. An earlier connection failure after the answer can also trigger this retry.
- STUN (stun.cloudflare.com:3478) lets Cloudflare see the public source address and can expose a public address to the other peer. The fallback can select a route outside the LAN. Files travel peer to peer without a TURN relay. Use the same version on both devices.
- Diagnostics D2 reports the attempt and, when available, selected ICE candidate types. An attempt with STUN may still select a host-to-host path.
- PeerJS signaling server is used only for exchanging initial connection information

## 4. Libraries Used

- **PeerJS** – Simplifies WebRTC peer-to-peer connection setup.
- **QRCode.js** – Generates QR codes for easy device connection.

## 5. Performance Considerations

- Implements **buffer management** to avoid overflowing the DataChannel.
- Dynamically waits if the buffer is full, preventing data loss.
- Uses **wakeLock** (when available) to keep the screen on during transfers.

---

## Limitations

- Use the same local network for best results. STUN does not guarantee connectivity across networks.
- Peer-to-peer connections require both devices to be reachable in the same network segment.

---

## Summary

SimpleShare LAN provides a **fast, browser-based, peer-to-peer file transfer solution**:

- No installation required.
- Supports multi-file transfers with progress tracking.
- Adjustable chunk sizes for performance optimization.
- Uses **WebRTC**, **PeerJS**, and **Blob** for efficient and reliable file transfers.

---

## Example Workflow

1. Host opens SimpleShare LAN → QR code or link is generated.
2. Guest scans QR code or opens the link → connection is established.
3. Files are dragged onto the upload area → sent in chunks.
4. Receiver can download individual files or one ZIP → progress and speed are displayed.

---

## Creator

- SimpleShare LAN was created by **Federicowitz**.
- Open source and free to use under the MIT License.


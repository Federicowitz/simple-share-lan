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

Only one pair can transfer files at a time. Return to the same tab to reconnect automatically. Pairing survives a reload via session storage. If one tab is permanently closed, select **Termina sessione** on the remaining device and pair again. Resend interrupted files from the beginning.

The code identifies a device and is not a password. Use a trusted network. The default configuration needs internet access for PeerJS signaling and external scripts.

### 3. Sending and Receiving Files

1. Either device can select files in the upload area to send to the other device.  
2. Files are split into **chunks** and sent sequentially.  
3. The receiving device reconstructs the files and offers a browser download.
4. Transfer progress and speed are displayed for each file.

---

## Chunk Size Configuration

SimpleShare LAN allows you to select the **chunk size** for file transfers:

- **16 KB (Stable)** – safe for unreliable networks.
- **256 KB** – medium performance.
- **512 KB (Default)** – balanced speed and reliability.
- **1 MB (Fast)** – maximum speed but higher risk of network buffer delays.

**How chunk size affects performance:**

- Smaller chunks reduce the chance of overloading the network but may increase overhead slightly.
- Larger chunks can increase throughput but require more buffer space, which can cause short pauses if the connection cannot keep up.
- Users can change the chunk size before sending files to optimize for network conditions.

---

## Technical Details

SimpleShare LAN uses modern web technologies to provide **efficient peer-to-peer file transfers** without external servers (except for initial signaling).

### 1. Peer-to-Peer Communication

- **WebRTC DataChannel** is used for all file transfers.
  - Transport protocol: **UDP**, encapsulated via **SCTP** for reliability.
  - Reliable mode ensures all chunks arrive in order without loss.
- **PeerJS** library simplifies establishing WebRTC connections.
  - Manages peer IDs and connection signaling.
  - Handles events such as connection open, data received, and connection close.

### 2. File Transfer Process

- Files are divided into **binary chunks** in JavaScript.
- Each chunk is sent through the DataChannel: state.conn.send({ type: 'CHUNK', id: fileId, data: chunk });
- The receiver keeps completed files as browser Blobs. Large transfers depend on available browser storage and memory.
- Automatic downloads are enabled by default and can be disabled under **Impostazioni trasferimento**. A completed transfer does not confirm that the browser saved the file.
- Use **Scarica** to retry a single file or **Scarica tutti (.zip)** for one uncompressed ZIP32 archive of all completed receipts in the tab. Duplicate names are numbered. For archives at or above 4 GiB, use individual downloads.
- Receipts survive disconnection and session changes in the same page. Clear them with **Svuota ricevuti**. Closing or reloading the tab discards them.
-  Transfer progress, percentage, and speed are updated in real time in the UI

### 3. Signaling and Network Requirements

- No STUN or TURN servers are configured (iceServers: []) so connections work only in LAN environments.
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

- SimpleShare LAN works reliably **only on a local network** unless a STUN/TURN server is configured for NAT traversal.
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


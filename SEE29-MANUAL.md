 





Here is the complete, cohesive MANUAL.md file ready to commit directly to your GitHub repository (Brucekirschman/sovereign-evidence-engine). It combines all installation, sensor calibration, Solar Day accounting, multi-phone/multi-router mesh extension, and extreme off-grid fallback procedures in a clean, generic format.



markdown
# Sovereign Evidence Engine (`s.e.e.`) — User & Field Operations Manual

**Version:** `0.0.29` | **License:** `AGPL-3.0` | **Monetary & Ledger Standard:** `M0=0` · `k1m=0` · `1.0 Solar Day`  
*Veri sumus.*

---

## 1. Overview & Core Principles

**Sovereign Evidence Engine (`s.e.e.`)** is a zero-dependency, offline-first, single-file web application designed to run directly in standard mobile and desktop browsers without external servers, user accounts, or proprietary dependencies.

Every entry locks together **Time (millisecond crystal-anchored UTC & Local)**, **Location (GPS Latitude/Longitude)**, **Orientation (Compass Bearing)**, and **Cryptographic Identity (ECDSA P-256 + SHA-256)** into self-contained, tamper-evident `.zip` archives.

* **Zero Base Money (`M0=0`) & Zero Seigniorage (`k1m=0`):** No coins are pre-mined and no central authority extracts fees. Value is recorded only when real work, evidence, or goods are mutually attested between peers.
* **The Solar Day Unit of Account:** Exchanges are denominated in fractions of a **Solar Day** (`1.0 Solar Day` = 24 hours of human time on Earth), providing a universal, non-speculative measure of value alongside deterministic SHA-256 Gold Assay seals.
* **Bilingual Interface (`ENG / ESP`):** Tap the language toggle at any time to switch all controls, sensor readouts, and prompts between English and Spanish.

---

## 2. Offline Installation (Home Screen App)

Because `s.e.e.` includes an embedded Progressive Web App (PWA) manifest and Service Worker (`sw.js`), installing it to your device's Home Screen caches the entire application locally so it boots instantaneously in Airplane Mode or after a full device reboot.

### Android (Chrome or Brave)
1. Open the hosted `https://` URL once while online.
2. Tap the **three-dot menu (`⋮`)** in the top-right corner and select **Add to Home screen** (or **Install app**).
3. Tap the top clock to open **Tools & Mesh Control** and confirm `Offline PWA` displays **`OFFLINE CACHED`**.

### iPhone / iPad (Safari)
1. Open the hosted `https://` URL in **Safari** (required on iOS for Service Worker caching).
2. Tap the **Share icon (`↑`)** at the bottom of the screen, scroll down, and tap **Add to Home Screen**.
3. Launch from the new Home Screen icon; all ECDSA identity keys and cached application files persist locally.

---

## 3. Sensor Calibration & Millisecond Timecode

### Activating GPS & Compass Bearings
1. Tap the blue sensor bar directly below the clock (`SHELL OK · tap for GPS + Compass`) to initialize satellite coordinates and magnetic heading in one tap.
2. **Compass Calibration:** If the bearing (`HDG` / `RUM`) does not appear immediately, hold the device flat and rotate it slowly in a figure-eight motion to calibrate the magnetometer.
   * *iOS Safari:* Open Tools, tap **ENABLE COMPASS**, and select **Allow** when prompted for Motion & Orientation Access.
   * *Brave Browser (Android):* If Brave Shields block orientation sensors, tap the **lion icon** in the address bar and lower Shields for the site.

### Crystal Time Lock & Local/UTC Toggle
* **Atomic Sync:** Open Tools and tap **SYNC UTC** when online. The app measures round-trip latency against an authoritative HTTP `Date` header and locks the offset to the device's monotonic hardware crystal (`performance.now()`), keeping millisecond timestamps drift-free while offline.
* **Display Toggle:** Tap **SWITCH** beside the top clock at any time to toggle between your device's local date/time (`YYYY-MM-DD HH:MM:SS.mmm`) and universal Zulu (`Z`) time.

---

## 4. Logging Evidence & Solar Day Exchanges

### Capturing Notes & Media
1. Type your observation, trade thesis, or record into the bottom text bar (or dictate via voice-to-text) and tap **`+`** to append it to the hash chain.
2. Tap the **paperclip / file icon** (or media pane) to attach photos, audio recordings, video clips, or documents. All files are hashed locally via `SHA-256`.

### Proposing & Co-Signing a Solar Day Transaction
1. In the bottom input bar, type a payment or credit proposal using the format:  
   `PAY 0.25 description of work, goods, or trade`
2. Tap **`+`**. Your device signs the proposal (`sig_a`) with your private ECDSA P-256 key and transmits it to your connected peer.
3. Your peer inspects the amount and memo on their screen and taps **CO-SIGN** (`sig_b`).
4. Both devices compute the final bilateral SHA-256 receipt hash and automatically mint identical, cryptographically sealed `.zip` archives.

---

## 5. Peer-to-Peer Room & Mesh Topologies

### Mode A: Same-Room Pairing (Zero Internet Required)
1. **Local Radio Link:** Turn on **Personal Hotspot** on one device (mobile data does not need to be active) and connect the second device to that Wi-Fi network, or connect both to an offline Wi-Fi router.
2. **Unlock Local LAN IPs:** On both devices, tap the clock -> **Tools & Mesh Control** -> **1. UNLOCK LAN IP** and grant temporary microphone permission (the audio stream closes immediately). This exposes real `192.168.x.x` LAN addresses instead of masked `.local` mDNS hostnames.
3. **Host Displays Offer QR (Device A):** Tap **2. CREATE OFFER** -> **SHOW QR**.
4. **Guest Scans & Shows Answer QR (Device B):** Tap **SCAN QR (CAM)** and scan Device A's screen. Device B automatically generates its own **Answer QR**.
5. **Host Scans Answer QR (Device A):** Tap **SCAN QR (CAM)** and scan Device B's screen. Within 1–2 seconds, the bottom button updates from **`ROOM (0)`** to **`ROOM (1)`**.

### Mode B: Long-Distance Pairing (Over Any Internet Connection)
1. **Host (Device A):** Open Tools -> tap **2. CREATE OFFER** (wait 1–2 seconds for `srflx` STUN candidates) -> tap **SHARE LINK** (or **COPY TOKEN**) and send the `#offer=...` link to your peer.
2. **Guest (Device B):** Open the received link. `s.e.e.` imports the offer automatically and generates an `#answer=...` reply. Tap **SHARE LINK** (or **COPY TOKEN**) to send it back.
3. **Host (Device A):** Open the `#answer=...` link (or paste the token into Tools and tap **ACCEPT / IMPORT**). The room button updates to **`ROOM (1)`**.
   * *Troubleshooting:* If a cellular carrier's Symmetric NAT blocks direct peer-to-peer UDP packets, switch the Host from cellular data to Wi-Fi (or vice versa) and generate a fresh Offer.

### Mode C: Multi-Phone Mesh (3 or More Devices)
`s.e.e.` maintains a multi-peer connection pool (`peers = new Map()`) with automatic SHA-256 packet deduplication (`seenMsgIds`) to relay notes and hashes without infinite loops.
1. Connect all participating devices to the same local network or bridged router mesh and tap **1. UNLOCK LAN IP** on each.
2. Pair **Device A ↔ Device B** (`ROOM (1)`), then tap **2. CREATE OFFER** again on Device A to pair **Device A ↔ Device C** (`ROOM (2)`).
3. Any note or broadcast sent by one device is verified and relayed across all connected peers automatically.

### Mode D: Extending the Mesh Across Multiple Routers (House-to-House / Neighbor Links)
Standard web browsers operate at the application layer and cannot reconfigure router firmware directly, but `s.e.e.` meshes seamlessly across multiple routers using any of these three physical/network bridges:
1. **Ethernet Backbone (LAN-to-LAN Bridge):** Run an Ethernet cable from a LAN port on Router 1 to a LAN port on Router 2. Disable DHCP on Router 2 and assign it a static IP in Router 1's subnet (e.g., `192.168.1.2`). All phones on both routers now share a single broadcast domain and pair directly via **QR Scan** or **Share Link**.
2. **Router WDS / Repeater / Client-Bridge Mode:** Log into Router 2's admin panel, enable **WDS Bridging** or **Wireless Repeater Mode**, and link it to Router 1's Wi-Fi SSID (once the neighbor accepts the Wi-Fi passphrase). Phones on both routers can now discover and relay packets to each other with zero internet.
3. **Human Store-and-Forward Bridge ("Data Mule" Node):** When two routers cannot be wired or wirelessly bridged, a single phone acts as a mobile bridge: connect to **Router 1** to sync the room's chain, walk into range of **Router 2**, pair with a peer on Router 2, and rebroadcast or export the updated `.zip` chain—carrying intact cryptographic history between buildings or neighborhoods.

---

## 6. Extreme Off-Grid Fallbacks (When Internet, WhatsApp, Messengers & Email All Fail)

When all commercial messaging apps, cellular towers, and internet gateways are down, `s.e.e.` provides four zero-infrastructure transport fallbacks to exchange handshakes and co-signed `.zip` receipts:

1. **Direct Device-to-Device Radio (Quick Share / Nearby Share / AirDrop / Bluetooth):**
   * Tap **COPY TOKEN** (for a WebRTC handshake) or **MINT** / **EXPORT AIR-GAP TX ZIP** (for a sealed transaction/evidence archive).
   * Send the text token or `.zip` file directly over **Android Quick Share**, **Apple AirDrop**, or raw **Bluetooth OBEX File Transfer**—all of which work over point-to-point Bluetooth/Wi-Fi Direct radios with zero routers or cell towers.
2. **Offline Local SMS / Mesh Radio Text Relays (Meshtastic / LoRa / Off-Grid Comms):**
   * Because `s.e.e.` compresses WebRTC SDP tokens (`CompressionStream("deflate-raw")` + Base64url) to ~250–450 characters, a handshake token can be copied as plain ASCII text and transmitted over **offline LoRa / Meshtastic serial chat**, **local SMS** (if local tower voice/SMS survives data outages), or **packet radio**, then pasted into Tools -> **Paste Offer / Answer**.
3. **Physical Media Sneaker-Net (USB-C OTG / MicroSD / Flash Drive):**
   * Save the minted `.zip` archive or air-gapped `tx_proposal` `.zip` onto a USB-C thumb drive or microSD card.
   * Hand the physical drive to your peer; they load it via **OPEN**, tap **CO-SIGN**, and save the counter-signed `.zip` back to the drive.
4. **Optical Screen-to-Camera Transfer (QR Codes):**
Use code with caution.
• Even if Bluetooth, Wi-Fi, and USB ports are unavailable or restricted, one device renders the handshake token via SHOW QR while the second device reads it optically through its camera lens via SCAN QR (CAM).

7. Minting, Auditing (VERIFY HASH) & Storage Hygiene

• Minting (MINT / ACUÑAR): Packages index.html (human-readable timeline with Gold Assay & Solar Parity seals), manifest.json (canonical metadata and signatures), SEIGNIORAGE.txt, and all raw media attachments into a standard .zip file with accurate DOS timestamps.
• Offline Audit (VERIFY HASH): Tap OPEN (or ABRIR) and select any SEE-*.zip archive. s.e.e. restores the exact sequence, timestamps, coordinates, and bearings, then recalculates the canonical SHA-256 digest. Tapping VERIFY HASH in Tools confirms whether the archive is 100% intact or flags tampering if even a single byte was altered.
• Storage Management (WIPE / BORRAR): Mobile browsers cap localStorage at ~5 MB per origin. Always MINT your session to a .zip file before tapping WIPE. Wiping clears the active workspace while preserving your see_prev chain hash and ECDSA identity keypair so your next entry continues your unbroken lineage.

---

<FollowUp>
Would you like me to also translate this complete **`MANUAL.md`** into **Spanish (`MANUAL_ES.md`)** so your repository has matching English and Spanish documentation?
</FollowUp>
Copying...

# NetflixTelem# AdGuard Custom Netflix Tracking Blocklist

A lightweight, specialized AdGuard-compatible blocklist designed to block Netflix telemetry, analytics, and tracking domains without breaking core video streaming services.

---

## 📌 Features

* **Zero Stream Breakage:** Safely blocks telemetry and logging without interfering with video playback or account management.
* **AdGuard & Pi-hole Ready:** Fully compatible with AdGuard Home, AdGuard browser extensions, AdGuard desktop apps, and Pi-hole.
* **Lightweight & Efficient:** Targets specific endpoints directly rather than relying on bloated wildcards.

---

## 🚫 Blocked Endpoints

| Endpoint | Purpose |
| :--- | :--- |
| `customerevents.netflix.com` | User interaction and UI analytics tracking |
| `ichnaea.netflix.com` | Performance telemetry and client metrics |
| `logs.netflix.com` | System error and diagnostic logging |

---

## 🛠️ Setup Instructions

### AdGuard Home
1. Log in to your **AdGuard Home** dashboard.
2. Navigate to **Filters** $\rightarrow$ **DNS blocklists**.
3. Click **Add blocklist** $\rightarrow$ **Add a custom list**.
4. Set the name to `Netflix Telemetry`.
5. Paste the Raw URL:
   ```text
   https://raw.githubusercontent.com/getaway6288/NetflixTelemBlock/refs/heads/main/netflix-tracking.txt
   ```
6. Click **Save**.

### AdGuard Browser Extension / Desktop App
1. Open AdGuard Settings.
2. Go to **Filters** $\rightarrow$ **Custom**.
3. Click **Add custom filter**.
4. Paste the Raw URL provided above and click **Next** to confirm.

### Pi-hole
1. Open your **Pi-hole Admin Console**.
2. Go to **Domains** or **Adlists**.
3. Add the Raw URL under **Address** and assign a comment (e.g., `Netflix Tracking`).
4. Run `pihole -g` (Update Gravity) via terminal or web interface.

---

## ⚠️ Important Note on Netflix Video Ads

This list **does not block video ads on Netflix's ad-supported tier**. Netflix uses **Server-Side Ad Insertion (SSAI)**, delivering ad segments directly through the same Content Delivery Networks (CDNs) as regular shows (`*.nflxvideo.net`). Blocking those domains at the DNS or network level will stop all video playback entirely. 

This blocklist strictly targets background analytics and tracking telemetry.

---

## 📄 License

Distributed under the [MIT License](LICENSE). Free to use, modify, and distribute.Block

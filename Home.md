# Livestream Page Architecture and Operations

## Overview

This repository hosts the **Agentics livestream landing page**.

The page allows visitors to:

* watch the livestream directly on the site
* open the stream on YouTube
* join a meeting (Zoom / Meet) when applicable
* access the Agentics site and admin tools

The design intentionally separates **configuration from page logic** so operators can change event settings without modifying the page layout.

Recorder Workflow

1. Start the Zoom
2. Broadcast to YouTube, *Live on YouTube* 
<img width="775" height="470" alt="image" src="https://github.com/user-attachments/assets/4036a448-be8b-4293-91ba-d9f04cc0e9ba" />
*DO NOT USER agent@ - use your ID, it must be connected to The Agentics Foundation brand account*
<img width="1104" height="434" alt="image" src="https://github.com/user-attachments/assets/268236d8-e249-4d3a-8abd-db591fc99f9c" />
e.g. martin.cleaver@ here
4. Pick the brand account
<img width="1045" height="354" alt="image" src="https://github.com/user-attachments/assets/acf79636-2658-4189-9ec4-840dc83893f2" />
5. Decide
<img width="965" height="674" alt="image" src="https://github.com/user-attachments/assets/ecee0c93-10ab-4c01-b068-6f834672ea65" />

Note:
You cannot use agent user
<img width="434" height="92" alt="image" src="https://github.com/user-attachments/assets/02f08309-9be8-4c40-b27d-6d020cf42fa1" />


------

# Operator Workflow

For a livestream event:

### 1. Create the YouTube livestream

In YouTube Studio create the broadcast.

### 2. Copy the video ID

Example livestream URL:

```
https://youtube.com/watch?v=abc123XYZ
```

Video ID:

```
abc123XYZ
```

### 3. Update `config.js`

Change:

```javascript
const VIDEO_ID_DEFAULT = "abc123XYZ";
```

### 4. (Optional) add a meeting link

```javascript
const MEETING_URL = "https://zoom.us/j/...";
```

### 5. Commit and push

```
git commit
git push
```

The livestream page will immediately update.

---

# System Architecture

The livestream page is built around three layers.

## 1. Page logic

File:

```
index.html
```

This file contains:

* layout and styling
* YouTube embed logic
* meeting button logic
* brand asset loading
* URL override handling

This file should **rarely need to change**.

---

## 2. Configuration layer

File:

```
config.js
```

This file contains the **editable operational settings**.

Example:

```javascript
const BRAND_BASE_URL = "/brand";

const VIDEO_ID_DEFAULT = "jfKfPfyJRdk";

const MEETING_URL = "https://us06web.zoom.us/j/83802209294?...";

const YOUTUBE_CHANNEL_ID = "UCq_8ihSPx2E2elW6Vyx2cdg";
```

Operators change event settings here.

---

## 3. Brand assets

Directory:

```
/brand
```

Contains:

```
agentics-brand.css
favicon.ico
```

These files define:

* theme colors
* typography
* shared UI components (`agentics-card`, `agentics-pill`, etc.)

Currently they are **hosted on the livestream site**, but the system is designed so they can later move to:

```
https://agentics.org/brand
```

without changing the page code.

---

# Video Selection Logic

The page chooses the livestream using the following priority:

```
1. URL parameter override
2. URL hash override
3. VIDEO_ID_DEFAULT from config.js
```

### URL parameter override

Example:

```
https://livestream.agentics.org?v=VIDEO_ID
```

### Hash override

Example:

```
https://livestream.agentics.org#VIDEO_ID
```

### Default video

If no override exists, the page embeds:

```
VIDEO_ID_DEFAULT
```

---

# Why Video ID is Used Instead of Channel Livestream

YouTube supports embedding a channel's current livestream:

```
youtube.com/embed/live_stream?channel=CHANNEL_ID
```

However this approach has drawbacks.

### Channel livestream limitations

* requires the stream to be **Public**
* sometimes **lags before appearing**
* fails with **Unlisted streams**
* unreliable before the stream starts

Because of these issues, this system embeds a **specific video ID instead**.

```
youtube.com/embed/VIDEO_ID
```

Advantages:

* works with **Unlisted streams**
* works before broadcast begins
* predictable behaviour

Operators simply update the video ID per event.

---

# Meeting Button Behaviour

The page supports Zoom or Meet sessions.

Controlled by:

```
MEETING_URL
```

## If MEETING_URL is set

Button displays:

```
Join Meeting
```

and links directly to the meeting.

## If MEETING_URL is empty

Button displays:

```
View Calendar
```

and links to:

```
https://agentics.org/community/calendar
```

This ensures the button is always useful.

---



---

# Branding System

The page styling depends on:

```
agentics-brand.css
```

This provides variables such as:

```
--agentics-bg
--agentics-text
--agentics-accent
--agentics-muted
--agentics-shadow
```

and reusable components:

```
.agentics-card
.agentics-pill
.agentics-pill-accent
```

Keeping this in a separate file allows consistent styling across:

```
agentics.org
livestream.agentics.org
future microsites
```

---

# Temporary Hosting Note

Brand assets are currently served from:

```
/brand
```

Later they may move to:

```
https://agentics.org/brand
```

When that happens, update only:

```javascript
BRAND_BASE_URL
```

in `config.js`.

No other code changes are required.

---

# Admin Interface (Future)

A planned improvement is an `/admin` page allowing operators to:

* change the livestream video
* set meeting links
* update branding location

without editing code.

This could store settings using:

```
localStorage
```

or a shared configuration service.

---

# Tips and Best Practices

### Use Unlisted streams during setup

Create the livestream as **Unlisted** while testing.

Switch to **Public** when ready to go live.

### Test the embed directly

If a video does not appear on the page, test:

```
https://www.youtube.com/embed/VIDEO_ID
```

If that fails, the issue is in YouTube settings.

### Ensure embedding is allowed

For livestreams verify:

```
Allow embedding
```

is enabled in YouTube Studio.

### Use URL override for quick tests

Instead of editing `config.js`:

```
https://livestream.agentics.org?v=VIDEO_ID
```

---

# Repository Structure

```
livestream-pages
│
├── index.html
├── config.js
│
├── brand
│   ├── agentics-brand.css
│   └── favicon.ico
│
└── admin (future)
```

---

# Future Improvements

Possible upgrades:

* automatic detection of active livestream
* shared configuration API
* admin UI for operators
* livestream "starting soon" screen
* multiple simultaneous streams

---

# Maintainers

**Agentics Foundation**

[https://agentics.org/](https://agentics.org)
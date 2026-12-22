# SHATRIXZZ — AI Theft Detection

## Overview
Browser-based theft-detection interface with clearly separated Live Webcam Mode and Simulated Detection Demo, plus optional Telegram alerts configured locally by the user.

Portfolio: https://jayakumar-ai.netlify.app  
GitHub: https://github.com/36gd/shatrixzz-ai-theft-detection  
GitHub Pages simulation: https://36gd.github.io/shatrixzz-ai-theft-detection/

> GitHub Pages hosts only static HTML/JS simulations. It does not run Python/Flask/FastAPI/PostgreSQL servers.

## Architecture
```mermaid
flowchart LR
 Camera[Live Webcam Mode] --> UI[Browser UI]
 Sim[Simulated Detection Demo] --> UI
 UI --> LocalCfg[Local config modal] --> Telegram[Telegram Bot API]
```

## Tech Stack
- HTML, CSS, JavaScript (static, GitHub Pages deployable)

## Setup / Run
```bash
# No build step. Open index.html locally, or serve statically:
python -m http.server 8000
# Then open http://127.0.0.1:8000
```

## Current Status / Limitations
- Simulated Detection Demo is simulation only and is badged as such.
- No Telegram credentials are in source code; configure them in the local modal (localStorage only).
- **Security action required:** a real Telegram bot token was present in the originally uploaded HTML. It has been removed from this package, but it must be revoked/rotated via BotFather because it was exposed in a file.
- No detection accuracy metrics are claimed.

## Demo Recording
<!-- TODO: Add a 30-second GIF/video of real execution here. Do not replace it with simulated footage labelled as real. -->
_Placeholder: 30-second GIF/video of real execution to be added._

## Author
Jayakumar E. — https://github.com/36gd — https://jayakumar-ai.netlify.app

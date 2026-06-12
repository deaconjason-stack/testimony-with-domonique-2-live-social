# Testimony with Domonique 2.0 — Live Social Network

This is the fresh no-build Vercel-ready version that restores the intended vision:

- Facebook-style Testimony Home Wall
- Testimony, praise report, prayer request, encouragement, and church announcement posts
- Likes, prayer reactions, comments, flags, and local moderation
- Domonique 2.0 visible companion
- Ask Domonique chat
- Browser speech recognition as the no-build WhisperD layer
- Speech synthesis so users can hear Domonique speak
- Domonique command phrase support
- Domonique Live Stage
- Camera/mic preview
- Screen sharing
- Audience question queue
- Manual no-server WebRTC offer/answer connector
- Creator Studio run-of-show generator
- Legacy Vault import/export
- PWA install/offline shell
- No npm install, no build command, no Node version issue, no database required for first deployment

## Production note

True multi-user live rooms need Supabase Realtime/LiveKit/Daily/Twilio or a custom Domonique ConnectD signaling server. True Whisper and Domonique AI should run behind secure server routes, not inside public browser code.

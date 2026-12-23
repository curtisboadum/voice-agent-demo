# Method and provenance

Prepared 23 December 2026 by Curtis Kusi Boadum for the AY Automate application. This page and the video are a work sample, not an application submission record.

## Result

- Video: `media/demo.mp4` — 157.40 s, 1760x990, 25 fps, H.264 High + AAC LC, 48 kHz stereo, 7,585,355 bytes.
- SHA-256: `1a57d517d2fc8902b12cc0e0ea4fb490677048332a463ec7ff134d35094f5e0a`.
- Poster: `media/poster.jpg` — frame from the final film at 00:02.50.
- Format probe: `docs/evidence/probe.json`.
- Hashes: `docs/evidence/sha256.txt`.

## Sources

### FlowAudit public demonstration

- Public page: https://flowaudit.co.uk/demos (captured 23 December 2026).
- Public video source: https://flowaudit.co.uk/media/smart-home.mp4 — 229.10 s, 1920x1080, H.264/AAC, 14,762,673 bytes, SHA-256 `e072e16c04c53b6cc2dfe30b263660a16a432d792e55d2fbf909ae6e6acf7484`.
- Excerpt used: 2:48.0 to 3:28.8 of the source (40.76 s), placed at 00:29.20 in the film. It includes the complete "now booked" line and the following privacy beep. The public page calls this the Street Smart Home Services 3:49 recording. Privacy edits in the source are preserved.
- Public page screenshots used: the `/demos` limits section and header, captured at 1320x990 on 23 December 2026.

What the public FlowAudit page says the recording shows: a two-service enquiry, both appointments booked, property details captured, availability checked and a booking record left for the team. It says the recording does not show attendance, completion, payment, a customer result, universal compatibility or production reliability.

### Public code evidence

- Evidence page: https://curtisboadum.github.io/sdr-voice-studio-template/ (captured 23 December 2026).
- Repository: https://github.com/curtisboadum/sdr-voice-studio-template (public).
- Screenshots used: the evidence page hero and the public GitHub repository header. The stack and token facts come from the public README and token contract: Next.js browser studio, Python LiveKit worker, Deepgram Nova-3, LiveKit Inference `gpt-4o-mini`, Cartesia Sonic-3, Silero VAD, a 10-minute token for one randomly named room with two participants, loopback Host checks and mismatch checks, and provider keys kept on the server.
- The template page states that the studio recording uses the repository owner as the prospect, no customer call is used, and the Agile Tech recording does not show a completed booking, ticket or team delivery.

## Narration

- Provider: ElevenLabs, voice `Curtis Clone` (`3BmJa2CD7Ot7CF2vo1Zy`), category professional, fine-tuned for `eleven_multilingual_v2`.
- Settings: stability 0.6, similarity boost 0.9, style 0.0, speaker boost on, speed 1.1.
- Three sections were generated on 23 December 2026 so the public call excerpt could sit between them: 27.074 s, 38.592 s and 46.301 s. The first section was recorded twice; the final take says “recorded in the public FlowAudit demo”. The full narration manifest, including per-request character cost and request IDs, is in `docs/evidence/audio.json`.
- No local macOS `say` voice was used. No previous narration audio was reused.

## Assembly

- Main canvas 1320x990 plus a 440x990 caption rail; 1760x990 at 25 fps.
- Public screenshots and designed cards make up the visual scenes. The recorded excerpt is placed inside a dark frame at its original 16:9 aspect ratio, scaled to 1320x742.
- The mixed audio places the three narration sections at 00:00.80, 01:10.36 and 01:49.56, and the public excerpt audio at 00:29.20. A 1.2 s slate runs from 00:28.00 to 00:29.20. The final mix is limited and padded to 157.40 s.
- Captions come from the ElevenLabs character alignment, grouped to at most four words per cue. `docs/evidence/captions.json` holds the cue map.

## Verification

- `ffprobe`: 1760x990, 25 fps, H.264 + AAC, 48 kHz stereo, 157.40 s, 3,935 decoded frames.
- `ffmpeg -v error -i media/demo.mp4 -f null -`: no errors.
- Audio: mean volume -22.2 dB, max -0.3 dB.
- `whisper-cli` base.en spot-checks confirmed the three narration sections and the call excerpt are present in the final mix; the ASR output is in `docs/evidence/whisper-transcript.txt`. ASR-only variations such as "Flow Audit" and "next JS" do not change the script.
- Visual checks used contact sheets and full-size frame inspection at key scenes. A 5-second OCR sweep of the delivered film (`docs/evidence/ocr-sweep.txt`) found no "Kedolabs", "wuss", email or phone-number markers. No human listening test was performed; the owner still needs to judge voice naturalness and editorial taste.

## Limits

- The FlowAudit codebase is private. The workflow description (states, tool calls, guardrails and failure paths) reflects my first-hand account of the FlowAudit implementation; the public FlowAudit page shows the observable call and bookings, and the public template repo shows the voice-layer code. The film does not claim that the public template is the exact runtime of the recorded FlowAudit call.
- No private FlowAudit dashboard, leads, transcripts or customer data were used.
- No customer outcome, attendance, payment, compatibility or certification is claimed.
- The page and video are public; no AY Automate application has been submitted by this build.

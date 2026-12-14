# Hi, I'm Gordon

**RTC & AI Realtime Infrastructure Engineer**

I build scalable streaming media infrastructure, low-latency media transport systems, and real-time communication platforms for voice AI and interactive applications.

My engineering background includes 10+ years of streaming media CDN development, specializing in video-on-demand (VOD) and live streaming, as well as 6+ years of RTC engineering and architecture at JD Technology. My current focus is AI realtime infrastructure, bringing together media distribution, reliable transport, and interactive voice systems, as well as AI-native software engineering for high-quality delivery.

## Featured projects

### [LiveKit Voice Agent](https://github.com/grootgordon/livekit-voice-agent-cn)

A real-time voice agent prototype for the Chinese AI model ecosystem, built with LiveKit, Python, React, and native Android (Kotlin).

- Streaming ASR → LLM → TTS pipeline, with custom Volcengine ASR and TTS integrations.
- DeepSeek, MiniMax, and local sherpa-onnx speech synthesis integration.
- Web and Android clients; supports self-hosted LiveKit and LiveKit Cloud.

### [RTMP over KCP](https://github.com/grootgordon/rtmp-over-kcp)

An experimental low-latency RTMP transport over reliable UDP, with FFmpeg and nginx-rtmp integrations.

- [FFmpeg protocol extension](https://github.com/grootgordon/ffmpeg-rtmp-over-kcp) for `kcp://` and `rtmpk://` URLs.
- [nginx-rtmp extension](https://github.com/grootgordon/nginx-rtmp-module-kcp) for KCP/UDP ingress.
- Shared handshake, unit and smoke tests, Wireshark tooling, and [weak-network experiments](https://github.com/grootgordon/rtmp-over-kcp/blob/main/weaknet/WEAK_NETWORK_TESTING.md).

## Engineering expertise

- **Real-time communication:** WebRTC, RTP/RTCP, SFU/MCU, mediasoup, LiveKit, Janus, FreeSWITCH.
- **Media transport:** reliable UDP, SCTP, DTLS/SRTP, weak-network optimization, distributed media relays.
- **Streaming media & CDN:** VOD, live streaming, distributed media delivery, edge caching, origin and relay services, HLS, RTMP.
- **Media servers & delivery platforms:** SRS (Simple Realtime Server), NGINX, OpenResty, crtmpserver (CRTMPServer).
- **Media processing:** FFmpeg, GStreamer, Opus, AAC, live streaming and transcoding.
- **Programming languages & runtimes:** C, C++, Go, Python, JavaScript, TypeScript, Node.js.
- **Systems engineering:** Linux networking, asynchronous I/O, concurrency and observability.

## AI-native software engineering

I am exploring agent-driven software development across the full delivery lifecycle: requirements discovery, architecture and implementation, code review, automated testing, user acceptance testing (UAT), and iterative delivery.

My recent hands-on work on a retail gold-recycling management system includes translating real operational workflows into software, validating business rules and exception paths, and refining the system through feedback from frontline users. I use AI coding agents such as Codex and Claude Code to accelerate development while keeping human review, domain correctness, and acceptance criteria central to engineering quality.

## Current focus

- Low-latency conversational AI and real-time multimodal interaction.
- RTC SDK architecture, transport abstraction, and audio quality under challenging network conditions.
- End-to-end latency measurement, interruption handling, and reliability for voice agents.
- AI-native development workflows, agent-assisted testing, and acceptance-driven software delivery.

# Gordon | Media Infrastructure Engineer

**Video Platforms & CDN · Real-Time Communication (RTC) · Voice AI**

I have 10+ years of experience building and scaling CDNs for video on demand (VOD) and live streaming. At JD Technology, I’ve spent 6+ years designing and building RTC systems, from client SDKs to cross-region media relays.

I’m building [OpenVaaS](https://github.com/grootgordon/OpenVaaS), a self-hosted platform for video uploads, FFmpeg transcoding, and signed HLS delivery at the edge. With [LiveKit Voice Agent](https://github.com/grootgordon/livekit-voice-agent-cn), I’m exploring how to make voice agents respond faster and handle interruptions naturally.

**Contact:** WeChat: `grootgordon` · Email: [liubin123@gmail.com](mailto:liubin123@gmail.com)

## Featured projects

### [LiveKit Voice Agent](https://github.com/grootgordon/livekit-voice-agent-cn)

A real-time voice agent prototype for the Chinese AI model ecosystem, built with LiveKit, Python, React, and native Android (Kotlin).

- Streaming ASR → LLM → TTS pipeline, with custom Volcengine ASR and TTS integrations.
- DeepSeek, MiniMax, and local sherpa-onnx speech synthesis integration.
- Web and Android clients; supports self-hosted LiveKit and LiveKit Cloud.

### [OpenVaaS](https://github.com/grootgordon/OpenVaaS)

A self-hosted video-on-demand platform built with Go, FFmpeg, and OpenResty.

- [OpenVOD](https://github.com/grootgordon/OpenVaaS/blob/main/docs/api/API-VOD.md) manages video uploads, renditions, and playback permissions.
- [OpenMPS](https://github.com/grootgordon/OpenVaaS/blob/main/docs/api/API-MPS.md) can run independently to transcode videos, extract thumbnails, and apply watermarks directly from object storage.
- [Edge](https://github.com/grootgordon/OpenVaaS/blob/main/docs/design/EDGE.md) uses OpenResty (NGINX + LuaJIT) to verify signed playback URLs and cache HLS playlists and segments.

### [RTMP over KCP](https://github.com/grootgordon/rtmp-over-kcp)

An experimental low-latency RTMP transport over reliable UDP, with FFmpeg and nginx-rtmp integrations.

- [FFmpeg protocol extension](https://github.com/grootgordon/ffmpeg-rtmp-over-kcp) for `kcp://` and `rtmpk://` URLs.
- [nginx-rtmp extension](https://github.com/grootgordon/nginx-rtmp-module-kcp) for KCP/UDP ingress.
- Shared handshake, unit and smoke tests, Wireshark tooling, and [weak-network experiments](https://github.com/grootgordon/rtmp-over-kcp/blob/main/weaknet/WEAK_NETWORK_TESTING.md).

## Engineering expertise

- **Real-time communication:** WebRTC, RTP/RTCP, SFU/MCU, mediasoup, LiveKit, Janus, FreeSWITCH.
- **Media transport:** reliable UDP, SCTP, DTLS/SRTP, weak-network optimization, distributed media relays.
- **Streaming media & CDN:** VOD, live streaming, distributed media delivery, edge caching, origin and relay services, HLS, RTMP.
- **Media servers, caching & delivery platforms:** Squid Cache, NGINX, OpenResty, SRS (Simple Realtime Server), crtmpserver (CRTMPServer).
- **Storage infrastructure:** MinIO, SeaweedFS.
- **Media processing:** FFmpeg, GStreamer, Opus, AAC, live streaming and transcoding.
- **Programming languages & runtimes:** C, C++, Go, Python, JavaScript, TypeScript, Node.js.
- **Systems engineering:** Linux networking, asynchronous I/O, concurrency and observability.

## Selected professional experience

- **Global RTC infrastructure:** designed and developed cross-region SFU cascading, reliable UDP media transport, RTC SDK components, and interoperability between real-time conferencing and media services.
- **Agentic RTC AIOps:** built AI-assisted diagnostics that combine observability data, domain object models, and expert troubleshooting knowledge. Natural-language investigation reduced typical troubleshooting from hours to minutes.
- **Real-time media gateways:** developed RTC-to-RTMP media pipelines with audio transcoding, media timestamp handling, and audio/video synchronization for interactive live streaming.
- **Large-scale streaming delivery:** built and optimized live and VOD CDN infrastructure and led technical support for major live events, from initial deployment to high-concurrency production operation.

## Engineering approach

- **0-to-1 system building:** designing and building end-to-end CDN, live streaming, VOD, and RTC conferencing systems, from architecture and implementation to deployment.
- **1-to-N scaling:** evolving systems from initial adoption to high-concurrency production workloads, addressing performance bottlenecks, capacity, reliability, and operational challenges.
- **Production reliability:** hands-on experience with large-scale live-event delivery, fault diagnosis, and continuous improvement of production systems.
- **End-to-end ownership:** taking responsibility for engineering outcomes, investigating complex problems to their root causes, and driving solutions through validation and delivery.

## AI-native software engineering

I practice AI-native software engineering across the full software delivery lifecycle, from requirements and architecture to implementation, testing, acceptance, and iterative delivery.

- **Parallel multi-project development:** coordinating AI coding agents across concurrent projects and independent engineering workstreams, with clear task boundaries and controlled integration.
- **Agent-driven quality engineering:** AI-assisted code review, automated regression and end-to-end testing, exception-path validation, and acceptance testing based on explicit requirements and criteria.
- **High-quality delivery:** using tools such as Codex and Claude Code to accelerate development while maintaining human oversight, engineering correctness, and verifiable delivery outcomes.

## Current focus

- Low-latency conversational AI and real-time multimodal interaction.
- RTC SDK architecture, transport abstraction, and audio quality under challenging network conditions.
- End-to-end latency measurement, interruption handling, and reliability for voice agents.
- Agentic AIOps for real-time media quality, observability, and root-cause diagnosis.
- AI-native engineering: parallel multi-project development, automated acceptance testing, and quality-driven software delivery.

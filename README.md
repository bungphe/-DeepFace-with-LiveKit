# DeepFace with LiveKit

This repository demonstrates how to combine **LiveKit** (real-time WebRTC) with **DeepFace** (face analysis) to build AI-powered video experiences.

## Overview

LiveKit and DeepFace complement each other:

- **LiveKit** handles low-latency media transport, room management, and server-side agents.
- **DeepFace** performs face analytics such as verification, emotion, age, gender, and race analysis.

A LiveKit Python agent can subscribe to participant video, convert frames to NumPy/OpenCV format, and run DeepFace inference in real time.

## Architecture

1. A client (web/mobile) joins a LiveKit room.
2. A Python LiveKit agent joins the same room.
3. The agent subscribes to a participant's video track.
4. Each frame is converted to an OpenCV-compatible array.
5. DeepFace analyzes the frame.
6. Results are returned through logs or LiveKit data channels.

## Typical Use Cases

- Real-time identity verification
- Emotion analytics during calls
- Automated attendee recognition

## Performance and Privacy Considerations

- Use **GPU acceleration** where possible for low-latency inference.
- Consider frame sampling (for example, process 1 of every N frames) to reduce load.
- Ensure compliance with privacy and biometric data regulations in your jurisdiction.

## Example Agent (Conceptual)

See [`examples/deepface_livekit_agent.py`](examples/deepface_livekit_agent.py) for a conceptual integration example.

## Notes

This example is intentionally lightweight and may require adaptation based on the exact LiveKit Agents SDK version and your deployment architecture.

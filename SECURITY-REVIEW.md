# Security Review

## High: Unauthenticated, unencrypted command channel

- **Location:** `src/InOut/out/Connection.java:52-57`
- **Confidence:** 10/10
- **Issue:** The Android client communicates with its command server over a plaintext TCP socket without authenticating the server or protecting commands. The server accepts connections without a handshake, and received commands trigger device actions.
- **Impact:** An attacker who controls the configured command-and-control endpoint, or can intercept and modify traffic on the network path, may issue commands that expose device location, camera, microphone, files, SMS, and calling capabilities.
- **Recommendation:** Require mutually authenticated TLS and authenticate each device and command. Reject unauthenticated sessions and avoid plaintext transport; consider certificate or public-key pinning.

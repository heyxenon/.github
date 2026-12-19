# Security

Report a vulnerability privately, not in a public issue. Open the repository's **Security** tab and choose **Report a vulnerability** (GitHub private vulnerability reporting), or write to contact.us@heyxenon.com.

Say what you found, the version or commit, and how to reproduce it. We acknowledge every report within 14 days, and tell you when it is fixed.

In scope: the xenon apps and the Go library, the `xenon-join` and `xenon-relay` servers, how device keys and API keys are stored, the network between a person's devices, the remote control of one device by another, and self-update signing.

Out of scope: a vulnerability in Tailscale, Headscale, llama.cpp or another dependency that is not made worse by how xenon uses it (report it to that project), and attacks that need a device that is already unlocked and in the attacker's hands.

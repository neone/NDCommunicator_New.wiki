# PURPOSE
This document serves to present the goals, design, and technology stack for the Neone Communicator service.

# GOALS
Extend Neone Network functionality to include:
- Ephemeral Text Chat
- Audio "calls"
  - 1:1, 1:* // See requirement refinement
- Video "calls"
  - 1:1, 1:* // See requirement refinement

# SECURITY CONSIDERATIONS
Keep in mind that Neone is attempting to provide a privacy-based approach to enabling communications among users. This means data should be: encrypted in transit, encrypted at rest, authenticated, and validated.
WebRTC overview and security review: https://webrtc-security.github.io/

# DESIGN
Current design is not fully worked out. The working theory is that a WebRTC relay will operate within a users Neone Hub. The relay is intended primarily to be a signaling server to help establish connections between users. It will also act as a backup to relay traffic to client devices that are unable to find a direct route to each other. 

## feature priority
1. Video:
	1. 1:1
	1. 1:*
1. Audio:
	1. 1:1
	1. 1:*
1. Text:
	1. 1:1
	1. 1:*

## Dataflow
Primary: End device direct to end device via WebRTC. Some handshake/signalling information may need to pass through Neone Hub but ideally not video/audio/text data.
Secondary: End device relay through Neone Hub to other end device

## Security
- Relying on Neone Authorization and WebRTC security implementation.

## Authentication Considerations
- Client to hub: NeOS has Authorizers.go.
	- Authorization will need to use primitives of at least crypto signature verification of JWT asin Authorizers.go.
- Client to Client:
	- Validate
- Service to Service authentication: mTLS via Istio <DevOps task>




# CHALLENGES
1. Billing isn't defined yet.
	- note: Set billing to the side, but plan for good monitoring. Billing will be based on monitoring.
1. Short time frame.
	- Deadline of mid-June to a limited demonstration showing a working but WIP feature.




# TECHNOLOGY CONSTRAINTS
- Language: Go [https://golang.org/]
- CI/CD: Google Cloud Build [https://cloud.google.com/cloud-build/]
- Version control: This repo on Github.


# requirement refinement
1. Calls will have an upper limit at some point from a technology standpoint, is there a designed in limit?
  - Difference between audio/video?
  - How many does UX design support?
    - Possible cases:
      - [1:0] = The precall screen where users can see themselves.
      - [1:1] = Direct call
      - [1:*] = Conference call.
        - Possibly test bandwidth to dynamically set limit?
          - Hard to do, because navigating firewalls to get handshakes could result in device to device or device to server to device via the WebRTC route negotiation. Adding the server will add latency to the relay, conferencing also adds synchronization latency.

1. How to bill bandwidth?
  1. Does this service care about metering or billing?
  1. How to meter bandwidth?
    1. Possible solution: Log scraping to Prometheus, billing service separately consumes usage data to generate user billing.
    1. Possible solution: This service self-reports usage directly to billing service.
    1. NOTE: There is presently no billing service


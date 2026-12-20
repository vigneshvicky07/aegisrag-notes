# ADR-0004: Server-Sent Events for streaming, not WebSocket

**Status:** accepted
**Date:** 2026-04-19

## Context

Streaming tokens materially improves perceived latency. The transport
options are Server-Sent Events (SSE), WebSocket, or gRPC streaming.

## Decision

Use **SSE** over HTTP/1.1 and HTTP/2. One direction, text framing,
reconnect-aware, trivially proxy-able.

## Consequences

+ Works with every browser, every HTTP client, every load balancer that
  speaks HTTP/1.1.
+ Abortable via `AbortController` in the browser Fetch API.
+ No separate protocol negotiation; it's just a long-lived GET/POST.
- Requires disabling response buffering on ingress (`proxy-buffering: off`
  on NGINX; equivalent settings on ALB / Envoy). This is the #1 SSE
  production footgun.
- One-way from server to client. Client sends the request up front and
  cannot mid-stream amend it.

## Alternatives considered

- **WebSocket**: full duplex, but overkill for one-shot queries. Requires
  explicit session management, heartbeats, and custom framing.
- **gRPC streaming**: strong typing, good for service-to-service. Poor
  browser story without grpc-web; adds a proxy.
- **Polling**: works but higher latency and server cost.

## References

- Kubernetes Ingress-NGINX: proxy-buffering annotation reference.
- WHATWG: Server-Sent Events living standard.

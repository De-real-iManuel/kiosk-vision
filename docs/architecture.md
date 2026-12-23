# Kiosk Vision — Architecture

## Status
This is a proposed architecture for an independent application. It is not evidence that a Vision API or Kiosk Intelligence service is deployed. Inspect current repository contracts and verify endpoint behavior before implementation.

## Boundaries
- SPECS Lens adapter: camera/target interaction, spatial cues, voice interaction, Lens lifecycle.
- Web experience: product landing page and browser simulation; not equivalent to SPECS hardware.
- Proposed Vision service: only if clients need a stable orchestration boundary. Potential responsibilities include target resolution, normalized product retrieval, provenance enforcement, comparison, Q&A orchestration, and stable client contracts.
- Kiosk Core: existing business identity and public business/product data.
- Kiosk MCP: existing business-agent discovery and capabilities.
- Kiosk Intelligence and Kiosk Commerce: future capabilities, not assumed to exist.

## Proposed flow
1. Lens or web resolves a known target using a supported demo method.
2. Client submits a product/business reference.
3. Vision resolves it against authorized Kiosk Core/MCP data.
4. Response includes normalized product data, provenance, and data status.
5. Client presents a short explanation or requests a focused answer/comparison.
6. Recommendations use verified attributes and user needs; inferences are labelled.
7. Business actions are exposed only when an existing authorized capability supports them.

## Contract principles
- Use stable product/business IDs, not display names as identifiers.
- Validate external input with typed schemas.
- Include provenance and verification state for important claims.
- Separate product facts from generated explanations and recommendations.
- Return unknown/unavailable values explicitly.
- Keep Lens-specific types out of shared product contracts.
- Version public contracts; document breaking changes.
- Never embed owner credentials or privileged tokens in clients.

## Security boundary
Previously reviewed Kiosk source indicated public discovery/MCP surfaces and Clerk JWT authentication for owner-facing REST operations. Re-verify against current source and deployed environment. Public read access does not authorize writes. Never expose owner operations, secrets, or write tools to unauthenticated clients.

## Data states
- Discovered: public identity/basic information only.
- Claimed/verified: business control verified through an explicit process.
- Connected: business authorized the integration and relevant data/capabilities are available.
- Simulated: controlled demo data/behavior, visibly labelled.

## Portability
Keep product/business contracts and recommendation logic platform-independent. Put camera, spatial UI, speech, and device lifecycle behavior behind platform adapters. This enables future adapters; it does not mean one Lens runs unchanged on every AR platform.

## Operations
Use request IDs, safe diagnostics, timeouts, graceful fallbacks, rate limits, and request-size limits. Avoid storing raw camera frames without a justified, consented feature. Measure p50/p95 latency; do not present targets as achieved results.

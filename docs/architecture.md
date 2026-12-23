# Kiosk Vision — Architecture

## 1. Architectural intent

Kiosk Vision is the AR experience layer that connects the physical world to Kiosk's business and commerce ecosystem. It is an independent application and service boundary, not a fork of the existing Kiosk frontend.

Its architecture must support a broader journey than product lookup: physical-world context, business discovery, catalogue exploration, conversational interaction, and progression into merchant actions supported by Kiosk.

This document describes a proposed architecture. It does not assert that a Kiosk Vision service, Kiosk Intelligence, or Kiosk Commerce is already deployed.

## 2. System boundaries

### Kiosk Vision clients
- **SPECS Lens adapter:** camera and target interaction, spatial presentation, voice interaction, and Lens lifecycle.
- **Web experience:** independent public product experience and browser simulation. It demonstrates the interaction and wider proposition; it is not equivalent to SPECS hardware.

### Kiosk Vision orchestration boundary (proposed)
Introduce a thin service only if the clients need a stable orchestration boundary that existing Kiosk APIs do not provide. Its potential responsibilities:
- resolve a physical-world target to a business/product/place identity;
- retrieve and normalize business identity, offerings, and catalogue context;
- orchestrate contextual questions and product explanations;
- support discovery across relevant business offerings;
- expose only merchant actions that are available and authorized;
- preserve provenance, verification state, and data status;
- provide stable, versioned contracts to Lens and web clients.

Do not duplicate existing Kiosk capabilities. Inspect the current APIs and MCP tools before deciding what belongs in this service.

### Existing Kiosk platform
- **Kiosk Core:** existing business discovery, identity, and public business/product data.
- **Kiosk MCP:** existing business-agent connectivity and published capabilities.
- **Kiosk Intelligence:** planned visual recognition and contextual understanding capability; not assumed to exist.
- **Kiosk Commerce:** planned commerce capabilities such as reservations, orders, transactions, and rewards; not assumed to exist.

Kiosk Vision is the experience that brings these capabilities into the physical world. It does not replace the underlying business or commerce systems.

## 3. Proposed journey through the system

1. A Lens or web client observes a supported physical target.
2. A supported recognition/resolution method returns a candidate business, product, or place reference.
3. The client confirms ambiguous identities rather than silently selecting one.
4. Kiosk Vision resolves the reference against available Kiosk Core and MCP data.
5. The response supplies business context, relevant offerings, product facts, provenance, and available actions.
6. The wearer explores through voice or concise spatial controls.
7. Kiosk Vision orchestrates focused explanations, discovery, and comparisons using grounded data.
8. If the business exposes an authorized capability, the client can initiate the corresponding handoff or request.
9. The underlying business/commerce system remains responsible for the authoritative state of any reservation, order, payment, or fulfilment.

## 4. Shared contract principles

- Use stable business, product, and offering identifiers.
- Keep business identity, catalogue data, and commerce actions separate but linkable.
- Validate external input with typed schemas.
- Include provenance and verification status for important claims.
- Separate factual data from generated explanations and recommendations.
- Represent unavailable capabilities and unknown values explicitly.
- Keep Lens-specific types out of shared business and commerce contracts.
- Version contracts and document breaking changes.
- Never embed owner credentials or privileged tokens in clients.

## 5. Business connection and trust states

- **Discovered:** public business identity/basic information can be presented.
- **Claimed/verified:** business control has been verified through an explicit process.
- **Connected:** the business has authorized the relevant integration and its data/capabilities are available.
- **Simulated:** controlled demonstration data or behavior, clearly labelled.

Discovery must not be confused with merchant authorization. Public read access does not authorize business writes or commercial actions.

Previously reviewed Kiosk source indicated public discovery/MCP surfaces and Clerk JWT authentication for owner-facing REST operations. Re-verify current source and deployed behavior before integration. Never expose owner operations, secrets, or write capabilities to unauthenticated clients.

## 6. Commerce action boundary

Kiosk Vision can present and initiate only actions exposed by an authorized connected business capability. A pending order request or WhatsApp handoff is not a paid order, confirmed reservation, or fulfilled purchase.

Payment, order confirmation, inventory reservation, refunds, and fulfilment must remain authoritative in the relevant commerce system. The AR client must not invent transaction status.

## 7. Portability

Keep business, catalogue, identity, and commerce contracts platform-independent. Put camera, spatial UI, speech, and device lifecycle behavior behind platform adapters. This supports future wearable integrations without claiming that a SPECS Lens can run unchanged on another platform.

## 8. Operational requirements

Use request IDs, safe diagnostics, timeouts, graceful fallbacks, rate limits, and request-size limits. Avoid storing raw camera frames without a justified, consented feature. Measure p50/p95 latency on representative networks and devices; do not present targets as achieved results.

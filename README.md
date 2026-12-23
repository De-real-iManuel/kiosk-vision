# Kiosk Vision

Kiosk Vision — Product Intelligence is the AR experience layer in the Kiosk ecosystem. It connects a person's view of a real-world product to business product information, explains important details conversationally, and helps the person decide whether a product fits their needs.

> Status: early development and hackathon prototype planning. Proposed capabilities are not yet deployed.

## Product direction
A person looks at a supported laptop or computing device. Kiosk Vision resolves it using a supported identification method, introduces a few useful facts, and lets the person ask about GPU, CPU, RAM, storage, display, upgradeability, suitability, and comparisons.

The experience is voice-led and progressive: a small visual cue, a short spoken explanation, and deeper detail only when requested.

## Principles
1. Truth before theatre: distinguish verified facts, merchant claims, sample data, and recommendations.
2. No imaginary X-ray vision: hidden components are explained from verified specifications or clearly labelled illustrations.
3. Voice first, not voice only: speech is primary; concise visual cues support it. Users can interrupt, repeat, ask for more, or mute.
4. Progressive disclosure: explain one useful thing at a time.
5. Independent architecture: keep product/business contracts separate from device-specific Lens adapters.
6. Explicit data state: distinguish discovered, claimed/verified, connected, and simulated.

## Kiosk ecosystem
| Layer | Responsibility | Position |
|---|---|---|
| Kiosk Core | Business discovery and identity | Existing platform |
| Kiosk MCP | Business-agent connectivity | Existing platform |
| Kiosk Intelligence | Visual recognition and contextual understanding | Future capability |
| Kiosk Commerce | Reservations, orders, transactions and rewards | Future capability |
| Kiosk Vision | AR experience and product intelligence | This project |

Kiosk Intelligence and Kiosk Commerce are not assumed to be implemented.

## Initial demonstration
The planned merchant demonstration is Emperor's Digital Ltd, Port Harcourt. Permission has been given to use the business identity. Its catalogue is currently empty, so invented laptop/PC entries must be labelled demo data until the merchant confirms inventory, prices, and claims.

## Repository map
- docs/product-definition.md — scope and experience principles
- docs/architecture.md — proposed boundaries and data flow
- docs/data-integrity.md — catalogue provenance and claim rules
- docs/experience-flow.md — Lens and web interaction
- docs/validation-plan.md — acceptance journeys
- docs/roadmap.md — phased delivery
- devpost/ — reserved for official Learn AR with SPECS generated files; do not fabricate or replace them

## Hackathon setup
On the development PC:
```bash
npx skills add challengepost/learn-specs --all -y
```
Then in Kiro run: Run the plan-lens skill.
Preserve the generated devpost planning materials. Build using the required CLAD and Lens Studio MCP workflow and validate in Lens Studio Preview.

## Non-goals for the first milestone
- Universal recognition of every laptop or store.
- X-ray/internal hardware detection.
- Treating sample catalogue data as real stock or live pricing.
- Full merchant portal or payment processing.
- Claiming browser simulation is equivalent to SPECS hardware.

Implementation choices will be finalized after the official planning output and inspection of current Kiosk API/MCP contracts.

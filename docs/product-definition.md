# Kiosk Vision — Product Definition

## Product statement
Kiosk Vision is Kiosk's AR product-intelligence experience. It connects a person's view of a real-world product to business product information, explains important details conversationally, and helps the person decide whether the product fits their needs.

The first focused use case is laptops and computing devices. The architecture should allow other product categories later.

## Problem
Specifications are dense and difficult to compare. A shopper may see a laptop but struggle to understand what its GPU means for their work, whether its memory can be upgraded, or whether it is a better choice than another device.

## Core experience
1. Resolve a supported target using visible appearance, model label, barcode/QR, or a controlled demo target.
2. Confirm the product identity and business context; allow correction.
3. Speak two or three meaningful highlights, not the entire specification sheet.
4. Answer focused questions about CPU, GPU, memory, storage, display, ports, battery, and other supported attributes.
5. Explain RAM/SSD upgradeability only from evidence for the exact model/configuration.
6. Ask the user's intended use: programming, gaming, video editing, design, study, or general use.
7. Ask one useful follow-up only when it changes the recommendation.
8. Recommend and compare devices, explaining fit, trade-offs, and uncertainty.
9. Offer an optional business handoff only when a supported capability exists. A pending request is not payment or confirmed fulfilment.

## Interaction model
- Glance: subtle spatial marker, identity, one short spoken cue.
- Explain: highlight one component/feature while speaking a concise explanation.
- Explore: follow-up questions, upgradeability, comparisons, recommendations.

Keep the visual field uncluttered. Avoid tiny text, dense dashboards, persistent panels, excessive animation, and unsolicited narration.

## Voice behavior
The user controls when to start and continue. Support interruption, repeat, more detail, and mute. Use clear listening/speaking/ready states. Speak in short plain-language turns and do not talk over the user.

## Product truth
The camera sees the exterior. It cannot inspect RAM modules, SSDs, GPU dies, or other components hidden inside an opaque chassis. Internal specifications must come from a source tied to the exact model/configuration. Label exploded views as explanatory illustrations, not live camera views. If identity is uncertain, ask the user to confirm.

## Recommendations
Base recommendations on stated needs and verified attributes. Explain why the product fits, where it may be insufficient, relevant trade-offs, and unresolved assumptions. Do not treat one specification as a complete measure of suitability.

## Initial scope
In scope: SPECS Lens prototype, independent web experience and browser simulation, known demo-target resolution, structured product information, component explanations, comparisons, workload recommendations, explicit sample/live labels.

Out of scope: universal recognition, X-ray detection, full merchant portal, unverified live inventory/pricing/warranty, payment processing, production multi-merchant onboarding.

## Success
A person can identify a known demo laptop, understand at least two features, ask a component question, compare it with another catalogue item, and receive a reasoned recommendation without invented facts or visual clutter.

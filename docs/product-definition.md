# Kiosk Vision — Product Definition

## 1. Product vision

**Kiosk Vision makes the physical world an interactive gateway to commerce.**

It is Kiosk's augmented-reality experience layer: people can look at a real-world business, place, or product and connect directly to the digital business ecosystem behind it. They can discover what is available, understand what they are seeing, ask questions, interact with the merchant's capabilities, make decisions, and continue toward supported commercial actions.

This is not a specification viewer, a product-rating tool, or a comparison-only shopping assistant. Product intelligence is one part of the experience. The larger ambition is to collapse the distance between seeing something in the physical world and engaging with the business that offers it.

## 2. The shift

Today, physical discovery and digital commerce are disconnected. A person sees a product or enters a store, then has to search for the business, find its website or catalogue, identify the right item, ask questions through another channel, and figure out what to do next.

Kiosk Vision brings those steps into one contextual experience. The physical object or place becomes the starting point; Kiosk connects it to business identity, offerings, knowledge, and available actions.

## 3. The core experience

1. **See the world.** The wearer looks toward a supported product, display, storefront, or business context.
2. **Recognize and resolve.** Kiosk Vision identifies a supported target and resolves it to a known business or catalogue entry using an available recognition method.
3. **Reveal the business.** Present the business identity and relevant digital presence — not just an isolated object label.
4. **Discover offerings.** Explore products, services, categories, and available merchant information.
5. **Understand naturally.** Ask questions by voice and receive useful explanations grounded in the business's data.
6. **Explore in context.** Inspect product features, ask about components, understand differences, and discover relevant alternatives.
7. **Make a decision.** Receive contextual assistance based on the person's stated needs and the information the merchant provides.
8. **Engage the business.** Use available capabilities to ask a question, make an enquiry, request a reservation, or initiate an order where supported.
9. **Continue the commerce journey.** Connect the physical discovery moment to the merchant's supported next step. Never imply payment, confirmation, or fulfilment unless the connected system actually completes it.

## 4. First experience: computing products

Laptops and custom-built PCs are the first proving ground because they demonstrate the depth of contextual interaction possible.

A person looks at a laptop. Kiosk Vision resolves the product, connects it to the merchant's catalogue, and introduces the most relevant details. The person can ask:
- What GPU does this configuration have, and what does it enable?
- Can the RAM or SSD be upgraded?
- What kind of display is this?
- Is it suitable for the kind of programming, gaming, editing, or design I do?
- What alternatives does this business offer?
- How does this compare with another laptop or a custom-built PC?

The system can then ask a focused question about the person's intended workload and help them choose. This product understanding is in service of a larger journey: discovering the merchant's offering and engaging with the business.

## 5. Interaction model

- **Discover:** a subtle spatial cue establishes what has been recognized and which business it belongs to.
- **Reveal:** the relevant business or product context appears without overwhelming the view.
- **Converse:** voice becomes the primary way to explore information and ask questions.
- **Act:** the experience presents the next available merchant action when the connected business supports it.

The experience should feel like the digital layer of the physical world — not a conventional website floating in front of the user's eyes.

## 6. Voice and spatial design

Voice is the primary interaction channel; spatial visuals provide context and focus. Keep overlays sparse, anchored, and relevant. Reveal one useful piece of information at a time. The wearer must be able to interrupt, repeat, ask for more, or mute. Do not talk over the user or narrate every object continuously.

Use concise listening, speaking, and ready states. Avoid tiny text, dense dashboards, excessive panels, and decorative animation that competes with the environment.

## 7. Recognition and product truth

The camera sees the exterior of an object. It cannot inspect components hidden inside an opaque laptop chassis. Product identity must be resolved using supported visual recognition, visible model text, a barcode/QR, or a controlled demonstration target.

Internal specifications must come from a source tied to the exact model and configuration. An exploded view is an explanatory illustration, not a live view through the chassis. If the target cannot be identified confidently, ask the wearer to confirm it.

Every response must distinguish verified product facts, merchant-provided information, demonstration data, and generated explanations or recommendations.

## 8. Platform and ecosystem

Kiosk Vision is independent from the existing Kiosk frontend and is designed as a distinct application and experience layer. It integrates with Kiosk Core and Kiosk MCP through documented contracts. It must not assume that future Kiosk Intelligence or Kiosk Commerce services already exist.

The business, catalogue, and commerce contracts should remain platform-independent. SPECS-specific camera, spatial, voice, and device behavior belongs in a wearable adapter. A future adapter for another AR platform would be a separate implementation, not an assumption that the same Lens runs everywhere.

## 9. Initial scope

**First proving slice**
- SPECS Lens experience in Lens Studio Preview.
- Physical-world recognition/resolution for controlled demo targets.
- Business identity and product discovery.
- Voice-led product and business questions.
- Contextual product exploration and alternatives.
- A clear next step into an available merchant interaction.
- Independent web experience that communicates the broader physical-world commerce vision.

**Later expansion**
- More physical business and product categories.
- Richer business discovery and contextual understanding.
- Deeper merchant interactions and commerce workflows.
- Additional wearable/platform adapters.
- Transactional capabilities only through secure, authorized commerce infrastructure.

**Not claimed in the first build**
- Universal recognition of every object or storefront.
- Seeing through opaque objects.
- Live stock, price, warranty, or fulfilment without connected authoritative data.
- Payment processing or completed transactions where no payment integration exists.
- Production-grade multi-merchant onboarding.

## 10. Product success

The first demonstration should make the larger proposition unmistakable: a person looks at something in the physical world, Kiosk connects that moment to the right business and offering, the person can understand and interact naturally, and the experience points toward a real merchant action where one is available.

The laptop journey is the proof point. **Physical-world commerce is the product.**

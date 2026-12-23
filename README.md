# Kiosk Vision

**Kiosk Vision turns the physical world into a connected commerce surface.**

It is Kiosk's augmented-reality commerce experience: a new way for people to discover businesses and products around them, understand what they are looking at, interact with merchants, and move naturally from real-world discovery toward a commercial action.

A product is no longer just something a person sees on a shelf, table, showroom floor, or in someone's hands. Through Kiosk Vision, it can become an interactive entry point into the business behind it — its catalogue, product knowledge, services, and commerce capabilities.

> **Status:** Independent product in early development, with a SPECS Lens prototype as the first experience. The broader commerce vision is the product direction, not a claim that every capability is already deployed.

## The vision: commerce begins in the physical world

Imagine looking at a laptop in a store. Kiosk Vision recognizes the product or its business context and brings the merchant's digital presence into the moment.

The wearer can ask what the product is, hear what matters, explore its components, discover alternatives, understand whether it fits a particular need, ask the business a question, and continue toward the next available action — without leaving the physical environment or searching through disconnected pages.

The same principle extends beyond laptops. A storefront, product, display, menu, service point, or physical business can become a doorway into its Kiosk-powered experience.

**Kiosk Vision is not a specification viewer or a comparison-only application. Product understanding is one capability inside a much larger physical-world commerce experience.**

## What Kiosk Vision brings together

- **See:** connect the physical object or place to a known business or product.
- **Discover:** reveal the business, its catalogue, offerings, and relevant context.
- **Understand:** explain products and services through natural, voice-led interaction.
- **Interact:** let people ask questions and engage with the business's available capabilities.
- **Decide:** explore options and make informed choices with contextual assistance.
- **Act:** connect discovery to supported commerce actions such as enquiries, requests, reservations, or orders as those capabilities become available.

The experience should feel immediate and spatial — not like a conventional shopping website pasted onto a pair of glasses.

## The Kiosk ecosystem

| Layer | Responsibility | Position |
|---|---|---|
| Kiosk Core | Business discovery and identity | Existing platform |
| Kiosk MCP | Business-agent connectivity | Existing platform |
| Kiosk Intelligence | Visual recognition and contextual understanding | Future capability |
| Kiosk Commerce | Reservations, orders, transactions and rewards | Future capability |
| Kiosk Vision | Physical-world AR discovery and commerce experience | This project |

Kiosk Vision is the experience layer. It connects people in the physical world to the Kiosk business ecosystem. Kiosk Intelligence and Kiosk Commerce are future platform capabilities and must not be represented as already deployed.

## First proving ground

The first merchant demonstration is **Emperor's Digital Ltd**, Port Harcourt. Permission has been given to use the business identity. Its catalogue is currently empty, so initial laptop and PC entries will be explicitly marked as demonstration data until the merchant confirms actual products, prices, availability, and claims.

Computing products give us a rich first experience: people can discover a device, hear what makes it distinctive, ask about its components and upgradeability, explore alternatives, and move toward a merchant conversation.

## Experience principles

1. **The physical world is the starting point.** The experience begins with what the person is looking at, not with a search box.
2. **Commerce, not a spec sheet.** Product explanation supports discovery, interaction, decision, and action.
3. **Voice-led, spatially aware.** Keep the view clear; reveal the right information at the right moment.
4. **Truth is foundational.** Distinguish verified facts, merchant-provided information, sample data, and recommendations.
5. **No fictional perception.** The camera cannot see through an opaque device. Hidden components are explained from verified records or clearly labelled illustrations.
6. **Open ecosystem.** Keep commerce and business contracts independent of any one wearable platform.

## Repository map

- docs/product-definition.md — physical-world commerce vision and experience
- docs/architecture.md — proposed boundaries and data flow
- docs/data-integrity.md — catalogue provenance and claim rules
- docs/experience-flow.md — physical-world customer journey
- docs/validation-plan.md — acceptance journeys
- docs/roadmap.md — phased delivery
- devpost/ — reserved for official Learn AR with SPECS generated files

## SPECS development setup

On the development PC:

```bash
npx skills add challengepost/learn-specs --all -y
```

Then in Kiro run: `Run the plan-lens skill.`

Preserve the generated `devpost/` planning materials. Build using the required CLAD and Lens Studio MCP workflow and validate in Lens Studio Preview.

## Delivery discipline

The first SPECS build proves a compelling slice of the larger vision. It does not need to implement every commerce capability at once. We will prove the physical-world entry point, product/business context, natural interaction, and a meaningful path to merchant engagement — then expand the connected commerce journey through verified Kiosk capabilities.

The browser experience will make the wider vision explorable while clearly identifying simulated recognition and demonstration data. It is not a claim that a browser can reproduce SPECS hardware.

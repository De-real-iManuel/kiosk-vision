# Product Catalogue and Data Integrity

## Demonstration merchant
Emperor's Digital Ltd, Port Harcourt, is the planned demonstration business. Permission has been given to use the business identity. Its catalogue is currently empty. Permission to use the identity does not make invented products, prices, stock, warranty terms, or service promises verified merchant facts.

## Demonstration catalogue
The initial catalogue may contain 5–10 illustrative laptops, gaming laptops, MacBooks, and custom-built PCs. Every invented entry must be marked sample/demo. Do not present fictional configurations as official manufacturer configurations. Verify exact real-model configurations before attaching specifications.

## Provenance fields
A normalized record should support stable product ID, business ID, display name/category, image reference and rights/source, specification values and units, source for important specifications, verification status, data status, last verified/updated timestamp, and price/availability/warranty status when supplied.

Finalize the exact schema after reviewing Kiosk Core's current product schema. Prefer documented extensions over duplicating existing fields.

## Evidence rules
1. CPU/GPU/RAM/storage/display facts must match the exact model and configuration.
2. Upgradeability requires model-specific evidence; variants may differ.
3. Do not infer OLED/IPS, refresh rate, resolution, or size from appearance.
4. Never invent price or stock.
5. Never infer warranty or delivery policies.
6. Use supplied or properly licensed images and match each image to the correct item. A stock image is not proof of the exact unit for sale.
7. Recommendations are inferences, not manufacturer specifications or merchant promises.

## User-facing labels
Use clear labels: Demo configuration, Merchant-provided, Manufacturer-verified, Not confirmed, Price unavailable, Availability not connected.

## Lifecycle
Create sample records; attach sourced images; verify real-model claims; ask the merchant to replace sample data with actual products; only then expose confirmed stock, pricing, warranty, or fulfilment as live merchant data.

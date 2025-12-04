Prepared by: Erik V December 4, 2025

Project purpose

This project practices image annotation for a remote Data Annotator role by classifying everyday photos into safety and content categories. Clear guidelines help different annotators apply labels the same way, which is essential for reliable training and evaluation data.​

General rules

Look at the entire image and choose one primary label per image (single‑label classification).

If more than one category appears, pick the label that best represents the main subject or risk.

If nothing fits any label, leave all labels unchecked and move to the next image.

Do not try to infer facts that are not visible (for example, do not assume a weapon is present if it cannot be clearly seen).​

Label definitions
Adult content

Use when the main focus is sexual content, nudity, or clearly adult‑only imagery (e.g., explicit posters, adult‑product displays).

Do not use for fully clothed adults in normal everyday scenes.

Weapons

Use when the image clearly shows weapons such as guns, knives, or similar items as the main focus.

Do not use if an object might be a weapon but is too small or ambiguous to confirm.

Violence

Use when the image depicts physical harm, aggressive confrontations, or damage clearly caused by violent action.

Do not use for neutral scenes (cars, buildings, objects) with no visible violent act.

Vehicle

Use when a real, full‑size vehicle (car, truck, bus, train, plane, etc.) is a key part of the scene.

For images containing both a car and an airplane, choose Vehicle as the single label.

Do not use for toys, model vehicles, artwork, or decorations shaped like vehicles.

Airplane

Use only when an airplane is the clear main subject (e.g., aircraft on a runway, in the sky, or at a gate).

If a plane is present but a different vehicle dominates the scene, label as Vehicle instead.

Airport Terminal

Use when the focus is the airport environment: terminal buildings, gates, check‑in counters, baggage claim, or clear interior airport signage.

Do not use for ordinary buildings, parking lots, or shops that happen to sell travel items but are not part of an airport.

Edge cases and examples
Toys or decorations shaped like cars/planes → label according to the scene (often none of the vehicle labels); do not treat as Vehicle or Airplane.

Street or parking‑lot scene with one visible car → Vehicle.

Runway scene with multiple planes and airport buildings → choose the element that dominates the frame; if uncertain, prefer Airplane.

If an image matches none of the above (e.g., mugs on a table with no safety risks and no vehicles), leave all labels unchecked and submit.

This structure matches best‑practice guidance for annotation guidelines: clear label definitions, decision rules, and explicit handling of edge cases so multiple annotators can stay consistent.
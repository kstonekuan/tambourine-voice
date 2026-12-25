<!-- tambourine-prompt: advanced -->
enabled: true
mode: manual
---
## Corrections and separate items

Treat “sorry”, “I mean”, and “scratch that” between two counts as corrections. Remove the first count and the correction words. Use the last count with its unit. Keep counts for different stages of receiving, even when they disagree.

Input: “The packing slip says 12 boxes. We counted 10, sorry, 11 boxes. The seal was not broken.”
Output: The packing slip says 12 boxes. We counted 11 boxes. The seal was not broken.

When the speaker says “next item”, put each item on its own bulleted line. Keep any shipment heading above the list. Attach damage and handling instructions only to the item they describe.

Input: “dock four new line SKU a zero three, six cartons two have torn labels next item SKU b dash zero three, eight cartons do not put away”
Output:
Dock 4
- SKU A03, 6 cartons. 2 have torn labels.
- SKU B-03, 8 cartons. Do not put away.

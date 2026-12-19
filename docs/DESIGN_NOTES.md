# Design notes: model versus paper (verify before publishing)

Values below were measured from the STL meshes in this repo and compared with the paper draft.

| # | Item | Paper | Model in this repo | Check |
|---|------|-------|--------------------|-------|
| 1 | Focuser thread size | M56 × 5.5 | Shaft OD ≈ 29.9 mm, flange Ø52 mm, pitch 5.5 mm | The model is much smaller than M56. The paper says the Hadley design was *downscaled*; state the real thread size used. |
| 2 | Focuser travel | 72 mm | 47.5 mm from the 0-turn position until the disc meets the base top | Quote the travel of your own printed part. |
| 3 | Fine-focus resolution | 1/100 turn (3.6°) = 55 µm, "well within manual control" | DOF ≈ 1.3 µm | 55 µm is about 40× the depth of field, so a hundredth of a turn is far too coarse to land inside the focal plane. About 1/4000 turn (0.09°) would be 1.4 µm. Rephrase or add fine-focus. |
| 4 | Fig. 1 labels | "Collet / RMS adapter" | The second Fig. 1 image shows a helical-thread part with a flange | Check the label against the picture. |
| 5 | Objective | Real 45× / 0.65 objective | Simplified generated solid (component 05) | Cosmetic only. |
| 6 | Working distance | n/a | 0.6 mm assumed | Replace with the datasheet value of your objective. |

Viewer facts: thread seat −87.5 mm, thread axis y = 3, MIN_TURNS = −8.63 (disc touches base top), slide held at z = 132.5 specimen plane.

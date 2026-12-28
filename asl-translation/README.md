# ASL Translation — iPhone Prototype 0.2

## Run on iPhone
1. Open the HTTPS page in Safari: https://esixenterprises-hue.github.io/asl-translation/
2. Tap **Start camera** and allow camera access.
3. Keep hands visible in good lighting. Tap **Stop camera** when finished.
4. Optional: Safari Share → Add to Home Screen.

This version is designed for a portrait phone screen and tries the GPU delegate first, then falls back to CPU if GPU setup fails.

## Current capability
This is a hand-landmark tracking test only. It can display up to 2 hands and their 21 landmarks. It does not yet recognize signs, infer ASL grammar, or translate sentences.

## Privacy
Camera frames are processed locally in the browser by this page. The page fetches the MediaPipe JavaScript library and model from public CDNs. No application server or recording feature is included.

## Next engineering milestones
1. Verify Safari camera access and stable landmark tracking on the target iPhone.
2. Add face and upper-body landmarks, preserving synchronized time sequences.
3. Create a consent-based, signer-diverse evaluation dataset.
4. Train and evaluate temporal sign recognition.
5. Add ASL linguistic structure and English translation.
6. Evaluate with Deaf and fluent ASL users before making translation claims.

Do not use research datasets or models commercially unless their licenses explicitly permit it. Dataset access does not automatically grant redistribution or commercial rights.

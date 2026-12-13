# Code0 Testing Reflection

## How Code0 Was Used

Code0 was used to analyse the Sahayak Chrome extension repository, identify important configuration and implementation details, and trace communication between the background service worker, message router, side panel, and options page.

## Independent Verification

I independently checked the generated findings against the relevant source files, including:

- manifest.json
- background/service-worker.js
- background/router.js
- sidepanel/panel.js
- options/options.js

I also performed browser-based checks to verify extension loading, options page loading, and settings persistence.

## Key Learnings

- AI-generated findings should not be accepted without verification.
- Source-code inspection and runtime testing serve different purposes.
- Evidence and reproducible test steps are important for reliable QA.
- Testing should distinguish between expected behaviour and observed behaviour.

## Limitations

Code0 helped accelerate source-code analysis, but browser-based verification was necessary to confirm the observed application behaviour. The completed tests do not represent exhaustive application coverage.
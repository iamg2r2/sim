# Interactive Learning Lab

A small GitHub Pages-ready site that brings together two standalone simulations:

1. **How WhatsApp Works** — follows a message from Sam to Gopi, illustrating encryption, packets, server delivery and receipts.
2. **Sam’s Classroom** — a 3D classroom diorama for exploring gamification, game-based learning and simulation-based learning.

## Publish with GitHub Pages

1. Create a new GitHub repository.
2. Extract this ZIP file.
3. Upload the contents of this folder to the **root** of the repository (so `index.html` is at the repository root).
4. In GitHub, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select your main branch and the `/(root)` folder, then save.
7. Wait for GitHub Pages to publish the site. The repository’s Pages URL will be shown in that section.

## Files

- `index.html` — landing page and simulation directory.
- `simulations/whatsapp-message-journey.html` — WhatsApp message journey simulation.
- `simulations/sams-classroom.html` — classroom engagement simulation.

The classroom simulation loads Three.js from a CDN, so an internet connection is required for its 3D scene. The WhatsApp simulation is self-contained.

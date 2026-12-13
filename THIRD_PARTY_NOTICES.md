# Third-party notices

This inventory refers to the Community application ZIP: the cited `licenses/` files are included with the application, not with this documentation repository.

Local build uses the exact versions in package-lock.json. React, React DOM, Scheduler, Lucide, GSAP and Lenis are bundled into the browser output; fonts are embedded from the local assets folder. Build tools and test tools are development dependencies.

- esbuild 0.25.12 — MIT — licenses/esbuild-LICENSE.txt (standalone IIFE conversion at build time)

- react 19.3.1 — MIT — licenses/react-LICENSE.txt
- react-dom 19.3.1 — MIT — licenses/react-dom-LICENSE.txt
- scheduler 0.28.0 — MIT — licenses/scheduler-LICENSE.txt
- lucide-react 0.468.0 — ISC — licenses/lucide-react-LICENSE.txt
- gsap 3.15.1 — Standard "no charge" license, https://gsap.com/standard-license — licenses/gsap-LICENSE-notice.txt (upstream copyright notice and license reference; not MIT)
- lenis 1.3.30 — MIT — licenses/lenis-LICENSE.txt
- tailwindcss 4.3.5 — MIT — licenses/tailwindcss-LICENSE.txt
- @tailwindcss/vite 4.3.5 — MIT — licenses/tailwindcss-vite-LICENSE.txt
- vite 6.4.6 — MIT — licenses/vite-LICENSE.txt
- @vitejs/plugin-react 4.7.0 — MIT — licenses/vitejs-plugin-react-LICENSE.txt
- typescript 5.9.3 — Apache-2.0 — licenses/typescript-LICENSE.txt

## Fonts

- Inter @fontsource/inter 5.3.1 — SIL OFL 1.1 — licenses/Inter-OFL.txt
- JetBrains Mono @fontsource/jetbrains-mono 5.3.1 — SIL OFL 1.1 — licenses/JetBrains-Mono-OFL.txt

The unmodified upstream font files include Latin, Latin Extended and Vietnamese subsets at weights 400, 500, 600 and 700. Font files and their license notices must travel with redistributed source; the standalone preview embeds these original bytes.

## Scope

This document is a package inventory, not legal advice or a claim that dependency auditing has been completed. The lockfile contains the full transitive graph and integrity hashes. npm install was run with package lifecycle scripts disabled. Layer 3 adds GSAP and Lenis. The canvas renderer remains local code with no additional drawing dependency. GSAP is covered by its own standard license and must not be represented as MIT.

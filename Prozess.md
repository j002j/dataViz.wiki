# Setup

# Structure 

[Data base schema](https://mermaid.live/edit#pako:eNqNVltvokAY_SuTedZGuwItb16oNbsW49JkuzEhAzPCZGGGjENSa_3vO1xFilqf4Lue78z5Rg7Q55hAExIxoygQKN4wAKYL5w18fvb7_ABerMX8eWK_rp9tewZMEKJdO2SxHM8t5fI5k4iy3H-ediVw-st2nhcvc3c6dqy5va6r1o7frxPnbWWdehdlyrAYJTSKkNi7mEjiS8rZ7hTa6a0arO3Vypq5FapEcJz65GbexJ69uavx2nEnE_tP1etSVnuahWMtT_hatS4EC7IlgjCfYNfbf4-0MtNHkgRc0A9yTnbF6eWGlBUpN1lUQmggzJmoBXLIngCgTAKfyr1LMVj9LGw7KSgLAEMxKQ0-Yoxg4HEeEcRAYfU8_g4keZfluy-IGgm7SIKZmt1ZLK3cc_wqukZzRmgQejwVIee4iaKJ7OmbyC4CaSOugJ0024BEYxSQW1A6sbdwbmlE3ATJsLBihUrSmKijT2QqcoQ1jq6DbGK6hAacdVSz8yRRlbPWp3Als4AyFLnVaNcBgYKkiCuNKhygYVNMpwyrVq7i0q3qgla95hEUrg071vI7W-6mDkvsnfzfYLeu3lrbRnmP472KF9LNdHC7fhZVGNQwUXYzbinOFqkpno59b04UcRlmZJXL3rVmksriqMqKXy6Crnq71JP75KtIu_q1xipTO2fI75iuflSS-Apj3fQ-fRfZpdFayH0ecdF5Ig2BIqmCvVQWV-QR9mAgKIbmFkU70oMxETHK3mE-5gbKkKjLBJrqESPxbwOVUlVSgthfzmNoSpGqNMHTIKxe0iQTevmnXEcQhomYqu2Q0NTyAtA8wHdo6sbdyNCGo9GjNlQ_Xe_BPTT794PhnfEw0IxHzdCNB-Ph2IMfecvh3VDThvpgoD-OdE3_Ydz3IMFUcrEsvgjyD4Pjf8emqFY)

# UI
#### **Library Versions & Notes**
| Library | Version | Note |
| :--- | :--- | :--- |
| `svelte` | 5.46.0 | Uses the new Snippet/Children pattern in layouts. |
| `@cosmos.gl/graph` | 2.6.2 | Requires a `div` container (not just a `canvas`). Uses `Float32Array` for GPU performance. |
| `vite` | 6.4.1 | Handles the import analysis for the visualization. |

#### Tests with Demos form Cosmos.gl
Initially we added a demo point cloud (1000x1000) from the deep cosmos.gl website for testing the setup. cosmos.gl uses js which had to be adapted to the lifecycle and architecture of Svelte. Because Cosmos.gl is written in "Vanilla" JavaScript, it follows an Imperative approach, while Svelte follows a Declarative approach.
* The Cosmos Approach (Imperative): The library manually creates HTML elements (using document.createElement) and manages the DOM directly. It expects the "stage" to be ready the moment the script runs.
* The Svelte Approach (Declarative/Lifecycle-based): Svelte manages the DOM for us. Components exist in a "Lifecycle" where the script often runs before the HTML is actually rendered on the screen.

_The Problem: Timing & DOM Access_
Thus the *problem* lies in Cosmos trying to access the DOM (the div) immediately upon script execution. But in SvelteKit, the DOM isn't ready until the component "mounts" (Hence the method OnMount). Attempting to initialize the graph here results in a null reference error.

_The Solution: Lifecycle Encapsulation_
1. onMount Hook: We encapsulated the new Graph() logic inside Svelte's onMount function. This ensures the library only initializes once the browser has fully rendered the container div and handed the reference to our script.
2. bind:this: Instead of searching the DOM for an ID (like the demo does with JS), we used Svelte’s bind:this={containerElement} to pass the specific element directly to the engine.
3. Memory Management: For performance and stability, we implemented the "Unmount" pattern. By returning a function inside onMount, we call graph.destroy() when the user leaves the page. This prevents "memory leaks" (where the engine keeps running in the background), ensuring the GPU is cleared during navigation.

_current bugs when displaying the demo:_
the graph floats to the upper with (assuming its the (0,0)). this is bypassed by positioning the camera view. It is still no ideal and visually Perfect solution (as of 2nd January 2026). ==> fitView and graph.fitView(0);

# Leanrings and Fails 



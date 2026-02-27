
# Frontend & UI
#### the Design 
[Figma prototype and design](https://www.figma.com/design/xWFdUtSlsngfeJKi33LZEx/Portfolio?node-id=0-1&t=JhhHZ7DehM6H0LSy-1)

The UI design should mirror and pick up on the data science approach for this project. This design choice should amplify the projects goal: putting a data approach to memes and images form the real world. It aims at  bridge the gap between data science, computer vision and real street images. 

Part of the visual language thus is borrowing elements from data science such as  matrix grid, harsh contrast and bounding boxed. 
The matrix aesthetic on the landing page frames the site as an experiment interface, aligning with the project’s blend of fashion sociology and data science. It is composed of harsh lines, contrasts, grids and Images from the data set sets the mood of the project. It echos the analytical approach and feature grids from ML, showing this website is trying to put a data approach to lifestyle topics and fashion. The flicker of of the landing page hint at underlying models that are scanning, clustering and updating visual signals.

The bright green and high contrasts create an unnatural colour scheme stressing the analytical, man-made data science approach. 

We use OpenCV for scanning the people and items in the images. OpenCV uses Bounding boxes which are picked up on in the design: the buttons as well as the cover image on the ABOUT section have these bounding boxes included. The about section additionally has a parallax added to add to the feel of live annotation/detection. Thus, the UI is labeling parts of the narrative/Ui-components in the same way the model labels clothing in street images. creating a close eccho between the UI design and the project's approach to using OpenCV for scanning for clothing items. 
The result is a consistent visual metaphor: the website is itself a detection window into urban fashion data.

The point cloud turns semantic relationships into an explorable map, embodying the promise that users can navigate urban culture not only by fixed categories but by similarity. Each dot represents an item or an outfit (aka a combination of clothing items) positioned by similarity. Showing semantic proximity in a point cloud lets the users see clusters of related styles instead of reading category labels: the closer points lie the more similar they seem and vice versa. 

#### storytelling choices

_**What storytelling elements do we have? And Key Questions:**_

The main interaction on our website is by clicking and exploring a point cloud. Users don’t just read about fashion patterns over time, but are able to uncover them themselves through time. The main storytelling elements include:
an Interactive point cloud: Viewers explore the “universe” of outfits by hovering over points and seeing the corresponding image appear. This turns abstract dots into real people, items and looks.
Live filtering in the cloud: Users can filter by item category, year, colour and place. The point cloud changes in real time and reshapes, thus visually narrating how  the fashion landscape changes under each lens.
Temporal views: Time-related and colour filters let the users look though seasons or years, watching styles fade in and out of popularity like a moving timeline.

The Key questions the website addresses? 
* What combination of items exist? 
* outfit popularit: What combination of items are the most common? 
* item popularity: How often does this type of clothing item occur? 
* time X clour: When was which colour the most popular?
* image based toolip: How bold are people dressing?

The User Interaction Flow: 
1. Visits landing page 
2. Enters the point cloud 
3. explores the point cloud: Play and interact with the filters, hover over points to see the image behind each point 
4. Discovery: notice which styles cluster, which colours rise and fall, and how your impression of fashion (combination) compares to the data


# Technical Choices

#### **Library Versions & Notes**
| Library | Version | Note |
| :--- | :--- | :--- |
| `svelte` | 5.46.0 | Uses the new Snippet/Children pattern in layouts. |
| Tailwind CSS + custom app.css | | Styling | 
| formerly: `@cosmos.gl/graph` | 2.6.2 | Requires a `div` container (not just a `canvas`). Uses `Float32Array` for GPU performance. |
| currenrly: Embedding Atlas (`embedding-atlas/svelte`) | | Visualizations: WebGPU-accelerated and provides built-in tooltip and selection callbacks | 
| `vite` | 6.4.1 | Handles the import analysis for the visualization. |
| Python (`generate_feature_matrica.py`) | | pre-processing: Offline script that generates embeddings and produces the coordinate CSVs | 
| .csv files | | processed datapoints for vizualization | 
| app.py | | Flask server, exposes `/api/items` and `/api/outfits` | 
| EmbeddingView.Svelte | | hold the logic for displaying the point cloud  | 
| StarterKitLayout.svelte  | | has the payout for the poointcloud page  | 

**_Svelte _** offers a high-performance and inetracivity in ata-heavy ui. It compiles components to minimal JavaScript at build time instead of shipping a large runtime, which keeps bundle sizes small and improves load times for users. SvelteKit provides server-side rendering ensuring that the first page loads quickly while enabling a highly dynamic client-side experience. This is especially important for data-driven websites where users expect fats feedback when applying filters to the point cloud. 

_**Tailwind**_ provides low-level utility classes (e.g. test-center) that are added directly into the HTML tags. This means styling is added right next to the components they affect. tailwind simplifies responsive design by enabling breakpoints and variants (e.g. md: lg:) which make it easy to adapt layout to different screen sizes. 

#### Workflow
```
generate_feature_matrica.py

        ↓ (produces CSVs with x/y coords)

app.py  →  /api/items  /api/outfits

        ↓ (JSON)

SvelteKit frontend

        ↓ (converts to typed arrays)

EmbeddingView (Embedding Atlas)
```

_**UI Components & Design System**_

**_+page.svelte_ Landing Page**
A two-section layout. A tall hero section (120vh) shows a tiling animated GIF that bleeds past the viewport fold on scroll. Below it, a full-viewport dark menu presents two navigation buttons. Typography and widths are fully fluid using CSS `clamp()` and `min()`.

**_StarterKitLayout.svelte _Layout ** of the main section on the app
Used on the `/globe` route. Provides:
- Top navigation bar with brand name and ITEMS / KITS tab switchers
- Left collapsible filter panel (slides open/closed)
- Bottom collapsible stats panel (slides open/closed)
- Central canvas area housing the `EmbeddingView` point cloud

**_EmbeddingView.svelte _Point Cloud**
Wraps Embedding Atlas. Handles data fetching, typed array conversion, and forwards `onTooltip` and `onSelect` events to the parent layout via callbacks.


## Migration: cosmos.gl → Embedding Atlas

The original renderer (cosmos.gl) was replaced with Embedding Atlas to gain:

- while cosmos.gl offers high-performance graph rendering, embedding atlas offers Semantic data exploration
- embedding atlas is specifically optimized for high-dimensional embeddings
- **WebGPU-accelerated** rendering for large datasets
- **Built-in tooltip support** which eliminates the need for custom DOM management
- **A cleaner selection API** with `onSelect` / `onHover` callbacks
- Better alignment with the project's goal of exploring relationships and embeddings. Instead of plain positioning on x, y coordinates 

_**1st test: Cosmos.gl + Fixed Geometry**_
The first implementation used cosmos.gl with a deterministic geometric layout where each point's position was explicitly computed from its index and mapped to fixed `(x, y)` coordinates in a 2D grid. There was no mapping of relationships between points hence it didn't capture the projects goal as there was no real meaning to proximity between points. It worked as a renderer proof-of-concept, but wasn't capable of representing semantic relationships.

_**2nd test: Pysics-Driven Graph**_
After the static layout, the point cloud was rebuilt as a force-directed graph where points treated as particles with spring physics. The grid structure emerged from link constraints rather than being directly encoded. This made the visualization feel more alive but introduced new questions: what should the points actually represent, and how should their relationships be encoded? The visual grid was an emergent side effect of physics constraints, not a meaningful semantic layout. The data was used straight for m the data base and was not pre-processed in any way. This also made it more difficult to depict meaningful relationships.

_**3rd test: Switching to Embedding Atlas**_
Resulting from the question above (2nd test), the final visualization goal became clear: semantic relationships and scalability matter more than physics or geometric aesthetics. So we switched to Embedding Atlas and used pre-computed UMAP/t-SNE embeddings which already encode the meaningful structure which then the renderer just needs to display. 


## Embedding Atlas 
Why Embedding Atlas and the EmbeddingView approach?

Embedding Atlas has two approaches: EmbeddingViewMosaic and EmbeddingView. 
* _**EmbeddingView**_ uses pre-computed coordinates and the library only focuses on rendering. We generate our own x, y values and put them in an array. The coders implement the filtering, lookup and loading and searching. 
* _**EmbeddingViewMosaic**_ connects directly to DuckDB-WASM that is running in the browser. Here the library manages the entire pipeline: loading data into DuckDB, computing coordinates, rendering, filtering, and searching.

Given the time and scope and for performance reasons we chose EmbeddingView and compute the coordinates offline with generate_feature_matrica.py using UMAP. The Mosaic approach requires more time and knowledge to implement. It is more complex as data needs to be loaded into DuckDB-WASM. This approach also gives us full control over the data pipeline: we decide how embeddings are computed, how filters are applied, and how different point clouds (items vs outfits) are loaded and switched. EmbeddingViewMosaic would unlock even more capabilities in the future, but at the cost of a steeper learning curve and a significantly more complex implementation.

## Challenges and Learnings 

_**Understanding the two layer architecture of the point cloud.**_ It consists of: 
A WebGL layer that renders the actual points
An SVG layer on top that handles user interaction, such as hover and click
At first, the console only showed the SVG layer, which made it seem like the point cloud was a static image with no interactive capabilities. The library’s TypeScript definition files revealed that the querySelection function (an async function that resolves the nearest data point to a given coordinate) was missing from our implementation. Without querySelection, the interactive layer remained empty and thus hover and click events could not resolve to any underlying data point. Once querySelection was implemented, hovering over points in the UI enabled the correct corresponding tooltip. 

_**stale callbacks**_
A second issue was that the first click after loading the website enabled hover and click effects, but interactions stopped working for other points afterward, unless the website was refreshed. The issue was that onSelection was triggered only once and never fired again. The issues lay in the svelte wrapper that captures component props at mount time inside the onMount. This means callbacks were only registered once. So onSelection was triggered only once and then never again. By using the querySelection function in addition with a simple onclick handler on the container div, the library's stale callback was completely bypassed.

_**Normalizing coordinates**_
Initially, the coordinates we generated were very large integers. As a precaution (and under the suspicion that it might be contributing to interaction issues), we normalized them into the range (-1, 1). To keep hover and selection behavior consistent, we stored the normalized coordinates back into rawData so that rendering used the exact same values. This ensured that what the user saw on-screen aligned with the coordinates used by querySelection.

_**Performance considerations with state and data**_
As mentioned, using reactive state on large arrays caused performance problems. It uses proxies to track reads and writes on objects and arrays. While this is powerful for precise updates, it becomes expensive when applied to thousands of points. The issue was that it ended up freezing the UI in the browser. We choose to leave the arrays holding the data (rawData and filteredData) as plain arrays. 

_**The switch between point clouds and avoiding race conditions**_
The website allows users to switch between different point clouds (items vs outfits). Occasionally after switching the wrong point cloud showed briefly before the correct one loaded. This behavior seems to be caused by overlapping fetch requests and whichever request finished last overwrote the view, regardless of whether it corresponded to the most recent user action. This was fixed with two approaches:
* On each switch, we create an AbortController for the previous request and cancel it before starting a new one. This guarantees that only the most recent request is allowed to update the view.
* We display a “loading data” state while new data is fetched and rendered. This makes the transition explicit to the user, smoothing the experience and avoiding confusing partial states.


## Technical optimization
_**Filter indexing**_
The current filter system rebuilds filteredData[] from scratch on every checkbox click. This approach is simple and acceptable at the current scale, but it will become inefficient if the project grows significantly. A better approach would be to build pre-computed indexes (for example, mapping from filter combinations to subsets of row IDs). Then, rather than rebuilding filteredData each time, we would simply look up the corresponding subset and reuse it. This would reduce the amount of work per interaction and make filters more scalable.

_**Faster point selection**_
At the moment, the implementation for point selection manually loops through each row in rawData to find the nearest neighbor. For small-to-medium datasets like ours, this is fine, but with larger datasets it will become a bottleneck. A more scalable solution would be to use a spatial index (such as a k-d tree) or similar nearest-neighbor structure. This would allow queries for the closest point to run in logarithmic time instead of linear time, making hover and click interactions more efficient and responsive as the dataset grows.

_**Potential of EmbeddingViewMosaic**_
Finally, there potential of the alternative approach to Embedding Atlas holds much potential: Embedding Atlas. Switching to EmbeddingViewMosaic in the future would allow us to offload more responsibilities (e.g. coordinate computation, filtering, and searching) directly into the DuckDB-WASM-backed pipeline. This would demand more setup and deeper knowledge but it could provide a powerful foundation for handling significantly larger datasets and more complex queries directly in the browser.

## Notes on performance: How did we handle performance?
Performance was a central concern as a lagging website disrupts the user experience greatly. 

Choosing SvelteKit improves the performance due to its rendering model. The pages are loaded progressively, so the user can start interacting soon after the initial load, while secondary data and assets continue to load in the background.

One key decision was to avoid making the large datasets deeply reactive. Using Svelte’s $state (or deeply reactive stores) on big arrays would cause Svelte to track changes on every element and property, leading to freezes in the browser when many points are rendered. Instead, we store the large collections (rawData, filteredData) as plain arrays and only use reactive state for small, scalar values and lightweight UI flags. This keeps reactivity focused on what actually changes in the interface, not on the full data volume.

The following tools are used to identify resource-heavy elements and optimize the visualization:
* [rStats](https://spite.github.io/rstats/)
* [stats.js](https://github.com/mrdoob/stats.js)



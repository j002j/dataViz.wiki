
# Frontend & UI
#### the Design 
[Figma prototype and design](https://www.figma.com/design/xWFdUtSlsngfeJKi33LZEx/Portfolio?node-id=0-1&t=JhhHZ7DehM6H0LSy-1)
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
|app.py | | Flask server, exposes `/api/items` and `/api/outfits` | 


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


####  UI Components & Design System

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


## 5. Migration: cosmos.gl → Embedding Atlas

The original renderer (cosmos.gl) was replaced with Embedding Atlas to gain:

- while cosmos.gl offers high-performance graph rendering, embedding atlas offers Semantic data exploration
- embedding atlas is specifically optimized for high-dimensional embeddings
- **WebGPU-accelerated** rendering for large datasets
- **Built-in tooltip support** which eliminates the need for custom DOM management
- **A cleaner selection API** with `onSelect` / `onHover` callbacks
- Better alignment with the project's goal of exploring relationships and embeddings. Instead of plain positioning on x, y coordinates 

#### 1st test: Cosmos.gl + Fixed Geometry
The first implementation used cosmos.gl with a deterministic geometric layout where each point's position was explicitly computed from its index and mapped to fixed `(x, y)` coordinates in a 2D grid. There was no mapping of relationships between points hence it didn't capture the projects goal as there was no real meaning to proximity between points. It worked as a renderer proof-of-concept, but wasn't capable of representing semantic relationships.

#### 2nd test: Pysics-Driven Graph
After the static layout, the point cloud was rebuilt as a force-directed graph where points treated as particles with spring physics. The grid structure emerged from link constraints rather than being directly encoded. This made the visualization feel more alive but introduced new questions: what should the points actually represent, and how should their relationships be encoded? The visual grid was an emergent side effect of physics constraints, not a meaningful semantic layout. The data was used straight for m the data base and was not pre-processed in any way. This also made it more difficult to depict meaningful relationships.

#### 3rd test: Switching to Embedding Atlas
Resulting from the question above (2nd test), the final visualization goal became clear: semantic relationships and scalability matter more than physics or geometric aesthetics. So we switched to Embedding Atlas and used pre-computed UMAP/t-SNE embeddings which already encode the meaningful structure which then the renderer just needs to display. 




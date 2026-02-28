# Setup
1.  Initialize a Python virtual environment:
    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```
2.  Install dependencies from `requirements.txt`. Specify the PyTorch CUDA 12.1 index for hardware acceleration:
    ```bash
    pip install -r requirements.txt --extra-index-url [https://download.pytorch.org/whl/cu121](https://download.pytorch.org/whl/cu121)
    ```
3.  Install Detectron2 from the repository source if it fails to resolve via PyPI:
    ```bash
    python -m pip install 'git+[https://github.com/facebookresearch/detectron2.git](https://github.com/facebookresearch/detectron2.git)'
    ```

## Configuration
Define API and client environment variables. Create a `.env` file in the project root containing:
```env
MAPILLARY_TOKEN=<your_mapillary_api_token>
USER_AGENT=<your_custom_user_agent_string>
```
# References
* [DeepFashion2](https://github.com/switchablenorms/DeepFashion2)
* [Detectron2](https://github.com/facebookresearch/detectron2)
* [YOLOv8](https://yolov8.com/)
* [Nominatim API](https://nominatim.org/release-docs/develop/api/Overview/)
* [Mapillary API](https://www.mapillary.com/developer/api-documentation)

# Backend & Preprocessing

## Structure 

[Data base schema](https://mermaid.live/edit#pako:eNqNVltvokAY_SuTedZGuwItb16oNbsW49JkuzEhAzPCZGGGjENSa_3vO1xFilqf4Lue78z5Rg7Q55hAExIxoygQKN4wAKYL5w18fvb7_ABerMX8eWK_rp9tewZMEKJdO2SxHM8t5fI5k4iy3H-ediVw-st2nhcvc3c6dqy5va6r1o7frxPnbWWdehdlyrAYJTSKkNi7mEjiS8rZ7hTa6a0arO3Vypq5FapEcJz65GbexJ69uavx2nEnE_tP1etSVnuahWMtT_hatS4EC7IlgjCfYNfbf4-0MtNHkgRc0A9yTnbF6eWGlBUpN1lUQmggzJmoBXLIngCgTAKfyr1LMVj9LGw7KSgLAEMxKQ0-Yoxg4HEeEcRAYfU8_g4keZfluy-IGgm7SIKZmt1ZLK3cc_wqukZzRmgQejwVIee4iaKJ7OmbyC4CaSOugJ0024BEYxSQW1A6sbdwbmlE3ATJsLBihUrSmKijT2QqcoQ1jq6DbGK6hAacdVSz8yRRlbPWp3Als4AyFLnVaNcBgYKkiCuNKhygYVNMpwyrVq7i0q3qgla95hEUrg071vI7W-6mDkvsnfzfYLeu3lrbRnmP472KF9LNdHC7fhZVGNQwUXYzbinOFqkpno59b04UcRlmZJXL3rVmksriqMqKXy6Crnq71JP75KtIu_q1xipTO2fI75iuflSS-Apj3fQ-fRfZpdFayH0ecdF5Ig2BIqmCvVQWV-QR9mAgKIbmFkU70oMxETHK3mE-5gbKkKjLBJrqESPxbwOVUlVSgthfzmNoSpGqNMHTIKxe0iQTevmnXEcQhomYqu2Q0NTyAtA8wHdo6sbdyNCGo9GjNlQ_Xe_BPTT794PhnfEw0IxHzdCNB-Ph2IMfecvh3VDThvpgoD-OdE3_Ydz3IMFUcrEsvgjyD4Pjf8emqFY)

# Setup


# Backend Architecture

Pipeline executes via modular, decoupled stages. State transitions managed via SQLite3 database (`pipeline.db`) utilizing Write-Ahead Logging (WAL) and concurrent locks.

## 1. Geographic Seeding
**Target Script:** `populate_cities_table.py`
Filters target municipalities from `worldcities.csv` using strict parameters: German jurisdiction, population bound between 150,000 and 5,000,000. Queries Nominatim API to extract JSON bounding boxes for qualifying zones. Commits geographic data to the `cities` table.

## 2. Image Acquisition
**Target Script:** `download_pipeline.py`
Executes asynchronous HTTP requests to the Mapillary API utilizing `aiohttp`. Maximizes spatial density by querying Nominatim for specific Points of Interest (POIs) (e.g., Altstadt, Hauptbahnhof, Universität) to constrain bounding box targets. Subdivides primary bounding boxes into 0.02-degree coordinate grids. Downloads thumbnail binaries and writes spatiotemporal metadata to `images_detected`.

## 3. Pedestrian Detection
**Target Script:** `detection_pipeline.py`
Deploys YOLOv8 for human entity detection within source imagery. Enforces a strict 0.75 confidence threshold. Generates coordinate bounds and extracts cropped pixel arrays to local storage. Implements multithreaded I/O (`ThreadPoolExecutor`) to asynchronously write crops and purge invalid source files lacking target entities. Commits extraction paths to `person_detected`.

## 4. Clothing Segmentation & Extraction
**Target Script:** `clothing_analysis_pipeline.py`
Processes localized person crops via Detectron2. Integrates Mask R-CNN instance segmentation with Keypoint R-CNN pose estimation. Validates categorical classifications against anatomical keypoint restrictions to eliminate topological false positives (e.g., trousers mandate ankle visibility).
Extracts deterministic physical metrics:
* **Color:** Computes normalized HSV vectors mapped exclusively to segmented tensor regions.
* **Texture:** Calculates Laplacian variance across masked grayscale image matrices.
* **Area:** Quantifies pixel ratio of specific garments relative to total crop dimensions.
Writes quantitative output to `clothing_item_detected`.

Anatomical Categories (DeepFashion2 mapped):
1: Short Sleeve Top, 2: Long Sleeve Top, 3: Short Outwear, 4: Long Outwear, 5: Vest, 6: Sling, 7: Shorts, 8: Trousers, 9: Skirt, 10: Short Dress, 11: Long Dress, 12: Vest Dress, 13: Sling Dress.

## 5. Dimensionality Reduction
**Target Script:** `generate_feature_matrix.py`
Aggregates relational database records via Polars DataFrames. Computes cyclic temporal features (sine/cosine functions of month, day, hour) and Cartesian spatial coordinates derived from raw geolocations. Executes PyTorch Autoencoder training (Linear layers, BatchNorm1d, LeakyReLU) to project visual, spatial, and temporal high-dimensional variables into a 2D latent space (`x`, `y`).
Generates distinct environmental configurations (base, time, loc, time_loc) for isolated items and aggregated outfit composites.

*`item_{config}.csv` output schema:*
| Field | Type | Description |
|---|---|---|
| `id` | Integer | Unique item identifier (`id_item`) |
| `x` | Float | Autoencoder embedding geometry |
| `y` | Float | Autoencoder embedding geometry |
| `id_image` | BigInt | Mapillary source file identifier |
| `crop_path` | String | POSIX-formatted relative path string |
| `date` / `time` | String | Substringed timestamp matrices |
| `city` / `state` | String | Parsed location designations |
| `category_list` | String | Stringified category code |
| `color` | String | Vectorized hex equivalent of HSV matrix |

*`outfit_{config}.csv` schema variances:*
| Field | Type | Description |
|---|---|---|
| `id` | Integer | Person sequence identifier (`id_person`) |
| `category_list` | String | Pipe-delimited sequence of internal category combinations |
| `color` | String | Hex representation of the dominant outfit item, determined by area ratio |

## 6. Matrix Visualization
**Target Script:** `visualize_matrices.py`
Consumes PyTorch autoencoder CSV outputs. Generates 8K resolution (7680x5760px) static scatter plots utilizing Matplotlib. Maps distributions via tab20 category indices or magma-scaled outfit item counts. Outputs encoded PNG renders to `data/feature_matrices`.

---

# Notes on Performance 
https://spite.github.io/rstats/
https://github.com/mrdoob/stats.js
* for viewing which Elements use how many resources (potential for optimization)

---

# Leanrings and Fails 
## Database
At first the Idea was to implement a pipeline that does the download and processing pipeline and writes the information to a postgres database inside of a docker image, however this turned out to be too complex for the rapid iterations that we were going through while creating the pipeline itself, therefore we pivoted to using sqlite3, which writes a `.db` file instead of the network based postgres process. For the final deployment we will have to look into a docker deployable solution.

## Optimizations
Throughout the development process of the backend pipelines we iterated through different methods of handleing the images, based on the hardware available. We had access to a few different systems, varying form a server with several GTX 1060 TI gpus, to PCs with RTX 4060 and even a high end server with dual RTX A4000 GPUs. On each system we had to implement different optimization tools, depending on the GPU architecture and system architecture, which caused problems in the database such as some filepaths being written for windows (eg. `D:\cropped_people\` vs `cropped_people/`) which made us have to clean up the database afterwards to get it all fitting.

## UI 
Each test phase has their own learnings and fail:

the Figma prototype: tis was an iterative process and needed regular adjustments and feedback to rework the design and incorporate the feedback given. 

_1st test: Cosmos.gl + Fixed Geometry_:
The Svelte timing problem: cosmos.gl's demo code uses `document.createElement` and expects the DOM to be ready on script execution. Pasting that into a Svelte component caused immediate null reference errors. The fix was learning to respect Svelte's lifecycle: wrapping everything in _onMount_, using _bind:this_ for the container reference, and returning _graph.destroy()_ for cleanup on unmount. This was a good early lesson in the difference between imperative (cosmos.gl) and declarative (Svelte) approaches.

_2nd test: Pysics-Driven Graph_
The camera positioning issue (fitView / graph.fitView(0)) was an ongoing issue. The graph kept floating to the upper corner (likely due to the origin being at (0,0)). The workaround was repositioning the camera on init. This helped, but never fully solved the problem to satisfactory level for the final users. 
